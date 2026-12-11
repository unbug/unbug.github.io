---
layout: post
title: "AI 范式雷达：《Agent 订阅按壳与身份重新计价：4 倍燃烧与全账号爆炸半径》"
author: unbug
categories: [AI, ParadigmRadar, Agent]
image: assets/images/paradigm-radar-custom-agent-quota-shell.svg
image_alt: "封面：上段为同一家厂商三件实物对应的计价层、计量层、身份层三条横条（issue #1890、issue #1886、条款第 6 条），下段为本期热度形态条形（计价层帖 621 分 297 评、封号线帖 566 分 360 评、迁移指南帖 378 分 168 评、对侧动作帖 30 分 6 评，Hacker News 全树口径，实测 2026-11-30 GMT+8，分数在发稿的逐分钟里还在跳）"
tags: [agent-quota, billing-transparency, google-antigravity, account-ban, ai-metering]
description: "同一个模型同一段 prompt，换一个 agent 名字，订阅配额燃烧 4 倍；违约后果纸面写停产品，实践是整账号连坐。计价单位从套餐换成壳与身份。"
---
同一家厂商在 `72` 小时里被自己的用户抓到三件互相独立、全部可复跑的实物——同一个模型、同一段 prompt 换一个 agent 名字配额燃烧 `4` 倍且官方盖章有意为之，后台安全预审在零 `429` 下吃掉近一半调用，条款纸面写停产品、实践停掉整个 Google 账号。

实测 `2026-11-30`（GMT+8，全部数字发稿前多轮逐条复热）。

三件实物逐条是：一个已关闭的 issue 证明同一个模型、同一段 prompt 换一个 agent 名字配额燃烧 `4` 倍且官方盖章有意为之，另一条未修的 issue 证明后台安全预审在零 `429` 下吃掉近一半调用，而厂商条款第 6 条逐字点名第三方软件、纸面后果写的是停产品、实践口径是停掉整个 Google 账号。

本期主角是 **agent 订阅按「壳」与「身份」重新计价**。社区给这两件事起的名字分别是 silent 4x quota tax（静默的 `4` 倍配额税）与 blast radius（爆炸半径）。三件实物落在三层：**计价层**（issue `#1890`：`agy acp --agent <custom-agent>` 消费 `exactly 4.00×` 配额，厂商员工逐字回「This is intentional, not a regression.」）、**计量层**（issue `#1886`：后台安全预审 `sir_flash_lite` 的调用比与 `2.6` 倍燃烧率，`/usage` 里没有逐项行）、**身份层**（条款第 6 条逐字点名第三方软件，官方 FAQ 逐字点名 Claude Code、OpenClaw、OpenCode）。判定它是范式波而不是「某厂商一个 bug 新闻」的依据只有一条：**当事厂商之外的五类互不隶属主体已经在按新算法定自己的账**——个人复现者、企业侧复现者、受害开发者与第三方 harness 仓库、独立开发者公开信与指南作者、以及一家做了反向动作的对侧厂商。

口径先立在这里，全文一个标签都不许丢。厂商的两句定价口径出自 issue 回复，属**自述**；`4` 倍这个倍数**厂商从未书面公布**，`exactly 4.00×`、`~4×`、`2.61×`、`about 4.0×` 全是用户实测或第三方换算；`#1886` 的 `2.6×`、`59%`、`39.6%`、`100% false-positive` **全部是用户从自家本地日志统计的自报数据，厂商至今零回应**，不能当成已证实的厂商行为；`antigravity.google/terms` 与 `/docs/faq` 两处厂商页逐字均为 HTML 加工过的**弯引号**（撇号也带弯形），照抄并就地标注；封号线的一手源是 Twitter 状态 `2126864616538165581`，本次 `curl` 返回 `rc=35`（TLS 不可达），一律**社区口径**。另有一句要提前钉住：**封号线与 `4` 倍线不是同一件事**，当事人本人在后续更新里已经推翻了自己最初的归因。

![封面：三件实物对应的三层与本期热度形态；数据实测 2026-11-30 GMT+8]({{ site.baseurl }}/assets/images/paradigm-radar-custom-agent-quota-shell.svg)

## 为什么这个话题重要

你如果每个月给某个 AI 订阅付钱，你默认三件事：价格表写在套餐页上；同一件事不管在哪个界面里做，扣的是同一个额度；账号被封顶多是这个产品不能用。这三条默认值在同一周里同时失效。

- **计价单位换轴**：厂商员工逐字写的是「Conversations run by a custom agent (`.agents/agents/*`, plugin agents, and their subagents) are billed as custom-agent requests, which draw quota at a higher rate than the default agent.」计费对象从「你买了什么套餐」变成「你用什么壳跑它」；
- **计量口径不可见**：`#1890` 评论区的 `ngmhhy1145147-cn` 逐字写「Four times the burn rate. No changelog. No warning before the request. No line item in /usage.」（说的是计价层，但三句在计量层同样成立——预审调用在 `/usage` 里同样没有独立行）；
- **违约后果换级**：条款纸面写的是停 Antigravity 和/或 Gemini CLI 账号（本期译），第三方指南的实践口径是「disable your entire Google Account」。

三条合起来改写的不是某个功能，而是订阅制的一条隐含契约：**额度是表具读出来的，而这套表具的换算规则、可见性、以及它的后果射程，都不在付钱的人手里。**

这也是它和上一期不是一件事的理由。`12-01` 那期[《Agent 访问权开始单独计价：入口、身份与价签同时换轴》][links-10]写的是 Workspace 数据访问面：agent 只能走厂商 MCP 或 CLI、OAuth 客户端要打标记、同一份数据按访问主体起账，两个日期都在未来、至今没人真为 agent 访问交过一分钱，那是一张**前瞻性价签**。本期写的是已经付了订阅费的人在同一周内被按壳多扣配额、并被整账号连坐——这是一张**回溯性的账单**。两期唯一的素材交集是 `50675069` 这个帖 id；本期对它的新增量是新的复测日期与一个新的矛盾位（见「对侧」一节）。与 `11-29` 简报 42 期[《一周两记配额重锤，用量账房成了新活计》][links-11]的分工也要说清：那期是消费侧自己搭代理层看住自己的 token，本期是厂商侧重算计量口径且不可见，一个向内省钱，一个向外被重算，方向相反。与上一期「agent 访问权单独计价」那期的分工则是一句话：那期写数据访问面的前瞻价签（本期不重引它的日期与字段），本期写已经付了订阅费的人拿到的一张回溯性账单（那期本站尚未上线，故站内链接先给已上线的上一期雷达《不可见干预的信任清算》——那期写模型能力被厂商动手脚，本期写表具与价签被动手脚——与简报 42 期）。

![一次调用在厂商侧的三条分岔：默认壳、自定义壳、后台安全预审；实测 2026-11-30]({{ site.baseurl }}/assets/images/paradigm-radar-quota-shell-three-forks.svg)

## 计价层拆解：一个 agent 名字值 4 倍配额

先把能逐字钉住的钉住。`github.com/google-antigravity/antigravity-cli/issues/1890`（GitHub API 实测 `2026-11-30`：`state closed`、`comments 47`、`updated 2026-11-30T03:43:31Z`，labels 逐字含 `bug`、`comp:billing/quota`、`regression issue`、`ACP`、`1.5.17`）。标题逐字：「[Bug]: agy acp --agent <custom-agent> consumes 4x Gemini quota per token in 1.5.17 vs 1.5.16」。提交人 `mascarenhas` 的正文逐字：

> Starting in `agy` **1.5.17**, running `agy acp --agent <custom-agent>` consumes **exactly 4.00× Gemini weekly and 5-hour quota per token** compared to **1.5.16** on the exact same custom agent, model, and prompt.

同一份正文还给了对照组：默认壳（不带 `--agent`）在 `1.5.16` 与 `1.5.17` 上每 token 消耗完全相同；复现用的 agent 定义逐字是 `name: notools-custom`、`tools: []`、`mainAgent: true subagent: false`——一个不带任何工具、单行 prompt 的 agent。也就是说，变量只有一个：请求上挂的 agent 名字。

厂商员工 `yaoshengzhe`（`2026-11-27T21:40:52Z`）的回复是本期的关键句（**自述，一手**）：

> This is intentional, not a regression.

同一条回复的完整版本逐字是：「Conversations run by a custom agent (`.agents/agents/*`, plugin agents, and their subagents) are billed as custom-agent requests, which draw quota at a higher rate than the default agent. The default agent and built-in agents are unchanged.」紧接着第二句给出了合规走法：「For the standard rate, run without `--agent` and put your instructions in rules (`AGENTS.md`/`GEMINI.md`) or skills.」

第二句比第一句更重要，因为它给出了一个功能对价：**想走标准费率，就别用厂商自己两个月前主推的那个功能。**这就是本期主轴，下一节单独展开。

`4` 倍这个数字要按口径拆开写。`exactly 4.00×` 是提交人的版本对照实测；复现者 `bgrablin` 在 `1.5.19` 无 ACP 路径上实测「~4×」；`wbkepler` 在无 ACP 的 headless 模式 `agy -p` 上实测「≈1.05×」——这条恰恰是反方实物，说明倍数和壳的形态绑在一起；`chenzhiwei199` 自建 `$3`/`$0.15`/`$15` 每百万 token 的加权对照表，换算出 `2.61×` 与 `about 4.0×`，同时逐字写了局限：「These are observations from different real tasks, not a controlled default-vs-custom replay. I can't identify the server-side rate of each request from my logs.」反方向也有一例：`aberoham` 在一个 **Gemini Enterprise Plus** 项目上交替跑六次，逐字写「I checked for the reported 4x difference on one Gemini Enterprise Plus project and didn't see it.」并补了机制细节——该项目把 Antigravity 额度以 `discoveryengine.googleapis.com/quota/ratev2/agentic_wtu_tier_enterprise_plus_pp_weekly_regional/net_usage` 导出到 Cloud Monitoring，「one unit is about $0.000002」，六次运行的响应全部记为「All six responses were logged as `quotaType: REGULAR_QUOTA`.」他也逐字承认局限：「The counter is pooled, so this is a small sample rather than an exact charge per request, and I can't say anything about consumer plans.」

所以本期成立的句子只有这一句：**消费侧多人复现出 `4` 倍量级、企业侧一例小样本未复现，两边都是用户自报，厂商没有倍数口径。**任何「所有计划都 4 倍」或「企业侧也没问题」的说法都越界。第三方换算里最刺的一句出自公开信作者转述的用户口径：「With a custom agent, every 1% of weekly quota went from ~$6 worth of usage to ~$1.」（作者 Anas Khan 的换算转述，不挂厂商名下）。

![Before 与 After：同一次调用在两个版本周期里的两种算法；实测 2026-11-30]({{ site.baseurl }}/assets/images/paradigm-radar-quota-shell-before-after.svg)

## 八月与十一月：同一家厂商的两段一手文本

本期最硬的实物不是任何一份第三方分析，而是厂商自己的两段文本，间隔约 `107` 天。

第一段：`antigravity.google/blog/introducing-custom-agents/`（实测 `http=200`，页内 JSON-LD 的 `datePublished` 逐字 `"2026-08-12T14:25:00.000Z"`，页标题逐字「Introducing custom agents | Google Antigravity Blog」）。厂商页弯引号，逐字照抄：

> Loading a massive, monolithic prompt containing all your coding guidelines, linters, and testing rules into every single chat turns into a token budget disaster.

紧接着：「Custom agents let you specify the subset of skills that are actually relevant for the specialization at hand.」八月，厂商把 custom agents 当作**避开 token 预算灾难**的卖点在卖。

第二段：`2026-11-27T21:40:52Z` 的 issue 回复，原始 ASCII 直引号，逐字照抄：「For the standard rate, run without `--agent` and put your instructions in rules (`AGENTS.md`/`GEMINI.md`) or skills.」十一月，厂商说**想要标准费率，就别用 `--agent`。**

把它拼成一句用户口径的是 `#1890` 里的 `hgd3470`（`2026-11-28T13:01:35Z`，他把这两段直接对贴）：「So the recommended path is now the token budget disaster, and the feature built to avoid it costs 4x. If this is intended, please at least put the multiplier in the release notes and the docs.」`yibol9768-alt`（`2026-11-28T22:21:08Z`）逐字：「**Zero disclosure:** Neither the 1.5.17 release notes, the custom agents documentation, nor `/usage` mentions a 4× quota multiplier.」

![八月博客与十一月 issue 回复对贴：同一家厂商、同一个功能；实测 2026-11-30]({{ site.baseurl }}/assets/images/paradigm-radar-quota-shell-august-vs-november.svg)

## 披露面：三处该写倍数的地方，全都写着别的事

「有没有预告」不是情绪问题，是可以 `grep` 的实物。本期把它跑成了四条命令。

`https://raw.githubusercontent.com/google-antigravity/antigravity-cli/main/CHANGELOG.md`（实测 `http=200`）：`1.5.17` 段只写鼠标选择、后台 shell 跟踪、`Orchestrator` 行、`/usage` 倒计时格式化、MCP OAuth `offline_access`、`agy update` 缩进、`401` token 刷新、`503` 续传、Enterprise 空钱包报错。对 `agentScript|custom_agent|agent_script|4x|4.00|multiplier` 全文 `grep`，只命中 `1` 行，且与计价无关，逐字是：「Added Vim numeric count multipliers so counts apply to operators, motions, and actions」——Vim 键位乘数。`custom agent` 在 CHANGELOG 的多条命中全是 bug 修复，例如「Fixed subagents failing to run when their custom agent's `name` contains a colon」，无一条提到计价。

`curl -sL "https://api.github.com/repos/google-antigravity/antigravity-cli/releases?per_page=20"`（实测 `2026-11-30`）：`1.5.17` published `2026-11-25T07:23:02Z`、`1.5.20` published `2026-11-29T03:17:42Z`；`1.5.17` 正文只讲鼠标光标定位与文本选择，`1.5.18` 只讲图片截断与插件加载修复，`1.5.19` 只讲 `agy conversations list/clean` 与 transcript mode；`1.5.17` 至 `1.5.20` 的 release body 对 `4×`、`quota`、`multiplier` **`grep` 零命中**。附带一个实物坑：`curl -sL .../releases/tag/v1.5.17` 返回 **`http=404`**（带 `-L` 确认不是跳转误判）——那个 tag 页不存在。

结论不是「厂商藏得深」，而是**厂商在自家两个公开披露面上确实一个字都没写**。剩下唯一一句关于价格的厂商逐字，就是那句 `a higher rate`。追问也没停：`#1890` 里有人要求公布确切倍数（「please publish the exact multiplier」），到 `2026-11-30` 发稿仍未获回答。

![披露面：CHANGELOG、Releases、/usage、文档四处对倍数的 grep 命中情况；实测 2026-11-30]({{ site.baseurl }}/assets/images/paradigm-radar-quota-shell-disclosure-surface.svg)

独立开发者 Anas Khan 在公开信（`labs.anaskhan.me/open-letter/`，实测 `rc=0/http=200`）里给出了二进制层的定位，以下全部**挂作者名下**：「Then Google wrapped it in a closed binary, a silent 4x quota hike, contradictory rules on third-party tools, and lockouts for the people who pay for it.」以及「In any custom agent conversation, it copies every request tagged `agent` and resends it tagged `custom_agent`」、「The 4x rate is applied on Google's servers and is not visible in the client.」他的三项诉求逐字：「Ship Neon to every paid Pro account, announce quota changes before they bill, and tell Pro users where they stand on sanctioned third-party access.」——本期的可证伪面也在这里：诉求二（先公布再生效）是任何一家厂商今天就能做到、且做了就能被 `grep` 出来的事。

## 计量层：后台安全预审是另一块看不见的表具

`#1886`（实测 `state open`、`comments 23`、`updated 2026-11-30T04:18:09Z`）是与计价层**正交**的第二件事：默认壳的后台安全预审把流量吃掉一块。标题逐字：「[Bug]: agy CLI: when the background safety pre-check hits HTTP 429, every tool call is re-reviewed by a larger model and silently drains the plan's 5-hour and weekly quota (about 2.6x normal burn rate)」。正文逐字：「Switching `--mode` (default, accept-edits, auto) or omitting the flag did not change the number of monitor calls in a controlled test (3 runs per setting, identical counts).」

评论区是本期密度最高的一组自报数据（`23` 条里多数明确标注 default agent、无 `--agent`、`agentScript=false`、与 `#1890` 无关、零 `429`）：

- `telemetrya2018-dotcom`（`2026-11-29T17:55:30Z`，Windows 11 x64，`antigravity-cli 1.5.20`，付费 Google AI Ultra）逐字：「**`96`** main `streamGenerateContent` calls」/「**`433`** `sir_flash_lite` background safety pre-checks」。
- `dzshzx`（`2026-11-29T07:38:19Z`，Linux WSL2，`179` 份本地日志）逐字：「20,146 `streamGenerateContent` requests in total. 11,981 of them were `sir_flash_lite` calls (59%) and 1,947 were `severe_internal_risks_agy` calls on `gemini-4-hydrogen-sonar`」。
- `pellorao-agent`（`2026-11-29T07:43:07Z`，`1853` 份日志 / `94 MB`）逐字：「**Total `streamGenerateContent` calls**: `53,914`」；「**Stage 1 (`agy_tool_safety`)**: `23,635 / 59,694` triggered (`39.6%` — `unquoted_shell_operators`: 11,106, `unsupported_tool`: 8,098, `unknown_command`: 3,469)」。
- `acrot0`（`2026-11-29T06:04:08Z`）逐字：「the background safety monitor is generating nearly half of all `streamGenerateContent` traffic and burning user quota on **100% false-positive Stage 3 escalations**」。
- `JosssphZhou`（`2026-11-26T07:00:41Z`）逐字：「**The 429 window looks fixed, not rolling.** Both `sir_flash_lite` 429 episodes we saw reset exactly 5 hours apart, at the same minute and second」。
- `AnhDuck`（`2026-11-26T10:56:07Z`）逐字：「Seeing something very similar on Google AI Pro (Windows, Antigravity ACP server), but **without any 429s**.」
- `yonghu996`（`2026-11-29T07:44:28Z`）标题逐字：「**Strong Protest: Background safety audits are platform-side security requirements — stop burning paying subscribers’ quota**」（本期译：强烈抗议，后台安全审计是平台侧安全需求，请停止燃烧付费订阅者的配额），并逐项列出三级监控链 `agy_tool_safety` -> `sir_flash_lite` -> `severe_internal_risks_agy`。

`#1890` 的评论区里还有人对这条链本身追问过：`nhinck3`（comment `50687189`）逐字第一段「Can anyone find anything other than this comment that states that this is the case?」与第二段「*The case that using custom agents burns 4x quota, I can't find reference to any documentation that states this.」（原帖为两段，第二段行首的星号照抄）这个追问是对的，而 `#1886` 的答案是：**没有任何文档，只有几千份互不相识的本地日志。**

社区还顺手做了一块表具：`18035613545` 在 `#1886`（`2026-11-28T11:22:55Z`）推荐自己写的只读插件（`github.com/18035613545/antigravity-safety-monitor-watch`），逐字：「I built a small **strictly read-only** Antigravity plugin to surface background safety-monitor overhead in real time」、功能逐字「**Zero-token inline anomaly alerts** (`PostInvocation` hook): incrementally parses local `language_server.log`」。`aberoham` 也在 `#1890` 自述自己的规避做法「my Claude Code plugin runs agy without `--agent`」。

**本节边界**：`2.6×`、`59%`、`39.6%`、`100%` 全部是各自本地日志统计，无可验证工具链、无厂商确认，本期成立的只有一句：多个独立账号、跨 Windows 与 Linux、几千份日志里看到同一个形状；已证实的厂商行为这一说法不成立。

![计量层：主调用与后台预审调用的份数与占比，全部为用户自报；实测 2026-11-30]({{ site.baseurl }}/assets/images/paradigm-radar-quota-shell-meter-blackbox.svg)

## 身份层：条款第 6 条与一个整账号

厂商把「用哪些工具」写进了条款。`antigravity.google/terms`（实测 `http=200`；厂商页为弯引号，以下为逐字）：

> You must not abuse, harm, interfere with, or disrupt the Service. This includes, but is not limited to, using the Service in connection with products not provided by us. Using third party software, tools, or services to access the Service (e.g. using OpenClaw with Antigravity OAuth) is a breach of this Agreement. Such actions may be grounds for suspension or termination of your Antigravity and/or Gemini CLI accounts.

注意三个细节：厂商**逐字点名**了第三方软件；书面后果的边界是「Antigravity 和/或 Gemini CLI 账号（本期译）」；用词是 `may`。另两句同页逐字标为厂商弯引号：「This includes, but is not limited to, using the Service in connection with products not provided by us.」与「Using third party software, tools, or services to access the Service (e.g. using OpenClaw with Antigravity OAuth) is a breach of this Agreement.」。`antigravity.google/docs/faq`（实测 `http=200`；`antigravity.google/faq` 实测 `http=404`）把口径说得更细，问答标题逐字：「Why can’t I use third-party software (such as Claude Code, OpenClaw, or OpenCode) with my Antigravity login?」答案逐字：「Using third-party software, tools, or services to access Antigravity is a violation of our … and severely degrades the experience for legitimate product users. Such actions can result in suspension or termination of your account. To use a third-party coding agent with Gemini, we recommend using a Gemini Enterprise or Google AI Studio API key.」另一条问答标题逐字：「Can I use Antigravity CLI headless mode in third-party coding agents or automate account switching?」配套逐字：「Antigravity CLI headless mode … inside third-party coding agents or applications, or automating account rotation, is not supported under consumer plans.」**厂商自述的合规出路只有两条，两条都不是消费者订阅价格。**

实践口径由第三方指南作者 Flavio Copes 写下（`flaviocopes.com/google-ai-account-bans/`，实测 `http=200`，本期为本期「纸面 vs 实践」的定义句；该页撇号逐字带弯形，照抄）：「On paper, an Antigravity violation should only stop you from using Antigravity and Gemini CLI. In practice, Google’s broader automated anti-abuse systems can still disable your entire Google Account if they think you’re doing something suspicious, like using multiple accounts or using a bot. You’ll be locked out of everything until you get an appeal.」同页另一句解释了这波执法的来源（第三方判断，撇号同上）：「Most of the enforcement wave around Antigravity started because developers connected third-party harnesses, proxies, and automated account switchers to Google’s backend using Antigravity OAuth tokens.」

被连坐的是什么？Gmail、Drive、Photos，以及所有用 Sign in with Google 登录的第三方站点。一手遭遇（`50686688` 串内，comment `50689095`，oliwarner；该帖为弯撇号，逐字照抄）逐字：「I asked Gemini to clean up a pixelated technical diagram of my grandmother’s 1950s air pistol … A couple of hours later I got an email: "Your account has been used in a way that violates Google's policies". Needless to say I'm not risking my Google account of some 20 years.」另一手（comment `50694357`，frenchtoast8）逐字第一段「My Gmail account was literally banned yesterday for seemingly no reason.」与第二段「I created this account when invites were required, so it is at least 20 years old.」（原帖为两个段落）`casey2`（comment `50690101`）逐字：「Former antigravity user, This happened to me 4 months ago "bot activity".」

第三方 harness 仓库这一侧有 GitHub 一手报告。`pingdotgg/t3code`（GitHub API 实测 `2026-11-30`：星数 `84141`、`created 2026-02-08T23:46:22Z`、`pushed 2026-11-30T03:52:45Z`；注意仓库已改名，`t3dotgg/t3code` 实测 `http=404`）本周收到两份停用报告。`#40713`（`closed`，`comments 6`）标题逐字：「[Bug]: Antigravity account suspended for "violation of Terms of Service" during T3 delegation — is the T3 Antigravity driver an allowed client?」正文逐字：「A Claude agent in a T3 thread delegated a review task to the Antigravity provider (`delegate_task`, `providerInstanceId: "antigravity"`, model `gemini-4-neon`, `thought_level: high`). A one-line test through the same route had succeeded minutes earlier.」`#41536` 更狠，正文逐字：「This report has no proxy and no earlier use: the account was suspended on its very first Antigravity prompt」。一个 一周里，这个星数已破 `8.4` 万星的仓库收到两份「首条 prompt 就 403」——这就是第三方 harness 生态在本期条款口径下的可行性证据。

![爆炸半径：条款纸面边界与社区实践口径对照；实测 2026-11-30]({{ site.baseurl }}/assets/images/paradigm-radar-quota-shell-blast-radius.svg)

**归因必须在这里收住。**封号线的一手源（Twitter 状态 `2126864616538165581`）本次 `rc=35` 不可达，`50688087`（ketzu）在帖内独立提醒逐字：「Unfortunately this doesn't seem to link to anything actually showing what happened, as the linked tweet is hypothesising about the problems of gemini with Google accounts.」当事人本人 `kumarm`（comment `50689149`）的后续更新逐字：「The combination of these two things tripped a few fraud signals and understandably disabled the account.」与「To be clear, this was not directly related to my usage of the Antigravity products. Using antigravity with your google account is perfectly safe.」厂商侧同口径由公开信作者转述（二手）：`Varun Mohan ( @_mohansolo ) , who builds Antigravity at Google DeepMind, quoted Noah's post to confirm: Just to make clear what happened here: the account ban was related to account inactivity and trial activation after a long time and not Antigravity usage.`（作者转述，非一手，不挂厂商逐字名下。）

所以本期**不把封号线与 `4` 倍线归因为同一事**。二者只在同一个帖里被社区接成一条线：`edot`（comment `50688812`）逐字：「That's the thing - no one knows what counts as adventurous. Maybe instead of charging 4x tokens for using a different agent, they instead ban your account and say you're trying to abuse the subscription and therefore they don't want to do business with you.」`kumarm` 那句「perfectly safe」本身也被反驳：`baobabKoodaa`（comment `50690636`）逐字：「You have first-hand experience of how Google's automated systems sometimes ban innocent users, and you're here telling people it's "perfectly safe" to use antigravity with their google account? What makes you think that?」`crossroadsguy`（comment `50690353`）先引用「Using antigravity with your google account is perfectly safe.」再逐字：「That's one of the weakest (and in fact unsafe) things to say about Google. I mean for heaven's sake it's google!」

## 对侧：有一家厂商明确停在原地

同类问题上，另一家厂商的页面至今写着「没变」。`support.claude.com/en/articles/15036540`（实测 `rc=0/http=200`，页标题逐字「Use the Claude Agent SDK with your Claude plan | Claude Help Center」，页内日期 October 30, 2026；页内为弯撇号，逐字照抄）：

> Update June 15, 2026: We've paused the previously-announced changes to Claude Agent SDK usage. For now, nothing has changed: Claude Agent SDK, claude -p, and third-party app usage still draw from your subscription limits.

同页另一条更新逐字：「Update October 7, 2026: Claude Max, Ultra, and Team plans now include monthly API credits. … Nothing changes for your plan: when you're signed in with your Claude plan, the Claude Agent SDK and claude -p still draw from your subscription limits.」（两条均为厂商自述。）这条实物在本期的用法要说准：**它是「同类问题未跟进」的反证，不是对本期的背书**——它的存在证明「按壳重计价」不是行业必然，一家厂商在同一个岔路口选择了停在原地。

与本期主轴相连的还有那条两期共享的 `50675069`：Google 官方 AI 套餐接入第三方 harness Pi 的 PR（`earendil-works/pi#12614`）到 `2026-11-30` 实测仍为 `state open`、`merged False`、`merged_at null`、`comments 45`、`commits 13`、`updated 2026-11-29T19:03:28Z`——**尚未合并**。于是本期这个矛盾位成立：一边把自家订阅按壳重算、把第三方壳写进违约条款，一边把同一套订阅往外部 harness 接的 PR 仍未合并。这条帖在 `12-01` 那期已作为「对侧厂商动作」使用过，本期不重引那两期的任何素材，只保留新的复测状态与新的矛盾位。

## 反方观点与边界条件

本期反方密度很高，四组都得引。

**「token 就是 token」 vs 「补贴从来有条件」。**`saagarjha`（comment `50687081`，原帖为弯撇号）逐字第一段「Tokens are tokens.」与第二段「I really hate how various providers have created a super confusing matrix of situations where some requests get billed at a subsidized rate but if you do something else slightly different then suddenly it’s not eligible. It’s even worse when this changes silently every other week :/」（原帖为弯撇号，两段）`verdverm`（comment `50690961`）逐字：「Net neutrality seems like prior art here, or imagine your mobile data plan charged different rates based on which app you are using.」对向三句：`BoorishBears`（comment `50687137`）逐字：「It's not about "slightly different" either, it's about "you're not using the product". ACP turns the product into a glorified proxy for another product that usually competes with their own.」`jeroenhd`（comment `50687162`）逐字：「"Tokens are tokens" doesn't work with subsidized tokens. They're subsidized to ensure users are locked into workflows, preferably ones that work best on the subsidizer's platform.」`otterley`（comment `50691105`）逐字：「What is the bad business practice here? Offering a model-use discount when a customer uses a particular agent with it?」同组两句：`joshuamorton`（comment `50691878`）逐字第二段「Codex, agy, and cc all provide discounted tokens to consumers, assuming you use them in the ways the companies expect.」；`trvz`（comment `50687157`）逐字「Tokens are tokens, but they get consumed at different rates. When the monetary amount paid is fixed it makes sense to adjust the amount of tokens for different behaviours.」本期不裁决这一组：厂商有权给折扣设条件，但它有没有在 minor 版本里静默改条件、且不写在任何披露面上，是另一件可查的事，而本期已经查了。

**替代解释：这不是价格，是流量整形或缓存。**`danpalmer`（comment `50692961`）逐字第一段：「I suspect this is an optimisation issue. The built-in agent will likely be optimised for caching, whereas the custom agents may not be.」`fedupnow` 给了两条同主题评论，本期按评论归属拆开引用：`50688389` 逐字「Because everyone bandwagon jumped last week when neon starting getting viral and now they're shaping traffic.」；`50689743` 逐字「And by shaping traffic, I mean they drain limits faster because they have to distribute limits across a larger pool of active users.」与「Gemini\'s/agy (and most subscription models) weekly limits fluctuate based on demand/capacity.」要证据的两句也留着：`edot`（comment `50692328`）逐字「Is this documented or at least demonstrated anywhere? Not doubting you, I just want to see evidence for this so I can spread the word if true.」；`nhinck3`（comment `50687189`）见上一节。**这组假说的代价要写清**：它同样无法解释为什么默认壳与自定义壳在同一 prompt 上燃烧率相差 `4` 倍而 CHANGELOG 零命中，但它确实构成本期不能忽略的替代解释，且 `#1890` 提交人的对照并非服务端受控重放。

**对封号指控本身的反方。**`antonvs` 两条同层引用：comment `50694596` 逐字第一段「Google bans tens of millions of accounts every year, due only to disallowed Youtube or Ads activity.」与第二段末句「People upset at the blast radius of the risk are exaggerating it.」；comment `50688277`（原帖为弯撇号，楼层带引用块）逐字「> there are countless first-hand verifiable claims of people randomly getting locked out of their accounts and banned.」第二段逐字「Keep in mind they have literally billions of users.」与末段逐字：If such banning were a frequent event, we’d be drowning in reports of it.'——同帖还有 `andai`（comment `50688485`）逐字：「Heard from several folks who got banned from Gemini during the OpenClaw craze … they said that they kept their GMail and YouTube working fine on the same Google account that got banned from Gemini.」——**这条直接反指「爆炸半径」被夸大**，与前面 Copes 的实践口径并存于同一周。`ketzu`（`50688087`）关于一手源的提醒也一并保留（逐字见上一节）。分母之争没有被任何一方解决。

**九条边界条件**：

1. **`4` 倍不是厂商公布数字。**厂商逐字只写 `a higher rate`，倍数只有第三方数字；`exactly 4.00×` 为提交人实测，`~4×` 为复现者实测，企业侧一例未复现且自评样本太小。
2. **`#1886` 全部是自报，厂商零回应。**`2.6×`、`100% false-positive`、`59%`、`39.6%` 不能作为厂商行为引用，评论区无 Google 员工发言。
3. **封号线一手源不可达。**Twitter 状态 `2126864616538165581` 本次 `rc=35`，封号截图与厂商个案回应本次均未获取，一律社区口径。
4. **当事人本人推翻了自己的归因。**`50689149` 逐字「this was not directly related to my usage of the Antigravity products」；封号线与 `4` 倍线并不成一条因果。
5. **「`12` 月 `2` 日公布新政策」是传闻。**`Iolaum`（comment `50687437`）逐字：「Presumably there will be an announcement at Dec 2 so we ll have to wait to see what the new policy will be.」与「I m hoping for allowing the subscription to be used from OpenClaw.」；`xaviervn`（comment `50687564`）逐字：「I was looking forward to this also, but this 4x usage thing coming few days before this rumored policy change... Seems like bait-and-switch.」无任何厂商页可对应，本期只作可证伪观察点。
6. **对封号本身的另一组一手与反方口径并存。**`croes`（comment `50694421`）逐字：「Hard to say because they won’t tell you.」与「My account was banned and I did nothing else as getting and reading emails on it. One day ok, next day banned, appealed, nothing.」`trollbridge`（comment `50690103`，原帖为弯撇号）从企业侧说同一件事：「The problem is nobody has any idea what earns a ban, and people like myself don’t exactly want to learn by trial and error.」与「Particularly when I’m associated with enterprise accounts at multiple clients + we have a family account.」`doginasuit`（comment `50694562`）则提醒方向相反的那条线索尚未证实：「At least one comment from that thread suggested it is already the case that a ban from gemini doesn\'t carry over to other services.」
7. **治理提案里有一条不能当方案引用。**`logicallee`（comment `50688901`）逐字：「We've just passed a law against this, available here:」后接链接段「https://stateofutopia.com/laws/4/law4」——该站点自述为「State of Utopia is an online AI-governed sovereign digital nation」，本期只作社区情绪样本。可认真引用的两条是：`varispeed`（comment `50694618`）逐字「Service provider like Google should be legally required to have human, accessible customer service.」，以及 `underlipton`（comment `50694612`）在同一子题下的通篇主张是：产品结构的捆绑让封号波及无关服务，因此治理层面应当看 antitrust（反垄断）——本期只取其主题、不逐字摘录该帖
8. **企业采购侧的自述动作。**`bwb`（comment `50689229`）逐字：「I bought a Workspace personal account purely to avoid having my digital life taken by Google as their support and system is so untrustworthy.」与「we are keeping two Google Cloud accounts in case they accidentally suspend or ban one of them at work.」——这是「拆账号」从论坛建议变成实际采购动作的一手自述，但它同样只是自述。
9. **热度不等于事实，本窗噪声极高。**同期另有高热事件与本机制无关；GitHub 同窗新建仓头部是一批量同名仿冒仓（实测 total_count `108`），本期不认领任何新建仓数据；外部中文检索渠道本次不可达，本期只说未发现同等深度的同类中文报道。

## 热度形态：厂商 0 分，复现者 621 分

把本期实测热度摆开（Hacker News 全树口径，逐条 `api/v1/items/<id>`，多轮复测于 `2026-11-30` GMT+8，末轮 `12:4x`）：

- 计价层 issue 帖 `50686688`：**`621` 分、全树 `297` 评论**（`11-29T10:46Z`）；漂移实录：`10:2x` 轮 `606/292`、`11:0x` 轮 `613/295`、发稿 `12:3x` 轮 `621/295`、`12:4x` 轮 `621/297`，仍在涨；
- 封号线帖 `50687973`：**`566` 分、全树 `360` 评论**（`11-29T14:01Z`）；漂移实录：`10:2x` 轮 `557/358`、发稿 `12:3x` 至 `12:4x` 轮 `566/360`；
- 迁移指南帖 `50693315`：**`378` 分、全树 `168` 评论**（`11-29T23:02Z`）；`10:2x` 轮 `266/123`、`11:4x` 轮 `343/158`、发稿 `12:3x` 轮 `373/163` 到 `377/166`、`12:4x` 轮 `378/168`，本期涨幅最大、发稿时仍在逐分钟跳的一条；
- 上线日复测同步（实测 `2026-12-02` `10:0x` GMT+8，全树口径）：计价层帖 `664/310`、封号线帖 `596/368`、迁移指南帖 `983/447`——涨得最猛的仍是迁移指南帖（`378` 到 `983`，约 1.9 天涨到 `2.6` 倍），热度继续长在自救需求上，本期形态判断不变。
- 对侧动作帖 `50675069`：`30` 分、全树 `6` 评论；
- **厂商自己的条款页与 FAQ 页：没有任何 HN 帖。**

同期窗口里 `50684745`（更早一发封号）`18` 分、全树 `12` 评（`11-29T03:32Z`）、`50688026`（第三方指南帖）`3` 分、全树 `2` 评（`11-29T14:07Z`）——本期的注意力全部集中在复现者与受害者身上。仓库侧两个星数：`google-antigravity/antigravity-cli` **`3293`**（`created 2026-05-13T17:38:00Z`、`pushed 2026-11-29T03:17:49Z`、forks `299`、open_issues `1361`；`10:2x` 轮 `3292`，发稿 `12:3x` 轮 `3293`）、`pingdotgg/t3code` **`84141`**（`10:2x` 轮 `84003`，发稿 `12:3x` 轮 `84141`；该仓星数在复测的几分钟内从 `84133` 一路跳到 `84141`，正文与图取末轮实测）。对照盘一句：同窗新建仓 total_count `108`，头部为仿冒仓盘，本期不认领。

这个形态与第 36 期（官方公告 `5` 分 / 事故帖 `271` 分）、第 37 期（机制披露 `59` 分 / 指控帖 `720` 分）、第 38 期（官方原帖 `1` 分 / 讨论串 `422` 分）同构：**叙事主导权不在厂商手里**。本期比前三期更进一步——厂商连一条公告或澄清帖都没有，它的口径是一条被用户追到 `47` 条评论的 bug 回复。而本期热度涨得最快的一条帖（`50693315`，从 `266` 到 `378`）讲的既不是计价也不是封号条款，而是被停之后怎么把依赖的 Google 服务换掉（该站页标题逐字为 bannedfromgoogle - Replace the Google services you depend on）：热度长在自救需求上。

![热度形态与生态侧实物：三条帖分数、两个仓库星数、厂商侧零热度；实测 2026-11-30]({{ site.baseurl }}/assets/images/paradigm-radar-quota-shell-heat-shape.svg)

## 总结与行动清单

这一期一句话讲完：**厂商把订阅额度的换算规则从「你买了什么」改成「你用什么壳跑它、挂哪个账号」，而这次改价的倍数没写在任何一个公开披露面上；同时条款把违约后果的射程从停产品扩到整账号——纸面用词是 `may`，实践只有社区证据。**三件实物分别是：`#1890` 的 `exactly 4.00×` 用户实测与厂商 `This is intentional, not a regression.`；`#1886` 的 `96` 对 `433` 调用比与 `59%` 占比（全为用户自报、厂商零回应）；条款第 6 条与 FAQ 的逐字点名与两条非消费者出路。本期与 `12-01` 那期的分工是一句话：那期写数据访问面的前瞻价签，本期写订阅壳的重计价与账号连坐。

**你现在可以做的**（六条全部今天能跑，数字口径自己留档）：

1. **对照你自己的 `/usage`**：同一段 prompt 在同一个模型上跑两遍，一遍 `agy acp` 不带 `--agent`，一遍 `agy acp --agent <你的 agent 名>`，把两边的额度消耗差记下来。这是 `#1890` 提交人的原始对照，`5` 分钟能跑完；跑之前先确认你所在计划的额度余量。
2. **数一数你后台的隐形调用**：`ls ~/.gemini/antigravity-cli/log/cli-*.log`，统计 `streamGenerateContent` 总量与其中 `sir_flash_lite` 的占比；若你的形态与 `dzshzx` 的 `59%` 接近，你就是 `#1886` 那条链上的又一个样本。不想自己数就用社区那把只读尺子（`antigravity-safety-monitor-watch`）。
3. **查你的壳有没有进高价桶**：确认你的自定义 agent 是不是通过 `--agent` 启用的，包括 `.agents/agents/*`、plugin agents 与它们的 subagent；厂商逐字给的走法是「run without `--agent` and put your instructions in rules (`AGENTS.md`/`GEMINI.md`) or skills」。这一步是纯配置问题，今天就能改。
4. **把 AI 用量从主身份里拆出来**：检查你的 AI 订阅挂在哪个 Google 账号上；`alt227`（comment `50689805`）的口径是「Why use your personal Gmail for a work Gemini subscription? Just make a dedicated google account for Gemini and you're good to go.」同时逐个清点哪些第三方站点用 Sign in with Google 登录（`djoldman`，comment `50688400`，列表项拆段逐字：「(new) Don't use google for any AI unless it's through their websites」、「Limit blast radius:」、「Never enable "Sign in with Google / Apple" as you'll lose access if your account is disabled」），并在换号之前先处理邮件域名可携性。
5. **保留你的申诉与合规路径**：欧盟用户有一条实测可复跑的路径，`Tenemo`（comment `50688443`）逐字：「I then complained under DSA, to their dedicated DSA address, as I live in the EU: unbanned almost right away, all fully restorable after all.」
6. **复热本期数字**：`curl -s "https://hn.algolia.com/api/v1/items/50686688"`（计价层）、`curl -s ".../items/50687973"`（封号线）、`curl -s ".../items/50693315"`（迁移指南）；全树评论数用 children 递归计数（`items` 响应体里没有 `num_comments` 字段），引用时「自述」「第三方换算」「社区口径」三个标签一个都不能丢。

**下期验证这五个口**（全部可复跑，且都能证伪本期）：`curl -sL https://raw.githubusercontent.com/google-antigravity/antigravity-cli/main/CHANGELOG.md | grep -niE "4x|4×|multiplier|custom agent.*quota"` 是否出现计价行（本期实测：`1.5.17` 至 `1.5.20` 零计价命中）；`releases?per_page=20` 里 `1.5.21+` 是否补写倍数；`/usage` 是否出现逐项乘数行；`antigravity.google/docs/faq` 的第三方 harness 口径是否改写（传闻中的 `12` 月 `2` 日政策即落在此处）；`#1886` 能否拿到厂商口径（实测 `open`、`23` 评、无员工回复），以及 `earendil-works/pi#12614` 能否从 `open` 走到合并——**当「按壳重计价」与「把订阅往外部 harness 接」同时摆在同一家厂商桌上时，这条轴还没走完。**

## References
- [HN 621 分：agy acp --agent 消耗 4x 配额的 issue #1890 讨论帖（抓取日 2026-11-30）][links-1]
- [google-antigravity/antigravity-cli issue #1890（closed，GitHub API 实测 2026-11-30）][links-2]
- [google-antigravity/antigravity-cli issue #1886（open，GitHub API 实测 2026-11-30）][links-3]
- [google-antigravity/antigravity-cli CHANGELOG.md（实测 http=200，2026-11-30）][links-4]
- [HN 566 分：Google account banned due to Gemini usage? 讨论帖（一手源 Twitter 状态本次 rc=35 不可达，抓取日 2026-11-30）][links-5]
- [HN 378 分：被停之后怎么换掉依赖的 Google 服务：迁移指南讨论帖（抓取日 2026-11-30）][links-6]
- [antigravity.google/terms：条款第 6 条（弯引号，厂商自述，实测 http=200，2026-11-30）][links-7]
- [antigravity.google/docs/faq：第三方软件与 headless 口径（弯引号，厂商自述，实测 http=200，2026-11-30）][links-8]
- [antigravity.google/blog/introducing-custom-agents/：2026-08-12 厂商博客（弯引号，实测 http=200，2026-11-30）][links-9]
- [站内：不可见干预的信任清算（第 37 期，写模型能力被厂商动手脚；本期写表具与价签被动手脚；第 38 期《Agent 访问权开始单独计价》实测本站尚未上线，故改链本期内链）][links-10]
- [站内：一周两记配额重锤，用量账房成了新活计（简报 42 期，消费侧网关）][links-11]
- [labs.anaskhan.me/open-letter/：独立开发者公开信与二进制定位（实测 http=200，2026-11-30）][links-12]
- [flaviocopes.com/google-ai-account-bans/：第三方账号停用指南（实测 http=200，2026-11-30）][links-13]
- [support.claude.com/en/articles/15036540：Claude Agent SDK 与订阅用量口径（June 15 与 October 7 更新，实测 http=200，2026-11-30）][links-14]
- [pingdotgg/t3code issue #40713 与 #41536（GitHub API 实测 2026-11-30）][links-15]
- [earendil-works/pi pull request #12614（state open、merged False，GitHub API 实测 2026-11-30）][links-16]


[links-1]: https://news.ycombinator.com/item?id=50686688
[links-2]: https://github.com/google-antigravity/antigravity-cli/issues/1890
[links-3]: https://github.com/google-antigravity/antigravity-cli/issues/1886
[links-4]: https://raw.githubusercontent.com/google-antigravity/antigravity-cli/main/CHANGELOG.md
[links-5]: https://news.ycombinator.com/item?id=50687973
[links-6]: https://news.ycombinator.com/item?id=50693315
[links-7]: https://antigravity.google/terms
[links-8]: https://antigravity.google/docs/faq
[links-9]: https://antigravity.google/blog/introducing-custom-agents/
[links-10]: {{ site.baseurl }}/paradigm-radar-invisible-intervention-trust-reckoning/
[links-11]: {{ site.baseurl }}/innovation-brief-usage-quota-gateway/
[links-12]: https://labs.anaskhan.me/open-letter/
[links-13]: https://flaviocopes.com/google-ai-account-bans/
[links-14]: https://support.claude.com/en/articles/15036540
[links-15]: https://github.com/pingdotgg/t3code/issues/40713
[links-16]: https://github.com/earendil-works/pi/pull/12614
