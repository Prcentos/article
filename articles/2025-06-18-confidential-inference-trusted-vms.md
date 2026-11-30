# Confidential Inference via Trusted Virtual Machines
- 日期：2025-06-18
- 原文链接：https://www.anthropic.com/research/confidential-inference-trusted-vms
- 分类：engineering（research 团队发布，工程实现导向）
- 完整报告（与 Pattern Labs 合著）：https://assets.anthropic.com/m/c52125297b85a42/original/Confidential_Inference_Paper.pdf

## 讲了什么

Anthropic 提出一套"机密推理"（Confidential Inference）架构，目标是让敏感数据（用户 prompt 和模型权重）全程保持加密，只在加密计算环境内解密的瞬间才能被读取，并且这个"只有可信环境能解密"这件事有密码学证明。

架构核心是一个极小的"可信加载器"（trusted loader）：它跑在机密虚拟机（TDX/SEV 这类硬件隔离的 TEE）里，对外伪装成一块"虚拟加速器"。推理服务主体全部放在不可信侧（跑在普通 VM 里，频繁更新也没关系），不可信侧只能把加密数据交给 loader，由 loader 解密后喂给 GPU、再加密结果传回。关键设计是信任边界收缩到极致：整个系统的机密性"无论其余部分怎么被攻破"都成立，前提是 loader 本身跑对了。

"loader 跑对了"靠 attestation（远程证明）闭环保证：TPM 作为信任根，度量每一级启动过程，产出一个哈希证明（代码是 CI 签名过的、调试接口已禁用、内存隔离生效）；keyserver 验证这个证明后才下发解密密钥。模型权重走更简单的路径：一直加密存储，在 loader 里解密，永远不离开。文章还指出当前短板：加密内存与加速器之间的安全共享机制尚未成熟，暂时依赖云厂商守住物理数据中心和 hypervisor。

## 关键洞察

1. **信任边界的数学本质**：这套架构的价值不在用了多新的技术（TDX、TPM、attestation 都是十年级的成熟件），而在于把"需要被信任的代码"从整个推理栈收缩到一个小 loader。安全系统的强度 = 信任边界内代码的审计面大小。推理引擎、tokenizer、API 层随便更新随便坏，都不影响机密性——这是"不可信侧可以任意烂"的设计哲学，比"让所有组件都可靠"现实得多。
2. **attestation 是把"我保证"变成"我证明"**：传统上"我们的服务器安全"是承诺，现在变成 keyserver 只认密码学证明。信任从主体（公司）转移到可验证的度量值（hash）。这对自托管场景的启示是：你信任的不是运维的人品，是可以脚本化验证的状态。
3. **诚实承认未解问题**：加密内存与 GPU 之间的安全共享是硬伤（NVIDIA H100 的 CC 模式是目前答案，但生态未完善），文章直接说"暂时依赖云厂商的物理安全"。把信任边界画在哪、哪里是妥协，说清楚，是工程报告的成熟标志。
4. **权重安全与用户数据是同一套机制的两个投影**：用户数据需要两处解密（API server + inference server），权重只需一处。同一套 attestation 框架覆盖两类威胁，说明抽象是干净抽象。

## 落到你手上

1. **给 .114 的模型权重加一层"验证过的隔离"**：机密虚拟机在消费级 EPYC 上不可行（TDX/SEV-SNP 需要主板支持且你单台机器没有可信第三方 keyserver），但 attestation 思想可以降级复用：给 .114 上的模型服务加 systemd 的 `ExecStartPre` 校验步骤，对权重文件算 SHA256 并与签名清单比对，权重目录 700 权限 + 专用运行用户。半天工作量，把"权重只在一个被验证过的最小环境里解密"的等价物做到位。
2. **chenliangorient.xyz 的推理入口加 mTLS 或 IP 白名单**：文章的核心是"数据在到达可信点之前保持加密"。你的自建推理服务目前走 Tailscale 组网，已经解决了"只对我可见"，但 Tailscale 本身是信任你的账号。加一层 114 上 caddy/nginx 的 TLS + 客户端证书，或至少把 API 绑定到 tailnet 100.x 并拒绝公网直达，成本为零。今天可以验证：从 Mac 跑 `curl` 走公网域名确认 114 的推理端口不对外响应。
3. **把 HanaAgent 的"完成声明必须带证据"对照 attestation 读一遍**：你记忆里"说做完了必须附可验证证据"的纪律，本质上就是给 agent 行为做 attestation——不信任声明，只信任可验证的状态哈希。以后写 HanaAgent 的技能包时，可以把"证据"定义得更严格：日志行、文件 hash、可复跑的检查命令，而不是"我确认完成了"。

## 原文摘录

> "The end result is to ensure that, should the loader be run correctly, our confidentiality requirements are met *no matter what the rest of the system does*."

> "A keyserver can check this proof and only release decryption keys when the recipient has proven itself secure."

> "If there is a hardware root of trust attached to the accelerator, then the trust boundary of this kind of system can be significantly reduced."
