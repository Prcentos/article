# AI for scientific discovery: How researchers use Claude

- 日期：2026-11-05
- 链接：https://www.anthropic.com/research/how-researchers-use-claude
- 分类：research（AI 工程/采用研究）
- 作者：Johannes Hermle, Ben Jones, Lukas Althoff 等（*为共同一作）

## 【讲了什么】

Anthropic 用隐私保护方法分析了 207,000 个 Claude / Claude Code 科研会话（2026 年 8 月初至 9 月底），用 LLM 分类器把每个会话打上 SciNet 分类体系（34 个领域、318 个子领域、7262 个任务）的标签，只保留标签不保留内容。

核心发现：Claude 的采用高度集中在形式科学（计算机、数学、统计）。计算机科学只占全球研究者 4.3%，却占了 Claude Code 会话的 32.7%。任务层面，数据分析占 Claude 会话约三分之一、Claude Code 近一半；而研究者自评最重要的任务——创意生成和数据获取——恰恰用得最少。

文章构建了一个"AI 理论能力"度量：AI 能力最强的前 20% 任务获得的用量是时间投入预期的 2~4 倍，最弱的后 20%（多为实体操作）用量极低。结论是"科学家在用 AI 最好使的地方"。最后给出加速场景：现有能力广泛采用可让部分领域科研产出翻倍；若 AI 承担全部非实体工作，计算机/统计类领域产出最高可达 15 倍，而化学、生物等实体瓶颈领域只有 3~4 倍。

## 【关键洞察】

1. **用量是能力信号，不是需求信号。** 任务重要性排序和实际用量排序是反的（idea generation 最重要却最少用）。从底层看，AI 在"反馈回路紧"的任务上可靠：数据分析跑完立刻知道对不对，有明确成功判据、可迭代；idea generation 没有即时验证信号，模型输出质量方差大且用户无法快速证伪。所以采用模式本质上是"可验证性"的函数。这对所有 agent 系统设计都是同一规律：你的 harness 能给 agent 提供多快的正确性反馈，决定它在哪类任务上真正可用。

2. **界面设计改变任务分布，不只是模型能力决定。** 最容易被忽略的数据点：Claude Science（专为科研设计的界面）上 idea generation 的占比是通用 Claude 的两倍。同一批模型，换个接口，任务结构就变了。这说明"用户不用 AI 做 X"很多时候不是模型不行，而是通用对话界面不提供 X 的脚手架。产品层面，为高价值任务做专用入口/模板，比换更强的模型划算。

3. **LLM-as-classifier 的低成本度量方法学。** 整份报告的方法可以复现：固定分类体系 + LLM 打标 + 只存标签不存原文 + 最小样本聚合。这让"分析用户到底怎么用你的产品"第一次变得便宜且隐私安全——以前要么问卷（自报偏差），要么全量日志（隐私灾难），现在中间有一条低成本路径。

4. **反馈回路放大效应。** 产出加速最大的领域恰恰是生产 AI 本身的领域（CS、ML 子领域占 Claude Code 15.2% 会话而只占 1.2% 研究者），意味着 AI 研究加速会反哺 AI 本身，形成自引用加速。这是"15 倍"数字背后的结构性原因，不只是线性外推。

## 【落到你手上】

1. **给你的 HanaAgent 加"可验证性"偏置**：agent 在哪类任务上可靠，取决于你给它的反馈回路。HanaAgent 的 harness 里已经有一些（测试、health check），可以刻意强化：每次 agent 执行任务后，把可自动验证的结果（命令退出码、测试通过数、接口响应）显式回灌给模型，让它自我迭代。这比调 prompt 更能提升它在"数据分析类"任务上的可靠性。

2. **在 114 服务器上复刻这套度量法**：用本地 Qwen 当分类器，把你过去两周的 HanaAgent session 日志按"任务类型"打标（只存标签），看看自己实际把 AI 用在哪些任务上、哪些自认为重要的任务很少用。EPYC 7452 跑这个推理绰绰有余，一个周末能搭出来，而且数据完全不出内网。

3. **借鉴 Claude Science 思路做专用入口**：如果发现自己"想让 agent 帮想方案/架构，但实际很少发生"，可以在 HanaAgent 里加一个显式的"思考模式"入口（固定提示结构 + 强制多角度展开），而不是指望通用对话里自发产生高质量 idea。

## 【原文摘录】

> Data analysis alone accounts for about one-third of sessions on Claude and nearly half of sessions on Claude Code. Scientists use it less for idea generation and data gathering, even though, in an accompanying survey, they rank those tasks as the most important for scientific discovery.

> On Claude Science, for instance, idea generation makes up about twice the share of use that it does on Claude.

> In a hypothetical scenario where AI fully automates all non-physical work, highly cognitive fields such as computer science or statistics could see up to a 15-fold increase in output.
