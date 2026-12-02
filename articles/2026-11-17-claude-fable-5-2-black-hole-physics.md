# Claude Fable 5.2 解决了两个黑洞物理的开放问题
- 日期：2026-11-17
- 原文链接：https://www.anthropic.com/research/claude-black-hole-physics
- 分类：research（AI for Science / 多智能体研究）

## 讲了什么

Anthropic 的 Fable 5.2 解决了两个量子引力的开放问题，都与黑洞有关。

第一个是 Hawking-Page 相变：2003 年物理学家算清了判定"高温气体转黑洞是突变还是渐变"需要计算哪个数（三圈系数，N=4 超杨-米尔斯理论），但这个数涉及数千个费曼图，从没人手工算完。Claude 用一组自己的副本 agent 组成的"小研究组"独立完成了它：几乎每个部分都由两个独立 agent 各算一遍，并与文献已知结果对照，结论是相变是突变的，和强耦合端一致，暗示黑洞形成是内建在底层量子理论里的，不只是广义相对论的产物。

第二个是模引自举（modular bootstrap）：用自洽性排除错误理论的方法。2009 年以来数值计算暗示最轻黑洞质量上界可压到约 c/9.1，但解析证明的最好上界停在 c/8.5。Claude 在复现数值实验时发现一个物理学家们二十年来没注意到的规律（上界随 c 变化的偏移模式），从球体堆积问题借来"谱曲线"工具，证明了精确上界 Λ≈9.1266，并证明这是该方法的理论极限。这是引自举首次在黑洞起作用的区域得到精确结果。

过程本身和结果同样值得看：这是研究员 Hongbin Chen 的副业项目。他让 Claude 列出 22 个开放问题，每个问题派一个独立 agent 攻关，agent 之间互相读 progress post、在相关问题上协作，后台无特殊配置跑了约六周。Hawking-Page 结果后来与一位物理学家用 Claude 独立解出的答案吻合（方法不同，互为校验）；引自举结果还有两个 agent 独立复现，方法先用一个 OpenAI 模型刚证明的球体堆积结果校准过，九月份用 Lean 形式化验证，论文由 Claude 主导撰写、物理学家逐条核对主要结论。

## 关键洞察

1. **"做两遍"是可靠性机制，不是效率优化。** 数千个项的长计算，单个 LLM 输出的错误率不可信。这套做法的本质是用"独立重复采样"替代数学界传统的第二个人复核：两个 agent 走不同的提示路径和推导顺序，系统性错误不相关，两者一致才采信。这正是长计算第一次变得可行的原因——瓶颈不是算力，是验证成本，而 LLM 把"重新算一遍"的成本压到了接近零。

2. **真正的系统不在模型里，在共享的 progress post 里。** 引自举结果是跨 agent 接力：查文献的 agent 发现规律，做球体堆积的 agent 把它变成方法，验证通过后再回头应用。知识沉淀在共享进展记录中，而不是任何单个上下文窗口里。六周、无特殊配置的后台运行，等于给"agent 研究组"这个组织形式做了一次现实验证——上下文工程（effective context engineering）系列讲的原则，在这里长成了科研组织形态。

3. **先校准工具，再让它测量。** Claude 声称精确结果之前，先证明新方法能复现已知的球体堆积结论，最后整条证明在 Lean 里形式化验证。这个次序是 LLM 用于高风险工作的正确姿势：模型是假设生成器，Lean、文献、独立复现才是守门员。"我算出来了"永远不是证据，"我能先算对已知答案"才是。

4. **科学发现的瓶颈从"想法"转向了"验证产能"。** 2003 年的问题不是没人想到解法，是算不完；引自举的规律不是没人猜过，是没人从数值序列里看出模式。AI 把"洞察力"和"体力活"解耦了，同时它逐 token 读数字的能力让它对数值序列的模式识别有天然优势——这是人类画完图凭直觉才有的东西。

## 落到你手上

1. **在 HanaAgent 里搭一个"双盲复核"模式。** 你已有 subagent 和 workflow 的并行节点能力：下次做重要任务（比如全量审查 114 上某个服务的代码、排查一个复杂故障），对关键结论派两个独立 agent 各做一遍，两者一致才采信，并把各自进展写进共享目录而不是只留在自己的上下文里。这是本文验证机制的最便宜复刻，成本只是多一倍 token。
2. **给本地模型建一个"校准题集"。** "先校准再测量"直接适用于你 8001 端口的 multi-model router：维护十几道有标准答案的题（数值计算、代码逻辑），每次新模型上线先跑一遍校准集再放流量。这比看 benchmark 分数能更早发现本地部署（量化、采样参数）引入的退化。
3. **做一次"六周后台 agent"小实验。** 让一个 agent 长期挂在你服务器上，通过 Tailscale 定期巡检自建服务（114 状态、端口存活、日志异常），结果写进一个 progress 文件而不是实时找你要确认。本文证明这种无人值守的长程 agent 不需要特殊基础设施，只需要共享进展通道——这正好是你"手机远程指挥"场景的扩展。

## 原文摘录

> "To solve the problem, Claude ran a small research group of agents, all copies of itself. Almost every piece of the calculation was done twice, by agents acting independently."

> "Claude noticed a pattern in the numerical results that physicists had missed and borrowed a method from elsewhere in math and physics to calculate the precise ceiling."

> "The agents ran in the background, with no special setup, for about six weeks."
