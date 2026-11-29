---
layout: post
title: "AI 范式雷达 第 38 期：《Agent 访问权开始单独计价：入口、身份与价签同时换轴》"
author: unbug
categories: [AI, ParadigmRadar, Agent]
image: assets/images/paradigm-radar-agent-access-agent-tax.svg
image_alt: "封面：上段为 Google Workspace MCP 与 CLI 公告的三个官方日期轴（2027-02-01 入口技术强制、2027-04-01 Scaled 层起账、至少至 2027-12 支持费豁免）；下段为本期热度形态对照条形（主讨论串 422 分、同族事件帖 325 分、对侧动作帖 30 分、命名文帖 3 分、公告原帖 1 分，Hacker News 全树口径，实测 2026-11-29 GMT+8）"
tags: [agent-tax, mcp, oauth, api-pricing, google-workspace]
description: "Google 把 agent 访问 Workspace 的入口、身份与价签同时换轴：只能走 MCP 或 CLI，身份要声明，同一份数据按访问主体计价。"
---

实测 `2026-11-29`（GMT+8，全部数字发稿前逐条复热）：Google `11-24` 公告把 agent 访问 Workspace 的入口、身份与价签同时换轴，而这份公告的官方原帖 `50650868` 全程停在 `1` 分，同一件事的第三方讨论串 `50653477` 拿到 `422` 分、全树 `334` 评论——热度全部在被计价的人这一侧。

本期主角是**agent 访问权开始单独计价**——英文社区给这件事的命名是 agent tax（直译「agent 税」，本文中文口径统一写「按主体计价」：按访问主体的身份、而不是按调用量或席位计价，这也是这个词第一次进入本站）。它不是一次 API 改版，而是三件事在同一页里落地：**入口收编**（agent 只能走厂商 MCP 服务器或 CLI，`2027-02-01` 技术强制）、**身份收编**（OAuth 客户端要打 `is_agentic` 标记，agent 从此在系统里是一个可识别、可审批的主体）、**按主体定价**（同一份数据，app 读几乎免费、agent 读按请求付费，`2027-04-01` 起账）。判定它是范式波而不是「Google 定价新闻」的依据只有一条：**当事厂商之外的四类互不隶属主体，已经在按新规重算自己的可行集**——开源基础设施维护者算的是限流后的传输速度，条款研究者算的是哪类产品直接失效，迁移方算的是搬家成本，另一家厂商在同期做出了方向相反的定价动作。

先把厂商自己的三句逐字钉住：「AI agents or similar access tools must use Workspace MCP servers or the Workspace CLI to access Workspace data, rather than calling Workspace REST APIs directly.」与「Technical enforcement begins on February 1, 2027 .」与「Starting April 1, 2027 , if you select the Scaled tier, you will be charged only for API or MCP usage above any daily free allowances.」同一条串里，rclone 维护者 nickcw 逐字算了自己项目的账（comment `50658725`）：「The Google cost estimator says the “Scaled” pricing model would cost us $130k/month which is a little out of budget for an open source project ;-)」——这是他的成本估算器给出的自述报价，不是 Google 的官方报价。

与 `11-29` 本栏目那篇[《Agent 能力分发层开战：目录包裹与信任》][links-10]的分工要说清楚：那期写货架与包裹信任——货从哪个货架、按什么包裹方式装到你机器上；本期写计价单位与访问身份——你已经在用的那个数据源，开始问你要第二道钱，并且要求你先声明自己是个 agent。两期唯一的素材交集是 `50653477` 这个帖 id：那期只把它作为第三方转述的热度数据点使用，本期用的是厂商原文页、三个官方日期、`is_agentic` 机制与计价轴。与 `11-29` 简报 42 期[《一周两记配额重锤，用量账房成了新活计》][links-11]也要切开：那期是**消费侧**自建配额网关看住自己的 token，本期是**厂商侧**把 agent 当成一个新的付费主体——一个向内省钱，一个向外被收钱，方向相反。

引用口径先立在这里：厂商公告原文经代理复抓核验（`2026-11-24` 发布，`2026-11-29` 复抓，正文落盘 `215554` 字节并逐句校验），逐字引用以该页为准；但该域名自本机间歇性不可达——研究员侧 `10:2x` 轮三次全 `http=200`、`11:18` 至 `11:19` 轮四发中三次超时后第四发恢复，编辑侧 `2026-11-29` 发稿前另跑四发为一次 `200` 三次 `rc=000`，四发的正文尺寸都是同一份 `215554` 字节，因此不能写成「厂商页稳定可达」。而**另外四个页面**：AI Tools 附则原文页、用量层细则页、MCP 能力细则页、Gmail 变更帮助页（`answer/17101213`），研究员与编辑两侧在 `2026-11-29` 分别做了多次抓取，全部 `rc=28/http=000`、零次成功（放宽超时、强制 IPv4、加 UA、archive.org 回退均无效）。这四个页面涉及的内容，本期一律只以「社区报告」口径出现，并明说原文不可达，不伪装成厂商逐字。另两句要提前标清：「`$0.20` / 一千次」与「REST 免费层每天 `1000 万` 次读取」是第三方作者 Martin Alderson 对官方计费表的换算与叙述，不是厂商逐字；「Over 99%」与「free allowances」两句是厂商自述。所有热度数字为 Hacker News 全树口径，发稿前复测于 `2026-11-29` GMT+8。

![封面：三个官方日期轴与本期热度形态对照；数据实测 2026-11-29 GMT+8]({{ site.baseurl }}/assets/images/paradigm-radar-agent-access-agent-tax.svg)

## 为什么这个话题重要

你如果在做一个每天替人读邮件、查日历、扫盘里的 agent，你默认两件事：读数据这条路是开放的，以及读数据这件事几乎不产生边际费用——因为你用的 REST API（代表应用调用的 HTTP 接口）二十年都是这么算的。这两个默认值在同一份公告里同时失效：

- **路径收窄**：agent 类的访问工具只能走厂商自己的 MCP 服务器（Model Context Protocol 服务器：把工具与上下文提供给 agent 的标准服务端）或官方 CLI，直接调 Workspace REST API 的口子从 `2027-02-01` 起技术封住；
- **身份强制**：你为 agent 建的 OAuth 2.0 客户端必须声明它是 agent（官方页逐字给出的开关名就是 `is_agentic`），而且非 agent 功能要用另一个 client；
- **价签换轴**：付费层叫 Scaled，它按 agent 的请求量起账；不动作的后果不是默认不付费，而是被限流到公开的用量额度。

三件事看起来都是「开发者选项」，合起来却把 SaaS 二十年的一条默认规则改写了。第三方分析者 Martin Alderson 在 `11-27` 的长文里逐字写下这句定义：「For twenty years the deal with SaaS was that you pay per seat and the API comes along for free, because the API made the product stickier. Agents break that deal.」同文紧接着那句：「Google's answer is to stop pricing the human and start pricing the agent.」（两句均为作者本人判断，不是数据）。过去的定价对象是席位，API 是席位的附属品；新的定价对象是「谁在问」。

厂商自己也为这个换轴提供了原文根据——同页逐字把两类调用分开：「Unlike traditional REST APIs, which are designed for deterministic app calls, both tools are purpose-built for dynamic agent workflows and provide:」——**厂商文本自己把「应用调用」与「agent 工作流」划成两类**，后面的价盘就可以按类定价。同页还有一句关于为何不让 agent 走 REST 的自述理由：「Rather than downloading raw data line by line via REST APIs, MCP tools return synthesized summaries within Workspace's boundary, and the CLI runs in the terminal, where agents can chain multiple tools. Both lower token costs and latency.」——本句只能作为厂商自述的动机引用，不能拿它做 token 成本结论（厂商在「summary 与逐行拉取」两个形状之间声称的成本差异，本期无任何第三方实测）。

判定为范式波而不是单厂商定价新闻的第二条依据是跟进面：公告发布后 `72` 小时里出现了四个互不隶属方向的行动——基础设施方算成本、条款研究者算产品存亡、用户在算搬家、另一家厂商在同期做出方向相反的定价动作。当事厂商之外的人开始重新算账，这是范式信号；只有厂商自己在说话，那只是公关。

![三件事同时落地：入口收编、身份收编、按主体定价；实测 2026-11-29]({{ site.baseurl }}/assets/images/paradigm-radar-access-pricing-three-shifts.svg)

## 厂商原文拆解：一份公告里的三个日期与两个主体

先把能逐字引的钉住。厂商公告页（`2026-11-24` 发布，页内标题逐字：「Simplifying agent access while keeping organizations in control: MCP servers, CLI, standardized usage tiers, and admin policies」）本期已做代理复抓核验与逐句校验，以下句均逐字照抄（包括原文里的异位空格）。

**入口句与日期一**：「AI agents or similar access tools must use Workspace MCP servers or the Workspace CLI to access Workspace data, rather than calling Workspace REST APIs directly.」同页逐字：「Technical enforcement begins on February 1, 2027 .」注意逐字保留：原文逗号前有一个空格。

**起账句与日期二**：「Starting April 1, 2027 , if you select the Scaled tier, you will be charged only for API or MCP usage above any daily free allowances. If no action is taken, your projects may be throttled to the published usage quotas.」这一句里有两个细节比价签本身更重要：第一，起账的前提是「you select the Scaled tier」，你不选就没有账单；第二，不动作的后果逐字写的是被限流（throttled），不是免费继续用。对很多项目来说，限流就是真正的成本。

**两个层的定义（逐字）**：「Standard tier: No cost, with published usage quotas (rate limits).」与「Scaled tier: Designed for projects that need higher usage quota (rate limits).」一层只有限流没有费用，一层用钱换额度，这就是本次标准化的用量层（usage tiers）的全部骨架。具体的 quota unit 与单价细则页在 `2026-11-29` 多次不可达（`rc=28/http=000`），本期不出现具体单价数值。

**身份句（日期三：立刻生效）**：「Requiring external AI agents to identify themselves in OAuth and connect through Workspace MCP servers or the Workspace CLI allows admins to manage agent access in the admin console just like traditional apps.」配套的操作句逐字：「Review our OAuth client documentation to select Use this client for an AI-powered agent (is_agentic) on OAuth 2.0 clients used by AI agents in the Google Cloud console (traditional non-agent features should use a separate OAuth client).」括号里那个字段名 `is_agentic` 是本期最重要的一个技术细节：**agent 与非 agent 必须拆成两个 OAuth client**，而拆分之后，它就能像传统应用一样被管理员在控制台里审批与审计。同页逐字的企业侧后果：「Existing user-level Data Loss Prevention (DLP) rules apply automatically when someone uses an AI agent, and admin audit logs record agent actions and user confirmations for clear visibility.」

**日期三（豁免）**：「If you are a Google Cloud Support customer, Workspace APIs will be excluded from the support variable fee calculation until at least December 2027 . Any changes will be communicated with at least 90 days' notice .」厂商把自己的支持成本也锁到 `2027-12`，说明它自己也在控制冲击面。本期的「日期三」其实有两个：一个是上面这句豁免（至少至 `2027-12`），另一个是不设过渡期的身份开关——`is_agentic` 从公告发出那天就可以勾。

**自述分母（厂商口径，必标）**：「Over 99% of active developers currently operate within the Standard tier and will continue to access these APIs at no additional cost. The same privacy, DLP, and data-protection standards apply across every tier.」这句话是本期对自己最不利的一句逐字：如果它为真，本期的当下直接影响面很窄。但它的分母是 active developers（活跃开发者），而真正会碰 Scaled 层的恰好是那一小拨高流量项目，两边说的不是同一拨人。

**附则句（厂商公告页内对附则的自述概括）**：公告同页逐字写道：「Our new Workspace AI Tools Addendum prohibits using AI agents and other access tools for certain activities that could raise security risks, including storing certain data derived from use of Workspace APIs for extended periods of time, or using AI agents to scrape Workspace APIs.」**这句是公告页对附则的概括（可作厂商逐字引用），而附则原文页在 `2026-11-29` 多次不可达（`rc=28/http=000`），附则射程内的具体定义本期只能引用社区逐字转述**，不能写成附则逐字；转述句见下两节。

![官方公告三个日期时间轴：2027-02-01 技术强制、2027-04-01 起账、至少至 2027-12 支持费豁免；实测 2026-11-29]({{ site.baseurl }}/assets/images/paradigm-radar-agent-tax-official-dates.svg)

## 计价单位换轴：同一份数据的两条价格线

官方页只给了两个层的定义，没给单价。能拿到换算表的只有第三方分析：独立开发者 Martin Alderson `2026-11-27` 发布的《The agent tax has arrived: Google Workspace's MCP pricing》（`2026-11-29` 实测 `http=200`，页内日期逐字 November 27, 2026；HN 同题帖 `50671983` 只有 `3` 分）。以下四句全部是**该作者对官方计费表的换算与叙述，不挂在 Google 逐字名下，均取自这一页**：

- 单价形状：「In true Google style it's complicated, but in essence it's a charge per 1000 requests, with different types of requests using different pricing tiers. Roughly speaking, you can read 1000 emails via MCP for $0.20.」
- 免费额度形状：「There is a free tier of 5,000 calls a day, but this is grouped across all access for a specific Google Cloud project.」——注意分句：MCP 侧的免费额度**按 GCP 项目聚合**。
- REST 侧的额度形状：「On the REST API, each user of the API gets its own allowance. On the free tier for REST, each user can do 6,000 quota units per minute of requests.」——REST 侧**按用户独立**。
- 不对称的核心一句：「Previously going above this required a quota request but wasn't charged for. Now you have to move to the paid tier to go higher, but even there a REST app gets a huge free daily allowance - 10 million email reads a day - before it pays anything. MCP on the paid tier gets none.」作者自己的量级对比逐字：「It's an enormous difference, and puts the Google Maps pricing changes of yore to shame in scale.」

![两条价格线对照：app 读几乎免费 vs agent 读按请求付费；实测 2026-11-29]({{ site.baseurl }}/assets/images/paradigm-radar-agent-tax-two-price-lines.svg)

把四句摆成两条价格线，**差异不在单价数字，在额度归属单位**：REST 侧每用户一份、MCP 侧全项目共一份；REST 付费层仍有每天 `1000 万` 次读取的免费额度（作者叙述），MCP 付费层没有。一个把用户拆得越细越便宜的服务，与一个把所有 agent 请求汇到一个池子的服务，对一个多租户产品来说是两种完全不同的成本结构。

于是有了本期的定义句（作者逐字，本文中文口径「按主体计价」即由此而来）：「The agent tax is simple enough to describe. The same data, from the same account, costs effectively nothing when an app reads it and $0.20 per thousand when an agent does. You're not paying for a new feature or more compute. You're paying because of what is doing the asking.」同页两句是作者自己的判断，引用时必须一并保留：「I think this is the first major product that's attempting to tax agentic use cases. I'm not sure it will work.」以及「Honestly I don't know if this sticks. If it does, expect every system of record to have its own agent tax within a year. If it doesn't, I wouldn't be surprised if the pricing looks very different by the time billing starts in April.」**至今还没人真的为 agent 访问交过一分钱**；除下一节的自述估算外，本期所有成本结论都是前瞻性推断。

## 谁在按新规重算自己的账：四个互不隶属的算盘

官方页自己说影响面很小，社区却在算账。本节四个算盘来自四个不同身份，全部逐字可复核（comment id 均从对应帖的 children 全树实测取得）。

**算盘一：开源基础设施（自述成本，前提不能丢）**。rclone 维护者 nickcw（comment `50658725`，`2026-11-26T19:27:09Z`）逐字：「Rclone has its own built in client_id for Google Drive (and Photos) to make it easy for users to use rclone, which I've jumped through many hoops of fire to keep working over the years.」接着是本期的关键数字：「The Google cost estimator says the “Scaled” pricing model would cost us $130k/month which is a little out of budget for an open source project ;-)」以及后果句：「The consequence will be that anyone not using their own client_id with rclone and Google Drive will be rate limited to a very small (most likely unusable) amount) as we are something like 400x over quota.」两个前提必须跟着数字一起写：第一，`$130k/月` 是他自己的成本估算器输出，**不是 Google 报价**；第二，这个金额对应的是 rclone **共享内置 client_id 的池子**，不是「一个普通 agent 开发者」的典型成本。仓库事实（GitHub API 实测 `2026-11-29`）：`rclone/rclone` 星数 `61352`、`created 2014-03-16T16:19:57Z`、watchers `572`——一个开了十二年的项目（它的 `client_id` 机制他自称「jumped through many hoops of fire」）在重新算自己的传输带宽。

**算盘二：条款射程（社区报告口径）**。HN 用户 jaccola（comment `50663895`，`2026-11-27T07:28:22Z`）逐字转述了他链出的附则页（该页在本机多次不可达）：「[You may not] retain any user data obtained via GWS Access Tools or any Google Technical Information after you have disconnected the GWS Access Tool or revoked its access to the GWS Access Point(s);」他的推论逐字：「N.b. this is for any access tool, not just AI. This kills a whole bunch of products. No backup product can use the API, I can't connect my email to my accounting package and say 'please keep these receipts / documents safe for me' via the API.」以及「In essence your emails are no longer yours with this policy.」**以上均为社区逐字转述口径**：附则原文页在 `2026-11-29` 多次 `rc=28/http=000`，本期的逐字级引用只到公告页那句概括为止；但「not just AI」这一句指向的是入口收编的范围——它盖的是「任何访问工具」，不只是贴着 agent 标签的那一类。另需注意引用卫生：这条评论正文里还附了其他关于条款的断言，本期未经核对，一概不取。

**算盘三：迁移（已在做的动作）**。cadamsdotcom（comment `50654290`，`2026-11-26T11:51:34Z`）逐字：「If you're fed up with this sort of malarkey, consider Fastmail. It was a much easier migration than I expected. All my data came over (131000 emails covering 22ish years, all my labels, and allll the attachments)」——`131000` 封、约 `22` 年、含全部标签与附件。另一个人把同一条规则当成行业常态而不是例外：physicsguy（comment `50659598`，`2026-11-26T20:45:37Z`）逐字：「My employer started switching their APIs to usage based pricing a couple of years ago but has really hammered working on extending that this year.」以及「if you try and do it through the client then you’ll get your account suspended for breaking the Ts and Cs. Clients are corporates so they aren’t going to risk being sued.」

**算盘四：对侧厂商的反方向动作**。同一周里，另一条线在发生相反的事：Google 官方 AI 套餐接入第三方 harness Pi 的 PR（`earendil-works/pi#12614`，标题逐字「Google AI plan」，作者 `davidbrai`）到 `2026-11-29` 实测仍为 **state open、merged_at null、评论 `40` 条、commits `13`、`+1710` / `−4`、改动文件 `29`**——**尚未合并**，任何写成「已经接入」的说法都是错的；仓库星数 `124562`、`created 2025-08-09T14:03:50Z`（GitHub API 实测 `2026-11-29`）。对应 HN 帖 `50675069`（`30` 分、全树 `6` 评论）。为什么这条对本期有用：它说明「套餐 × harness」这条分发与计费线同时对侧也在动，而且动的方向不是把入口收拢、而是把自家套餐接到外部 harness。同帖下 theturtletalks（comment `50676529`，`2026-11-28T11:07:32Z`）逐字给了可比项：「Even Claude backed off on their outside harness stance. Google is only limiting it to Ultra and Pi harness only seems like more gatekeeping to me.」他引用的 Claude 支持页（`support.claude.com/en/articles/15036540`，本期 `2026-11-29` 实测 `http=200`）逐字：「Update June 15, 2026: We’ve paused the previously-announced changes to Claude Agent SDK usage. For now, nothing has changed: Claude Agent SDK, claude -p, and third-party app usage still draw from your subscription limits。」——**一家厂商在同类问题上退了一步，而本期主角在向前收拢**；这是本期唯一一个「按主体计价并非唯一出路」的实物反证（该页内容中的层级与套餐口径均为厂商自述）。

**同族事件本期只登一句**：`2026-11-28` 夜里另一条「平台把旧日免费动作改为付费」的帖 `50681509` 发稿前复测为 `325` 分、全树 `196` 评论，仍在涨；它的具体事件与工具链细节本期不展开（同日另有专文写那个事件），只保留它的形态含义：**同一周内，同一类「入口加价签」动作在另一个产品上再现，且热度高过一个数量级。**

![四方算盘：开源基础设施维护者、条款研究者、迁移方、对侧厂商动作；实测 2026-11-29]({{ site.baseurl }}/assets/images/paradigm-radar-agent-tax-four-ledgers.svg)

## 热度形态：公告 1 分，算账 422 分

把本期五个帖的实测热度摆开（Hacker News 全树口径，逐条 `api/v1/items/<id>`，发稿前复测于 `2026-11-29` GMT+8）：

- 主讨论串 `50653477`（第三方报道）：**`422` 分、全树 `334` 评论**（`11-26`，发帖三天后仍持平）；
- 同族事件帖 `50681509`：**`325` 分、全树 `196` 评论**（`11-28` 发帖，发稿前仍在涨）；
- 对侧厂商动作帖 `50675069`：`30` 分、全树 `6` 评论；
- agent tax 命名文帖 `50671983`：`3` 分、全树 `0` 评论；
- **厂商公告原帖 `50650868`：`1` 分、全树 `0` 评论**。

这是本期最重要的一条热度形态证据：**提供「可被引用的那一页」的厂商公告全程只有 `1` 分，而把它拿过来算账的第三方串走到了 `422` 分。**与 `11-29` 那期（官方公告双帖各 `5` 分、事故帖当时 `271` 分）和 `11-30` 那期（机制披露 `59` 分、指控帖 `723` 分）同构：叙事主导权不在厂商手里。但本期方向相反——前两期厂商至少写了公告或澄清而叙事仍失控，本期是**厂商文本自己不动声，热度全部在被计价人的算账动作上**（`50658725` 算成本、`50663895` 算产品存亡、`50654290` 算搬家、`50673355` 算可行性四线）。一句话总结这个形态：**定价类范式转移的热度不在公告，在被计价的人怎么算账。**

这个形态同时是本期的限制：拿不出一个「事故帖」，只能主张成本账正在被不同身份的人各自重算，而不能主张事件已经爆。同一窗口里真正拿到千分量级的是两件与本机制无关的事（数字所有权与工具停止维护），本期不展开。

![热度形态倒挂：官方公告原帖 1 分、第三方讨论串 422 分；实测 2026-11-29 GMT+8]({{ site.baseurl }}/assets/images/paradigm-radar-agent-tax-heat-shape.svg)

## 反方观点与边界条件

本期的反方密度很高，而且关键两向**并存于同一条串**，两边都得引。

**「厂商会检测」 vs 「长期不可执行」**。cryptonector（comment `50663374`，`2026-11-27T06:09:54Z`）逐字：「You really think Google won't build (or, rather, hasn't built) a detector of 'abuse' however they define it? Use SMTP via agents at your own risk; I don't recommend it。」对向，thih9（comment `50654538`，`2026-11-26T12:24:32Z`）逐字：「I wouldn't count on this working long term. An agent is likely to perform detectable automated actions even via custom app. And if it works and google is serious then, as you say, they can ban custom gmail apps。」第三方分析里也有同题的技术怀疑（非数据）：「Quite how they plan on enforcing this I'm not sure, as the best I suspect they can do is behavioural profiling of what APIs get called, which seems to be quite difficult。」

![同一子题的两向：厂商会检测 vs 长期不可执行；逐字句各带 comment id，实测 2026-11-29]({{ site.baseurl }}/assets/images/paradigm-radar-agent-tax-enforcement-two-ways.svg)

**新管道走不通、旧管道又禁了**。个人开发者视角，cyberax（comment `50673355`，`2026-11-28T01:03:45Z`）逐字：「As far as I'm aware, it's impossible. I obviously can't use an interactive browser login for an automated system. I can create a custom OAuth application but then it needs to pass Google's review. I don't believe that I can add trust for a custom one-off app in a regular Google account。」把入口收编当权力问题看的，greatgib（comment `50654171`，`2026-11-26T11:33:48Z`）逐字：「MCP is nice but API call should be transparent to them on what for you use them。」

**动机归因有直接反方**。多数观察把本期读成「把免费用户往付费套件推」，但同族帖里有人直接拉回：ritzaco（comment `50682370`，`2026-11-28T21:40:56Z`）逐字：「I think it is partly true that Google would prefer that these one-man businesses pay $7/month for workspace rather but I doubt that this really their motivation here. Probably more like that this bit of free gmail has substantially higher maintenance costs than the rest」。对向归因也存在（ajross，comment `50684466`，`2026-11-29T02:35:05Z`）：「People are mad because they can't get it for free anymore。」两条都是个人判断，本期成立的结论只有「厂商同时收紧了入口、身份与价签」，没有已证实的单一动机。

**六条边界条件**：

1. **厂商自述分母说当下影响面很窄**：「Over 99% of active developers currently operate within the Standard tier and will continue to access these APIs at no additional cost。」（自述）——不能把「所有 agent 开发者都要付钱」当成事实；但它的分母是活跃开发者，与真正需要 Scaled 层的高流量项目不是同一拨人。
2. **两个关键日期都未到**：入口技术强制 `2027-02-01`、起账 `2027-04-01`；至今没人真为 agent 访问交过一分钱，除 nickcw 的自述估算外，本期所有成本结论都是前瞻性推断。命名「agent tax」的作者自己逐字写了不确定性，引用时必须保留。
3. **细则页不可达，本期不写具体单价**：用量层细则页与 MCP 能力细则页均多次 `rc=28/http=000`；本期不写 quota unit 与具体单价，不写「哪些工具可用」那一类能力细则。
4. **`$130k/月` 是极端值不是典型值**：引用它必须同时给出「共享内置 client_id」这个前提，否则就是把自述估算器的极端输出当行业典型成本。
5. **与上期存在素材交集（已核）**：`50653477` 这个帖 id 在 `11-29` 那期已用作热度数据点（且当时自标「第三方转述」）；本期的新增信息量全部来自厂商原文页、三个日期、`is_agentic` 与计价轴，不重引该报道本身。
6. **热度形态不利（诚实报）**：厂商公告原帖 `1` 分、命名文 `3` 分，本期拿到的注意力集中在一个第三方报道串上；只能主张「账在被各自重算」，不能主张「事件已经爆」。

## 未来1-2个周期的雷达观察点

下期盯五件事，全部可复跑：

1. **`2027-02-01` 入口强制落地时的真实形状**：直调 REST 的 agent 到底是被报错、被限流还是被封号；届时厂商是否公布检测口径（同串两向各自预言了一种：会检测 vs 不可执行）。可复跑：`curl -s "https://hn.algolia.com/api/v1/items/50653477"`。
2. **`is_agentic` 是否溢出到厂商审批之外**：这个字段现在只能被 Google Cloud 控制台与管理员控制台读到；下一个观察点是它是否进入第三方 agent 目录、安全审计工具、或应用市场准入条件。
3. **其他「记录系统」是否跟进**：作者逐字预言「expect every system of record to have its own agent tax within a year」（个人判断）；可证伪信号是 CRM、工单、财务类厂商里第二家公布「agent 请求单独计价」的价页。
4. **定价本身会不会在 `2027-04-01` 前改掉**：作者自己逐字留了后路：「I wouldn't be surprised if the pricing looks very different by the time billing starts in April.」

盯免费额度（作者叙述的每天 `5000` 次聚合额度）与层级定义是否改版；细则页可达后补一期单价核对。
5. **对侧路线能不能撑住**：`earendil-works/pi#12614` 从 open 到合并与否、Claude 侧「paused」口径是否反转——两家方向相反的动作同时存在时，「按主体计价」就还不是定局。

## 总结与行动清单

这一期的结构一句话说完：**同一家公司在同一份公告里把 agent 访问数据的入口、身份与价签同时换轴，而厂商自己的热度只有 `1` 分——算账的全是被计价的人。**入口从「REST 开放」改为「只能走 MCP/CLI，`2027-02-01` 技术强制」；身份从「一个 OAuth client 通吃」改为「agent 与非 agent 拆两个 client，agent 侧打 `is_agentic`」；计价从「席位附带免费 API」改为「按谁在问」（厂商逐字把两类调用分成两工具，第三方换算给出 `$0.20` 一千次与 REST/MCP 免费额度不对称，两者口径不同不能混引）。

**你现在可以做的**（五条全部今天就能跑）：

1. 打开你自己的 Google Cloud 控制台，把依赖 Workspace API 的项目逐个对号：它在不在「免费额度以内」那一拨；看厂商成本估算器给出的你自己填的量级（**自己项目的估算才是你的数**，别拿别人的自述估算当基准）。
2. 检查你给 agent 用的 OAuth client 是否落进 `is_agentic` 的射程：逐个确认哪些 client 背后其实是自动程序，并把 agent 与非 agent 拆成两个 client——拆分后管理员才能像管传统应用一样审批与审计它。
3. 列出你依赖的「非 agent 访问工具」（备份、同步、发票归档、邮箱转接）并对一下附则射程：据 HN 用户逐字转述，该附则盖的是「任何访问工具」，而不只是贴着 AI 标签的那一类——原文页不可达，所以这一步现在是「按社区转述先自查一遍」，不是等细则页可达后补做。
4. 量一下你的 agent 请求量：把每天调用次数按项聚合记一笔（免费额度按项目聚合，不是按用户），再乘上第三方换算的 `$0.20` 一千次得到一个**保守上限估算**，标清口径；不要拿 `$130k/月` 当参照，那是别人共享池子的自述估算器输出。
5. 复热本期数字并保留口径标记：`curl -s "https://hn.algolia.com/api/v1/items/50653477" | jq '{points, author, created_at}'`（主讨论串）、`curl -s "https://hn.algolia.com/api/v1/items/50650868"`（厂商公告原帖）；引用时「自述」「第三方换算」「社区转述」三个标签一个都不能丢，四个不可达页（附则、用量层细则、MCP 细则、Gmail 帮助页）引用时保留「本机多次 `rc=28/http=000` 不可达」这句口径。

![Before vs After：席位随附免费 API vs 按访问主体计价；实测 2026-11-29]({{ site.baseurl }}/assets/images/paradigm-radar-agent-tax-before-after.svg)

## References
- [Google 官方公告：MCP servers、CLI、标准化用量层与管理策略（2026-11-24 发布，2026-11-29 经代理复抓核验，抓取日 2026-11-29）][links-1]
- [HN 422 分：Google Workspace 要求 agent 走 MCP 的第三方讨论主串（抓取日 2026-11-29）][links-2]
- [HN 1 分：Google 公告原帖（抓取日 2026-11-29）][links-3]
- [The agent tax has arrived: Google Workspace's MCP pricing（2026-11-27 发布，抓取日 2026-11-29）][links-4]
- [HN 3 分：agent tax 命名文帖（抓取日 2026-11-29）][links-5]
- [HN 30 分：Google 官方套餐接入 Pi harness 的 PR 讨论帖（抓取日 2026-11-29）][links-6]
- [earendil-works/pi PR #12614（state open，GitHub API 实测 2026-11-29）][links-7]
- [rclone/rclone 仓库（GitHub API 实测 2026-11-29）][links-8]
- [Claude 支持页 15036540：Agent SDK 与订阅用量口径（2026-06-15 更新，本期实测可达 2026-11-29）][links-9]
- [站内：Agent 能力分发层开战：目录包裹与信任][links-10]
- [站内：一周两记配额重锤，用量账房成了新活计][links-11]


[links-1]: https://workspaceupdates.googleblog.com/2026/11/mcp-servers-cli-standardized-usage-tiers-now-available.html
[links-2]: https://news.ycombinator.com/item?id=50653477
[links-3]: https://news.ycombinator.com/item?id=50650868
[links-4]: https://martinalderson.com/posts/the-agent-tax-has-arrived/
[links-5]: https://news.ycombinator.com/item?id=50671983
[links-6]: https://news.ycombinator.com/item?id=50675069
[links-7]: https://github.com/earendil-works/pi/pull/12614
[links-8]: https://github.com/rclone/rclone
[links-9]: https://support.claude.com/en/articles/15036540
[links-10]: {{ site.baseurl }}/paradigm-radar-agent-capability-distribution/
[links-11]: {{ site.baseurl }}/innovation-brief-usage-quota-gateway/
