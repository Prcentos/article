# Writing effective tools for agents — with agents（给 Agent 写工具：工具本身也要被"评测驱动"地写）

- **日期**：2025-09-11
- **链接**：https://www.anthropic.com/research/writing-tools-for-agents
- **分类**：Engineering（工具设计 / MCP / 评测）
- **作者**：Ken Aizawa 及 Research / MCP / Product Engineering 团队

## 【讲了什么】

这篇文章回答一个被很多自建 Agent 的人忽略的问题：工具（MCP tools）不是写给人用的 API，而是"确定性系统与不确定性 Agent 之间的契约"。Agent 可能幻觉、可能不按时机调工具、可能参数传错，所以工具的写法必须从"给人用的函数"重新设计成"给非确定性消费者用的接口"。

作者给出完整工作流：1）先搭本地原型（包一层本地 MCP server 接进 Claude Code/Desktop）；2）基于真实使用场景生成几十个评测任务（强调要"难而真实"，要需要多次工具调用，不要过简单的沙箱题）；3）用简单 while 循环 + LLM API 批量跑评测，同时记录准确率、工具调用次数、token 消耗、错误率；4）把评测 transcript 直接喂给 Claude Code，让它自己分析、批量重构工具。他们内部 Slack 和 Asana 的 MCP 工具经这套流程优化后，held-out 测试集上的准确率显著超过"专家手写"版本。

之后是五条设计原则：选对工具（宁少勿多、合并多步操作）、命名空间划分边界、返回值只给高信号信息（UUID 换成语义化名字就能明显减少幻觉）、token 效率（分页/截断/精简错误信息）、以及对工具描述做 prompt engineering（SWE-bench 上仅靠打磨工具描述就刷过 SOTA）。

## 【关键洞察】

1. **工具是契约，但对方是概率性的。** 传统 API 假设调用方是确定性的，出错意味着代码 bug；而 Agent 调用方会"理解错、时机错、参数错"。所以工具的鲁棒性设计对象从"调用方代码"变成了"调用方的认知"——描述、参数名、返回值语义都要按"最容易被误解"的方向去防御。这是一个根本性的软件设计范式转换：接口的消费者第一次变得不可预测。

2. **上下文预算比内存预算稀缺，工具设计要围绕"Agent 省 token"。** 文中地址簿的类比很本质：传统程序可以全量遍历（内存便宜），Agent 逐 token 读全量列表是在烧最稀缺的资源。所以 `search_contacts` 优于 `list_contacts`，`get_customer_context` 优于三个 get。工具设计的第一问不是"API 怎么拆得干净"，而是"这个调用会让 Agent 多读多少无用的 token"。

3. **评测必须是"难而真实"的，弱任务会高估工具质量。** 文中强弱任务对比（"查一下 9182 号客户的日志" vs "客户 9182 被扣了三次款，找出所有相关日志并判断是否其他客户也中招"）揭示了一个评测学原理：单步可完成的任务测不出工具设计的缺陷，多步、跨工具、含歧义的任务才会暴露命名冲突、描述含糊、返回冗余。用弱任务调优等于过拟合到简单路径。

4. **"Agent 没说出来的"比"说出来的"更重要。** 评测里 LLM 不会总说实话（文中引用了 tracing thoughts 的研究），所以分析 transcript 要读 raw tool calls 而不仅是 CoT 声明。这呼应了更一般的原理：Agent 的自我报告是不可靠的观测渠道，行为数据（调了哪些工具、错了多少次、烧了多少 token）才是一手证据。

5. **描述即 prompt。** 工具描述不是文档，是注入 Agent 上下文的指令，所以值得像 system prompt 一样反复打磨。SWE-bench 的例子证明：不动代码、只改描述就能大幅提升表现。这说明"工具质量"很大一部分不在实现里，而在元数据里。

## 【落到你手上】

1. **给 HanaAgent 的工具做一次"描述审计"。** 挑 3 个你最常用的工具（比如 file、exec_command、search 类），检查参数名是否无歧义（`user` vs `user_id`）、描述是否把隐含假设说显（日期格式、路径解析规则）、错误信息是否可操作而非裸 traceback。按文中方法：把最近几次你观察到 Agent 用错工具的 transcript 收集起来，直接让 Agent 自己分析并改写描述。当天可动手，零成本。

2. **在自建推理服务上写一个"迷你评测循环"。** 用 EPYC 7452 上跑的 Qwen 本地模型，写一个 50 行的 while 循环评测脚本：给 10 个需要多次工具调用的真实任务（比如"查 114 服务器最近报错并定位原因"这种多步任务），记录准确率 + 工具调用次数 + token 数。哪怕模型比 Claude 弱，这个循环也是你判断"某个工具改版到底有没有用"的唯一客观依据，替代你现在"凭感觉觉得它变聪明了"。

3. **给常用工具加 `response_format: concise|detailed` 参数。** 文中 Slack 例子证明 concise 模式能把 token 降到 1/3。你可以在自己的 MCP 工具（如果有对接 NAS/服务器监控的）里加一个枚举参数：concise 只回内容，detailed 带上 ID（thread_ts 类）供下游调用。对长对话场景（微信桥接、长任务 Agent），这是最直接的上下文省法。

## 【原文摘录】

> Tools are a new kind of software which reflects a contract between deterministic systems and non-deterministic agents.

> LLM agents have limited "context" ... if an LLM agent uses a tool that returns ALL contacts and then has to read through each one token-by-token, it's wasting its limited context space on irrelevant information.

> We have found merely resolving arbitrary alphanumeric UUIDs to more semantically meaningful and interpretable language (or even a 0-indexed ID scheme) significantly improves Claude's precision in retrieval tasks by reducing hallucinations.
