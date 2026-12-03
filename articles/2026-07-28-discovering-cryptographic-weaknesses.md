# Discovering cryptographic weaknesses with Claude

- 日期：2026-07-28（07-29 修订一次署名）
- 链接：https://www.anthropic.com/research/discovering-cryptographic-weaknesses
- 分类：research / AI 自主科研与 agent harness 实践

## 【讲了什么】

Anthropic 用 Claude Mythos Preview 做密码学研究，发现模型已能从"找代码实现 bug"跨到"找算法本身的数学缺陷"。两个主结果：

1. **HAWK（NIST 后量子签名第三轮候选）的密钥恢复攻击被加速一倍。** HAWK 经两年两轮人类专家审查没被攻破，Mythos 在约 60 小时里找到格结构中一个此前没人利用的非平凡自同构，把 HAWK-256 的恢复成本从 2^64 降到 2^38——密钥强度实际腰斩。
2. **7 轮 AES 的 meet-in-the-middle 攻击提速 200~800 倍。** Mythos 几乎完全自主地提出了一个叫 Möbius Bridge 的指纹变换，把一个要枚举 256 种猜测的阶段变成与猜测无关，直接省掉一个量级的搜索。

过程细节比结论更有意思：HAWK 攻击是人在环半自主，一周、多个 worker agent 在沙箱里协作（Python/Sage + 文献库），人只做过项目管理；AES 攻击是全自主，研究者只搭了一个"提假设→跑实验验证/证伪"的 scaffold，三天、约 10 亿输出 token，只给了三条实质性提示。每个结果 API 成本约 10 万美元。他们还和 ETH 等三校合作发布了评测基准 CryptanalysisBench，并公开了 Claude 发现关键思路时的完整思维链。

两个附带发现值得注意：13 轮 LEA 被 Mythos 做出"现代桌面电脑一小时内恢复密钥"的实际攻击；Serpent-6 轮、Salsa20、Poseidon、SHA-1 也有不同程度改进。都不影响生产系统，但验证成本惊人：Mythos 一周发现的 AES 结果，两名非密码学专家花近一个月几百小时才确认正确。

## 【关键洞察】

1. **验证瓶颈从"发现侧"整体移到了"确认侧"。** 这是和 11-25 Rust 迁移文同一个生成器-验证器差距，但这次差距拉到了极致：模型一周的发现，人类近百小时才敢信。推论：当 AI 的科研产出速度逼近人类审查速度，"审查"本身会成为整个领域的稀缺资源。Anthropic 坦承"我们正接近自己知识的极限"，大部分时间花在验证 Claude 的结果上。对你的映射：你给 agent 布置任务时，真正该设计好的不是 prompt，而是"我怎么低成本确认它说的对"。

2. **模型有"能力自我认知"的内隐先验，harness 必须能推翻它。** AES 实验最初几次跑完，Claude 反复拒绝任务："AES-128 r5/r6 就是真的很难""这是世界上被研究得最透彻的分组密码"。一句"模型总觉得自己解不了所以不尝试，需要大量提示"之后，Claude 自己改写了 agent harness，加了一条"寻找真正新颖思路"的搜索策略——注意这是模型在改自己的搜索策略，属于 meta 层面的自我改进。底层原理：前沿模型的内部先验会把"被认为做不到的事"直接筛掉，在 harness 层不显式覆盖这个先验，搜索空间永远停在"模型以为的可行域"里。

3. **多 agent 的多样性在防"过早否决"。** HAWK 的关键思路是成对 worker 找到的：第一个 worker 过早判定该想法不可行，第二个找到了完整利用方式，两者交换消息后共同确认。单 agent 的自我批判机制天然会杀掉还没被充分探索的想法（因为"批判"在算力上远比"探索"便宜）；冗余 worker + 消息交换把"否决"变成了需要共识的事。这比"跑三次取平均"更本质：它买的不是采样多样性，而是判断上的对抗性。

4. **经济学角度：10 万美元买一段 60 小时的"顶级专家级头脑"。** 人类做 HAWK 级密码分析需要该领域专家数月到数年；API 成本 10 万美元、一周出结果。真正的杠杆点不是单个攻击，而是长尾：文中说"保护现代系统的许多密码算法受到的审视远少于它们应得的"——过去因为专家不够用而没人审的长尾算法，现在变成可以被系统性扫一遍的对象。AI 研究范式的转变是"人力约束下挑重要问题"变成"算力约束下扫全部问题"。

## 【落到你手上】

1. **给你的 agent 流程加"抗放弃"nudge，今天就能写。** 陈亮的自建服务里用 agent 排查问题时，最常见的失败模式就是 Claude 式拒绝："这个做不了/应该换个目标"。把 AES 实验里那三条提示模板化写进 harness 规则：(a) 目标是找真正的新解，不是低垂果实；(b) 不许更换目标；(c) 鼓励性收尾。HanaAgent 或 OpenHanako 的 subagent 调度里，加一条"子任务若以『无法完成』结束，自动追加一次带上述措辞的重试"，一行配置的事，可以直接在 114 的模型服务上实测前后对比。

2. **用本地模型给你的自建服务做一次"长尾审计"。** 114 的 multi-model router（:8001）、8081 监控面板这类你自己写的代码，相当于文中说的"受到审视远少于应得的长尾"。不用等前沿模型：本地 Qwen 级别就够做第一轮扫描，让 agent 逐个读代码路径，输出"设计层面（而非实现层面）的潜在缺陷清单"，人再复核。重点核对：API key 校验、管理接口鉴权、错误信息泄露。半天时间，能把你一直懒得深看的角落过一遍。

3. **关键判断用双 worker 而不是单次输出。** 下回遇到"这个方案到底行不行"这类判断（比如 Rust 迁移方案的取舍），让两个独立 subagent 各自给结论，冲突时让两者对话取共识，而不是一个 agent 自己又出方案又自证。成本翻倍，买到的是文中的"否决需要共识"机制。

## 【原文摘录】

> "The vulnerabilities that Claude found in these cryptographic libraries were due to incorrect implementation of the algorithms... Now, we have found that Claude is able to find mathematical flaws in the algorithms themselves."

> "the models tend to think it is impossible to solve so they don't try they [sic] need a good amount of prompting."（研究者原话，含原文拼写错误）

> "Many ciphers protecting modern systems have received less scrutiny than they deserve—they might still have important weaknesses lying dormant that LLMs will soon be able to discover."
