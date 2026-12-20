---
title: "SlopCodeBench：用迭代 checkpoint 衡量 agent 的代码退化"
original: "SlopCodeBench: Measuring Code Quality Over Time"
week: "10"
slug: "w10-slopcodebench"
source_url: "https://scbench.ai"
author: "SlopCodeBench / SprocketLab"
date: "2026"
kind: "开源项目"
coverage: "全文精译"
minutes: "8"
blurb: "一个用连续 checkpoint 评估 coding agent 的社区 benchmark：不只看能不能解出新需求，还衡量代码在反复扩展中如何变啰嗦、变臃肿、变难维护。"
---

## 总结

SlopCodeBench（SCBench）是一个**社区驱动的迭代式 coding benchmark**：它不只看 agent 能否一次性解题，而是把任务拆成连续的 checkpoint，让 agent 在同一个问题上不断接收新需求、扩展自己之前写的代码。

- 当前版本 v1.0：**36 道题、196 个 checkpoint、22 个模型**。
- 每道题都是一串 checkpoint：agent 先实现初始版本，再按照后续 checkpoint 的新要求修改自己的实现。
- 评估是**黑盒**的：只规定 CLI 或 API 的外部契约，不规定架构、函数签名或模块边界，因此早期的设计选择会一路累积到后面的 checkpoint。
- 除了正确性，还衡量 **code erosion**（代码退化）：代码是否越来越啰嗦、堆积死分支和冗余结构。
- 设计哲学：Aider、SWE-Bench 这类在冻结仓库上做单次快照的评估只能反映一个时间点；真实的软件工程是迭代的，需要用 iterative benchmark 衡量 agent 在长周期修改中的表现。
- 首页排行榜（2026-12-20 抓取）中，GPT 5.6 SOL 以 32.1% 的 isolated solve 排第一；Opus 5.5 为 29.6%。

## 原文逐段对照翻译

> **翻译说明：**原文是 scbench.ai 首页与站内 “Design Philosophy” 页（2026-12-20 访问）。首页排行榜取页面展示的前 10 名；顶部导航、页脚、代码动画，以及首页每次访问随机抽取的 3 张题目卡片不逐字翻译，完整题目集合见原文 `/problems` 页。以下按“首页 → 设计哲学”的顺序翻译。

### 首页：SlopCodeBench

<div class="bilingual-pair">
<p class="src">v1.0 · 36 problems · 196 checkpoints · 22 models</p>
<p class="dst">v1.0 · 36 道题 · 196 个 checkpoint · 22 个模型</p>
</div>

<div class="bilingual-pair">
<p class="src">SlopCodeBench. A community benchmark measuring code erosion as agents iteratively extend their own solutions across checkpoints.</p>
<p class="dst">SlopCodeBench：一个社区 benchmark，用来衡量 coding agent 在跨 checkpoint 迭代扩展自己解决方案的过程中，代码质量如何退化（code erosion）。</p>
</div>

<div class="bilingual-pair">
<p class="src">leaderboard → docs paper</p>
<p class="dst">排行榜 → 文档 · 论文</p>
</div>

### 排行榜（前 10 名）

<div class="bilingual-pair">
<p class="src">top 10 models · full leaderboard →</p>
<p class="dst">前 10 名模型 · 完整排行榜 →</p>
</div>

<p><strong>原文表格：</strong>首页展示的 top 10 模型。表中模型名后的 <code>XH</code> / <code>M</code> / <code>H</code> 与 harness 标注按原文保留（例如 <code>GPT 5.6 SOL · XH / Codex</code>）。</p>

| 模型 | isolated solve（% / 100，越高越好） | erosion（0–1，越低越好） | verbosity（0–1，越低越好） |
|---|---|---|---|
| 01 · GPT 5.6 SOL · XH / Codex | 32.1% | 0.658 | 0.376 |
| 02 · GPT 6 Astra · XH / Codex | 31.6% | 0.559 | 0.158 |
| 03 · Opus 5.5 · M / Claude Code | 29.6% | 0.700 | 0.347 |
| 04 · GPT 6.1 SOL · M / Codex | 29.1% | 0.704 | 0.218 |
| 05 · GPT 5.5 · H / Codex | 28.1% | 0.494 | 0.319 |
| 06 · GPT 6 SOL · XH / Codex | 28.1% | 0.754 | 0.363 |
| 07 · Fable 5.1 · XH / Claude Code | 27.6% | 0.467 | 0.240 |
| 08 · GPT 5.3-Codex · H / Codex | 26.0% | 0.644 | 0.461 |
| 09 · GPT 5.4 · H / Codex | 25.5% | 0.280 | 0.237 |
| 10 · GLM 5.3 · XH / OpenCode | 24.0% | 0.561 | 0.316 |

### 精选题目

<p><strong>说明：</strong>原文此处随机展示 3 道题卡片，包含题目 id、难度、标签和描述，每次访问都会变化；这里不固定复现，完整 36 道题见原文 <code>/problems</code> 页。</p>

### 概述（Overview）

<div class="bilingual-pair">
<p class="src">SlopCodeBench evaluates coding agents the way real software actually gets built: through repeated requirement changes and extensions. Each problem is a sequence of checkpoints — the agent implements an initial version, then extends its own solution as new requirements arrive. Evaluation is black-box: only a CLI or API contract is given, with no prescribed architecture, function signatures, or module boundaries, so early design decisions compound across the run. Beyond correctness, we measure code erosion — verbosity, dead branches, and redundant structure — to surface the agents that stay clean under sustained change instead of patching their way into slop.</p>
<p class="dst">SlopCodeBench 按照真实软件实际被构建的方式来评估 coding agent：需求反复变化、不断扩展。每道题都是一个 checkpoint 序列——agent 先实现初始版本，再随着新需求的到来扩展自己的解决方案。评估是黑盒的：只给出 CLI 或 API 契约，不规定架构、函数签名或模块边界，因此早期的设计决策会在整轮运行中不断累积。除正确性之外，我们还衡量 code erosion——啰嗦、死分支和冗余结构——以此找出那些在持续修改中仍能保持代码干净的 agent，而不是一路打补丁打到变成 slop。</p>
</div>

<div class="bilingual-pair">
<p class="src">Supported by Special thanks to Snorkel AI for supporting this work through the Open Benchmarks Grant.</p>
<p class="dst">本项目获得支持。特别感谢 Snorkel AI 通过 Open Benchmarks Grant 对这项工作的资助。</p>
</div>

### 设计哲学：迭代评估才是未来

<div class="bilingual-pair">
<p class="src">Design Philosophy. Iterative Evaluation Is The Future.</p>
<p class="dst">设计哲学：迭代评估才是未来。</p>
</div>

<div class="bilingual-pair">
<p class="src">Aider and SWE-Bench evaluate an agent’s ability to solve an issue given a frozen repository. Undoubtedly, this is an important capability, but this is a single point in time. An agent could produce an entirely viable, but utterly different from the ground truth, fix that would fundamentally change how a developer would solve the inevitable extension. Thus, measuring qualitative metrics at a single snapshot in time yields a noisy signal that is scaffolded by prior human decisions. Furthermore, agents are not evaluated on their performance in long-horizon coding tasks, where they must either live with or redesign their original choices. Viewing agentic benchmarks as iterative processes is the only way to evaluate the true nature of software engineering.</p>
<p class="dst">Aider 和 SWE-Bench 评估的是 agent 在仓库被冻结的情况下解决某个 issue 的能力。这当然是一项重要能力，但它只反映一个时间点。agent 可能给出一个完全可行、但与标准答案截然不同的修复，而它会从根本上改变开发者之后处理必然出现的扩展需求的方式。因此，在单个时间快照上衡量质量指标，得到的只是一个带噪声的信号，而且这个信号还建立在人类此前做出的决策之上。更进一步，这些评估没有考察 agent 在长周期编码任务中的表现——在那种任务里，agent 必须接受或重新设计自己最初的选择。只有把 agentic benchmark 看作迭代过程，才能真正评估软件工程的本质。</p>
</div>

<div class="bilingual-pair">
<p class="src">We must adopt this framing both now and for the future of agentic coding. Much of the recent discourse on agentic coding tools has focused on the “slop” they generate (i.e., verbose comments, defensive coding, bloat). While “slop” is ill-defined, the core of these grievances hits squarely on the limitations of single-iteration benchmarks. It is tough to understand and maintain code riddled with these issues. This extends to structural issues generated by models: making minor modifications often requires rewriting the entire codebase because it is easier than extending agent-written code. Iterative benchmarks like SCBench are crucial for truly autonomous SWE agents. Without them, we would have no way to measure their ability to function autonomously given only specification updates, because it is impossible for us to know every required feature or extension from the outset.</p>
<p class="dst">无论现在还是面向 agentic coding 的未来，我们都必须接受这个视角。近来关于 agentic coding 工具的讨论，很多都集中在它们生成的 “slop” 上（比如啰嗦的注释、防御式编码、代码膨胀）。虽然 “slop” 本身定义模糊，但这些抱怨的核心，恰恰击中了单次迭代 benchmark 的局限：满是这些问题的代码很难理解和维护。这还延伸到模型造成的结构性问题——想做一点小改动，往往要重写整个代码库，因为重写比在 agent 写的代码上继续扩展更容易。像 SCBench 这样的迭代式 benchmark 对真正自主的 SWE agent 至关重要。没有它们，我们就无法衡量 agent 在只拿到规格更新的情况下自主工作的能力，因为我们不可能从一开始就知道所有需要的功能或扩展。</p>
</div>

<div class="bilingual-pair">
<p class="src">Design Philosophy. None of this would be possible without deliberate design choices in our benchmark construction:</p>
<p class="dst">设计哲学。如果没有下面这些刻意的基准设计选择，这一切都不可能实现：</p>
</div>

<div class="bilingual-pair">
<p class="src">No prescribed interfaces. All that is provided is the external contract of either the CLI interface or the API endpoints and response formats. Agents select the underlying architecture and the approach to solving the problem. Providing a function signature or other internal hints would mask the signal we want to measure.</p>
<p class="dst">不规定接口。只提供 CLI 接口，或 API 端点和响应格式这类外部契约。底层架构和解题方式由 agent 自己选择。如果给出函数签名或其他内部提示，就会掩盖我们想要测量的信号。</p>
</div>

<div class="bilingual-pair">
<p class="src">No explicit test cases or test suite. The model only sees the examples in the spec and the explanation of the behaviors. Part of eroding code quality is the inability to think of obvious edge cases for a spec. Thus, we require the agent to identify and handle the specified edge cases.</p>
<p class="dst">不提供显式测试用例或测试套件。模型只能看到规格里的示例和对行为的说明。代码质量退化的表现之一，就是无法为规格想到明显的边界情况。因此，我们要求 agent 自己识别并处理规格中指定的边界情况。</p>
</div>

<div class="bilingual-pair">
<p class="src">Black-box and language agnostic evaluation. Solutions are judged purely on the outputs they produce, given an input. Each problem includes normalization code to ensure that minor arbitrary decisions, such as white-space formatting, do not affect the solution’s correctness.</p>
<p class="dst">黑盒且语言无关的评估。解决方案只根据给定输入产生的输出进行评判。每道题都包含归一化代码，确保空白格式之类的细微随意选择不会影响解决方案的正确性判断。</p>
</div>

## 学习者视角

### 关键收获

1. **评估对象从“一次解题”变成“持续修改”。** 真实代码库里，agent 往往要接着自己之前写的代码继续改；迭代式 checkpoint 才能暴露这种路径依赖。
2. **正确率不是全部。** 即使新需求通过了，代码也可能越写越啰嗦、堆满死分支；erosion 和 verbosity 就是在量化这部分成本。
3. **不规定内部接口，才能测到真实设计能力。** 只给外部契约意味着架构、模块边界和抽象都由 agent 自己决定，早期决策的后果会累积到后面。
4. **不给测试用例是一种有意的压力。** agent 必须自己从规格里推断边界情况，而不是照着测试反向拟合。
5. **榜单只反映当下。** 模型版本、harness 和配置都在快速变化，排行榜应该当作某一时刻的快照，而不是长期结论。

### 放回课程里看

这篇对应 Week 10 的“AI 原生团队与未来”。它和 [WarpBench](w9-warpbench.html) 正好互补：WarpBench 关心的是**用自己的真实任务做内部 benchmark，再据此做模型路由和成本优化**；SlopCodeBench 关心的是**用什么任务形态评估 agent**——从单次快照转向连续 checkpoint，并把代码退化纳入指标。放到软件工厂的语境里，它回答的是“怎么判断一个 agent 写出来的代码在反复迭代后还值不值得维护”。

### 一个反直觉点

我们习惯用“解题率”判断 coding agent 好不好，但 SlopCodeBench 指出：**一个 agent 可能每次都能满足新需求，却在这个过程中把代码库改得越来越难维护。** 更麻烦的是，这种退化在单次 benchmark 里几乎看不见，只有把任务拉长成连续的规格变更才会暴露出来。

## 拓展

### 思考题

1. 如果只给你一个 CLI 或 API 的外部契约，你会怎样设计实现，才能让后续几次需求扩展不需要推倒重来？
2. 为什么“不提供显式测试用例”能区分出 agent 的哪些能力？它会不会让评估噪声变大？
3. 在你的项目里，如果要衡量“代码退化”，你会选哪些指标？LOC、圈复杂度、重复代码、函数长度，还是 review 时间？
4. 单次快照 benchmark 和迭代式 benchmark，分别适合回答什么问题？什么时候前者仍然够用？

### 练习

为一个小型 CLI 工具设计一个迷你版 SlopCodeBench：

- 写一份初始规格，只描述外部命令行行为和输出格式，不规定内部结构；
- 设计 3 个后续 checkpoint，每个都在前一个版本上增加新需求；
- 让一个 agent 从头到尾自己改自己的代码，每个 checkpoint 都跑回归测试；
- 记录每个 checkpoint 后的代码行数、函数数量、重复代码和最明显的设计债；
- 对比“一次性把最终规格全部给出”和“逐次给规格”两种方式的结果。

### 接着读

- [WarpBench：用内部 benchmark 把每个 PR 的成本从 80 美元降到 30 美元](w9-warpbench.html)
- [Beyond the Diff：上下文、测试与模型选择](w6-beyond-the-diff-context-testing-and-model-selection.html)
- [AI 花的钱真的换来了更快交付吗？](w10-ai-spend-roi.html)
