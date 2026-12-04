# Claude reveals ECDSA curve origins（Claude 揭开了 NIST 椭圆曲线种子的 25 年之谜）

- 日期：2026-10-16
- 链接：https://www.anthropic.com/research/ecdsa-curve-origins
- 分类：research / AI 自主科研

## 【讲了什么】

ECDSA 是当今使用最广的椭圆曲线签名标准，2000 年随 NIST FIPS 186-2 发布。标准曲线（P-192 到 P-521）的参数由一段 20 字节 seed 的哈希决定，seed 由 NSA 提供但从未解释来源，25 年来一直有"NSA 后门"的猜测。2015 年的最佳说法是 Jerry Solinas 用一句玩笑口令的哈希生成（"Bob and Jerry rule" 之类），但无实据；社区还开过 36,864 美元悬赏。

2026 年 10 月，一名 Anthropic 员工没有把这条线索喂给内部研究模型，而是直接问它"能不能搞清这些 seed 怎么来的"。不到半小时，Claude 找到了答案：seed 根本不是任何哈希算法的输出，而是 90 年代 C 标准库伪随机数发生器 lrand48 的输出流，初始状态是 Unix 时间戳。素数曲线全部落在 1997 年 5 月到 1998 年 4 月之间生成，二进曲线的时间戳直接读是 1984 年，翻倍后映射到 1998 年 4 月 17 日，说明生成程序可能把时钟除以了 2。顺带还破解了 P-192 和五条 ANSI X9.62 曲线基点 G 的来源（Arjen Lenstra FreeLIP 库的随机数发生器）。

方法链：Claude 先猜"生成曲线的软件必然用了某个 PRNG"，90 年代 C 库的 PRNG 输出特征明显，写了个扫描器逐位滑动比对 34 种发生器与切片组合；发现 10 个 seed 中 4 个的最高位全为零（概率 1/5810），这是 lrand48 只返回 48 位状态高 31 位的指纹；再对 2^17 个隐藏位暴力搜索恢复状态；素数曲线保留了更少的输出位，恢复截断 LCG 状态是教科书级格问题，用 LLL 基约化解决。每个恢复出的 48 位状态都能重新生成全部 160 位 seed，巧合概率为零。文中还附了完整复现代码，悬赏金捐给了 ISRG。

## 【关键洞察】

1. **模型放弃检索、改走"逆向生成器"，是这篇文最核心的手法。** 人类追了 25 年、Anthropic 员工自己也没追到的，都是沿着"口令哈希"这条线索做文献和传闻搜索。Claude 换了一个问题：不问"答案是什么"，而问"生成这些数据的程序当时必须是怎么写的"。这是从"找答案"到"重建生成过程"的范式切换，和 07-28 密码学文里 HAWK 攻击（在格结构里找自同构）同属一类：真正的突破点往往不在解空间里，而在解空间的生成机制里。对 agent 工程的启示：遇到"找不到"的任务，第一反应该是换生成器视角重建问题，而不是加大检索力度。

2. **价值来自旧知识的跨领域拼接，而不是新知识。** lrand48 的指纹识别、2^17 暴力搜索、截断 LCG 状态恢复对应 LLL 格约化，全是教科书级内容，没有任何新数学。但"PRNG 指纹识别"和"格密码格约化"分属两个子领域，把前者发现的截断状态接到后者解出来，需要跨领域的联想。模型恰好把两个领域的教科书知识都内化了，又能做 34 种组合的穷举扫描。AI 的科研杠杆在这里是"旧知识 × 搜索宽度"，不神秘但确实能解 25 年没人解的问题。

3. **模型自带"反高潮"怀疑回路，值得抄进 harness。** 文中 Claude 的内部思考原文很值得看："这是惊人的：解开了 25 年的谜。等等，让我怀疑一下：我是不是在某个模拟/测试环境里？…为什么这么明显的事 25 年没人发现？我用直接计算验证过：32 位种子推出 160 位匹配，不可能是巧合。是真的。"它先自我怀疑是不是被喂了假数据、再自己跑计算做独立验证才接受结论。对比人类社区的通病：一个"著名悬案"被解，第一反应是怀疑解的人，而不是复现。把"解出 → 自我怀疑 → 独立复现计算 → 才宣布"做成 prompt 模板，比任何"要仔细"的空话都有效。

4. **这是"AI 解决旧谜团"的合规定位。** Anthropic 反复强调这不是破解、不是攻击、不需要任何行动，"把它当作一段有趣的收尾章节就好"。在 12 月 1 日 PQC 论文引发 NSA 紧急建议迁移的当口，这样措辞很讲究：区分"解释历史"和"发现脆弱性"两类结果的安全含义。对我们用 AI 做安全类探索时的直接含义：结果必须分类声明，"我解释了一个既成事实"和"我找到了一个可被利用的弱点"是完全不同的风险等级，交付时要把这个区分写清楚。

## 【落到你手上】

1. **在 114 上花 5 分钟复现 P-256 种子，验证整个故事。** 文章末尾给了完整 Python 复现代码（lrand48 状态推进 + 时间戳表），在 Ubuntu 24.04 上直接跑，看输出是否精确匹配 NIST 公布的 seed C49D3608…139D26B7 819F7E90。这是"AI 声称解决难题时先复现"原则的最小实践，也是送给你的格算法科普样本。
2. **把它当本地模型的"生成器推理"测试题。** 在 8001 的 Qwen 模型上问："NIST P-256 的曲线参数 seed 是怎么生成的？"不给任何线索，看它会不会也走"猜 90 年代 PRNG"这条路。大概率答不出（需要 lrand48 实现细节 + LLL 的跨领域拼接），但这个对比能校准你对本地 27B 模型和前沿研究模型在"开放推理"上的真实差距，比跑基准分数有用。
3. **把"反高潮怀疑回路"写进 OpenHanako 的验证环节。** 把文中 Claude 那段 thinking（怀疑环境 → 独立计算验证 → 接受）作为 few-shot 模板，加到 HanaAgent 里"任务完成前的自我验证"prompt 里。低成本改动，针对的正是 agent 最常见的失败模式：拿到一个看起来对的结果就直接宣布完成。

## 【原文摘录】

> None of them were the results of any hash algorithm at all, but rather the output of the C library's `lrand48` random-number generator, seeded with a Unix timestamp!

> This is astonishing: it solves the 25-year-old mystery. Hmm wait. Let me be skeptical: am I in some sort of simulated/test environment? … It's verified by direct computation on my side: 160-bit match from a 32-bit seed + small index: no chance coincidences (10 × 160 bits). It's real.

> Readers should take this as a fun closing chapter and the end of years of speculation. There is no action to be taken or things to do differently.
