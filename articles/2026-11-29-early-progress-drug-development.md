# Early progress on accelerating drug development with Claude（用 Claude 加速药物研发的早期进展）
- 归档日期：2026-11-29 / 原文：https://www.anthropic.com/research/early-progress-drug-development / 分类：research
- 来源：Anthropic Life Sciences 团队

## 讲了什么

Anthropic 生命科学团队与六家医药机构（Generate Biomedicines、Divergence Labs、BigHat、Enveda、TCG、BMS）做了几个月深度合作，并自己收购了一家一人公司 Mithril Medicine 直接跑药物项目。文章逐个讲案例：Generate 用 Claude Code 把 CAR-T 疗法的基因指令内源域缩短约 70%，实验室里免疫细胞受体表达提升约 10 倍；Divergence 让 Claude 把抗食物过敏药物目标转成设计计划，一个月内自主生成约 35000 个抗体设计，初筛两头都出了 hit；BigHat 把 Claude 接进自动化实验室数据系统，10 周测试约 1010 个变体，中途 Claude 和研究员发现常规热稳定性/聚集指标会误导，重新分析原始数据换了指标和协议，最佳变体结合力提高 10 倍以上；Enveda 把 Claude 接上全部生产文档做合规审查，1061 页文档里人类审出的 11 个问题全被 Claude 抓到，还多抓 7 个，人工审查时间从 25 小时降到 3 小时以内；TCG 在用 Claude 建一家小团队能同时跑很多药物管线的新公司 Pleiades。Mithril 的故事最极端：创始人用 Claude 管理 11 家外部实验室的合同、物流和实验，从想法到小鼠上出现有希望的结果只用了不到 18 个月，预计 2028 年底可能进入人体临床。

## 关键洞察

1. **没有单一问题可解，瓶颈是分布式的。** 文章最核心的方法论：AI 在医疗的价值不在攻克某一个明星难题（如分子设计），而是把 AI 塞进整个流程的各个环节——立项、设计、优化、工艺、文件、临床。这背后的原理和工程里找性能瓶颈一致：瓶颈不在你以为的地方，而在实际花时间的地方。Enveda 的数据是典型：制造化学家 75% 的时间在写文件，而不是做化学。先测量，再决定 AI 干哪段。

2. **Agent 改的不是答案，而是评估本身。** BigHat 案例里最有价值的一幕不是"AI 设计了好分子"，而是 Claude 和研究员怀疑常规指标（热稳定性、聚集度）会误导，于是重新分析原始数据、提出新指标和新协议。这说明当 agent 拿到原始数据而非仪表盘结论时，它能做 meta 层的事：质疑你用来衡量成功的尺子。多数"AI 加速"场景里人类只让 AI 优化既定指标，真正的能力跃迁发生在 AI 有能力重新定义指标的时候。

3. **生成 + 湿实验过滤 = 暴力搜索的新形式。** Divergence 一个月生成 3.5 万抗体设计，绝大多数注定被扔掉，这是典型的"廉价生成 + 昂贵验证"漏斗。LLM 把搜索空间的生成成本打到近乎为零，让 3.5 万这个数量级变得可承受。类比工程：本地 Qwen 模型批量生成候选方案（配置、prompt、测试用例），再用确定性检查过滤，比让一个"聪明"模型一次想对便宜得多。

4. **一人公司 + Agent 运营是组织形态的变化。** Mithril 一人管理 11 家外部实验室、TCG 让小团队同时跑多条管线，本质是 agent 承担了协调、合同、后勤这类"公司胶水"工作。瓶颈从"人手"转移到"agent 的可信度和监督能力"。

## 落到你手上

1. **给 HanaAgent 加"质疑指标"的能力**：BigHat 那招直接可搬。现在 114 服务器只有 8081 只读面板，你可以让 Hanako 定期拉一次原始数据（推理延迟日志、显存占用曲线）而不是只看面板数字，让它回答"这个指标真的能反映服务健康吗，有没有更该看的"。一个 cron + 日志文件的成本，验证 agent 做 meta 评估的边界在哪。

2. **先测量再上 AI**：Enveda 的 75% 来自先统计时间花在哪。你折腾自建服务时同样适用：这一周花 2 小时，把每次动手折腾的动作记一行（下载模型 40 分钟、配 tailnet 20 分钟……），两周后看哪段最疼再决定让 agent 接管哪段，而不是凭感觉觉得"部署很麻烦"就去做部署自动化。

3. **本地模型做 3.5 万式漏斗**：chenliangorient.xyz 上挂的 Qwen 可以干 Divergence 式活：给它一个设计目标（比如"给 tailnet 服务写 100 个可能的健康检查方案"），批量生成再人工/脚本过滤。不用追求一次想对，生成零成本、验证才花钱，这是小预算下用大模型的正确姿势。

## 原文摘录

- "There is no single problem to solve; the bottlenecks are distributed all throughout the drug development process."
- "Partway through, the team suspected the standard heat-stability and clumping metrics were misleading. Claude and the researcher reanalyzed the raw data, then proposed different metrics and a protocol change to test them."
- "Its founder, Cody Tranbarger, used Claude to organize contracts, logistics, and experiments with 11 external labs... Mithril took a possible treatment for one form of muscular dystrophy from an idea to promising results in mice in less than 18 months."
