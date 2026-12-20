---
title: "Uber 如何把软件工厂的成本管住：四层用量、成本方程与优化杠杆"
original: "Running a Software Factory Efficiently at Uber Scale"
week: "10"
slug: "w10-uber-software-factory-cost"
source_url: "https://x.com/ubereng/status/2093444169037762840?s=43"
author: "Uber Engineering（@udaykiran）"
date: "2026-08-28"
kind: "工程博客"
coverage: "全文精译"
minutes: "16"
blurb: "Uber 的 AI coding 支出治理实录：把总支出拆成六个相乘的项，再从模型选择、token、请求轮次和可见性四层逐个优化。"
---

## 总结

Uber Engineering 在 X 上发布的一篇长文，讲的是**如何在用量暴涨的同时把 AI coding 成本管住**。背景是：超过 70% 的 PR 已经由本地或云端 agent 贡献，工程师构建了 3,600+ 个 agent skills，每天执行 3 万+ 次。2026 年 2–8 月，agentic 周活用户涨了 7 倍、周请求涨了 9.4 倍，但总 AI 支出自 4 月起相对稳定。

- **成本方程：** `Total Spend = Users × Sessions/User × Turns/Session × Requests/Turn × Tokens/Request × Price/Token`。前两项（采用与参与度）要继续增长，中间三项和最后一项是可优化空间。
- **固定模型看优化收益：** 2–7 月固定同一模型，每 1,000 次请求成本比峰值降近 34%，每次会话成本比 6 月峰值降 52%。
- **四层用量：** 从最专用的 managed agents（Minion、uReview、Agentic XP、Conan AI、Fawkes）到通用 agent、带 skills 的会话、原始交互会话；层次越高，对成本、质量和模型选择的控制越强。
- **优化每 token 价格：** 用真实工作构建 benchmark，选 Pareto 最优模型；交互式界面里，最有影响的默认杠杆是“subagent 用更便宜、够用的模型”。
- **优化每请求 token：** 400K 自动 compaction、reasoning effort 默认 Medium；prompt cache 对交互会话用 1 小时 TTL、subagent 用 5 分钟；把 1,000+ 个 MCP 工具转成 CLI / tool search；用 code-mode 把多轮工具调用压进一个脚本。
- **优化每轮请求数：** 用 AI Context Graph（2,400 万节点、8,000 万条边）给 agent 提供 grounding，把 20 分钟的错误搜索变成 38 秒的正确回答。
- **可见性与教育：** 状态栏实时成本、共享的 harness 支出档位、Slack 50/80/100% 提醒、会话分析看板（识别 16 种反模式）。
- **核心战略判断：** 从交互式开发者工作流转为完全托管的 managed agents；优化一支带专属 benchmark 和 Pareto 最优模型的 agent 队伍，比优化数千名工程师各自的终端会话更省、更可扩展。

## 原文逐段对照翻译

> **翻译说明：**原文是 Uber Engineering 在 X 发布的 X Article（2026-08-28）。本页按原文顺序全文翻译，包括致谢与商标声明；12 张正文图表与 3 张表格已下载到本地并按原位置插入。原文中内嵌的产品与文档链接保留名称，不逐一展开；页首原文标注的 “Post author: @udaykiran” 也一并翻译。

### 引言

<div class="bilingual-pair">
<p class="src">Post author: @udaykiran</p>
<p class="dst">帖子作者：@udaykiran</p>
</div>

<div class="bilingual-pair">
<p class="src">AI tools are now embedded in every phase of software development at Uber. More than 70% of pull requests are attributed to local or cloud agents. Engineers have built over 3,600 agent skills across the software development life cycle, and executed more than 30K agent skill executions per day.</p>
<p class="dst">在 Uber，AI 工具已经嵌入软件开发的每个阶段。超过 70% 的 pull request 来自本地或云端 agent。工程师们围绕软件开发生命周期构建了 3,600 多个 agent skills，每天执行超过 3 万次 agent skill。</p>
</div>

<div class="bilingual-pair">
<p class="src">At the AI Engineer 2026 conference, we shared our vision for the Software Factory and the building blocks and managed agents we are building across the lifecycle. As we progress on that vision, a growing share of sessions aren’t initiated by humans, but by automated managed agents handling code review, self-healing CI failures, completing E2E PRs with visual validation, triaging on-call alerts, debugging incoming bugs, and handling a variety of code maintenance tasks with human reviews/escalations.</p>
<p class="dst">在 AI Engineer 2026 大会上，我们分享了 Software Factory 的愿景，以及我们正在构建的、贯穿整个生命周期的 building blocks 和 managed agents。随着这一愿景推进，越来越多的会话不再由人类发起，而是由自动化 managed agents 发起：处理代码审查、自修复 CI 失败、完成带视觉验证的端到端 PR、分诊 on-call 告警、调试新报的 bug，以及处理各种代码维护任务，并由人类进行审查或升级处理。</p>
</div>

<div class="bilingual-pair">
<p class="src">As shown in Figure 1, from February to Aug 2026, weekly active users across all agentic offerings across all our employees (engineers &amp; non-engineers) grew 7x, and weekly agentic requests grew 9.4x. Meanwhile, our total AI spend has relatively stabilized since April due to optimizations across the board.</p>
<p class="dst">如图 1 所示，从 2026 年 2 月到 8 月，所有员工（工程师与非工程师）使用全部 agentic 产品的周活跃用户数增长了 7 倍，每周 agentic 请求数增长了 9.4 倍。与此同时，得益于各层面的优化，我们的 AI 总支出自 4 月以来已相对稳定。</p>
</div>

<figure class="article-figure">
<a href="assets/figures/w10-uber-software-factory-cost/fig1.jpg" target="_blank" rel="noopener noreferrer"><img src="assets/figures/w10-uber-software-factory-cost/fig1.jpg" alt="Weekly active users, agent requests, and cost from Feb to Mid Aug 2026"></a>
<figcaption>原文图注：Figure 1: Weekly active users, agent requests, and cost from Feb–Mid Aug 2026, with users deduplicated across tools.（2026 年 2 月至 8 月中旬的周活跃用户、agent 请求数与成本，用户已跨工具去重。）</figcaption>
</figure>

<div class="bilingual-pair">
<p class="src">Since adoption, workload mix, and model upgrades are all continuously changing, isolating our own optimization gains means holding one model fixed, since behavior shifts with every upgrade and model family. We did that from February to July: cost per 1,000 model requests is down almost 34% from its peak, and cost per session is down 52% from its June peak.</p>
<p class="dst">由于采用范围、工作负载构成和模型升级都在持续变化，要单独衡量我们自己的优化收益，就必须固定使用同一个模型，因为每次升级、每个模型家族的行为都会变化。我们在 2 月到 7 月这样做了：每 1,000 次模型请求的成本比峰值下降了近 34%，每次会话的成本比 6 月峰值下降了 52%。</p>
</div>

<figure class="article-figure">
<a href="assets/figures/w10-uber-software-factory-cost/fig2.jpg" target="_blank" rel="noopener noreferrer"><img src="assets/figures/w10-uber-software-factory-cost/fig2.jpg" alt="Cost optimization impact with model held constant"></a>
<figcaption>原文图注：Figure 2: Cost optimization impact with model held constant. *Cost/session data starts from end of May.（固定模型时的成本优化效果。* 每次会话成本的数据从 5 月底开始。）</figcaption>
</figure>

<div class="bilingual-pair">
<p class="src">This blog walks through how we think about our software factory: the four layers agent sessions run in, the cost equation we use to decompose spend, how we measure each term, and how we optimize those terms across every layer.</p>
<p class="dst">这篇博客会完整介绍我们对软件工厂的思考方式：agent 会话运行所在的四个层次、用来拆解支出的成本方程、我们如何度量每一项，以及如何在每一层优化这些项。</p>
</div>

<div class="bilingual-pair">
<p class="src">All pricing and vendor metrics in this comparison are based on publicly available information, with cost efficiency gains driven by routing our internal Uber workloads more intelligently within standard tier-pricing. While specific cost reductions we measure are unique to our environment and your mileage may vary depending on your codebase, team size, and agent workflows, the methodology of benchmarking real work and optimizing for accuracy and cost is universally applicable.</p>
<p class="dst">本对比中的所有定价和供应商指标都基于公开信息；成本效率的提升来自在标准阶梯定价范围内，更智能地路由我们的内部 Uber 工作负载。虽然我们测得的具体降本幅度只适用于我们的环境，你的结果会因代码库、团队规模和 agent 工作流而异，但“用真实工作做 benchmark，并同时针对准确性和成本做优化”的方法论是普遍适用的。</p>
</div>

### 软件工厂与成本方程

<div class="bilingual-pair">
<p class="src">Four Layers of Agent Usage. We organize AI usage into four layers, from the most specialized to the most general. As shown in Figure 3, the higher the layer, the more control we have over cost, quality, and model selection.</p>
<p class="dst">agent 用量的四个层次。我们把 AI 用量划分为四个层次，从最专用到最通用。如图 3 所示，层次越高，我们对成本、质量和模型选择的控制力越强。</p>
</div>

<figure class="article-figure">
<a href="assets/figures/w10-uber-software-factory-cost/fig3.jpg" target="_blank" rel="noopener noreferrer"><img src="assets/figures/w10-uber-software-factory-cost/fig3.jpg" alt="The four layers where agent sessions run"></a>
<figcaption>原文图注：Figure 3: The four layers where agent sessions run.（agent 会话运行所在的四个层次。）图中自下而上依次为：原始会话（Claude Code、Codex、OpenCode）、带 skills 的会话、通用 agent（Cortana），以及最上层的专用 agent（Minion、uReview、Agentic XP、Conan AI、Fawkes）；层次越高，越能定位到“每个产出单位的成本”。</figcaption>
</figure>

<div class="bilingual-pair">
<p class="src">The Cost Equation. Across any of the layers above, we can decompose the cost of an agentic session into the following terms, which we could measure and optimize independently.</p>
<p class="dst">成本方程。在上述任意一层，我们都可以把一次 agentic 会话的成本拆成下面几项，从而分别度量并独立优化。</p>
</div>

<figure class="article-figure">
<a href="assets/figures/w10-uber-software-factory-cost/fig4.jpg" target="_blank" rel="noopener noreferrer"><img src="assets/figures/w10-uber-software-factory-cost/fig4.jpg" alt="Total spend decomposed into six terms that multiply"></a>
<figcaption>原文图注：Figure 4: Total spend, decomposed into six terms that multiply.（总支出被拆解为六个相乘的项。）六个项分别是：Users × Sessions / User × Turns / Session × Requests / Turn × Tokens / Request × Price / Token。前两项要增长（采用与参与度），中间三项和最后一项要压缩（agent 轨迹与单价）。</figcaption>
</figure>

<div class="bilingual-pair">
<p class="src">The first two terms represent adoption &amp; engagement, which we want to keep growing across our overall user base, whether users use it interactively or agents handle tasks on their behalf. The three middle terms provide opportunities for optimization: the work the agent does on its own behalf, on top of the request an engineer actually made. That is where most of our effort goes. This includes mechanisms that help agents plan faster, reduce unwanted turns or errors, optimize input tokens, and more.</p>
<p class="dst">前两项代表采用与参与度，我们希望它们在整个用户群中持续增长，无论用户是交互式使用，还是由 agent 代替他们处理任务。中间三项提供了优化空间：agent 在工程师实际请求之外、为完成工作而自己做的事情。我们的大部分精力都花在这里，包括帮助 agent 更快规划、减少不必要的轮次或错误、优化输入 token 等机制。</p>
</div>

### 我们如何度量

<div class="bilingual-pair">
<p class="src">Below is the full set of metrics we track weekly and monthly that enable us to forecast &amp; plan our efforts short-term and long-term.</p>
<p class="dst">下面是我们每周和每月跟踪的完整指标集，用来做短期与长期的能力预测和规划。</p>
</div>

<figure class="article-figure">
<a href="assets/figures/w10-uber-software-factory-cost/table-metrics.png" target="_blank" rel="noopener noreferrer"><img src="assets/figures/w10-uber-software-factory-cost/table-metrics.png" alt="Metrics table: Layer, Metrics, What it answers"></a>
<figcaption>原文表格：按“Layer / Metrics / What it answers”三列，列出五层指标——Portfolio（总归因成本、去重用户、各工具/agent 的成本与占比）；Unit economics, per tool（每用户成本、每用户请求数、每 1,000 请求成本、输入/输出/总 token、每百万 token 成本、每 1,000 会话成本、活跃会话小时成本、Prompt Cache 命中率）；Model economics（各模型的成本与占比、请求与占比、每 1,000 请求成本、每百万 token 成本）；Driver decomposition（把成本变化依次拆成 adoption、engagement、input workload、output workload）；Managed agent outcomes（按产出计价，如每个已合并 PR、每次审查、每次告警、每次清理的成本；revert rate、F1、MTTR 等质量信号；以及落地 diff、发布 review、分诊告警等数量）。</figcaption>
</figure>

### 优化杠杆

<div class="bilingual-pair">
<p class="src">In the following sections, we detail the key levers we used to optimize each part of the cost equation. Some of these levers affect one or more rows in the cost equation.</p>
<p class="dst">接下来的章节会详细介绍我们用来优化成本方程各项的关键杠杆。有些杠杆会同时影响成本方程中的一行或多行。</p>
</div>

<figure class="article-figure">
<a href="assets/figures/w10-uber-software-factory-cost/table-levers.png" target="_blank" rel="noopener noreferrer"><img src="assets/figures/w10-uber-software-factory-cost/table-levers.png" alt="Optimization levers mapped to cost equation terms"></a>
<figcaption>原文表格：优化杠杆与成本方程各项的对应关系——Price / Token：基于 benchmark 的 Pareto 最优模型选择、模型默认值；Tokens / Request：默认 400K 上下文上限与 Medium reasoning effort、Prompt Caching、tool search 与 CLI 解析的 MCP 调用、code-mode 批量工具调用、网关路由的 SaaS MCP；Requests / Turn：graph-grounded context、持续 Skill 优化；Visibility &amp; Education：状态栏实时成本计数器、可见性与支出档位、会话分析看板。</figcaption>
</figure>

### 优化每 token 价格

<div class="bilingual-pair">
<p class="src">The vendor sets the token price. We pick which model runs which workload. Across all our managed agents’ layers, we pick the model that’s most Pareto efficient for that workload. For us, Pareto efficient means cost/completed task, output quality, and model reliability.</p>
<p class="dst">token 的单价由供应商决定；我们决定哪个工作负载由哪个模型来跑。在我们的所有 managed agents 层中，我们为每个工作负载选择 Pareto 最优的模型。对我们来说，Pareto 最优意味着在“每个已完成任务的成本、输出质量、模型可靠性”之间取得最佳平衡。</p>
</div>

<div class="bilingual-pair">
<p class="src">Benchmark-Driven Model Selection. Model selection happens in four steps, the same for every managed agent we run.</p>
<p class="dst">基于 benchmark 的模型选择。模型选择分四步进行，对我们运行的每个 managed agent 都一样。</p>
</div>

<div class="bilingual-pair">
<div class="src"><ul>
<li>Build a benchmark out of the agent’s real work.</li>
<li>Run the agent on a harness that serves any model, frontier or open-weight, behind one interface.</li>
<li>Move to whatever is Pareto optimal, and keep moving. The frontier shifts every few weeks.</li>
</ul></div>
<div class="dst"><ul>
<li>用该 agent 的真实工作构建一个 benchmark。</li>
<li>在同一个 harness 上运行该 agent；这个 harness 在统一接口后面接入任意模型，无论前沿模型还是开放权重模型。</li>
<li>切换到 Pareto 最优的模型，并持续移动。前沿每几周就会变化。</li>
</ul></div>
</div>

<div class="bilingual-pair">
<p class="src">Looking ahead, we continually refine our workload performance by leveraging aggregated insights from our managed agents to test and deploy various model routing strategies.</p>
<p class="dst">展望未来，我们会持续利用从 managed agents 汇总出的洞察，测试和部署各种模型路由策略，不断改进各工作负载的表现。</p>
</div>

<div class="bilingual-pair">
<p class="src">For example, we use uReview, which handles AI code review for all pull requests. We built its benchmark from real pull requests with known bugs and graded them easy, medium, and hard. We score precision, recall, and F1 against those bugs, plus cost per review, latency, timeouts, and noise. As shown in Figure 5, switching models improved our F1 while dramatically reducing cost/PR. In the figure, the dashed line is the Pareto frontier. Everything below and left of it is beaten by something cheaper or better.</p>
<p class="dst">举个例子，我们用 uReview 处理所有 pull request 的 AI 代码审查。它的 benchmark 是用带有已知 bug 的真实 pull request 构建的，并按简单、中等、困难分级。我们针对这些 bug 计算 precision、recall 和 F1，同时记录每次审查的成本、延迟、超时和噪声。如图 5 所示，切换模型提高了 F1，同时大幅降低了每个 PR 的审查成本。图中虚线是 Pareto 前沿；位于它下方和左侧的配置，都会被某个更便宜或更好的方案比下去。</p>
</div>

<figure class="article-figure">
<a href="assets/figures/w10-uber-software-factory-cost/fig5.jpg" target="_blank" rel="noopener noreferrer"><img src="assets/figures/w10-uber-software-factory-cost/fig5.jpg" alt="Every configuration we tested for uReview"></a>
<figcaption>原文图注：Figure 5: Every configuration we tested for uReview.（我们对 uReview 测试过的所有配置。）</figcaption>
</figure>

<div class="bilingual-pair">
<p class="src">Using thousands of real-world PRs across our large monorepos, we internally also have an Uber SWE Benchmark that runs frontier and open-weight models across different task types. We use it to inform model selection across all our SDLC-managed agents.</p>
<p class="dst">我们还在内部维护了一个 Uber SWE Benchmark，使用大型 monorepo 中数千个真实 PR，让前沿模型和开放权重模型跑不同类型的任务。我们用它来指导所有 SDLC managed agents 的模型选择。</p>
</div>

<div class="bilingual-pair">
<p class="src">Default Model Selection. In the interactive interface, token unit costs remain fixed; however, you can strategically manage token distribution across models. Two default settings primarily govern this distribution: the initial session model and the subagent model.</p>
<p class="dst">默认模型选择。在交互式界面中，token 单价是固定的；不过，你仍然可以策略性地管理不同模型之间的 token 分配。决定这种分配的主要有两个默认设置：会话初始模型和 subagent 模型。</p>
</div>

<div class="bilingual-pair">
<p class="src">The subagent default setting has proven to be the most impactful lever, and its significance continues to grow. The proportion of sessions initiating subagents has steadily increased as the latest model capabilities enable more effective multi-agent orchestration. Because subagents perform well-defined tasks with specified inputs that often do not require frontier-level reasoning, we default them to a weaker, more cost-effective model while still allowing manual overrides. The primary model handles task decomposition and evaluation while subagents execute the work.</p>
<p class="dst">事实证明，subagent 的默认设置是最有影响力的杠杆，而且重要性还在持续上升。随着最新模型能力让多 agent 编排更有效，发起 subagent 的会话比例稳步增长。由于 subagent 执行的是输入明确、定义清晰的任务，通常不需要前沿水平的推理，我们默认把它们交给更弱、更具成本效益的模型，同时仍然允许手动覆盖。主模型负责任务拆解和评估，subagent 负责执行。</p>
</div>

### 优化每次请求的 token

<div class="bilingual-pair">
<p class="src">Every turn re-sends the full conversation history, project context, and tool results. Anything that reduces the per-request payload compounds across the session.</p>
<p class="dst">每一轮都会重新发送完整的对话历史、项目上下文和工具结果。任何能减少单次请求负载的改动，都会在整个会话中复利。</p>
</div>

<div class="bilingual-pair">
<p class="src">Defaults. All interactive harnesses use a unified wrapper for installation management, configuration, authentication, and cost visibility. Two standardized default configurations directly reduce token consumption per request:</p>
<p class="dst">默认设置。所有交互式 harness 都使用统一的 wrapper 来管理安装、配置、认证和成本可见性。有两项标准化的默认配置直接降低了每次请求的 token 消耗：</p>
</div>

<div class="bilingual-pair">
<div class="src"><ul>
<li>Automatic compaction is triggered at 400k tokens even for 1M context window models: This threshold balances model performance against cache bursts and repeated input token costs. Our measurements show a meaningful reduction in fleet-wide input tokens per request.</li>
<li>Reasoning effort defaulted to Medium: Output tokens, including internal reasoning tokens, are billed at multiples of the rate of input tokens on primary models; this policy adjustment directly reduces spend in the highest-cost token category. For a large category of tasks, Medium reasoning hits a good balance between cost vs quality.</li>
</ul></div>
<div class="dst"><ul>
<li>即使是 1M 上下文窗口的模型，也会在 400k token 时触发自动 compaction：这个阈值在模型性能、缓存突发和重复输入 token 成本之间取得平衡。我们的测量显示，整个 fleet 的单次请求输入 token 数都有明显下降。</li>
<li>reasoning effort 默认设为 Medium：输出 token（包括内部推理 token）在主力模型上的计费单价是输入 token 的数倍；这项策略调整直接压缩了成本最高的 token 类别。对很大一类任务来说，Medium reasoning 在成本和质量之间达到了不错的平衡。</li>
</ul></div>
</div>

<div class="bilingual-pair">
<p class="src">Prompt Caching Strategy. Our prompt caching strategy is driven by the economics of provider prompt cache reads and writes. Since each turn re-transmits the full conversation history, caching the preceding context avoids paying the full cost repeatedly, reducing subsequent reads to just 0.1x the standard input token rate. However, write premiums vary: 5-minute cache entries cost 1.25x, while 1-hour entries cost 2x. Choosing an optimal TTL (Time-to-Live) therefore depends on the duration of gaps between turns. Available TTL options include 5 minutes and 1 hour from Anthropic®, alongside 30 minutes from OpenAI®.</p>
<p class="dst">Prompt caching 策略。我们的 prompt caching 策略由各家供应商的 prompt cache 读写经济性驱动。由于每一轮都会重新发送完整对话历史，缓存之前的上下文可以避免反复支付全价，把后续读取降到标准输入 token 费率的 0.1 倍。不过，写入溢价各不相同：5 分钟的缓存条目按 1.25 倍计费，1 小时的条目按 2 倍计费。因此，选择最优 TTL（Time-to-Live）取决于两轮之间空闲间隔的长度。可选的 TTL 包括 Anthropic® 的 5 分钟和 1 小时，以及 OpenAI® 的 30 分钟。</p>
</div>

<figure class="article-figure">
<a href="assets/figures/w10-uber-software-factory-cost/fig6.jpg" target="_blank" rel="noopener noreferrer"><img src="assets/figures/w10-uber-software-factory-cost/fig6.jpg" alt="A comparison of 5 turns under both TTL durations"></a>
<figcaption>原文图注：Figure 6: A comparison of 5 turns under both TTL durations.（两种 TTL 时长下 5 轮对话的对比。）</figcaption>
</figure>

<div class="bilingual-pair">
<p class="src">Because engineers often leave interactive sessions idle for more than 5 minutes, we transitioned from the default 5-minute TTL to a 1-hour window. These frequent idle gaps previously invalidated the prefix cache, forcing costly full-price context rebuilds. Sub-agents, by contrast, retain a 5-minute cache TTL because their execution focus is limited to single, short-lived tasks.</p>
<p class="dst">由于工程师经常让交互式会话空闲超过 5 分钟，我们把默认的 5 分钟 TTL 调整成了 1 小时。之前这些频繁的空闲间隔会让前缀缓存失效，迫使系统以全价重建上下文，成本很高。相比之下，subagent 仍保留 5 分钟的缓存 TTL，因为它们只专注于单个短生命周期的任务。</p>
</div>

<div class="bilingual-pair">
<p class="src">Executing MCP Tools via the Shell. At Uber, all MCP (Model Context Protocol) interactions are routed through a unified gateway. This single entry point encompasses more than 1,000 MCP servers across internal and third-party SaaS MCP, enabling centralized authentication and policy enforcement.</p>
<p class="dst">通过 Shell 执行 MCP 工具。在 Uber，所有 MCP（Model Context Protocol）交互都通过统一网关路由。这个单一入口涵盖 1,000 多个内部及第三方 SaaS MCP server，实现集中式认证和策略执行。</p>
</div>

<div class="bilingual-pair">
<p class="src">However, standard MCP loads all tool schemas directly into every session, regardless of whether an engineer will ever invoke them in that session or not. For example, with over 100 tools installed, this pre-loading added approximately 50K-70K tokens of schema overhead to the initial prompt, which was subsequently re-sent on every context turn.</p>
<p class="dst">但是，标准 MCP 会把所有工具的 schema 直接加载进每个会话，不管工程师在这个会话里是否真的会调用它们。例如，安装超过 100 个工具时，这种预加载会给初始 prompt 增加约 50K–70K token 的 schema 开销，而且之后每一轮上下文都会重新发送它。</p>
</div>

<figure class="article-figure">
<a href="assets/figures/w10-uber-software-factory-cost/fig7.jpg" target="_blank" rel="noopener noreferrer"><img src="assets/figures/w10-uber-software-factory-cost/fig7.jpg" alt="What an agent carries at the start of a session under three tool access methods"></a>
<figcaption>原文图注：Figure 7: What an agent is already carrying at the start of a session, under 3 ways of reaching the same tools.（在会话开始时，agent 在三种访问同一组工具的方式下已经背负的上下文开销。）</figcaption>
</figure>

<div class="bilingual-pair">
<p class="src">To address this context bloat, we introduced two complementary optimization mechanisms:</p>
<p class="dst">为了解决这种上下文膨胀，我们引入了两种互补的优化机制：</p>
</div>

<div class="bilingual-pair">
<div class="src"><ul>
<li>CLI tool resolution: Replaces direct MCP integration by allowing the model to execute a shell command. The CLI resolves and invokes the required tool against the gateway dynamically at call time, eliminating Uber MCP schemas from the session context. All 1K+ MCP tools from our internal MCP gateway are projected as CLI commands.</li>
<li>Tool search: Scales to thousands of tools by allowing the model to search the tool catalog and load only required tools on demand. This approach mitigates context bloat, typically reducing token usage for tool definitions, and maintains high selection accuracy even as the available tool library expands, preventing degradation associated with large tool sets.</li>
</ul></div>
<div class="dst"><ul>
<li>CLI 工具解析：它取代直接 MCP 集成，允许模型执行一条 shell 命令。CLI 在调用时动态地针对网关解析并调用所需工具，从而把 Uber MCP 的 schema 从会话上下文中移除。我们内部 MCP 网关的全部 1K+ 个 MCP 工具都被映射成了 CLI 命令。</li>
<li>工具搜索：它让模型可以搜索工具目录，只按需加载所需工具，从而扩展到数千个工具。这种方式缓解了上下文膨胀，通常能减少工具定义占用的 token，并且在可用工具库扩大时仍保持较高的选择准确率，避免工具集过大导致的性能退化。</li>
</ul></div>
</div>

<div class="bilingual-pair">
<p class="src">Code-Mode. When tools call functions directly as shell commands, models can batch multiple actions within a single script. This batching is particularly advantageous for chatty tool protocols. Under standard MCP workflows, each action requires a separate model turn to emit a request, load the raw response into the context window, and process the results sequentially. For instance, executing a single SQL query requires submitting the request, polling status 2 to 5 times, and retrieving the output. Code-mode streamlines this entire flow into an automated Python loop, keeping intermediate polling out of the model’s active context. As shown in Figure 8 on the left, the model participates in the polling loop, and every response lands in its context. On the right, the loop runs in a subprocess, and only the summary comes back.</p>
<p class="dst">Code-Mode。当工具以 shell 命令的形式直接调用函数时，模型可以在单个脚本中批量执行多个动作。对于交互频繁（chatty）的工具协议，这种批处理尤其有利。在标准 MCP 工作流中，每个动作都需要单独一轮模型：发出请求、把原始响应加载进上下文窗口，再按顺序处理结果。比如执行一次 SQL 查询，需要提交请求、轮询状态 2–5 次，再取回输出。Code-mode 把整个流程简化为一个自动化的 Python 循环，把中间的轮询挡在模型的活跃上下文之外。如图 8 左侧所示，模型参与轮询循环，每个响应都会落进它的上下文；右侧的循环在子进程中运行，只有摘要回到模型上下文中。</p>
</div>

<figure class="article-figure">
<a href="assets/figures/w10-uber-software-factory-cost/fig8.jpg" target="_blank" rel="noopener noreferrer"><img src="assets/figures/w10-uber-software-factory-cost/fig8.jpg" alt="The same warehouse query, both ways"></a>
<figcaption>原文图注：Figure 8: The same warehouse query, both ways.（同一条仓库查询的两种执行方式。）</figcaption>
</figure>

<div class="bilingual-pair">
<p class="src">We measured this by running 5 identical SQL queries through both paths in the same session:</p>
<p class="dst">我们在同一个会话中，通过两条路径各运行了 5 条相同的 SQL 查询来测量效果：</p>
</div>

<figure class="article-figure">
<a href="assets/figures/w10-uber-software-factory-cost/table-sql.png" target="_blank" rel="noopener noreferrer"><img src="assets/figures/w10-uber-software-factory-cost/table-sql.png" alt="Tokens per query in LLM tool-use vs code-mode"></a>
<figcaption>原文表格：同一 Claude Code 会话中每条查询的 token 消耗（LLM tool-use → Code-mode，节省比例）——SELECT 1（1 行）：903 → 402（55%）；COUNT(*)（1 行）：954 → 403（58%）；GROUP BY LIMIT 20（20 行）：1,600 → 457（71%）；SHOW COLUMNS（175 行）：2,200 → 900（59%）；SELECT * 宽表（50 行）：1,431,594 → 900（约 100%）。</figcaption>
</figure>

<div class="bilingual-pair">
<p class="src">The initial three rows highlight the main finding: even for minimal result sets far below response-size limits, code-mode reduces token usage by more than 50%. Rather than bypassing large data payloads, these efficiencies stem from eliminating unnecessary overhead, including schema initialization, multi-turn polling, and redundant step-by-step reasoning.</p>
<p class="dst">前三行凸显了主要发现：即使结果集非常小、远低于响应大小限制，code-mode 也能把 token 使用量降低 50% 以上。这些节省并不是靠绕开大数据负载实现的，而是来自消除不必要的开销，包括 schema 初始化、多轮轮询，以及冗余的逐步推理。</p>
</div>

<div class="bilingual-pair">
<p class="src">Bulk workflows compound the effect, because the loop that would have been N model turns becomes one script and the savings compound to more than 90%. By deploying more than 25 pre-built code-mode skills for our most-accessed MCP servers, we ensure standard workflows default to the most cost-effective path.</p>
<p class="dst">批量工作流会让效果进一步放大：原本需要 N 轮模型的循环变成一份脚本，节省可以累积到 90% 以上。我们为最常访问的 MCP server 预置了 25 个以上的 code-mode skill，确保标准工作流默认走最具成本效益的路径。</p>
</div>

<div class="bilingual-pair">
<p class="src">SaaS MCPs. Managing third-party software proved significantly more challenging than our internal servers. Vendors design MCP servers to expose full product capabilities because they can't anticipate specific customer usage. For instance, a workspace suite bundles 49 tools into a single server, requiring ~22K tokens of schema, while messaging and project tracking vendors ship 34 and 46 tools, respectively. Loading two or three vendor servers makes the agent carry more schema overhead than the file being edited before a user even enters a prompt.</p>
<p class="dst">SaaS MCP。管理第三方软件比管理我们的内部 server 难得多。供应商设计 MCP server 时会暴露完整的产品能力，因为他们无法预知具体客户会怎么用。例如，某个工作区套件把 49 个工具打包进一个 server，需要约 22K token 的 schema；消息与项目跟踪供应商则分别提供 34 个和 46 个工具。只要加载两三个供应商的 server，用户还没输入 prompt，agent 背负的 schema 开销就已经超过正在编辑的文件本身。</p>
</div>

<div class="bilingual-pair">
<p class="src">To address this, we route SaaS MCP servers through our MCP gateway using the same mechanism we do for our internal MCPs. We also expose all these MCPs as CLIs that any agentic surface can invoke. Additionally, we author dedicated skills within our code-mode plugin for each server to encapsulate common workflows. This unlocked efficient agentic workflows across many SaaS vendors.</p>
<p class="dst">为了解决这个问题，我们让 SaaS MCP server 也通过 MCP 网关路由，机制与内部 MCP 相同。我们同样把这些 MCP 暴露为 CLI，让任何 agentic 入口都能调用。另外，我们在 code-mode 插件中为每个 server 编写了专用 skill，把常见工作流封装起来。这让许多 SaaS 供应商的 agentic 工作流都变得高效可行。</p>
</div>

<figure class="article-figure">
<a href="assets/figures/w10-uber-software-factory-cost/fig9.jpg" target="_blank" rel="noopener noreferrer"><img src="assets/figures/w10-uber-software-factory-cost/fig9.jpg" alt="Every SaaS MCP server exposed behind the MCP gateway"></a>
<figcaption>原文图注：Figure 9: Every SaaS MCP server is exposed behind our MCP gateway to ensure a unified, efficient access pattern.（每个 SaaS MCP server 都通过我们的 MCP 网关暴露，以保证统一、高效的访问模式。）</figcaption>
</figure>

### 优化每轮请求数

<div class="bilingual-pair">
<p class="src">An ungrounded agent fails slowly rather than cheaply, repeatedly sending an expanding context window to search one more location. Providing richer information upfront remains the single most powerful lever to reduce this search overhead.</p>
<p class="dst">没有 grounding 的 agent 失败得慢，而不是失败得便宜：它会反复发送不断膨胀的上下文窗口，只为再多搜一个位置。提前提供更丰富的信息，仍然是减少这种搜索开销最有力的杠杆。</p>
</div>

<div class="bilingual-pair">
<p class="src">Context Engineering. Across Uber’s vast codebase and data ecosystem, comprising hundreds of millions of code lines and thousands of tables, agents spend most of their turns locating information rather than generating code. To address this, we engineered the AI Context Graph: a unified network containing 24 million nodes and 80 million edges across 86 nodes and 117 edge types. It integrates data from over 30 internal systems, including services, engineering teams, incident logs, pull requests, architectural design docs, deployments, datasets, and historical table usage queries, and lets any agent query it in natural language.</p>
<p class="dst">上下文工程。在 Uber 庞大的代码库和数据生态中——包含数亿行代码和数千张表——agent 的大部分轮次都花在定位信息上，而不是生成代码。为此，我们构建了 AI Context Graph：一个统一的网络，包含 2,400 万个节点和 8,000 万条边，覆盖 86 种节点类型和 117 种边类型。它整合了 30 多个内部系统的数据，包括服务、工程团队、事故日志、pull request、架构设计文档、部署、数据集和历史表使用查询，并允许任何 agent 用自然语言查询。</p>
</div>

<figure class="article-figure">
<a href="assets/figures/w10-uber-software-factory-cost/fig10.jpg" target="_blank" rel="noopener noreferrer"><img src="assets/figures/w10-uber-software-factory-cost/fig10.jpg" alt="Comparison of execution paths with and without graph grounding"></a>
<figcaption>原文图注：Figure 10: Comparing execution paths for the identical prompt submitted to the same model, with and without graph grounding.（同一个模型面对完全相同的 prompt，在有、无 graph grounding 时的执行路径对比。）</figcaption>
</figure>

<div class="bilingual-pair">
<p class="src">The grounded agent queried historical usage, identified the specific table used by over 50 analysts, and delivered the answer in 38 seconds. Conversely, the ungrounded agent lacked visibility into that table; it spent 20 minutes inspecting service code, spawning 2 subagents, and hitting 3 errors before incorrectly concluding the dataset was unqueryable.</p>
<p class="dst">有 grounding 的 agent 查询了历史使用记录，定位到 50 多位分析师使用的具体表，38 秒就给出了答案。相反，没有 grounding 的 agent 看不到那张表；它花了 20 分钟检查服务代码、启动了 2 个 subagent、遇到 3 次错误，最后错误地得出结论：这个数据集无法查询。</p>
</div>

### 可见性与教育

<div class="bilingual-pair">
<p class="src">The levers here are visibility and feedback loops that help engineers and agents converge faster.</p>
<p class="dst">这里的杠杆是可见性和反馈闭环，帮助工程师和 agent 更快收敛。</p>
</div>

<div class="bilingual-pair">
<p class="src">The Status Line. We put a live cost counter in the harness status line that tracks live spend per harness and across all harnesses for each user.</p>
<p class="dst">状态栏。我们在 harness 状态栏里放了一个实时成本计数器，跟踪每名用户在每个 harness 上以及所有 harness 合计的实时支出。</p>
</div>

<figure class="article-figure">
<a href="assets/figures/w10-uber-software-factory-cost/fig11.jpg" target="_blank" rel="noopener noreferrer"><img src="assets/figures/w10-uber-software-factory-cost/fig11.jpg" alt="The status line with the session analyzer and efficiency guide"></a>
<figcaption>原文图注：Figure 11: The status line, with the session analyzer and efficiency guide that ship alongside it.（状态栏，以及随它一起提供的会话分析器和效率指南。）</figcaption>
</figure>

<div class="bilingual-pair">
<p class="src">Visibility and Spend Tiers. To avoid imposing strict caps, we implemented real-time spend tracking and automated nudges:</p>
<p class="dst">可见性与支出档位。为了避免强硬的封顶限制，我们实现了实时支出跟踪和自动提醒：</p>
</div>

<div class="bilingual-pair">
<div class="src"><ul>
<li>Statusline live counter. Running session cost is always visible in the terminal.</li>
<li>Harness pool. One shared tier across all interactive harnesses, not per-tool budgets. And separate tiers for managed agents.</li>
<li>Slack nudges. Alerts at 50/80/100% of expected spend so engineers have time to plan.</li>
<li>Easy approval flows. Manager sign-off for tier upgrades with quick propagation.</li>
<li>Cost check skill and tips. A dashboard skill for on-demand cost breakdown and live status line coaching.</li>
</ul></div>
<div class="dst"><ul>
<li>状态栏实时计数器。运行中的会话成本始终显示在终端里。</li>
<li>Harness 池。所有交互式 harness 共享一个档位，而不是每个工具单独预算；managed agents 使用单独的档位。</li>
<li>Slack 提醒。在达到预期支出的 50%/80%/100% 时告警，让工程师有时间规划。</li>
<li>便捷的审批流。档位升级由经理批准，并快速生效。</li>
<li>成本检查 skill 与提示。一个看板 skill，用于按需拆解成本，并对状态栏的实时使用给出建议。</li>
</ul></div>
</div>

<div class="bilingual-pair">
<p class="src">These enable engineers to evaluate task ROI independently while mitigating runaway expenses.</p>
<p class="dst">这些机制让工程师可以独立评估任务 ROI，同时避免支出失控。</p>
</div>

<div class="bilingual-pair">
<p class="src">Session Analysis Dashboard. While the status line highlights a session's total expenditure, it lacks visibility into cost drivers or actionable efficiency steps. General guidance provides high-level principles, but can’t evaluate individual developer workflows. The session analysis dashboard bridges this gap by inspecting session artifacts directly.</p>
<p class="dst">会话分析看板。状态栏虽然显示了会话的总支出，但看不出成本驱动因素，也给不出可操作的提效步骤。通用指南只能提供高层原则，无法评估单个开发者的工作流。会话分析看板填补了这个空缺：它直接检查会话产物。</p>
</div>

<div class="bilingual-pair">
<p class="src">Built directly into the runtime, it requires zero setup or opt-in. Executing the cost dashboard skill analyzes all session traces for the user across local and remote cloud sandboxes across all harnesses they use. Rather than producing an aggregate metric, it flags 16 distinct anti-patterns across sessions, pairing each with its financial impact and a targeted remediation. Some of the categories include:</p>
<p class="dst">它直接内建在 runtime 中，不需要任何配置或主动开启。执行 cost dashboard skill，它会分析该用户在本地与远程云沙箱、所有使用过的 harness 上的全部会话轨迹。它不只是给出一个汇总指标，而是标出跨会话的 16 种不同反模式，并为每一种给出财务影响和有针对性的修复建议。部分类别包括：</p>
</div>

<div class="bilingual-pair">
<div class="src"><ul>
<li>Suboptimal model routing: Executing simple multi-turn sessions on Opus that Sonnet could easily fulfill.</li>
<li>Context window bloat: Large MCP payloads (for example, 40KB responses) persisting in context and incurring repeated billing on subsequent turns.</li>
<li>Cache expiration inefficiencies: Resuming sessions after extended breaks where expired prompt caches force full-price prefix rebuilds.</li>
<li>Prompt initialization overhead: Pre-loading 100,000 tokens of system instructions and tool definitions before any user input is provided.</li>
</ul></div>
<div class="dst"><ul>
<li>模型路由不优：在 Opus 上跑 Sonnet 就能轻松完成的简单多轮会话。</li>
<li>上下文窗口膨胀：大型 MCP 负载（例如 40KB 的响应）一直留在上下文里，在后续轮次中被反复计费。</li>
<li>缓存过期导致的低效：长时间中断后恢复会话，prompt cache 已过期，迫使系统按全价重建前缀。</li>
<li>Prompt 初始化开销：在用户输入任何内容之前，就预加载了 100,000 token 的系统指令和工具定义。</li>
</ul></div>
</div>

<figure class="article-figure">
<a href="assets/figures/w10-uber-software-factory-cost/fig12.jpg" target="_blank" rel="noopener noreferrer"><img src="assets/figures/w10-uber-software-factory-cost/fig12.jpg" alt="Session-level cost dashboard identifies waste patterns and potential savings"></a>
<figcaption>原文图注：Figure 12: Session-level cost dashboard identifies waste patterns and potential savings.（会话级成本看板识别浪费模式与潜在节省。）</figcaption>
</figure>

### 下一步

<div class="bilingual-pair">
<p class="src">What’s Next? Current initiatives in progress include:</p>
<p class="dst">下一步？当前正在推进的举措包括：</p>
</div>

<div class="bilingual-pair">
<div class="src"><ul>
<li>Growing the fleet of managed agents: For every new agent, we follow a consistent roadmap: establish target outcome metrics, assemble evaluation benchmarks, and identify a Pareto-optimal model. This systematic approach aims to elevate each stage of the SDLC higher up the factory maturity model.</li>
<li>Dynamic Model Routing: We’re expanding benchmark coverage across diverse programming languages, code repositories, and agent modalities. Effective model routing relies heavily on comprehensive evaluation, given that model capabilities vary widely.</li>
<li>Deepening context-graph integration: We’re unlocking graph query capabilities across a wider selection of autonomous agents.</li>
<li>Evolving session analytics into real-time developer guidance: By shifting from periodic batch detection of anti-patterns to continuous trace monitoring, we aim to deliver personalized, real-time efficiency recommendations directly to engineers.</li>
<li>Continuous Skill Improvement: We are working on an automated way to record papercuts from agent skill executions and auto-generate skill updates from the collected traces.</li>
</ul></div>
<div class="dst"><ul>
<li>扩充 managed agents 的队伍：每增加一个新 agent，我们都遵循一致的路线图：确定目标产出指标、组装评测 benchmark、找到 Pareto 最优模型。这套系统化方法旨在把 SDLC 的每个阶段都推向软件工厂成熟度模型的更高层。</li>
<li>动态模型路由：我们正在扩大 benchmark 覆盖范围，涵盖不同编程语言、代码仓库和 agent 模态。考虑到模型能力差异很大，有效的模型路由高度依赖全面的评测。</li>
<li>深化 context graph 集成：我们正在让更多自主 agent 具备图查询能力。</li>
<li>把会话分析演进为实时开发者指导：从周期性批量检测反模式转向持续跟踪 trace，目标是把个性化的实时效率建议直接送达工程师。</li>
<li>持续改进 Skill：我们正在研究一种自动化方式，用来记录 agent skill 执行中的小痛点（papercuts），并根据收集到的轨迹自动生成 skill 更新。</li>
</ul></div>
</div>

### 结论

<div class="bilingual-pair">
<p class="src">Managing and curbing rising AI coding expenses is also a tractable engineering challenge. By eliminating wasted, zero-value token consumption rather than relying solely on lower unit prices or downgrading tooling, we scaled usage 7x while simultaneously reducing unit costs across all metrics and improving/maintaining output quality.</p>
<p class="dst">管理和遏制不断上升的 AI coding 支出，也是一个可以解决的工程挑战。我们没有只依赖更低的单价或降级工具，而是消除浪费、零价值的 token 消耗；在把用量扩大到 7 倍的同时，降低了各项指标的单位成本，并提升或保持了产出质量。</p>
</div>

<div class="bilingual-pair">
<p class="src">The core strategic shift is moving from interactive developer workflows to fully managed agents. Transitioning SDLC workloads into managed environments grants complete control over model routing, execution harnesses, and operational spend. Optimizing a fleet of specialized managed agents, each paired with dedicated evaluation benchmarks and a Pareto-efficient model, is inherently more cost-effective and scalable than optimizing individual terminal sessions across thousands of engineers.</p>
<p class="dst">核心战略转变是从交互式开发者工作流转为完全托管的 agents。把 SDLC 工作负载迁入托管环境，可以让我们完全控制模型路由、执行 harness 和运营支出。优化一支由专用 managed agents 组成的队伍——每个都配有专属评测 benchmark 和 Pareto 最优模型——天然比优化数千名工程师各自的终端会话更具成本效益、也更可扩展。</p>
</div>

### 致谢

<div class="bilingual-pair">
<p class="src">This is a collective effort by many engineers who are building the most efficient blocks to implement Software Factory at Uber scale, while ensuring we get ROI for every token we spend. We would like to thank our core team involved in various efforts across Software Factory listed here: Abhishek Bhatia, Adam Huda, Aditya Patel, Alok Srivastava, Ameya Ketkar, Anil Purohit, Atakan Kandemir, Ben Chou, Brandon Barker, Danielle Yim, Deepanshu Mehndiratta, Gaurav Gill, Israel Marban, Jason Varbedian, Karen Xu, Lei Shi, Mager Mager, Meghana Somasundara, Peng Liu, Preet Inder, Qiushen Wang, Rush Tehrani, Shesh Patel, Shiven Tripathi, Shubham Gupta, Stas Khalup, Ting Chen, Tse-Shi Wang, Ty Smith, Vikram Hullukunte, Weiqiang Wang, Will Bond.</p>
<p class="dst">这是在 Uber 规模上实现 Software Factory 的集体成果，许多工程师正在构建最高效的模块，同时确保我们花出去的每一个 token 都有 ROI。感谢参与 Software Factory 各项工作的核心团队：Abhishek Bhatia、Adam Huda、Aditya Patel、Alok Srivastava、Ameya Ketkar、Anil Purohit、Atakan Kandemir、Ben Chou、Brandon Barker、Danielle Yim、Deepanshu Mehndiratta、Gaurav Gill、Israel Marban、Jason Varbedian、Karen Xu、Lei Shi、Mager Mager、Meghana Somasundara、Peng Liu、Preet Inder、Qiushen Wang、Rush Tehrani、Shesh Patel、Shiven Tripathi、Shubham Gupta、Stas Khalup、Ting Chen、Tse-Shi Wang、Ty Smith、Vikram Hullukunte、Weiqiang Wang、Will Bond。</p>
</div>

<div class="bilingual-pair">
<p class="src">Also would like to thank Johannes Gehrke, Mattie Toia, Sumanth Sukumar, and Praveen Neppalli Naga for their leadership.</p>
<p class="dst">也感谢 Johannes Gehrke、Mattie Toia、Sumanth Sukumar 和 Praveen Neppalli Naga 的领导支持。</p>
</div>

<div class="bilingual-pair">
<p class="src">Anthropic® is a registered trademark of Anthropic PBC. Claude Code™ and Claude® are trademarks of Anthropic, PBC. OpenAI® and its logos are registered trademarks of OpenAI®.</p>
<p class="dst">Anthropic® 是 Anthropic PBC 的注册商标。Claude Code™ 和 Claude® 是 Anthropic, PBC 的商标。OpenAI® 及其标志是 OpenAI® 的注册商标。</p>
</div>

## 学习者视角

### 关键收获

1. **先拆方程，再谈优化。** `Users × Sessions/User × Turns/Session × Requests/Turn × Tokens/Request × Price/Token` 把“AI 账单”拆成六个可独立测量的项；前两项追求增长，后四项追求下降。
2. **固定模型才能看清自己的优化收益。** 模型升级会同时改变行为和单价，如果不控制变量，很容易把“换了模型”误算成“流程优化”。
3. **最有价值的默认值往往在调用结构里。** subagent 默认用更便宜的模型、交互会话 cache TTL 调到 1 小时、400K 自动 compaction、reasoning effort 默认 Medium——这些小默认在 fleet 规模上产生巨大复利。
4. **上下文开销是隐形成本。** MCP 工具 schema 在会话开始前就可能占掉 50K–70K token；把 MCP 工具映射为 CLI、按需 tool search、用 code-mode 批处理，都是在减少“agent 为用工具而背的包袱”。
5. **Grounding 是最强的“减少轮次”杠杆。** 同样的问题，有 context graph 的 agent 38 秒答对；没有 grounding 的 agent 花 20 分钟、2 个 subagent、3 次错误还答错。
6. **可见性比硬上限更有效。** 状态栏实时成本、共享档位、50/80/100% Slack 提醒和会话分析看板，让工程师自己判断任务 ROI，而不是被一刀切封顶。
7. **战略方向是从交互式会话转向 managed agents。** 托管环境能统一控制模型路由、harness 和支出，也更容易按“每个已合并 PR / 每次审查 / 每次告警”定价和优化。

### 放回课程里看

这篇是 Week 10 “AI-native team” 主题下最具体的企业实践，几乎把课上讲的 MCP portal、LLM gateway、成本优化、模型路由都落成了一套可操作的工程系统。它和 [Steps of AI Adoption](w10-steps-of-ai-adoption.html) 的 Step 3–4 对应：当 agent 数量到百级、千级，成本控制和监控本身就是“护栏”的一部分；和 [WarpBench](w9-warpbench.html) 对照，可以看到“用真实工作建 benchmark 选模型”在两家公司里的不同落地方式；和 [AI 支出的 ROI 调查](w10-ai-spend-roi.html) 对照，则能看到“内部精细化治理”和“外部公司普遍算不清账”之间的差距。

### 一个反直觉点

很多人以为降低 AI 成本要么靠“换更便宜的模型”，要么靠“少用”。Uber 的结论相反：**在标准定价内，通过消除浪费的 token 消耗（工具 schema、重复上下文、多轮轮询、无 grounding 的搜索），可以同时把用量扩大 7 倍、把单位成本降下来，还不牺牲质量。** 成本问题被当成一个工程问题来解决，而不是采购谈判问题。

## 拓展

### 思考题

1. 把你团队的 AI 支出按 `Users × Sessions/User × Turns/Session × Requests/Turn × Tokens/Request × Price/Token` 拆开，哪一项最大？哪一项最可控？
2. 为什么“固定一个模型”对衡量优化效果很重要？如果你无法固定模型，还可以用什么方法归因？
3. 为什么 subagent 的默认模型选择是交互式界面里最有影响的杠杆？这个结论在什么情况下不成立？
4. 在你的 agent 工作流里，有哪些“为了用工具而背负的上下文开销”？tool search、CLI 化、code-mode 哪些适用？
5. 实时成本可见性和硬性预算封顶，你更倾向哪一种？它们各自会导致什么行为？

### 练习

为你的 agent 工作流做一次“成本方程体检”：

- 选一个真实任务，估算它在六个项上的数值（至少给出量级）；
- 记录当前会话的输入 token 构成：系统提示、工具 schema、项目上下文、工具结果各占多少；
- 如果 MCP 工具超过 20 个，尝试用 CLI / tool search 替代全量加载，并比较前后 token；
- 把一条需要多轮轮询的工具流程改成一个脚本批量执行，记录节省；
- 给团队加一个实时成本可见性或周报，观察一周内使用行为有没有变化。

### 接着读

- [AI 采用的五个台阶：从 0 个 agent 到 1,000+ 个](w10-steps-of-ai-adoption.html)
- [AI 花的钱真的换来了更快交付吗？](w10-ai-spend-roi.html)
- [WarpBench：用内部 benchmark 把每个 PR 的成本从 80 美元降到 30 美元](w9-warpbench.html)
- [The Context Tax：什么时候该做 compaction](w2-the-context-tax-when-to-compact.html)
