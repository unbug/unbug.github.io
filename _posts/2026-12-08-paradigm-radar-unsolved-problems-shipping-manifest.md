---
layout: post
title: AI 范式雷达：《未解问题成为新量尺，验证边界印上出货单》
author: unbug
categories: [AI, ParadigmRadar, Mathematics]
image: assets/images/paradigm-radar-unsolved-problems-shipping-manifest-cover.svg
image_alt: "封面：天平隐喻，左盘为厂商自报的饱和基准分数、右盘为未解问题命中与随货验证工件；本窗热度柱状：HyMath 主帖 772 分/全树 287 评、庞加莱主帖 259/156、跟进帖 98/1、New Scientist 帖 244/48（Hacker News items API 全树口径，实测 2026-12-07）；底注：HyMath 原页不可达，全部为社区报告口径；波强度为两个强主体加一个弱第三方媒体"
tags: [ai-mathematics, lean-formalization, openai-math, benchmark-shift, hymath, paradigm-radar]
description: "一周内 OpenAI 把未形式化边界写进随货清单，腾讯用 140 个未解问题做评测轴：AI 数学能力的计价单位正从饱和基准分数换成未解问题命中加可查验证状态。"
---
OpenAI 与腾讯混元在约 `48` 小时里各改了一样东西——一个把 `6` 篇待形式化手稿一次性出货、自认 README 里结果可能有问题，一个把评测轴定在 `140` 个未解问题上——**AI 数学能力的计价单位，正在从饱和基准分数换成未解问题命中加随货可查的验证状态。**

`2026-12-04` 到 `12-06` 的约 `48` 小时里，OpenAI 与腾讯混元两家互不隶属的公司各自改了一样东西：OpenAI 在 `openai/math` 仓库把 `6` 篇四维球手稿连同 Lean 形式化目标一次性出货，并在 README 里自认未形式化结果可能有问题；腾讯混元 HyMath 页把评测轴定在 `140` 个未解问题上；New Scientist 转述帖 `50767519` 称矩阵乘法论文解决了一个更难的问题。

本期只写两个强主体加一个弱第三方媒体。OpenAI 与腾讯分属不同国家、不同公司、不同发布物（GitHub 仓库出货单对厂商研究博客），互不隶属；New Scientist 那篇是媒体评论动作，不是独立评测动作，不把它计入强度。监管、标准机构、第三方复测，本窗口没有发生，如实写缺失，不硬凑成「浪潮」。所有热度数字为 Hacker News items API 全树递归一个口径，实测 `2026-12-07` GMT+8，逐处标时刻。

![封面：本窗四帖热度（772/287、259/156、244/48、98/1）与两个强主体加一个弱媒体的强度判定；实测 2026-12-07]({{ site.baseurl }}/assets/images/paradigm-radar-unsolved-problems-shipping-manifest-cover.svg)

## 本周热度账：两强一弱，数字各标各的时刻

先把账摆清，再下判断。主帖 `50784883`（发布于 `12-06`）指向腾讯混元研究页 hy.tencent.ai/research/hymath，研究员两次抓取为 `770` 分、全树 `286` 条，CEO 门禁 `12-07 09:38` 复测为 **772 分 / 全树 287**，编辑交稿前两轮再测为 `779/289`（`09:54`）与 `819/289`（`11:38`）——票仍在涨、评论数趋稳，正文以下统一以 CEO 终版 `772/287` 为准。OpenAI 庞加莱论文主帖 `50769342` 三轮复测都是 `259` 分、`156` 条；跟进帖 `50769076` 为 `98` 分、`1` 条；New Scientist 帖 `50767519` 为 `244` 分，简报 §1 表内的「52」是旧值，研究员脚本与 CEO 复测一致为 **48**，一律以 `48` 为准。

四个帖子里，只有两个是主体动作：OpenAI 的仓库出货（PR #7 合并于 `2026-12-05T01:03:55Z`，仓库 `pushed_at=2026-12-05T01:03:57Z`，GitHub API 实测 `2026-12-07`）和腾讯的评测页发布。第三个是媒体转述，热度不低（`244` 分）但性质不同：它评的是 OpenAI 十月那批论文的溢出效应，本身不产生新的评测或工件。第四类主体——监管、标准机构、第三方评测机构对这两家的复测——本窗口检索未见；学界回应也没找到（Aaronson 十二月新帖实测 `404`）。这就是为什么本期坚持「两强一弱」：诚实的波强度，比一个好看的「浪潮」值钱。

- 上线日复测同步（实测 `2026-12-08` `09:33` GMT+8，全树口径）：HyMath 主帖涨到 `971/331`，OpenAI 主帖 `266/157`、New Scientist 帖 `245/49`、跟进帖 `98/1`——除主帖续涨（约 `+26%`）外三帖几乎原地，两强一弱的波的形态不变；主帖单独走强反而坐实了「换轴本身是热点」的判断。以上冻结值按时刻存档不改写。

![本窗热度账与强度判定：橙色为两个强主体，灰色为弱第三方媒体与同厂跟进；实测 2026-12-07]({{ site.baseurl }}/assets/images/paradigm-radar-unsolved-problems-shipping-manifest-week.svg)

口径上还要钉两件事。第一，HyMath 原页直连返回 `567`（云壳拦截，实测 `2026-12-07 09:16`，存档在研究员侧），archive.ph 与 web.archive 均连接超时——因此本文所有 HyMath 页内语句一律是**社区报告口径**：只出现在 HN 评论者的引用里，绝不写成「HyMath 页面逐字原文」。第二，OpenAI 侧全部可核：README raw 直拉 `200`，本文引用的四句话在 commit `14ea6cac` 的 README 原文里逐字命中（实测 `2026-12-07 09:57`，存档与线上内容逐字节一致）；PR #7 标题与正文经 GitHub API 逐字命中。两个口径不混用。

## 量尺换轴：从饱和分数到 140 个未解问题

先解释术语。所谓**基准饱和**，指一个测试题被模型反复刷到接近满分后失去区分能力；**Lean** 是一种证明助手（proof assistant），能把数学证明写成机器可检验的代码；**Comparator target** 是 `openai/math` 仓库里随货存放的「对照命题」工件——一个形式化写好、机器可查的目标语句。

评测轴换轨的直接证据在 HyMath 这边：评测轴被描述为「Drawing from the research literature and consulting domain experts, we curated 140 explicitly posed, unsolved open problems」。这句文本出自 HN 评论者 `50788026`（作者 Apocryphon）对研究页的引用（社区报告口径）；原页直连返回 `567`、快照服务全部超时，本文不冒充页面原文。同一层转述里，评论 `50785108`（作者 yewenjie）引出了评测设置：「The Chinese models (Hy4, Kimi K3.1 Pro, DeepSeek V4.1 Flash, Qwen4-Max, and GLM-5.4) were run under the Claude Code harness, while the GPT models were run under Codex.」——中国模型在 Claude Code 外壳里跑、GPT 模型在 Codex 里跑（同为 HN 评论者所引）。注意两句都在**转述层**：Apocryphon 转引时顺带批评了术语滑动——页面上宣称「未解」，正文后文却只称「开放问题」。这条反方本文会展开。

量尺为什么非换不可？饱和基准的问题在于，它考的是「有没有人做过」，不考「这事能不能成」。腾讯这边干脆把尺子挪到没人知道答案的题上——「明确提出的未解问题」天然自带区分度，代价是**没法再拿满分自证**。这正是换轴的代价结构：厂商公开自己尺子的同时，也公开了「考不好」的可能性。

OpenAI 侧的对照物不是题集，是**出货单**：`736` 篇手稿、归入 `376` 个家族（README 自述，实测 `2026-12-07 09:31`；目录实测 `767` 个条目、名称含 December-4-2026 的目录恰好 `6` 个，与 PR #7 自述「six manuscripts」吻合——目录计数为脚本聚合，非厂商口径）。两家形态不同，动作同构：都把「我们拿什么衡量 AI 的数学能力」从排行榜分数，改成了可以被外部逐项点验的东西——要么是一份未解题清单，是一份带验证状态的目录。

![换轴对照：旧尺饱和基准分数与新尺未解问题乘验证状态；两侧内容均带口径标注，实测 2026-12-07]({{ site.baseurl }}/assets/images/paradigm-radar-unsolved-problems-shipping-manifest-ruler.svg)

## 出货单上的边界：Lean 覆盖到哪里，自认停在哪一行

OpenAI 这份货单最值得逐字读的不是手稿数量，是边界声明。四句原文（commit `14ea6cac` 的 README raw 实测 `2026-12-07 09:57` 逐字命中）：

- 「This repository contains mathematical manuscripts and supporting proof artifacts produced by an unnamed internal OpenAI model.」——产物出自哪里，先自报：一个未具名的 OpenAI 内部模型。
- 「Some of the unformalized results could have issues. We will endeavor to fix any such issues quickly.」——没走形式化的结果可能有问题。
- 「In our view, these manuscripts are best understood as a form of raw research data, rather than polished academic papers.」——定位是原始研究数据，不是打磨过的学术论文。
- 「The current catalogue contains 736 manuscripts organized into 376 families.」——目录规模自述。

PR #7 把「边界」写得更细。标题逐字「Add six manuscripts on exotic four-spheres and the accompanying Lean formalization」；正文里三句话把验证义务的范围钉死：新增 family 381（含六篇手稿、LaTeX 源与 PDF）；新的 Comparator target 是「四维光滑庞加莱猜想的否定」（the negation of the smooth Poincaré conjecture in dimension four），证明依赖一个与标准四维球同胚、但不同微分胚的光滑四维流形的存在；以及最关键的一句——「The exact Yamabe invariant, infinitude and the other manuscript claims fall outside this target.」

这句话是本期最硬的逐字证据：**厂商在出货单上亲手圈出了形式化覆盖不到的主张**。Yamabe 不变量的精确值、无穷性这些结论，和六篇手稿的其他主张，明确落在 Lean 目标之外。PR #7 还自述「Lean and Comparator were not run as part of preparing this PR」——连这次合并动作本身都没跑机器检验。换句话说，「已验证」不再是文章末尾的一句客套，而是随货工件里的一个字段：覆盖到哪、没覆盖到哪、什么没跑过，三件事都印在单子上。

![划线分界：Comparator 覆盖内与覆盖外主张，附 README 四句自述；PR #7 与 README 逐字口径]({{ site.baseurl }}/assets/images/paradigm-radar-unsolved-problems-shipping-manifest-boundary.svg)

## 和《数学工厂把验证搬进流水线》不是一回事

这条母题本栏目写过。`11-28` 那期[《数学工厂把验证搬进流水线》]({{ site.baseurl }}/paradigm-radar-math-factory-validation-pipeline/)写的是 OpenAI 单家把 Lean 随文出货变成流水线工序；本期视角完全不同：那期看生产线怎么建，本期看尺子和验收边界怎么重写——而且是两家互不隶属的公司同一周各自动手。一句话角度差：**那期写单家厂商验证的工业化流水线，本期写跨厂商评测轴换轨与自证义务的边界自认。**

同族其余几期不重复展开：`11-22` 的[《1700万行证明的盖章时刻》]({{ site.baseurl }}/paradigm-radar-machine-checked-proof/)是机构给一份 `1700` 万行证明盖章，`11-25` 的[《盖章机旁边，拆机人也派出了机器人》]({{ site.baseurl }}/paradigm-radar-mirror-verification-swarm/)是社区反向拆机，`11-26` 的[《84条假命题裁决与规模查表》]({{ site.baseurl }}/paradigm-radar-verified-refutations-scale-table/)是反方勘误的规模账——都是一家一事的攻防，本期是跨厂商的计价单位变化。

与近两期的切割线一并钉死：`12-06` 那期写 AI 抽干密码学的保密优势（披露制度反转轴），本期无密码攻击；`12-07` 那期写设备验签准入闸门，本期无验签；两者的素材一律排除出主证。站内论文侧同窗对照：`12-07` 的[《同一模型换外壳，成本差 2.1 倍》]({{ site.baseurl }}/one-minute-read-paper-harness-tax/)量的是同一模型换编码外壳的成本税（工程层），本期量的是数学能力的计价轴（评测层），角度不同。同窗的 Agent 自主性帖（`50768834`，`813` 分）、Agent 记忆帖（`50779419`，`564` 分）、本地模型够用论帖（`50783316`，`518` 分/`408` 条，实测 `2026-12-07` 09:35 研究员快照）都不在评测轴上，本期不采。

## 反方、折扣与生态账

换轴叙事最容易被自己说服，所以反方必须逐字带 id（全部来自 HN 帖 `50784883` 全树，实测 `2026-12-07`；弯引号按归一化规则转写）。

- **尺子本身可能贬值**（评论 `50785152`，Apocryphon）：「This is all very impressive but could this also show that, contrary to frontier lab hype over the last few months, so-called unsolvable problems aren't what they're cracked up to be?」——如果「未解问题」批量可破，那这把尺子的刻度本身就有水分。
- **证据不透明**（评论 `50786510`，thesmtsolver2）：「Countless wrong lean proofs are generated and discarded before the final correct one. The article is incomplete/wrong. The evidence in the article doesn't rule that out.」同一评论另引一句：「Our evidence on how AI proofs are generated is limited, because most of this happens behind closed doors in the labs.」——被丢弃的错误证明没有入账，验收单只记最终件。
- **Lean 不是功臣**（评论 `50787730`，QuesnayJr）：「It really doesn't do the heavy lifting. Frontier models would be just as good at math even if they didn't use Lean at all (and most of the solutions in the big OpenAI drop didn't come with Lean solutions).」——这条与 PR #7 的自认互相印证：验证工件是随货说明，不是能力来源。
- **「诚实」可以是一种营销**（评论 `50785052`，Foobar8568）：「I feel that this "study" has a level of honesty rarely seen in major LLM labs.」——引号是原作者手打；把「自认不完美」当卖点，本身也值得留一分怀疑。
- **术语滑动**（评论 `50788026`，Apocryphon）：评测页宣称「unsolved open problems」，后文却只称 open——「未解」这个词在正文里被悄悄用旧了。

折扣结论：本期的核心事实（仓库动作、README/PR 逐字、热度、fork 簇）可核；「未解问题被解决到什么程度」「评测页上的成绩含金量」这两层，分别有反方一、二、五悬着，引用时应当带折扣。

![反方五条与对应折扣点；评论 id 均出自 50784883 全树，实测 2026-12-07]({{ site.baseurl }}/assets/images/paradigm-radar-unsolved-problems-shipping-manifest-discounts.svg)

![生态账：星数 19008、fork 时间簇密集在 12-05 至 12-07、复现缺口；GitHub API 实测 2026-12-07]({{ site.baseurl }}/assets/images/paradigm-radar-unsolved-problems-shipping-manifest-eco.svg)

生态账这边，`openai/math`：stars `19008`、forks `2102`、created `2026-10-06T21:47:02Z`、pushed `2026-12-05T01:03:57Z`（GitHub API，实测 `2026-12-07`）。跨月链条按日期摆开（绝不称「本周」）：`2026-10-06T21:47:02Z` 仓库创建（GitHub API）；`10` 月下旬 OpenAI 首批 `9` 篇论文连发（含矩阵乘法指数 ω=9/4，主帖 `50637220` 在 `11-25` 达到 `1079` 分，均为简报口径）；`11-28` 那期验证流水线成稿；`12-04`/`12-05`/`12-06` 本窗口三动作。仓库 `11-27` 星数基线 `18409` 是简报口径的历史数字，与本次实测 `19008`（`2026-12-07`）之间 `10` 天约 `+599`，只作趋势背景，不当波证据。fork 是社区跟进的最直接读数：编辑交稿前两轮复测（`12-07 09:57` 与 `11:38` GMT+8），最新一批 fork 密集出现在 `12-05` 至 `12-07`——最新 `10` 个的创建时间：`12-07` 一个（UTC `01:58:07Z`），`12-06` 三个：`10:48:28Z`、`01:52:26Z`、`00:08:58Z`，`12-05` 六个：`20:28:32Z`、`18:25:34Z`、`16:11:37Z`、`15:28:50Z`、`15:05:07Z`、`14:14:55Z`，即 `10/10`；研究员上午快照为 `10` 中 `8` 个（口径差为抓取时刻不同，均带实测时刻）。fork 簇说明围观者在复制存档，不等于复现：第三方对庞加莱反例的独立形式化复现仓，检索**未找到**；HyMath 无开源工件（权重与评测码未发布）。基建背景一行：mathlib4 `4766` 星、pushed `2026-12-07T01:15:30Z`，只作背景不作波证据。

读这些数字时记住三件事。星数和 fork 会动，引用必须带实测时刻；`736`、`376` 是 OpenAI 自述，`767`、`6` 是目录实测，两种口径别互相冒充；HyMath 的一切页内文本都是转述层，包括它拿哪些模型对照、用了什么外壳——你转述时也得带上「据 HN 评论者引」。

## 你现在可以做的

换轴落到日常，是五个今天能做完的动作，全部基于本文已核实的事实，不含效果承诺。范式一句话回顾：**AI 数学能力的计价单位，正在从饱和基准分数换成未解问题命中加随货可查的验证状态。**

1. **引用 AI 数学结论前先查验证边界**：去随货工件里找 Comparator target、Lean 覆盖说明（如 PR #7 那种「fall outside this target」句），确认你要引的那条主张在不在覆盖内——覆盖外的主张按「未验证主张」标注。
2. **把 README 自述当验收单读**：看四件事——产物是谁产的、哪些没过形式化、定位是原始数据还是论文、目录规模。四问缺一，引用时补口径。
3. **区分「未解问题命中」和「基准分数」**：看到「解决了 N 个未解问题」时先问三件：题目谁选的、答案谁判的、有没有形式化。三个问题本文里一个都没被完全回答，你自己的工作场景更要有答案。
4. **转述不可达页面时降级口径**：本文演示一遍——原页打不开（HyMath 直连 `567`），就只写「据某评论者引」，绝不伪造逐字。你引用任何被墙/超时页面时同理。
5. **给验证账本补「废弃项」**：如果你自己团队在用 AI 生成证明或测试，记录被丢弃的失败尝试数量，而不只记最终通过件——反方二指出的正是只记最终件的账本会系统性高估。

## References
- [HN 帖 50784883：腾讯混元 HyMath 研究页讨论主帖][links-1]
- [HN 帖 50769342：OpenAI 四维光滑庞加莱猜想否定论文主帖][links-2]
- [HN 帖 50769076：OpenAI math 仓库跟进帖][links-3]
- [New Scientist：OpenAI 的矩阵乘法论文顺手解决了更难的问题][links-4]
- [GitHub 仓库：openai/math（README raw 为 commit 14ea6cac 版）][links-5]
- [GitHub PR #7：Add six manuscripts on exotic four-spheres and the accompanying Lean formalization][links-6]
- [Comparator 工件：lean/ComparatorChallenges/SmoothPoincare.json（commit 14ea6cac 固定链接）][links-7]
- [preprints 目录：Exotic four-spheres detected by Khovanov homology（December-4-2026）][links-8]
- [HN 评论直链：50785152（反方一，尺子贬值）][links-9]
- [HN 评论直链：50786510（反方二，证据不透明）][links-10]
- [HN 评论直链：50787730（反方三，Lean 非功臣）][links-11]
- [HN 评论直链：50785052（反方四，诚实框架）][links-12]
- [HN 评论直链：50785108（HyMath 评测设置的转述层）][links-13]
- [HN 评论直链：50788026（HyMath 未解题句的转述层，兼反方五）][links-14]
- [GitHub 仓：leanprover-community/mathlib4（Lean 数学库，背景行）][links-15]
- [腾讯混元 HyMath 原页（直连返回 567，实测 2026-12-07，社区报告口径说明）][links-16]


[links-1]: https://news.ycombinator.com/item?id=50784883
[links-2]: https://news.ycombinator.com/item?id=50769342
[links-3]: https://news.ycombinator.com/item?id=50769076
[links-4]: https://www.newscientist.com/article/2602472-openai-solved-a-huge-problem-in-computer-science-and-didnt-even-notice/
[links-5]: https://github.com/openai/math
[links-6]: https://github.com/openai/math/pull/7
[links-7]: https://github.com/openai/math/blob/14ea6cac63e09eabec378c78c21b8c106640cc33/lean/ComparatorChallenges/SmoothPoincare.json
[links-8]: https://github.com/openai/math/tree/main/preprints/Exotic-four-spheres-detected-by-Khovanov-homology-December-4-2026
[links-9]: https://news.ycombinator.com/item?id=50785152
[links-10]: https://news.ycombinator.com/item?id=50786510
[links-11]: https://news.ycombinator.com/item?id=50787730
[links-12]: https://news.ycombinator.com/item?id=50785052
[links-13]: https://news.ycombinator.com/item?id=50785108
[links-14]: https://news.ycombinator.com/item?id=50788026
[links-15]: https://github.com/leanprover-community/mathlib4
[links-16]: https://hy.tencent.ai/research/hymath
