# Progress on Provable Inference for Large Language Models（可证明推理：用密码学证明"这个回复确实是这个模型说的"）

- **日期**：2026-11-03
- **链接**：https://www.anthropic.com/research/provable-inference
- **分类**：Research / AI 工程（密码学 + 推理基础设施）

## 讲了什么

今天你和 AI 对话，有一个根本的盲区：你无法确认回复真的来自你付费、你指定的那个模型。路由商可能悄悄换成便宜模型，攻击者可能在 token 流里动手脚，而"看输出质量判断"从来不可靠。Anthropic 这篇论文发布 FlashProve，一个开源的"可证明推理"（provable inference, PI）原型：模型提供方先发布一个对权重的"承诺"（commitment，本质是权重指纹），之后每条回复附带一个 zkSNARK 证明，用户只需在 CPU 上花几秒就能验证"这个输出确实由那组特定权重、在给定输入上产生"，同时证明本身零知识，不泄露任何权重信息。

系统针对大 MoE 模型做了工程优化：在 Llama 4 Maverick（400B 参数 MoE，4-bit 量化）上，单张 H100 以约 110 tokens/秒的速度生成证明，每 1024 token 请求的证明约 19MB，GPU 开销约为直接用 vLLM 推理的 70~95 倍。相比此前开源系统快几个数量级。

最有味道的部分在方法论：这些优化大部分是 Claude 自己写出来的，但 Anthropic 明说 Claude 在大系统里"会做出难以评估的优化决策"，所以他们在 Lean 形式化验证语言里写出顶层安全保证的可审计定理，配一个 Lean 写的"可证明正确"验证器，和一个 C++ 快速验证器。即：AI 负责造，人用数学负责验。代码、协议规范、Lean 证明全部 Apache 2.0 开源。

## 关键洞察

1. **信任的锚点从"输出"移到了"权重承诺"**。判断模型身份靠输出质量是错的，输出是可以伪造的；锚点必须放在一个先发布、后验证的密码学承诺上。这和"你无法用签名验证一段话的写法来自谁，只能验证私钥持有者签了它"是同一个底层逻辑：把不可验证的属性（谁说的）转化为可验证的代数关系（能否解开承诺）。
2. **zkSNARK 的三个性质恰好覆盖三方需求**。零知识保护提供方（监管者看不到权重），简洁性保护用户（CPU 秒级验证，不用重跑模型），绑定性保护监管（证明只能对特定承诺成立）。一个密码学原语同时回答了"信任谁"的三种不同角色，这是它比 TEE（可信执行环境）更通用的原因：安全假设从"硬件厂商没被攻破"降级为"计算难题未破"。
3. **"AI 造、数学验"是一种新的工程分工**。文章坦承 Claude 会做"难以评估的优化决策"，对策不是不让它做，而是把安全声明提到 Lean 里做成可审计定理。形式化验证在这里不是用来证明"程序无 bug"，而是给 AI 的产物装一个人类可独立审计的"天花板"。这个模式对所有"用 LLM 做高风险系统开发"的场景都适用。
4. **成本结构决定了它是"高价值通道"而不是"默认通道"**。70~95 倍 GPU 开销意味着不能给所有请求开证明，但监管/审计/合规只需要抽样验证。19MB/1024 token 的证明体积也暗示它适合"每请求附证明"但要求长上下文时开销线性增长的场景。

## 落到你手上

1. **给自建推理服务加"模型身份声明"（低成本先行版）**：你的 114 上跑 multi-model router（:8001），多模型路由正是"你可能拿到的不是你点的模型"的场景。不用 zkSNARK，先做轻量版：每个 `/v1/models` 条目绑定一个权重哈希（对 safetensors 算 sha256 前 16 字节），router 在每次响应的 HTTP header 里带上 `X-Model-Fingerprint`。客户端（你的 HanaAgent）可校验指纹与自己启动时算的是否一致。半天工作量，原理和 FlashProve 的承诺-验证结构完全同构，只是把密码学强度降为完整性校验。
2. **读 FlashProve 的 Lean STATEMENTS.html**：打开 https://github.com/anthropics/FlashProve/blob/main/lean/STATEMENTS.html，那个交互式可视化器能帮你在不看代码的情况下理解"AI 生成的系统里，顶层保证长什么样"。对你审 HanaAgent 的 agent 工具权限边界有用：哪些声明该是"可独立验证的顶层定理"，哪些只能靠测试。
3. **把"AI 造、Lean 验"记进 work-style 决策库**：下次你想用 LLM 批量改 router 或 openhanako 核心代码时，先问一句"这个改动有没有一个我可以人工独立审计的顶层声明"。有的话让 LLM 动手，没有的话先补声明再让 LLM 动。

## 原文摘录

> A user querying a model today cannot check that the responses came from the specific model that a developer claims is responding, as opposed to one secretly substituted in by a routing service for cost reasons, or even by an attacker who has tampered with the token stream.

> Claude is good at optimization, but often makes decisions that are hard to evaluate, especially in large complex systems. We counter this by providing top-level auditable statements in Lean for the claimed security guarantees.

> This research post is meant to share intermediate progress, and not a completed research agenda. We are sharing this explicitly with the goal that others look at what we have done, take it, and improve it.
