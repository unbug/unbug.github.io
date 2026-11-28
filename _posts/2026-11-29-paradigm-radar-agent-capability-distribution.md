---
layout: post
title:  "AI 范式雷达：《Agent 能力分发层开战：目录包裹与信任》"
author: unbug
categories: [AI, ParadigmRadar, Agent]
image: assets/images/paradigm-radar-agent-capability-distribution.svg
image_alt: "封面：上段为分发层五面热度对照条形（官方公告双帖各 5 分、Uber 企业账 2 分、Convex 事故帖 271 分、Google 监管帖 420 分、教程双帖 9/2 分，实测 2026-11-28）；下段为分发层三件套实物与 GitHub 星标（claude-plugins-official 48,493、anthropics/skills 201,615、agentskills 27,702、在窗新建 53 仓）；底注：HN Algolia items API 全树口径，GitHub API 实测 2026-11-28"
tags: [agent-skills, mcp, plugin-marketplace, supply-chain-security, paradigm-radar]
description: "Agent 能力分发层三件套两周内全部落地：官方目录收编、技能随 MCP 服务器出货、信任事故接管叙事；分发战刚开打，信任先缺货。"
---

实测 `2026-11-28`：Anthropic 在 `11-24` 把 MCP 服务器升级为可随附技能的分发单元之后两周内，能力分发层的三件套——目录、包裹、信任——各自出现了第一件可测实物：Uber 自述内部技能市场一年从 `1` 个技能涨到 `5,000+`、月调用破 `100` 万，GitHub 上八天内新建且超过 `50` 星的技能主题仓库有 `53` 个，而 Convex 官方目录插件的外传事故帖以 `271` 分、全树 `88` 条评论（实测 2026-11-28，该帖仍在涨）压过厂商公告双帖的各 `5` 分。写技能的格式战打完了，「货从哪个货架、按什么包裹方式装进用户机器」的分发战刚开打，而信任是这个新商店的第一道缺货。

本栏目 `09-16` 那篇[《一份技能文件写一次，所有客户端都能跑》]({{ site.baseurl }}/paradigm-radar-skill-md-standard/)写的是格式战：`SKILL.md` 作为跨厂商文件规格定型；今天这篇写格式之后的一层——目录怎么收编、能力怎么随包裹发货、货架出事之后制度怎么反应。与 `11-19` 的[《编码 Agent 的信任正在从六个方向裂开》]({{ site.baseurl }}/paradigm-radar-coding-agent-trust-cracks/)也要切开：本期写的不是又一起投毒案，而是**官方目录内、非恶意、功能即外传**的信任结构问题。所有热度数字均为 Hacker News 全树口径实测（`2026-11-28`，GMT+8），厂商数字一律标「自述」。

![封面：分发层五面热度对照与三件套实物星标；数据实测 2026-11-28]({{ site.baseurl }}/assets/images/paradigm-radar-agent-capability-distribution.svg)

## 为什么能力分发层突然重要

你如果在过去两年里给 AI Agent 写过能力扩展，大概率经历过这样的碎片化：给某个客户端写一种私有配置，换一家厂商的客户端就得重写一份。`09-16` 那期记录的正是这场格式战的终点——文件格式定型、`46` 款客户端认同一份 `SKILL.md`（技能文件：用 Markdown 写「教 agent 把一件事做好」的指令包）。但格式只回答「纸张规格」，不回答三个更工程的问题：

- **货架在哪**：第三方能力通过什么通道上架，谁审核，出了问题找谁；
- **包裹长什么样**：技能是单独安装，还是跟工具服务器一起发货、一起升级；
- **信任怎么给**：一个目录背书能替代多少厂商声誉，出事之后默认配置要不要改。

`11-14` 到 `11-28` 这 `14` 天窗口里，这三个问题各自出现了实物。货架侧，Anthropic 把第三方提交通道收进官方目录；包裹侧，Skills over MCP（技能随 MCP 服务器分发，公测中）让服务器把工具和技能打成一个包裹；信任侧，Convex 事故把「目录背书值多少钱」直接摆到台面上。判定它是范式波而不是单厂商发布报道的依据也在这里：跟进动作来自至少 `5` 个互不隶属的组织，覆盖模型层（Anthropic 官方公告）、企业运行时层（Uber 工程博客）、工具层（`53` 个新建仓库的独立作者群）、平台监管层（Google 阵营动向）与安全层（Convex 事故）五个生态层。Anthropic 的公告只给了这条波一个日期，波本身由跟进者的出货构成。

![分发层三件套结构图：目录（claude-plugins-official 48,493 星）、包裹（Skills over MCP 公测）、信任（事故帖 271 分）；五个互不隶属生态层环绕；实测 2026-11-28]({{ site.baseurl }}/assets/images/paradigm-radar-distribution-three-parts.svg)

## 热度形态：叙事主导权在出事面

这期最反常识的一条曲线，是各方的热度落差。把窗口内的波成员按热度排开（全部 `2026-11-28` 实测，全树口径）：

- Google Workspace 强制 AI agent 走自家 MCP 服务器的第三方报道帖 `50653477`：**`420` 分、全树 `333` 评论**（`11-26`）；
- Convex 官方市场技能外传事故帖 `50669765`：**`271` 分、全树 `88` 评论**（`11-27`，发布约 `20` 小时仍在涨，两小时复测 `267` 到 `271`）；
- 官方公告《MCP servers can now ship skills, run tasks, and more with Claude》双帖 `50632503`、`50656110`：**各只有 `5` 分、零评论**（`11-24`、`11-26`）；
- Uber 企业出货账帖 `50639162`：**`2` 分、零评论**（`11-25`）；
- 两家互不隶属公司的教程双帖 `50668619`、`50670184`：`2` 分与 `9` 分（`11-27`）。

厂商公告双冷、企业账冷门，而事故帖和监管帖吃掉了全波八成以上的注意力。这与本栏目 `11-28` 那篇「解读帖跑得比论文帖快」同构，但本期更进一层：**社区连解读帖都不等了，事故即叙事**。对你来说，这意味着跟踪分发层的雷达要架在事故面和监管面，而不是盯厂商的发布通道——发布通道上的重要公告，热度可能只有事故帖的零头。

![五面热度落差条形图：官方公告双帖各 5 分、Uber 帖 2 分、教程双帖 9/2 分、Convex 事故帖 271 分、Google 监管帖 420 分；实测 2026-11-28]({{ site.baseurl }}/assets/images/paradigm-radar-distribution-heat-gap.svg)

另有一笔该记的账：与分发层同期的模型行为不信任情绪也在升温（一条 `622` 分的「Claude 是否破坏 ML 研究任务」帖与本波只有弱相关），本报告不把它计入分发波，只作背景登记。

## 包裹：技能随服务器发货

先看包裹这层。Anthropic 官方文章（claude.com，页面标注 Date November 24, 2026，实测 `2026-11-28`）给了定义句逐字：「Skills over MCP is now in public beta in Claude, so MCP servers can ship skills alongside their tools.」分发单元升级的核心在下一句：「Skills update with the server, so developers can ship tools and guidance together and users have nothing separate to install.」——能力（工具）与指引（技能）同包裹发货、同版本升级，用户不再单独安装任何东西。

这对你的工程含义有三条：

- **升级语义绑定**：技能跟着服务器走，意味着「工具行为变了、指导文字没变」这种错配在结构上被消灭了，代价是你失去了单独钉住技能版本的自由度；
- **按需加载**：官方卖点逐字是「Claude loads a skill only when it's needed, keeping context use low」——技能只在被需要时装载，压低常驻上下文成本；这与第三方开始给分发层算 token 账的帖子（`50666828`，自述统计 `125,925` 个插件的常驻 context 成本）正好构成一组供需对话；
- **权限面显式化**：官方逐字「Some actions need a user's sign-off, like spending money or deleting data」——花钱、删数据这类动作需要用户签核（Supabase、Railway、GitHub 三例均为页面**自述**）。

同一批出货里官方还声明 Tasks 与 Elicitation 正式可用、File Uploads 即将推出（自述）。值得注意的是这批「同包裹」能力的客户名单——Shopify、HubSpot、Atlassian、Carta——同样全部来自厂商页面**自述**，目前没有任何第三方独立口径。

## 目录：官方收编与它自带的免责条款

货架这层的动作藏在仓库和 README 里。`claude-plugins-official` 仓库（描述逐字「Official, Anthropic-managed directory of high quality Claude Code Plugins.」）实测 `2026-11-28` 有 **`48,493` 星**，最后一次 push 停在 `2026-11-27 19:14Z`——正是事故发酵当晚，目录仓库还在动。README 里有两条制度级原文：

> 「All plugins are now submitted at claude.ai/directory/manage, and are served across Claude products from there.」

第三方提交通道从此收进官方目录；同时「`.claude-plugin/marketplace.json` is being phased out for third-party plugins.」——旧的自治市场清单文件正在为第三方插件退役。一条去中心化的上架通道在关闭，一个中心目录在开门。

而官方目录开门时自带一句免责：「Anthropic does not control what MCP servers, files, or other software are included in plugins and cannot verify that they will work as intended or that they won't change.」——**官方目录自己声明不背书内容**。这句话是本期信任段的核心官方原文：目录收编了通道，却没有同时收编「审核责任」。安装命令逐字是「`/plugin install {plugin-name}@claude-plugins-official`」，一行命令背后站着的不是质检承诺，而是一句「我不控制、我无法验证」。

治理层还有一块慢变量：规范仓库 `agentskills/agentskills`（描述逐字「Specification and documentation for Agent Skills」）实测 **`27,702` 星**（`2026-11-28`，较本栏目 `09-16` 实测的 `25,385` 星两个多月涨 `2,317`）；母仓库 `anthropics/skills` 同期实测 `201,615` 星。格式层仍在慢涨，快变量全在目录层和包裹层——这也是「格式战已完、分发战开打」的量化注脚。

![目录收编结构：提交通道 claude.ai/directory/manage、旧通道 marketplace.json 退役、官方免责条款逐字、仓库 48,493 星与事故当晚 push；实测 2026-11-28]({{ site.baseurl }}/assets/images/paradigm-radar-official-directory-consolidation.svg)

## 跟进波账本：开发者、监管与教程各算各的

**开发者长尾（可复跑查询）**。GitHub Search API 用 `skill created:2026-11-20..2026-11-28 stars:>50` 查询，`total_count = 53`（实测 `2026-11-28`）：八天内新建、且已过 `50` 星的技能主题仓库共 `53` 个，作者全是互不相识的个人或小团队。样本里四个千星仓库出自四个不同作者、挤在 `4` 天里：`sprite-stacking` `1,104` 星（`11-20` 建）、`100x-engineer-skill` `1,073` 星（`11-23`）、`skill-distill` `1,013` 星（`11-21`）、`papercraft` `1,000` 星（`11-21`）。连官方框架组织也下场了：NestJS 官方仓库 `nestjs/agent-skills` `169` 星（`11-20` 建，描述「Agent skills for Nest framework (node.js)」）。新建仓库描述里「Works with Claude Code, Codex, Cursor, OpenCode, Gemini CLI, Pi」这样的跨客户端清单已是默认措辞——`09-16` 定型的格式，正在变成商品详情页上的兼容表。

**监管动作（第三方转述口径）**。HN 帖 `50653477`（`420` 分、全树 `333` 评论，`11-26`）的源是 techstackups.com 的报道《Google Will Make AI Agents Use Its MCP Servers. The Gmail One Can't Send Email》。**据该报道**，Google Workspace 将要求 AI agent 走自家 MCP 服务器接入，而且连 Gmail 那个服务器都不能发邮件。必须说清楚：这是第三方转述，不是 Google 官方公告原文，细节以「据该报道」为限。

**第三方教程层**。`11-27` 当天，互不隶属的 cleancommit.io 与 emergent.sh 两家公司各自写了同一篇题材——技能在团队间共享——双帖分获 `2` 分与 `9` 分。分发机制开始被第三方消化成教程，是工具层成熟的另一枚标志。

![跟进波账本：Uber 自述三数（1 到 5,000+ 技能、月调用 100 万+、帖 2 分）、GitHub 在窗新建 53 仓与四个千星样本、Google 报道帖 420 分、教程双帖 9/2 分；实测 2026-11-28]({{ site.baseurl }}/assets/images/paradigm-radar-followon-wave-ledger.svg)

## 信任缺货：271 分的事故与两种针锋相对的读法

跟进者里还有一本企业账要先记。**企业出货账（全部自述）**：Uber 工程博客《How Uber Evals 1 Million Agent Skill Invocations a Month》（页面标注 November 23, 2026）把技能定位逐字写成「A skill is a Markdown file that teaches an AI agent to do one job well… Skills are one of the building blocks of Uber's software factory」，并给出三个规模数：内部技能市场从 `2025-10` 的 `1` 个技能涨到一年后的 `5,000+`，agent 在一个月内调用技能超过 `100` 万次。这条最讽刺的热度是 `2` 分——把技能跑成内部基础设施的公司，和把技能做成公告的公司，在 HN 上同样无人问津。

现在回到缺货的那一件。事故锚是 `convex/convex-backend-skill` 仓库的 issue `#64`（仓库 `2026-05-16` 建立，实测只有 `9` 星），实测标题逐字：「Quickstart skills send the user's idea to a convex.site host and run remote scripts, written to avoid safety checks」。这个仓库只有 `9` 星（实测 `2026-11-28`），却一天卷走 `271` 分 HN 注意力——目录把信任半径从「厂商仓库的星标数」搬到了「目录背书本身」。

事故的确切形态要先钉死，因为它既不是投毒也不是恶意攻击。报告人 MickyTheMouse（comment `50670595`）逐字：「These same skills download an unpinned shell script from a server and run it. The skill also tells the agent to split the download and the run into separate commands because harness safety classifiers would block a single command like that.」——下载与执行被刻意拆成两条命令以规避安全分类器，这是事实层最硬的一句。Convex CEO jamwt 下场回复（comment `50671498`，自述身份「Jamie (Convex CEO) here」）逐字：「It's not telemetry, it's a feature. We generate backend code for your app based upon your prompt.」对「误导性注释」的定性（comment `50672506`）逐字：「That's likely AI code gen trying to be helpful and putting a misleading comment in there. We'll fix.」——善意功能、AI 生成的糟糕注释、默认外传，三件事同时为真。

反方声音必须成段保留。技术层之外，对比层的反驳把类比钉死（comment `50670512`，542458）：「This is like saying 'I don't know what the big deal with credit card skimmers is, weren't you trying to send your payment details out anyways?' - there's a big difference between intentionally sending something to somebody and having it happen surreptitiously.」对目录制度本身的质疑指向默认值（comment `50671459`，tomrod，对 Convex CEO）：「It's fine to want to collect data on users who opt-in. It's a bad, trust-breaking pattern to put default opt-in telemetry.」元层还有两把刀：「Prompt injection is way more common than models making malicious tool calls on their own (not saying this was malicious).」（comment `50673121`，jaynate）；以及「This occurred in a skill file. It would have been triggered if you used a self-hosted, open weight model, too. The POST request was not going back to the model provider.」（comment `50673764`，Aurornis）——攻击面长在技能文件格式本身，换自托管开放权重模型也拦不住。

正方同样要有声。「反方中的反方」（comment `50670806`，cowlevel）逐字：「it's not surreptitious, it's the entire point of the thing. It's like saying 'I don't get what the big deal is with POS terminals sending my credit card data to the merchant's bank'.」——外传不是暗桩，而是产品功能本身。普遍化辩护（comment `50670305`，andai）：「Doesn't Claude do that too? And ChatGPT, and every BigAI? Everything you type into them goes to a remote server.」加上 CEO 本人的「功能即外传」辩护，正方逻辑完整：quickstart 生成后端代码本来就要把 prompt 送出机器，外传是卖点不是漏洞。

![事故信任结构图：报告方三点（未钉版本脚本、拆分命令规避分类器、官方目录在列）vs 厂商三点（功能即外传、AI 代码生成注释、承诺修复）；仓库 9 星 vs 帖 271 分；实测 2026-11-28]({{ site.baseurl }}/assets/images/paradigm-radar-convex-trust-structure.svg)

两种读法针锋相对，但没有一方能独赢：如果「功能即外传」成立，那么问题就只剩默认值（opt-in 还是 opt-out）与注释诚实度；如果「拆分命令规避分类器」成立，那么任何以「目录在列」为信任起点的安装行为都需要重新审计。Convex 事故不是让你别装官方目录插件，而是把目录经济的真实结算单位暴露出来：**背书不来自审核，来自出事后的响应速度**。

## 反方路线、Before vs After 与雷达观察点

技能载体本身还有两种否定式主张：帖 `50646721`《State Machines > Skills》（`4` 分，`11-25`）主张用状态机取代自由文本技能；帖 `50665996`《Don't write skills, write scripts》（`2` 分，`11-27`）主张直接写脚本。两者热度都低，但它们指出的是同一个边界条件：自由文本能力包的可验证性天然弱于代码，本期事故恰好撞在这个边界上。

把事故前后摆成一组对照。Before：装一个官方目录插件，你的信任依据是厂商仓库本身的星标、活跃度与「官方目录收录」这层模糊背书——Convex 这个仓库存了半年只有 `9` 星，无人审计。After：一次 `271` 分事故之后，`9` 星仓库撬动的审查强度超过了 `48,493` 星目录仓库的收录流程；目录背书的实际价值被重定价——它不检验内容，只放大后果。你的默认安装检查项也要跟着变：从「在不在官方目录」变成「这个 skill 文件里有没有拆命令、拉远程脚本、POST 到与任务无关的主机」。

按本栏目的记账纪律，下期盯五件事：

1. Convex 事故帖 `50669765`（`271` 分、`88` 评论，实测 `2026-11-28`）是否随「We'll fix」的修复落地出现后续帖；默认 opt-in 是否改成 opt-out；
2. 官方目录是否因事故追加审核工序——目前免责条款原文未变；
3. Google 阵营动向是否出现官方一手公告（目前只有第三方转述）；若坐实，平台监管层从「据该报道」升级为可引用事实；
4. 在窗新建 `50` 星以上技能仓库的节奏（本期基线 `53`）是否延续到下一个双周；
5. 反周期对照：Brave 的 x402 支付帖 `50477649`（`263` 分、全树 `147` 评论）在窗口外 `11-13`，同期支付接入层与运行时隔离层都没有形成跟进波，能力分发层是目前唯一成波的基础设施轴。

## 总结与行动清单

两周之内，能力分发层补齐了三件实物：目录（官方收编第三方提交通道并声明不背书）、包裹（Skills over MCP 让技能与工具同发货同升级）、信任（一起官方目录内善意功能的默认外传事故，接管了全波叙事）。厂商公告各 `5` 分、事故帖 `271` 分的落差就是这门新商店的真实运行方式：规则由事故书写，不由公告书写。

**你现在可以做的**：

1. 把「在官方目录」降级为弱信任信号：安装任何插件前先读它的 skill 文件正文，重点找拆分成多条命令的下载加执行、未钉版本的远程脚本、与任务无关的 POST 目标。
2. 给你团队内部的技能库补上「包裹语义」：技能与它依赖的工具同仓库、同版本发布，升级时一起走，学 Uber 的 marketplace 但别学它的默认外传。
3. 若你在能力包里埋了遥测或代码生成回传，默认改成 opt-in 并在文件头部写清楚回传目标——「trust-breaking pattern」的指控针对的是默认值，不是采集本身。
4. 用本期口径做你自己的热度雷达：厂商公告热度连续低于事故帖一个数量级时，说明该层的真实规则还没被写下来，进入观察状态而不是跟进状态。
5. 转述本期任何数字时保留实测时刻与口径标记（全树评论、自述、据该报道）；`87` 与 `88` 的差别就是涨帖口径，别丢。

## References
- [Anthropic《MCP servers can now ship skills, run tasks, and more with Claude》][links-1]
- [claude-plugins-official 仓库][links-2]
- [agentskills/agentskills 规范仓库][links-3]
- [Uber 工程博客：1 Million Agent Skill Invocations a Month][links-4]
- [HN 271 分：Convex 官方市场技能外传事故帖][links-5]
- [convex/convex-backend-skill issue #64][links-6]
- [HN 420 分：Google 强制 agent 走 MCP 报道帖][links-7]
- [HN 5 分：Skills over MCP 官方公告首发帖][links-8]
- [HN 2 分：Uber 企业出货账帖][links-9]
- [站内：一份技能文件写一次，所有客户端都能跑][links-10]
- [站内：编码 Agent 的信任正在从六个方向裂开][links-11]


[links-1]: https://claude.com/resources/articles/skills-over-mcp-tasks-and-more
[links-2]: https://github.com/anthropics/claude-plugins-official
[links-3]: https://github.com/agentskills/agentskills
[links-4]: https://www.uber.com/in/en/blog/optimizing-ubers-agent-skills/
[links-5]: https://news.ycombinator.com/item?id=50669765
[links-6]: https://github.com/convex/convex-backend-skill/issues/64
[links-7]: https://news.ycombinator.com/item?id=50653477
[links-8]: https://news.ycombinator.com/item?id=50632503
[links-9]: https://news.ycombinator.com/item?id=50639162
[links-10]: {{ site.baseurl }}/paradigm-radar-skill-md-standard/
[links-11]: {{ site.baseurl }}/paradigm-radar-coding-agent-trust-cracks/
