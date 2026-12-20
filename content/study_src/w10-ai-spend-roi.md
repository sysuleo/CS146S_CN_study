---
title: "AI 花的钱真的换来了更快交付吗？27 家公司的账单与 PR 产出"
original: "What’s the ROI of software engineers’ spending on AI?"
week: "10"
slug: "w10-ai-spend-roi"
source_url: "https://substack.com/home/post/p-221357696"
author: "Gergely Orosz / The Pragmatic Engineer"
date: "2026-10-20"
kind: "数据研究"
coverage: "公开预览精译"
minutes: "14"
blurb: "调查 27 家公司的 AI 支出与 PR 产出：支出从每月每开发 $150 到 $3,000 不等，PR 数普遍上升，但合并速度和交付价值的变化差异很大。"
---

## 总结

Gergely Orosz（The Pragmatic Engineer）访谈了 27 家公司的工程负责人和资深工程师，并结合 CodeRabbit、Gitar 的汇总数据，回答一个越来越现实的问题：**公司在 AI coding 工具上花这么多钱，到底换来了什么？**

- **PR 数量普遍上涨。** CodeRabbit 的数据显示，平台开发者的人均周 PR 数同比增长 113%，月 PR 数增长 127%；跟踪同一批 2 万名开发者，增幅为 128%。Gitar 的数据把团队分成几档：从“Pre-AI”大厂约 5 PR/人/周，到小型 AI-native 团队 60+，再到极端“AI-pilled”团队 100+。
- **支出差异极大，且与公司规模无关。** 样本中既有 2 人公司每月每开发花 3,000 美元，也有 1,500 名工程师的上市公司把上限压在 150 美元。
- **支出在夏季见顶后回落。** 多数公司在 6–7 月达到峰值；API 计费公司的成本之后大约减半，主要原因是换用 Opus 5.5 和开源模型。
- **中高支出者普遍设置上限，但上限经常很好绕过。** 有些公司靠公开 @ 超支者的 Slack 频道施压，有些要求先跑“查烧 token 原因”的 skill 再申请提额。
- **订阅制掩盖了真实成本。** 几家公司的补贴订阅即将到期，面临要么优化、要么账单涨 5–10 倍的选择。
- **PR 多不等于交付快。** 有公司的 PR 频率持平但单个 PR 体积变成 3 倍；有公司 PR 数量和合并速度都没怎么变；也有团队用“关闭的用户故事数”衡量，看到 3 倍增长。
- **这篇文章是付费内容。** 公开预览只包含引言、第 1–3 节和第 4 节开头；关于 Meta、NVIDIA、Apple 的细节，以及中等支出者、低支出者和最终 ROI 结论都在付费墙后，本页不翻译那部分。

## 原文逐段对照翻译

> **翻译说明：**原文为 The Pragmatic Engineer 的付费文章（2026-10-20 发布，公开页面为免费预览）。本页完整翻译公开预览可见的部分：引言、第 1–3 节和第 4 节开头；付费墙之后的内容未公开，已在对应位置注明。文中 5 张图表已下载到本地，并按原文位置插入。原文页首的订阅提示与作者简介从略。

### 引言

<div class="bilingual-pair">
<p class="src">A software engineer whose company is looking into its own spending on AI tools pinged me with a very timely question recently, asking what other companies spend on AI, per engineer. They were also keen to find out what the PR throughput was before and after the spending on AI at other places.</p>
<p class="dst">最近，一位工程师来找我，他所在的公司正在盘点自己在 AI 工具上的支出。他问了一个很及时的问题：其他公司平均每个工程师在 AI 上花多少钱？他们也很想知道，其他地方在 AI 上的投入前后，PR 吞吐量发生了什么变化。</p>
</div>

<div class="bilingual-pair">
<p class="src">Spending on AI agents is ballooning at all the tech companies I talk with this year. With 2027 coming around fast, many companies are seeking to put a realistic number on how much they really spend on AI.</p>
<p class="dst">今年我交流过的所有科技公司，在 AI agent 上的支出都在快速膨胀。随着 2027 年临近，许多公司都在试图给自己在 AI 上的真实花费算出一个靠谱的数字。</p>
</div>

<div class="bilingual-pair">
<p class="src">The change in PR throughput is a very simple metric, and one of those “readily-available” measurements at nearly all companies, It’s also one that probably has not been “gamed” by devs yet, and it’s possible to compare a “before AI” and “after AI” measurement with this metric.</p>
<p class="dst">PR 吞吐量的变化是一个非常简单的指标，几乎是所有公司都“随手可得”的度量；它大概也还没有被开发者“钻空子”，而且用这个指标可以比较“用 AI 之前”和“用 AI 之后”。</p>
</div>

<div class="bilingual-pair">
<p class="src">To find out more and to try and answer the reader’s question, I asked around and got to talk with engineering leaders and senior+ engineers at 27 workplaces. I also gathered aggregate data from CodeRabbit and Gitar. This article summarizes what I found, covering:</p>
<p class="dst">为了找到更多答案、尽量回答读者的提问，我四处打听，并与 27 家工作单位的工程负责人和资深及以上工程师进行了交流。我还收集了来自 CodeRabbit 和 Gitar 的汇总数据。本文总结了调查发现，涵盖以下内容：</p>
</div>

<div class="bilingual-pair">
<div class="src"><ul>
<li>Stats from CodeRabbit and Gitar. Weekly PRs by devs using the AI code review tool increased by around 2x compared to a year ago. Meanwhile, Gitar sees “AI-native” teams ship 60+ PRs/dev/week.</li>
<li>AI spending patterns of 27 companies. Spending caps are common, and there’s no connection between company size and AI spend.</li>
<li>High spenders ($1,000+ per month). A quant shop has seen AI costs increase 15x since January, while a two-person .NET shop spends $3,000/dev/month, plus details from six more companies.</li>
<li>AI spend at Big Tech. Meta and NVIDIA encourage devs to use AI heavily, while engineers at Apple are far more cautious.</li>
<li>Medium spenders. Details from five companies spending $300-500/month/dev.</li>
<li>Low spenders. Companies spending below $300/month/dev, many of which use subsidized subscriptions. Including details from a publicly traded company, a nonprofit, fintech Lendscape (UK), and startups Lonestone (France), Paulina24 (Germany) and 5 others.</li>
<li>What’s the ROI of AI? A question that few companies seem able to answer – at least for now.</li>
</ul></div>
<div class="dst"><ul>
<li>CodeRabbit 和 Gitar 的数据。使用 AI 代码审查工具的开发者，每周 PR 数比一年前增长约 2 倍；Gitar 看到“AI 原生”团队达到每开发每周 60+ 个 PR。</li>
<li>27 家公司的 AI 支出模式。支出上限很常见，且公司规模与 AI 支出没有关系。</li>
<li>高支出者（每月 $1,000+）。一家量化交易公司自 1 月以来 AI 成本增长了 15 倍，一家两人 .NET 公司每开发每月花 $3,000；另附六家公司的细节。</li>
<li>大厂的 AI 支出。Meta 和 NVIDIA 鼓励开发者大量使用 AI，而 Apple 的工程师谨慎得多。</li>
<li>中等支出者。五家每开发每月花 $300–500 的公司细节。</li>
<li>低支出者。每开发每月低于 $300 的公司，很多使用补贴订阅；包括一家上市公司、一家非营利组织、英国金融科技公司 Lendscape、法国创业公司 Lonestone、德国创业公司 Paulina24，以及另外五家。</li>
<li>AI 的 ROI 是什么？这个问题似乎很少有公司能回答——至少目前如此。</li>
</ul></div>
</div>

### 1. CodeRabbit 与 Gitar 的数据

<div class="bilingual-pair">
<p class="src">The team at CodeRabbit polled data engineers using the platform, anonymized it, and has kindly shared it with us. They saw a 113% increase in weekly PRs:</p>
<p class="dst">CodeRabbit 的团队对平台上使用的数据工程师做了调查，做了匿名化处理，并慷慨地把数据分享给了我们。他们看到每周 PR 数增长了 113%：</p>
</div>

<figure class="article-figure">
<a href="assets/figures/w10-ai-spend-roi/fig1.png" target="_blank" rel="noopener noreferrer"><img src="assets/figures/w10-ai-spend-roi/fig1.png" alt="Weekly PRs per active developer rose 113%"></a>
<figcaption>原文图注：On average, devs are creating more than twice as many PRs as they did a year ago. Source: CodeRabbit.（平均而言，开发者创建的 PR 数是一年前的两倍多；来源：CodeRabbit。CodeRabbit 数据——活跃开发者的每周人均 PR 数同比增长 113%，从 2025 年 9 月的 3.80 升到 2026 年 9 月的 8.10。）</figcaption>
</figure>

<div class="bilingual-pair">
<p class="src">There’s a 127% rise in monthly PRs:</p>
<p class="dst">每月 PR 数增长了 127%：</p>
</div>

<figure class="article-figure">
<a href="assets/figures/w10-ai-spend-roi/fig2.png" target="_blank" rel="noopener noreferrer"><img src="assets/figures/w10-ai-spend-roi/fig2.png" alt="Monthly PRs per active developer rose 127%"></a>
<figcaption>原文图注：Monthly PRs have a very similar trajectory as weekly ones. Source: CodeRabbit.（月均 PR 数的走势与周均非常相似；来源：CodeRabbit。CodeRabbit 数据——每名活跃开发者的月均 PR 数从 2025 年 9 月的 9.6 升到 2026 年 9 月的 21.7，增长 127%。）</figcaption>
</figure>

<div class="bilingual-pair">
<p class="src">When tracking the same group of 20,000 developers, the increase is nearly identical across the platform: a 128% increase:</p>
<p class="dst">在跟踪同一批 20,000 名开发者时，平台整体的增幅几乎一致：增长 128%：</p>
</div>

<figure class="article-figure">
<a href="assets/figures/w10-ai-spend-roi/fig3.png" target="_blank" rel="noopener noreferrer"><img src="assets/figures/w10-ai-spend-roi/fig3.png" alt="The same developers created 128% more PRs"></a>
<figcaption>原文图注：Tracking 20,000 devs for a year. Source: CodeRabbit.（跟踪同样的 20,000 名开发者一年；来源：CodeRabbit。CodeRabbit 数据——持续跟踪同样的 20,211 名人类 PR 作者 13 个月，人均月 PR 数从 15.2 升到 34.6，增长 128%。）</figcaption>
</figure>

<div class="bilingual-pair">
<p class="src">Across customer groups, there seems to be “tiers” of PR frequency.</p>
<p class="dst">在不同客户群体之间，PR 频率似乎呈现出“分层”。</p>
</div>

<div class="bilingual-pair">
<p class="src">Here’s data from Gitar (Sonar’s AI code verification agent) on PRs/week/dev across hundreds of customers:</p>
<p class="dst">下面是 Gitar（Sonar 的 AI 代码验证 agent）在数百家客户中统计的每开发每周 PR 数：</p>
</div>

<figure class="article-figure">
<a href="assets/figures/w10-ai-spend-roi/fig4.png" target="_blank" rel="noopener noreferrer"><img src="assets/figures/w10-ai-spend-roi/fig4.png" alt="Gitar team categories by PRs per week per developer"></a>
<figcaption>原文图注：Gitar’s categorization of teams, based on PR output, per dev, per week.（Gitar 基于每开发每周 PR 产出对团队的分类。）团队层级——Pre-AI 顶级大厂（Meta、Uber）约 5；AI 早期采用者约 6；Top tier 15–20；小型 “AI-native” 团队 60+；离群值（“AI-pilled”）100+。</figcaption>
</figure>

<div class="bilingual-pair">
<p class="src">I suspect that a lot has to do with company culture: whenever you join a new team, you pick up the pace pretty quickly. If the company is one where ~5 PRs per week is considered a high output, then new joiners get used to that pace. If it’s a place where most people ship 20-30 PRs to production per week, then new joiners pick up that pace!</p>
<p class="dst">我怀疑这在很大程度上与公司文化有关：每当你加入一个新团队，你很快就会被带着适应那里的节奏。如果一家公司认为每周约 5 个 PR 已经算高产出，新来的人就会习惯这种节奏；如果一个地方大多数人每周往生产环境交付 20–30 个 PR，新来的人也会跟上这个节奏！</p>
</div>

### 2. 27 家公司的 AI 支出模式

<div class="bilingual-pair">
<p class="src">I got details on AI spending and changes in the rate of PRs from 27 different companies. I anonymized most names by request. At a glance, here’s how spend looks like:</p>
<p class="dst">我从 27 家不同公司拿到了关于 AI 支出和 PR 频率变化的详细信息。应受访者要求，我隐去了大多数公司的名字。先一眼看一下支出分布：</p>
</div>

<figure class="article-figure">
<a href="assets/figures/w10-ai-spend-roi/fig5.png" target="_blank" rel="noopener noreferrer"><img src="assets/figures/w10-ai-spend-roi/fig5.png" alt="Spend on AI per engineer per month, split across 27 companies"></a>
<figcaption>原文图注：Spend split across the 27 companies.（27 家公司的支出拆分。）27 家公司的 AI 支出分布（每名工程师每月）——极高支出（$3,000+/开发/月）4 家；高支出（$1,000–3,000）8 家；中等支出（$300–1,000）5 家；低支出（低于 $300）10 家。</figcaption>
</figure>

<div class="bilingual-pair">
<p class="src">A few common themes from this data set:</p>
<p class="dst">从这组数据里可以总结出几个共同主题：</p>
</div>

<div class="bilingual-pair">
<div class="src"><ul>
<li>Company size and spend on AI are unrelated. In the data set, a 2-person .NET startup spends $3,000/month/dev, and a publicly traded company with 1,500 engineers, limits devs to $150 of AI spend per month.</li>
<li>Spend peaked during the summer, and is falling. June and July saw peak monthly spend at nearly all companies, and costs have roughly halved for those on API plans. A mix of Opus 5.5 and moving to open models is the reason for the drop at most companies.</li>
<li>Spending caps are common at medium-and-above spenders. It’s normal to have a spending cap in place at medium-and-above spenders, where additional spend needs to be justified. Most people say the caps are easily avoided.</li>
<li>Subscriptions conceal concrete AI costs, but some subsidies are ending. Several companies mentioned that their subsidized AI subscriptions are coming to an end, so they need to prepare to either optimize costs, or have their bill increase 5-10x.</li>
<li>Claude and Opus 5.5 seem to be the favorite models. Within this rather limited data, Claude and Opus 5.5 dominated answers about where most of the spending goes. Cursor, Codex and GitHub Copilot were also mentioned.</li>
</ul></div>
<div class="dst"><ul>
<li>公司规模与 AI 支出无关。在这组数据里，一家 2 人 .NET 初创公司每名开发每月花 $3,000，而一家有 1,500 名工程师的上市公司把每名开发的 AI 支出限制在每月 $150。</li>
<li>支出在夏季见顶，之后在回落。几乎所有公司的月度支出峰值都出现在 6 月和 7 月，对使用 API 计费方案的公司来说，成本大约减半。多数公司成本下降的原因，是转向 Opus 5.5 与开源模型的组合。</li>
<li>中高支出者普遍设有支出上限。对中等及以上支出的公司来说，设置支出上限很正常，额外支出需要说明理由。不过大多数人表示，这些上限很容易绕过去。</li>
<li>订阅制掩盖了真实的 AI 成本，但部分补贴正在结束。几家公司提到，他们的补贴 AI 订阅即将到期，因此需要准备好要么优化成本，要么接受账单上涨 5–10 倍。</li>
<li>Claude 和 Opus 5.5 似乎是最受欢迎的模型。在这份相当有限的数据里，问到大头支出流向哪里时，Claude 和 Opus 5.5 占据绝对多数回答。Cursor、Codex 和 GitHub Copilot 也被提到。</li>
</ul></div>
</div>

### 3. 高支出者（每月 $1,000+）

<div class="bilingual-pair">
<p class="src">Here are details of companies spending considerable amounts each month on AI coding tools.</p>
<p class="dst">下面是一些每月在 AI coding 工具上花费不菲的公司的细节。</p>
</div>

#### 量化交易公司，约 5,000 名员工（约 2,000 名开发）

<div class="bilingual-pair">
<p class="src">This company has seen its AI spend balloon overall: total spend was $8M/month in September, a 16x increase on the $500K/month spend in January!</p>
<p class="dst">这家公司的 AI 总支出整体暴涨：9 月总支出达到每月 800 万美元，是 1 月每月 50 万美元的 16 倍！</p>
</div>

<div class="bilingual-pair">
<p class="src">The average spend is $1,600/dev/month (up from around $80 in January). Most are going to Claude, and the biggest spenders are not devs, but traders. A current engineer there told me:</p>
<p class="dst">人均支出为每开发每月 1,600 美元（1 月约为 80 美元）。大部分钱流向了 Claude，而且最大的支出者不是开发者，而是交易员。该公司的一位在职工程师告诉我：</p>
</div>

<div class="bilingual-pair">
<p class="src">“Lots of traders are using Claude. Engineering is learning the importance of rate limiting for traders who accidentally run expensive queries without realizing it.”</p>
<p class="dst">“很多交易员都在用 Claude。工程团队正在体会 rate limiting 的重要性——有些交易员会不小心跑出昂贵的查询，自己却没意识到。”</p>
</div>

<div class="bilingual-pair">
<p class="src">The company has a $25,000 limit per employee for AI, which is extremely high, more than at NVIDIA! The engineer explained this generous limit:</p>
<p class="dst">公司给每名员工的 AI 额度是 25,000 美元，高得离谱，甚至超过 NVIDIA！这位工程师解释了为什么额度这么宽松：</p>
</div>

<div class="bilingual-pair">
<p class="src">“The last few years have, generally, been extremely profitable for trading firms. For us, last year was our most profitable year ever – and we’re already on track to beat it this year. So, the spend on AI is well within what these companies can afford.”</p>
<p class="dst">“过去几年对交易公司来说总体上极其赚钱。对我们来说，去年是有史以来最赚钱的一年——而今年已经有望再次打破纪录。所以这些公司在 AI 上的花费，完全在可承受范围内。”</p>
</div>

<div class="bilingual-pair">
<p class="src">AI outlay is expected to grow: this firm is building its own internal GPU and CPU farms to run models, and are building models expected to beat state-of-the-art (SOTA) models like Fable, according to their own data.</p>
<p class="dst">AI 开支预计还会增长：这家公司正在建设自己的内部 GPU 和 CPU 集群来跑模型，而且按照他们自己的数据，他们还在训练有望击败 Fable 这类最先进（SOTA）模型的自研模型。</p>
</div>

<div class="bilingual-pair">
<p class="src">ROI is measured differently at trading firms. The ROI of any spend is the profit or loss made by a trading desk, and AI spend is now part of the costbase. So, provided the desk’s profit increases, no questions are expected.</p>
<p class="dst">交易公司衡量 ROI 的方式不一样。任何支出的 ROI 都体现为交易台的盈亏，而 AI 支出现在已经是成本基础的一部分。所以，只要交易台利润在涨，通常没人会追问。</p>
</div>

#### 欧洲小型 .NET 初创公司，2 名开发

<div class="bilingual-pair">
<p class="src">Outside of Big Tech where the monthly AI spend can be $10K+ for some people, the largest per-developer bill comes from a two-person .NET shop in Europe: Ix Technologies. This agency builds assessment games for a niche, global HR platform. Everything is built in C# and Blazor, running on Azure. A single tech stack was a great decision, especially now, cofounder Rogier van der Hee told me.</p>
<p class="dst">除了大厂里有些人每月 AI 花费能达到 1 万美元以上之外，人均账单最高的是欧洲一家只有两个人的 .NET 工作室：Ix Technologies。这家代理公司为一个面向细分市场的全球 HR 平台开发测评游戏。所有东西都用 C# 和 Blazor 编写，跑在 Azure 上。联合创始人 Rogier van der Hee 告诉我，统一技术栈是个非常好的决定，尤其是在现在。</p>
</div>

<div class="bilingual-pair">
<p class="src">$3,000/month/dev (€2,500/dev/month) is what they spend on AI tools. Most of the spend goes on Claude Opus, and GitHub Copilot. As Rogier explained:</p>
<p class="dst">他们在 AI 工具上每名开发每月花 3,000 美元（每开发每月 2,500 欧元）。大部分支出来自 Claude Opus 和 GitHub Copilot。Rogier 解释说：</p>
</div>

<div class="bilingual-pair">
<p class="src">“We barely type code anymore. We do a lot of feature development, but also a ton of backlog cleanup. Most of our systems are 5-10 years old. We do about 60 PRs/dev/week (so around 10-15/day). It’s amazing how fast we’re clearing out our ~10 years-old backlog. If you have high agency and know what to build, these are fun times!”</p>
<p class="dst">“我们现在几乎不怎么敲代码了。我们做很多功能开发，也清理大量积压任务。我们的系统大多已经有 5–10 年历史。现在每名开发每周大约做 60 个 PR（也就是每天 10–15 个）。我们清理大约 10 年前的 backlog 的速度快得惊人。如果你有很强的主动性，又知道该做什么，现在是个很有意思的时代！”</p>
</div>

<div class="bilingual-pair">
<p class="src">PR frequency: up 5-10x. From Rogier:</p>
<p class="dst">PR 频率：提升 5–10 倍。Rogier 说：</p>
</div>

<div class="bilingual-pair">
<p class="src">“We used to do 1-2 PRs per day, and now it’s 10+. It feels like our two-person team is doing the work that would have taken about 5-7 people before AI.”</p>
<p class="dst">“我们以前每天做 1–2 个 PR，现在每天 10 个以上。感觉我们两个人的团队，正在干以前在 AI 出现之前大概要 5–7 个人才能干的活。”</p>
</div>

#### D 轮公司，酒店服务行业，1,000 名员工、约 200 名工程师，美国

<div class="bilingual-pair">
<p class="src">$1,500/dev/month is the default spending cap, but devs can ask for an increase. A current software engineer told me they spent $2,200/month in September. with Opus 5. With the latest version, Opus 5.5, this dev expects their spending to be cut in half.</p>
<p class="dst">每开发每月 1,500 美元是默认支出上限，但开发者可以申请提高。一位在职软件工程师告诉我，他们 9 月用 Opus 5 花了每月 2,200 美元。换成最新版本 Opus 5.5 后，这位开发者预计自己的花费会减半。</p>
</div>

<div class="bilingual-pair">
<p class="src">PR frequency has not much changed. This engineer told me:</p>
<p class="dst">PR 频率没有太大变化。这位工程师说：</p>
</div>

<div class="bilingual-pair">
<p class="src">“We aim to maintain the previous PR standard in terms of PR size and quality. We have, however, built an agent to review PRs and point out, e.g., large PRs, verbose code, and similar things, and that part is going well.”</p>
<p class="dst">“我们希望保持以前在 PR 大小和质量上的标准。不过，我们构建了一个 agent 来审查 PR，指出诸如过大的 PR、啰嗦的代码之类的问题，这部分进展得不错。”</p>
</div>

#### 上市 SaaS 公司，约 2,500 名员工、约 600 名工程师，美国 + 欧洲

<div class="bilingual-pair">
<p class="src">$1,200/month/dev is the budget limit, but a Staff Engineer at the company reports that fewer than 5% of devs hit this mark.</p>
<p class="dst">每开发每月 1,200 美元是预算上限，但该公司一位 Staff Engineer 表示，只有不到 5% 的开发者会用到这个数。</p>
</div>

<div class="bilingual-pair">
<p class="src">PR volume: it’s up (no data). However, the velocity of PRs merged has not seemed to change much! From the same engineer:</p>
<p class="dst">PR 数量：上升了（没有具体数据）。但是，PR 被合并的速度似乎没有太大变化！还是这位工程师说：</p>
</div>

<div class="bilingual-pair">
<p class="src">“We have a complicated codebase in my team and even frontier models like Opus 5.5 are still doing weird things when someone delegates thinking to them. We still do human PR reviews, and they catch a lot of stuff that agents and agentic review misses, like changes that are not needed at all, or those that are 10 times bigger than they should be.”</p>
<p class="dst">“我们团队的代码库很复杂，即使是 Opus 5.5 这样的前沿模型，当有人把思考完全交给它时，它还是会做出些奇怪的事。我们仍然保留人工 PR 审查，它们能抓住很多 agent 和 agentic review 漏掉的问题，比如完全不需要的改动，或者比应该的大小大了 10 倍的 PR。”</p>
</div>

<div class="bilingual-pair">
<p class="src">The engineer identified areas where AI has helped a lot:</p>
<p class="dst">这位工程师指出了 AI 帮助很大的几个领域：</p>
</div>

<div class="bilingual-pair">
<div class="src"><ul>
<li>Triaging of customer issues. What previously took a whole day sometimes, is now finished in a few minutes with agent work and a maximum one hour of human verification.</li>
<li>Research. Devs can get the info on why something was done in code based on Slack/design docs/PRs history, within minutes. Previously, this would take a day or two of manually digging into stuff.</li>
<li>Proof-of-concept (POC) prototyping. Creating a POC with very complicated features can be done in a few hours for Product Managers to play with. Previously, this would take a week or two!</li>
</ul></div>
<div class="dst"><ul>
<li>客户问题分诊。以前有时要花一整天的事，现在由 agent 做几分钟，再加最多一小时的人工验证就能完成。</li>
<li>调研。开发者可以在几分钟内，根据 Slack、设计文档和 PR 历史找出代码里某个东西为什么这么写。以前这要手工挖一两天。</li>
<li>概念验证（POC）原型。带非常复杂功能的 POC 现在可以在几个小时内做出来，给产品经理试用。以前这要花一两周！</li>
</ul></div>
</div>

<div class="bilingual-pair">
<p class="src">When the focus is on quality, velocity probably does not increase all that much. The engineer had this observation:</p>
<p class="dst">当重点放在质量上时，速度可能并不会有太大提升。这位工程师观察到：</p>
</div>

<div class="bilingual-pair">
<p class="src">“Overall, I personally see accelerated slop produced all around me. However, when the team cares about the quality in production code and wants to keep it like before AI, then actual development speed had not increased much.”</p>
<p class="dst">“总体而言，我个人看到周围到处都是被加速生产出来的 slop。但是，当团队在意生产代码的质量、希望保持 AI 之前的水准时，实际开发速度并没有提高多少。”</p>
</div>

#### 上市公司，25,000+ 员工、约 5,000+ 开发，美国 + 欧洲

<div class="bilingual-pair">
<p class="src">$1,000/dev/month spend is the average, according to an engineering lead. While not in place yet, the company is considering a $1,000/dev/month soft cap.</p>
<p class="dst">据一位工程负责人说，每开发每月 1,000 美元是平均水平。虽然还没正式实施，公司正在考虑设置每开发每月 1,000 美元的软上限。</p>
</div>

<div class="bilingual-pair">
<p class="src">PR frequency: 2x. In 2025 there were around 4 PRs/dev/week; Today, this is closer to 8 PRs/dev/week. The lead engineer observed a 2-3x increase in PRs by experienced engineers compared to a year ago.</p>
<p class="dst">PR 频率：2 倍。2025 年大约是每开发每周 4 个 PR；现在接近每开发每周 8 个 PR。这位工程负责人观察到，有经验的工程师的 PR 数量比一年前增加了 2–3 倍。</p>
</div>

#### 上市公司，5,000 名员工，美国 + 欧洲

<div class="bilingual-pair">
<p class="src">$1,000/dev/month spending cap: this is the default, companywide, and can be spent on any provider, any way that devs want. It’s a “soft” spending cap and it’s trivial to request a larger budget: just fill out a short form to justify it, and it’s approved fast.</p>
<p class="dst">每开发每月 1,000 美元的支出上限：这是全公司默认值，可以花在任何供应商上，开发者想怎么用就怎么用。这是一个“软”上限，申请更大预算很简单：填一张简短的表说明理由，很快就会批准。</p>
</div>

<div class="bilingual-pair">
<p class="src">A current team lead shared with me the numbers they’re seeing:</p>
<p class="dst">一位现任 team lead 分享了他看到的数字：</p>
</div>

<div class="bilingual-pair">
<div class="src"><ul>
<li>Most backend engineers use around $1,500/month</li>
<li>Most team leads / Staff+ engineers are using around $2,500/month.</li>
</ul></div>
<div class="dst"><ul>
<li>大多数后端工程师每月花约 1,500 美元；</li>
<li>大多数 team lead / Staff+ 工程师每月花约 2,500 美元。</li>
</ul></div>
</div>

<div class="bilingual-pair">
<p class="src">PR frequency: flat. The team lead observed no real increase compared to a year ago.</p>
<p class="dst">PR 频率：持平。这位 team lead 观察到，与一年前相比没有真正增长。</p>
</div>

<div class="bilingual-pair">
<p class="src">PR size: 3x. Meanwhile, PRs have exploded in size and have 3x as many lines of code per change request as before. I wonder if this could be attributed to LLMs being pretty verbose, even when coding.</p>
<p class="dst">PR 大小：3 倍。与此同时，PR 的体积暴涨，每个变更请求的代码行数是以前的三倍。我在想，这是不是因为 LLM 连写代码都相当啰嗦。</p>
</div>

#### AI SaaS 公司，约 100 名员工，美国

<div class="bilingual-pair">
<p class="src">$2,000/month/dev allowance for devs. This is through a Claude or Codex Max subscription, plus credits used.</p>
<p class="dst">每开发每月 2,000 美元的额度。通过 Claude 或 Codex Max 订阅加上额外使用的 credits 实现。</p>
</div>

<div class="bilingual-pair">
<p class="src">This company has a public #ai-limits Slack channel, which publicly pings those nearing their limit, as well as top spenders and reminds them to rein in their AI usage, if possible; it sounds a bit like a “public embarrassment” strategy!</p>
<p class="dst">这家公司有一个公开的 #ai-limits Slack 频道，会公开 @ 那些接近额度的人以及花费最高的人，提醒他们尽量收敛 AI 用量；听起来有点像是“公开处刑”策略！</p>
</div>

<div class="bilingual-pair">
<p class="src">Getting an increase is more complicated than at most companies. As a current engineer explained to me:</p>
<p class="dst">申请提额比大多数公司都复杂。一位在职工程师向我解释：</p>
</div>

<div class="bilingual-pair">
<p class="src">“When needing a limit increase, you run an AI skill that looks for common reasons why you might be burning tokens. It looks through things like whether you are running too many loops, or using subagents, and more. It gives suggestions on how to fix those. If the skill doesn’t find things to improve, then submit an approval request to the manager for a budget increase. Personally, I’ve rarely seen these increases granted, so everyone treats the $2K as a hard cap.”</p>
<p class="dst">“需要提额时，你先运行一个 AI skill，它会查找你可能在疯狂烧 token 的常见原因。它会检查是不是跑了太多 loop，或者用了 subagent 等等，并给出修复建议。如果这个 skill 没找到可改进之处，你才提交预算提升的审批请求给经理。就我个人所见，这些提额很少被批准，所以大家都把 2,000 美元当成硬上限。”</p>
</div>

<div class="bilingual-pair">
<p class="src">Velocity: unchanged. The engineer told me they don’t see anything getting done faster than before:</p>
<p class="dst">交付速度：没有变化。这位工程师告诉我，他没看到任何事情比以前完成得更快：</p>
</div>

<div class="bilingual-pair">
<p class="src">“We are perhaps marginally faster in a few places. AI has not fundamentally changed any of our processes, and I wonder if this is one reason. Most people are still sleeping on AI to be honest, and are adopting it very slowly. There are the odd outliers like myself and a few others who’ve been able to push a ton more, particularly on greenfield projects or anything without blockers around OSS.”</p>
<p class="dst">“我们在少数地方可能稍微快了一点。AI 并没有从根本上改变我们的任何流程，我怀疑这也是原因之一。老实说，大多数人还在对 AI 睡大觉，采用得非常慢。像我这样能多推很多活的少数异类确实存在，尤其是在全新项目或没有开源阻塞的事情上。”</p>
</div>

#### 跨国企业，10K+ 员工，美国 / 欧洲 / 亚洲

<div class="bilingual-pair">
<p class="src">$4,000/dev/month maximum capped spend. This is a hard cap. Engineers at this company use GitHub Copilot and can choose between the models. Right now, Opus 5.5 is the top choice for devs across the company, a current team lead told me.</p>
<p class="dst">每开发每月最高 4,000 美元的封顶支出。这是硬上限。这家公司的工程师使用 GitHub Copilot，可以在不同模型之间选择。一位现任 team lead 告诉我，目前 Opus 5.5 是全公司开发者的首选。</p>
</div>

<div class="bilingual-pair">
<p class="src">$1,000/dev/month is what the average spend feels like, though from this team lead looking around the org. People are not getting close to the $4K monthly cap.</p>
<p class="dst">这位 team lead 环顾整个组织后感觉，平均支出大概在每开发每月 1,000 美元。大家离 4,000 美元的月上限还差得很远。</p>
</div>

<div class="bilingual-pair">
<p class="src">PR frequency: 4x compared to the start of this year for a single team, led by a team lead, who told me:</p>
<p class="dst">PR 频率：与他带领的单个团队今年年初相比是 4 倍。这位 team lead 告诉我：</p>
</div>

<div class="bilingual-pair">
<p class="src">“We had about 1.5 PRs/dev/week in January, and this is around 4 PR/dev/week today. However, these numbers are skewed because we have one engineer whose productivity has skyrocketed, while the others have not seen all that much change.”</p>
<p class="dst">“1 月我们大约每开发每周 1.5 个 PR，现在大约是 4 个。不过这些数字有偏，因为我们有一位工程师的生产力暴涨，而其他人没有太大变化。”</p>
</div>

<div class="bilingual-pair">
<p class="src">Velocity: 3x more stories closed than last year. This team lead has been using Scrum and Kanban for years at the company, which helps compare “business value delivered”, not just PRs. They told me:</p>
<p class="dst">交付速度：关闭的用户故事数量是去年的 3 倍。这位 team lead 在公司里用了多年 Scrum 和 Kanban，这有助于比较“交付的业务价值”，而不只是 PR。他说：</p>
</div>

<div class="bilingual-pair">
<p class="src">“For the last 5 years, we used Scrum + Kanban and always used a plan board. On average we close 3x more user stories per month since feb/march. It tells me we deliver more business value. And, for the first time ever we close more user stories than we have incoming! Keep in mind, this is all while not the whole team is there yet with AI.”</p>
<p class="dst">“过去 5 年，我们一直用 Scrum + Kanban，并且总有一块计划看板。从 2/3 月起，我们平均每月关闭的用户故事数量是原来的 3 倍。这说明我们交付了更多业务价值。而且，我们第一次做到关闭的用户故事多于新进来的！别忘了，这还是在整个团队尚未完全用上 AI 的情况下实现的。”</p>
</div>

### 4. 大厂的 AI 支出

<div class="bilingual-pair">
<p class="src">Some of the most “AI-pilled” places are in Big Tech, which is also home to some of the least “AI-pilled” approaches of all. Here are details about Meta, NVIDIA, and Apple:</p>
<p class="dst">有些最“AI-pilled”的地方就在大厂，但大厂里也存在一些最不“AI-pilled”的做法。下面是 Meta、NVIDIA 和 Apple 的情况：</p>
</div>

<p><strong>付费墙说明：</strong>公开预览到此结束。原文第 4 节对 Meta、NVIDIA、Apple 的具体细节，以及第 5 节“中等支出者”、第 6 节“低支出者”和第 7 节“AI 的 ROI 到底是什么？”，都属于付费内容，未包含在公开页面中，本页不翻译。完整内容见页首“阅读原文”。</p>

## 学习者视角

### 关键收获

1. **PR 数量会骗人。** CodeRabbit 的数据说明人均 PR 数确实翻倍了，但调查里也有公司 PR 数量持平、单个 PR 体积变成 3 倍，或者合并速度没有变化。单看 PR 数，无法判断交付是否真的变快。
2. **AI 支出没有统一的“合理值”。** 样本从每月每开发 $150 的硬上限，到 $3,000 的常态支出，再到 $25,000 的个人额度，取决于业务利润、文化和工具策略，而不是公司规模。
3. **成本优化是真实发生的。** 许多公司在 6–7 月见顶后把成本减半，靠的是模型升级到 Opus 5.5 和引入开源模型；这和 Uber 那篇里“同一模型下优化”的精细度不同，但方向一致。
4. **补贴结束会暴露真实账单。** 订阅制让成本不透明；一旦补贴退坡，公司可能面对 5–10 倍的账单增长，必须在此之前决定是优化还是接受涨价。
5. **ROI 最终要回到业务价值。** 关闭的用户故事数、分诊时间、调研速度、POC 周期，这些指标比“PR 吞吐量”更能说明 AI 到底改变了什么。

### 放回课程里看

这篇对应 Week 10 的“AI 原生团队”主题，讨论的是组织级采用后的成本与回报问题。和 [Uber 的软件工厂成本管理](w10-uber-software-factory-cost.html) 对比：Uber 给出了一套自顶向下的成本方程和优化杠杆；这篇文章则从外部调查的角度说明，很多公司连“花了多少钱、换来了什么”都还没算清楚。它也和 [SlopCodeBench](w10-slopcodebench.html) 呼应：PR 数量和代码质量、可维护性之间，并不是同一个指标。

### 一个反直觉点

大家以为“PR 数量”是最简单、最不容易被操纵的指标，但这篇调查恰恰说明：**PR 数量上升可以来自更多小改动，也可以来自单个 PR 变大 3 倍；当团队坚持质量门槛时，实际开发速度甚至可能没有提高。** 比起“我们多写了多少 PR”，更值得问的是“我们多交付了什么业务价值，以及额外花的钱值不值”。

## 拓展

### 思考题

1. 为什么“PR 吞吐量”在 AI 时代可能高估或低估真实产出？你会补充哪些指标？
2. 如果公司给每名开发设置 AI 支出上限，怎样设计才能既不误伤高价值使用，又能及时发现浪费？
3. 订阅制和 API 计费分别掩盖了哪些成本信号？补贴结束后，团队应该做哪些准备？
4. 在你的团队里，AI 带来的最大收益发生在哪些工作类型上（新功能、维护、调研、分诊、POC）？这些收益能否用现有指标衡量？

### 练习

给你的团队做一次小规模“AI ROI 基线”调查：

- 选取引入/扩大 AI 工具前后的各 6 周作为对比窗口；
- 不只记录 PR 数量，还记录 PR 大小中位数、从提交到合并的时间、revert/事故数量；
- 如果能拿到，再记录用户故事关闭数、客户问题分诊时间、调研任务耗时；
- 统计同一窗口的 AI 支出（API 账单或订阅席位折算）；
- 用一页纸回答：我们多交付了什么、多花了多少、哪些地方只是“更快地生产了 slop”。

### 接着读

- [Uber 如何把软件工厂的成本管住](w10-uber-software-factory-cost.html)
- [SlopCodeBench：用迭代 checkpoint 衡量 agent 的代码退化](w10-slopcodebench.html)
- [AI 采用的五个台阶：从 0 个 agent 到 1,000+ 个](w10-steps-of-ai-adoption.html)
