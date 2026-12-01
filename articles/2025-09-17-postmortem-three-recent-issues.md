# A Postmortem of Three Recent Issues（三个近期基础设施事故的复盘）

- **日期**：2025-09-17
- **链接**：https://www.anthropic.com/research/a-postmortem-of-three-recent-issues
- **分类**：Engineering / 基础设施事故复盘
- **作者**：Sam McAllister

## 【讲了什么】

2025 年 8 月到 9 月初，Claude 的回复质量间歇性变差。用户反馈开始零散，后来逐渐密集，Anthropic 调查后发现是三个互相重叠的基础设施 bug 叠加：

1. **上下文窗口路由错误**：部分 Sonnet 4 请求被错路由到为 1M token 长上下文准备的服务器池。起初只影响 0.8% 的请求，但 8 月 29 日一次"例行"负载均衡改动把影响放大，最坏时段 16% 的 Sonnet 4 请求中招。更糟的是路由是"粘性"的——一旦被坏服务器接住，后续追问大概率继续落到同一台，个别用户的体验被持续拉低。

2. **输出损坏**：TPU 服务器上一次误配置触发了运行时性能优化的错误行为，给本应罕见出现的 token 分配了高概率。症状是英文回复里突然冒出泰文/中文字符，或代码里出现明显语法错误。

3. **approximate top-k 的 XLA:TPU 误编译**：8 月 25 日部署的采样代码改写，意外触发 XLA 编译器里一个潜伏的 bug。根源是混合精度：模型用 bf16 计算下一个 token 的概率，但 TPU 的 XLA 编译器会基于 `xla_allow_excess_precision` 标志把部分算子"偷偷"转成 fp32，导致分布式 top-k 排序时各芯片对"哪个 token 概率最高"的判断不一致，最高概率的 token 有时直接从候选里消失。这个 bug 早在 2024 年 12 月就被发现过（当时表现为 temperature=0 时丢失最高概率 token），团队打了个 workaround 补丁。8 月修复精度问题时把 workaround 删了，结果揭开了更深层的 approximate top-k bug。最终方案是放弃近似 top-k、改用精确 top-k 并统一 fp32 精度。

## 【关键洞察】

1. **"永不降级"不等于"没有事故"，难点从来不在修复而在检测。** Anthropic 明确声明不会因负载降低质量，但质量事故照样发生了三次。真正暴露短板的是检测链路：batch eval 捕捉不到间歇性退化（模型经常能从单次错误里自我恢复），而内部隐私限制又让工程师没法直接查看出问题的对话。

2. **混合精度里的"隐式决定"是分布式系统的暗雷。** bf16 算子被编译器按默认标志优化成 fp32，两边对"最高概率 token"的判断不一致——这不是谁的逻辑写错了，而是数值内核的精度被编译器默默接管了。教训：在精度敏感的关键路径（排序、采样、阈值比较）上，要显式固定精度，别依赖编译器的默认优化行为。

3. **workaround 是技术债，它会悄悄掩盖真 bug。** 2024 年 12 月的补丁本来只是绕过 temperature=0 的丢 token 问题，却在不知不觉中屏蔽了底层 approximate top-k 的错误。把 workaround 当终点而不是债来管理，移除它的那一刻就是事故爆发的那一刻。workaround 应该带过期日期和回归测试。

4. **间歇性、多症状、跨平台重叠的退化最致命。** 三个 bug 在不同平台、不同速率上产生不同症状，叠加起来看起来像"随机的质量波动"，把排查引向噪声而非根因。事后改进（更敏感的 eval、生产环境持续评测、把用户反馈与最近的部署变更做关联）本质上都是在对抗这种"多因叠加的诊断迷雾"。

## 【落到你手上】

1. **本地推理升级后跑"固定提示回归"**：Qwen 在 7452 上本地部署，每次换 vLLM/llama.cpp 版本或改精度/后端配置后，用 3~5 个固定 prompt（同 seed）跑一遍并和上次的输出 diff。输出里突然冒出乱码、重复、语法崩坏，先怀疑 kernel/配置，别急着怀疑模型。
2. **给 114 的 multi-model router 加后端健康检查 + 路由粘性告警**：粘性路由把 0.8% 的错路由放大成个别人的持续事故，你的多后端推理路由同理。每个后端挂一个轻量 /health 探活，某个后端连续异常就摘除，别让坏后端一直"粘住"用户。
3. **在 HanaAgent 里加一条"差评日志"**：用户说"这回答不对"时落一行（时间戳 + 会话 + 一句话描述），每天的任务顺手对比近期差评与最近的配置/模型变更，这是 Anthropic 事后才补上的"用户信号 × 部署变更关联"，你现在加成本极低。

## 【原文摘录】

> We never reduce model quality due to demand, time of day, or server load. The problems our users reported were due to infrastructure bugs alone.

> The December workaround had been inadvertently masking this problem.

> Model quality is non-negotiable, so we accepted the minor efficiency impact.
