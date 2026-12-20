---
title: "AI 采用的五个台阶：从 0 个 agent 到 1,000+ 个"
original: "Steps of AI Adoption"
week: "10"
slug: "w10-steps-of-ai-adoption"
source_url: "https://claude.ai/artifact/QhDZmzvWmorjQD65d1Emxa"
author: "Boris Cherny"
date: "2026-07-16"
kind: "实践指南"
coverage: "全文精译"
minutes: "7"
blurb: "Boris Cherny 把团队采用 coding agent 的过程拆成 0–4 五个台阶：每个台阶对应一个数量级的 agent、一种角色变化、一个瓶颈和一组护栏。"
---

## 总结

Boris Cherny（Claude Code 的创建者与负责人）把工程团队使用 agentic coding 的过程，画成了一张从 **0 到 4 的五级台阶图**。他称之为“4 步”，因为 Step 0 是起点而不是一次升级。

| 台阶 | 你的角色 | 约多少 agent | 解锁什么 | 核心瓶颈 |
|---|---|---|---|---|
| 0 · Gated（门禁） | — | 0 | AI 还没真正进门 | 遗留的安全与审批流程；只关注每个 token 的成本而不看产出；决策桌上缺少真正懂技术的声音 |
| 1 · Assisted（辅助） | 你 + 一个 agent（结对） | ~1 | 过去占满一下午的改动，两个会议间隙就能完成 | 你的注意力：不信任模型输出、又缺少自我验证，只能逐条盯着看 |
| 2 · Parallel（并行） | 编排者（Orchestrator） | ~10 | 原本要全团队做几周的 backlog，变成一个工程师一下午的编排 | 审查输出：同时盯多路 diff，还要边切换会话边下指令、纠方向 |
| 3 · Supervised autonomy（监督下的自主） | 经理的经理（一棵组织树） | ~100 | 以前要手动发起的维护和清理，现在由 Claude 主动、持续地在后台完成 | 对闭环的信任与团队决策吞吐；在闭环赢得信任前就猛加 agent 数量是陷阱 |
| 4 · AI-native（AI 原生） | 用意图掌舵的 VP | ~1,000+ | 一个季度的迁移，变成启动后偶尔查看的工作流 | 在规模上识别并自动化工作，并为每类工作配上正确的护栏 |

核心论点：**更多 token、更多席位本身不会把你推上下一级。** 每升一级，都要找出并打破新的瓶颈，再补上新的护栏。图中的“瓶颈”全部是人的问题——注意力、审查、信任、决策吞吐——而不是模型能力。Anthropic 自述处在 Step 3、正推进 4；Boris 说自己个人刚到 Step 4。

## 原文逐段对照翻译

> **翻译说明：**原文是 Boris Cherny 于 2026-07-16 发布的 Claude Artifact。由于 Artifact 在部分网络环境无法直接打开，本页以作者公开的 Google Docs 镜像（标题、正文与表格）和他在 X 上的原帖为准逐段翻译；表格中的产品链接在原文中指向 Claude / Anthropic 文档，这里保留产品名，不逐一展开链接。

### 原帖开场

<div class="bilingual-pair">
<p class="src">I talk to engineers at other companies every day and hear the same thing: one person is 10x'ing their output with Claude but the rest of the org hasn't caught up. Watching teams adopt AI, I keep seeing the same 4 steps. I mapped them out here: Steps of AI Adoption.</p>
<p class="dst">我每天都在和其他公司的工程师交流，听到的总是同一件事：一个人已经用 Claude 把产出做到了 10 倍，但组织里的其他人还没跟上。观察了这么多团队采用 AI 的过程，我反复看到同样的 4 步。我把它们画在了这里：Steps of AI Adoption。</p>
</div>

### Step 0：Gated（门禁）

<div class="bilingual-pair">
<p class="src">Step &amp; your role: 0: Gated · Agents: 0</p>
<p class="dst">阶段与你的角色：0：Gated（门禁） · agent 数量：0</p>
</div>

<div class="bilingual-pair">
<p class="src">What it looks like: Only older or lighter/faster models are approved, latency compounds through AI gateways and custom auth, no MCP governance, internal access to AI tools is gated or process-heavy.</p>
<p class="dst">实际样子：只批准较旧或更轻、更快的模型；请求要穿过 AI 网关和自定义认证，延迟层层叠加；没有 MCP 治理；内部使用 AI 工具的通道被重重把关，或者流程极其繁琐。</p>
</div>

<div class="bilingual-pair">
<p class="src">No IT infra or approval path for hosting Claude-created code or artifacts; outputs only exist locally.</p>
<p class="dst">没有用于托管 Claude 生成的代码或 artifact 的 IT 基础设施与审批路径；产出只能留在本地。</p>
</div>

<div class="bilingual-pair">
<p class="src">What’s the bottleneck: Legacy security and approval processes, focuses on cost-per-token containment vs. outcomes, lack of true technical voices in decisionmaking.</p>
<p class="dst">瓶颈在哪里：遗留的安全与审批流程；关注点放在控制每个 token 的成本上，而不是产出结果；决策层缺少真正懂技术的声音。</p>
</div>

<div class="bilingual-pair">
<p class="src">Products that help with each step: Claude.ai chat.</p>
<p class="dst">对这一步有帮助的产品：Claude.ai 网页对话。</p>
</div>

<div class="bilingual-pair">
<p class="src">Guardrails: SSO/SCIM plus role-based access; Org-level budget caps; Deploy inside existing approvals/IAM; Data governance package.</p>
<p class="dst">护栏：SSO/SCIM 加基于角色的访问控制；组织级预算上限；部署在现有的审批与 IAM 流程之内；数据治理方案。</p>
</div>

<div class="bilingual-pair">
<p class="src">How to get from step 0 to 1: Executive/buyer alignment and escalation of blockers; frameworks for launching Claude securely.</p>
<p class="dst">如何从 Step 0 走到 Step 1：让高管与采购方对齐，并把卡点上报；建立一套能够安全上线 Claude 的框架。</p>
</div>

### Step 1：Assisted（辅助）

<div class="bilingual-pair">
<p class="src">Step &amp; your role: 1: Assisted — You + an agent (a pair) · Agents: ~1</p>
<p class="dst">阶段与你的角色：1：Assisted（辅助）——你 + 一个 agent（结对） · agent 数量：约 1</p>
</div>

<div class="bilingual-pair">
<p class="src">What it looks like: One engineer, one agent, mostly supervised—a fast pair programmer. You run one session at a time and review almost every change before it merges.</p>
<p class="dst">实际样子：一名工程师配一个 agent，大部分时间都在监督，像一个速度很快的结对程序员。你一次只开一个会话，几乎每个变更在合并前都要过目。</p>
</div>

<div class="bilingual-pair">
<p class="src">Unlock: A change that used to fill an afternoon becomes something you finish between meetings.</p>
<p class="dst">解锁：过去要占满一下午的改动，现在两个会议之间的空档就能做完。</p>
</div>

<div class="bilingual-pair">
<p class="src">What’s the bottleneck: Your attention and the need to inspect each response and code edit. Due to low trust for the model’s output and lack of self-verification, you feel you must read everything, so you never look away.</p>
<p class="dst">瓶颈在哪里：你的注意力，以及逐条检查每次回复和代码修改的需要。由于还不太信任模型的输出，模型又不会自我验证，你觉得自己必须读完所有内容，视线一刻也不能离开。</p>
</div>

<div class="bilingual-pair">
<p class="src">Work is synchronous: you sit and watch while Claude works, rather than moving on to the next task.</p>
<p class="dst">工作是同步的：Claude 干活时你只能坐在旁边看着，没法转身去做下一件事。</p>
</div>

<div class="bilingual-pair">
<p class="src">Products that help with each step: Claude Code in the Desktop, CLI, or IDE; Claude Cowork, Claude Design; Usage via Anthropic API, Bedrock, Vertex, or Microsoft Foundry; Claude Code analytics dashboard + Analytics API; Compliance API for Claude Enterprise; Plan mode to review intent before edits.</p>
<p class="dst">对这一步有帮助的产品：桌面端、CLI 或 IDE 中的 Claude Code；Claude Cowork、Claude Design；通过 Anthropic API、Bedrock、Vertex 或 Microsoft Foundry 使用；Claude Code 分析看板 + Analytics API；Claude Enterprise 的 Compliance API；在动手修改前先审阅意图的 Plan mode。</p>
</div>

<div class="bilingual-pair">
<p class="src">Guardrails: Per-seat spend caps; Centrally managed model/effort settings; Centrally managed policy; OpenTelemetry export into existing SIEM/observability stack.</p>
<p class="dst">护栏：按席位设置支出上限；集中管理模型与 reasoning effort 设置；集中管理策略；把 OpenTelemetry 数据导出到现有 SIEM / 可观测性体系。</p>
</div>

<div class="bilingual-pair">
<p class="src">How to get from step 1 to 2: Run more than one agent at a time; a self-verification loop you trust (tests + build + lint + e2e testing with a real dev environment); auto mode, to avoid blocking permission prompts; automate code review.</p>
<p class="dst">如何从 Step 1 走到 Step 2：同时运行不止一个 agent；建立一条你信得过的自我验证闭环（在真实开发环境里跑测试 + 构建 + lint + 端到端测试）；开启 auto mode，避免被权限确认弹窗卡住；自动化代码审查。</p>
</div>

### Step 2：Parallel（并行）

<div class="bilingual-pair">
<p class="src">Step &amp; your role: 2: Parallel — Orchestrator · Agents: ~10</p>
<p class="dst">阶段与你的角色：2：Parallel（并行）——编排者（Orchestrator） · agent 数量：约 10</p>
</div>

<div class="bilingual-pair">
<p class="src">What it looks like: One engineer orchestrates 5–10 agents at once, each on its own worktree or git checkout, jumping between them. Claude checks its own work—tests, build, lint, security scan—before you see it. Auto mode is always on. Automated code review and security review are on by default. Output multiplies, you review final diffs rather than keystrokes, and your backlog of maintenance work starts shrinking. Claude writes most of the code.</p>
<p class="dst">实际样子：一名工程师同时编排 5–10 个 agent，每个 agent 有自己的 worktree 或 git checkout，工程师在它们之间来回切换。Claude 会先检查自己的工作——测试、构建、lint、安全扫描——再拿给你看。Auto mode 一直开着，自动代码审查和安全审查默认开启。产出成倍增加，你审查最终的 diff，而不是每一次击键，维护类 backlog 开始缩小。大部分代码由 Claude 编写。</p>
</div>

<div class="bilingual-pair">
<p class="src">Unlock: A backlog that used to take the team weeks becomes one engineer's afternoon of orchestration.</p>
<p class="dst">解锁：原本要整个团队花几周的 backlog，变成一个工程师一下午的编排工作。</p>
</div>

<div class="bilingual-pair">
<p class="src">What’s the bottleneck: Reviewing output. You’re hand-writing less code and instead checking six streams of it, and this takes up more of your time.</p>
<p class="dst">瓶颈在哪里：审查产出。你亲手写的代码变少了，但你要同时检查六路输出，这反而占用了更多时间。</p>
</div>

<div class="bilingual-pair">
<p class="src">Prompting and steering the model as you juggle sessions.</p>
<p class="dst">在多个会话之间来回切换的同时，还要不断给模型下指令、纠偏。</p>
</div>

<div class="bilingual-pair">
<p class="src">Products that help with each step: Auto mode; Agent view; Claude Code Review; Claude Security Review; Claude Code on Mobile, cloud execution in Desktop; Usage via Claude Teams or Claude Enterprise; Claude Tag (do a single task); Worktree isolation in CLI and Desktop; Remote control, so you can monitor your agents from your phone.</p>
<p class="dst">对这一步有帮助的产品：Auto mode；Agent view；Claude Code Review；Claude Security Review；移动端 Claude Code、桌面端的云端执行；通过 Claude Teams 或 Claude Enterprise 使用；Claude Tag（托付单个任务）；CLI 和桌面端的 worktree 隔离；Remote control，让你可以用手机监控 agent。</p>
</div>

<div class="bilingual-pair">
<p class="src">Guardrails: Analytics to monitor team usage; Automatic code quality enforcement: lint, automated tests, typecheck; Claude powered end-to-end verification (eg. using the Claude Chrome extension or iOS/Android simulator MCP); Manual code review, code merge, and security review. Hold the same quality bar for human and agent-generated code; Pre-approve common safe bash and MCP commands in settings.json.</p>
<p class="dst">护栏：用 Analytics 监控团队用量；自动强制执行代码质量：lint、自动化测试、类型检查；由 Claude 驱动的端到端验证（例如使用 Claude Chrome 扩展，或 iOS/Android 模拟器 MCP）；人工代码审查、代码合并与安全审查，对人类写的代码和 agent 生成的代码坚持同一套质量标准；在 settings.json 中预先批准常见的安全 bash 与 MCP 命令。</p>
</div>

<div class="bilingual-pair">
<p class="src">How to get from step 2 to 3: Give Claude a way to pull in context (let Claude read code, wikis, discussions); agency and code review speed (agents may touch code owned by other teams); break up your work into loops and routines; let Claude kick off Claude.</p>
<p class="dst">如何从 Step 2 走到 Step 3：给 Claude 一条自己拉取上下文的路径（让它读代码、wiki 和历史讨论）；提升 agent 的自主行动能力与代码审查速度（agent 可能会改到其他团队拥有的代码）；把工作拆成 loop 和 routine；让 Claude 去启动 Claude。</p>
</div>

### Step 3：Supervised autonomy（监督下的自主）

<div class="bilingual-pair">
<p class="src">Step &amp; your role: 3: Supervised autonomy — Manager of managers (an org tree) · Agents: ~100</p>
<p class="dst">阶段与你的角色：3：Supervised autonomy（监督下的自主）——经理的经理（一棵组织树） · agent 数量：约 100</p>
</div>

<div class="bilingual-pair">
<p class="src">What it looks like: Claude writes all or nearly all of the code. “Did you read the code?” becomes “what context was the model missing and how do we solve it for next time?”</p>
<p class="dst">实际样子：Claude 写了全部或几乎全部代码。“你读过代码吗？”变成了“模型当时缺了什么上下文，下次我们怎么解决？”</p>
</div>

<div class="bilingual-pair">
<p class="src">Unlock: Claude proactively does work that you would have had to kick off manually before. Maintenance and cleanup that used to wait for someone to find the time now runs continuously in the background.</p>
<p class="dst">解锁：以前必须由你手动发起的活儿，现在 Claude 会主动去做。过去要等有人腾出时间才做的维护和清理，现在持续在后台运行。</p>
</div>

<div class="bilingual-pair">
<p class="src">What’s the bottleneck: Trust in the loop and your team’s decision throughput. The agent tree is too deep to babysit and your trap is scaling agent count before the loop has earned widespread trust.</p>
<p class="dst">瓶颈在哪里：对闭环的信任，以及团队的决策吞吐量。agent 树已经深到没法一个个盯着；最大的陷阱是在闭环尚未赢得广泛信任之前，就急着扩张 agent 数量。</p>
</div>

<div class="bilingual-pair">
<p class="src">Ensuring tokens are used efficiently as usage increases. Requires monitoring (via OTel or Analytics) and a culture that encourages experimentation while controlling costs once internal use cases find PMF. Ask yourself: is this something an engineer would have done?</p>
<p class="dst">随着用量上升，还要确保 token 花得有效。这需要监控（通过 OTel 或 Analytics），以及一种鼓励实验、但在内部用例找到 PMF 后又能控制住成本的文化。问自己一句：这件事，换个工程师会去做吗？</p>
</div>

<div class="bilingual-pair">
<p class="src">Products that help with each step: Subagents with worktree isolation (so parallel agents don’t collide); Routines, /loop, /batch, and /goal to fan out repetitive work; Dynamic workflows; Claude Tag (have it monitor a channel or data source and kick off tasks proactively).</p>
<p class="dst">对这一步有帮助的产品：带 worktree 隔离的 subagent（避免并行 agent 互相冲突）；用 Routines、/loop、/batch、/goal 把重复工作分发出去；动态工作流（Dynamic workflows）；Claude Tag（让它盯着某个频道或数据源，主动发起任务）。</p>
</div>

<div class="bilingual-pair">
<p class="src">Guardrails: Automatic code review; Automatic security review; Agent sandboxing; CLAUDE.md and Skills to encode standards; Tune Auto mode classifier based on your team’s usage; Manage token use with model selection, advisors, LSPs, breaking up CLAUDE.md into lazy Skills.</p>
<p class="dst">护栏：自动代码审查；自动安全审查；agent 沙箱；用 CLAUDE.md 和 Skills 把团队标准写下来；按团队的实际用法调校 Auto mode 分类器；通过模型选型、advisors、LSP，以及把 CLAUDE.md 拆成按需加载的 Skills 来控制 token 消耗。</p>
</div>

<div class="bilingual-pair">
<p class="src">How to get from step 3 to 4: Scaled automation of domain-specific use cases (eg. code migration, fuzzing, feature-building, feedback remediation).</p>
<p class="dst">如何从 Step 3 走到 Step 4：把特定领域的用例规模化自动化（例如代码迁移、fuzzing、功能开发、反馈修复）。</p>
</div>

### Step 4：AI-native（AI 原生）

<div class="bilingual-pair">
<p class="src">Step &amp; your role: 4: AI-native — VP steering by intent · Agents: ~1,000+</p>
<p class="dst">阶段与你的角色：4：AI-native（AI 原生）——用意图掌舵的 VP · agent 数量：约 1,000+</p>
</div>

<div class="bilingual-pair">
<p class="src">What it looks like: The loop is fully closed and most agents are kicked off by Claude. Hundreds to thousands of agents run; you steer by intent and monitor by exception.</p>
<p class="dst">实际样子：闭环完全合拢，大部分 agent 由 Claude 启动。成百上千个 agent 同时在跑；你负责用意图掌舵，按例外进行监控。</p>
</div>

<div class="bilingual-pair">
<p class="src">Unlock: The quarter-long migration becomes a workflow you kick off and check on.</p>
<p class="dst">解锁：一个季度的迁移工作，变成你启动之后偶尔查看一下的工作流。</p>
</div>

<div class="bilingual-pair">
<p class="src">What’s the bottleneck: Identifying and automating work at scale, and enforcing the right guardrails for each type of work.</p>
<p class="dst">瓶颈在哪里：在规模上识别并自动化工作，并为每一类工作落实正确的护栏。</p>
</div>

<div class="bilingual-pair">
<p class="src">Products that help with each step: Claude Agent SDK to programmatically build and schedule agents; Claude Tag (active in most Slack channels, auto-responding to posts).</p>
<p class="dst">对这一步有帮助的产品：用 Claude Agent SDK 以编程方式构建和调度 agent；Claude Tag（活跃在大多数 Slack 频道中，自动回复帖子）。</p>
</div>

<div class="bilingual-pair">
<p class="src">Guardrails: Cost controls for automation; Model selection for automation.</p>
<p class="dst">护栏：面向自动化的成本控制；面向自动化的模型选型。</p>
</div>

## 学习者视角

### 关键收获

1. **台阶由 agent 数量级定义，但真正的门槛是人的瓶颈。** 0 → 1 → 10 → 100 → 1,000+ 是表面刻度；每一级卡住你的分别是审批流程、注意力、审查吞吐、信任与决策速度。
2. **“4 步”其实是 5 个状态。** Step 0 是还没进门，不是一种采用级别；真正要爬的是 0 → 1 → 2 → 3 → 4 四次升级。
3. **每升一级靠“新护栏”而不是“更多 token”。** 没有自我验证闭环就开 10 个 agent，只会把 10 份没被读过的 diff 推给人；没有可信的审查与成本监控就到不了 Step 3。
4. **角色随台阶变化：** 从结对工程师，到编排者，到经理的经理，再到用意图掌舵的 VP。写代码的比重逐级下降，定义上下文、标准和例外的比重逐级上升。
5. **ROI 的问题要换一种问法。** 不要问“用了多少 token”，要问“这件事本来会不会做、会花多少人工小时”。这也是这道台阶图与 Week 10 成本优化主题的连接点。

### 放回课程里看

这篇是 Week 10 “AI-native team” 的核心组织框架。它把前面几周的具体工具串成了一条升级路径：Week 4 的 CLAUDE.md / hooks / subagent，Week 8 的 background agents，Week 9 的 software factory，分别对应 Step 2–4 里的不同护栏。对照 [Uber 的软件工厂成本管理](w10-uber-software-factory-cost.html) 会看到企业真实落地时的样子：Step 3–4 不只是“让 Claude 自己跑”，还包含 MCP 网关、模型路由、token 预算和会话分析等一整套治理设施。

### 一个反直觉点

直觉上，AI 采用是一条“模型越强、用得越多，组织自然升级”的曲线。Boris 的观察相反：**一个人 10 倍和整个组织升级之间没有自动传导**；卡点几乎从来不是模型，而是每一级独有的组织瓶颈。尤其是 Step 3，最大的风险不是 agent 不够多，而是在闭环赢得信任之前就把 agent 数量放大。

## 拓展

### 思考题

1. 用“谁启动大部分 agent、合并代码里有多少是 agent 写的、谁负责验证、凌晨 agent 出问题时会发生什么”这几个问题，诚实地判断你的团队在第几级？
2. 为什么 Step 1 → 2 的关键是“自我验证闭环”，而不是“一次多开几个会话”？
3. Step 3 的“这件事换个工程师会去做吗？”是在防什么问题？它和财务上的 ROI 判断是什么关系？
4. 在你的组织里，当前台阶最现实的瓶颈是审批、注意力、审查吞吐、信任，还是成本？对应的下一个护栏是什么？

### 练习

给自己的工作流做一次“台阶审计”：

- 列出你最近一周用 agent 完成的 5 个任务，标出每个任务中你实际做了哪些事（写代码、下指令、审查 diff、清理环境、写规范）；
- 数一数你通常同时运行多少个 agent，以及有多少工作由 agent 主动发起；
- 对照 0–4 台阶，写出你当前所在的级别，并列出“还没有建立的那条护栏”；
- 选一个下一级所需的最小护栏，在一周内落地（例如：自动测试 + lint 门禁、团队 analytics、预批准安全命令、或模型选型规则）；
- 一周后复盘：你的 agent 数量或审查方式有没有实际变化？

### 接着读

- [Uber 如何把软件工厂的成本管住](w10-uber-software-factory-cost.html)
- [Steering Claude Code：Skills、hooks、rules 与 subagents](w4-steering-claude-code.html)
- [Software Factory：10 天、688 个 PR、零人类手写代码的实验](w9-software-factory.html)
