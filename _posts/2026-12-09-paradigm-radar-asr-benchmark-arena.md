---
layout: post
title: AI 范式雷达：《语音模型抢的不是分数，是裁判席》
author: unbug
categories: [AI, ParadigmRadar, SpeechRecognition]
image: assets/images/paradigm-radar-asr-benchmark-arena-cover.svg
image_alt: "封面：a 面板为本窗三帖热度条形（微软发布帖 426 分/全树 130 评、Cohere 发布帖 261/93、Cohere Hugging Face 模型卡帖 22/5 为强主体计数，第三方评测机构 Artificial Analysis 帖 76/40 为相邻证据不计强度；Hacker News items API 全树递归口径，终版快照实测 2026-12-08 10:46 GMT+8）；b 面板为旧场地（厂商自家发布页与对比表）与新场地（公开第三方榜单页与评测机构口径页）对照；底注为缺失项与口径限定"
tags: [speech-recognition, benchmark-integrity, open-asr-leaderboard, artificial-analysis, benchmaxxing]
description: "微软与 Cohere 两家厂商把第三方榜单名写进发布页，社区互相对表并质疑分数可信：语音模型计价单位正从厂商自报对比表换成公开榜单排名。"
---
微软与 Cohere 在约 `48` 小时里先后把发布页成绩锚到第三方公开榜单，社区在帖子底下拿同一把尺子互相对表——**专用模态模型的计价单位，正在从「自家演示比上代强」换成「能不能在公开第三方榜单上排上名、榜单页可逐项复核」。**

`2026-12-06` 到 `12-08` 的约 `48` 小时里，三家互不隶属的主体各自把「语音识别模型怎么算好」这件事挪到了同一块场地上：微软（Microsoft）发布 MAI Transcribe 2.5，页内把成绩锚在 Google 的公开多语语音集 FLEURS 与独立评测机构 Artificial Analysis 的公开口径上（自述：「MAI Transcribe 2.5 ranks first on FLEURS across 64 languages」，页面日期标注 Dec 3, 2026）；Cohere 发布 Transcribe 2，页内直接把榜单名当标题级卖点（自述：「Transcribe 2 is now the highest-ranked open-weight model on the Hugging Face Open ASR Leaderboard, across both English and multilingual evaluation tracks.」），并把竞品连同上代模型逐格印成 WER 表；同窗社区在两个发布帖下面自发拿第三方基准口径互相对表，`52` 位独立评论者在 `55` 条评论里点名跨厂商模型（Hacker News 全树口径，实测 `2026-12-08`）。

三个动作共同指向：**榜单场本身成了被争夺的对象，而榜单可信度第一次成为发布帖评论区的主战场。**

波强度只写四层动作：两强主体（微软、Cohere，不同公司、不同发布物、互不隶属）加社区两层（对表层、质疑层）。本窗**没有**发生的事，如实写缺失：没有第三方评测机构对这两个新模型的独立复测帖；没有标准机构或监管动作；第三方评测机构 Artificial Analysis 窗内只有一个针对另一家公司（MiniMax）的独立页帖子，只当「第三方评测场本周活跃」的相邻证据，不计入波强度。所有热度数字为 Hacker News items API 全树递归一个口径，终版快照实测 `2026-12-08 10:46` GMT+8，逐处标时刻。本期被清算的对象是**发布时自报分数**（被清算的是数字，不是行为），与 `12-02` 那期处理「运行中不可见的产品改动」同词不同物，角度差异详见切割节。两个发布帖合计 `223` 条讨论（`130` 加 `93`，实测 `2026-12-08 10:46`）。

![封面：本窗三帖热度与新旧场地对照；热度为 Hacker News items API 全树递归口径，终版快照实测 2026-12-08 10:46 GMT+8]({{ site.baseurl }}/assets/images/paradigm-radar-asr-benchmark-arena-cover.svg)

## 本周热度账：两强加社区两层，缺失项单独摆

先把账摆清，再下判断。四个帖子里只有三个计入波强度（两个发布帖加一个弱帖，合计 `687` 分、`223` 条讨论）。微软发布帖 `50780836`（发布于 `12-06`）为 **`426` 分 / 全树 `130` 条**；Cohere 发布帖 `50799662`（发布于 `12-07`）为 **`261` 分 / 全树 `93` 条**；Cohere 的 Hugging Face 模型卡帖 `50795981`（发布于 `12-07`）为 `22` 分 / `5` 条——弱帖，但它是本期唯一带版本号与许可证字样的来源。以上为终版快照（实测 `2026-12-08 10:46` GMT+8）；同口径首轮快照（`10:40`）与终轮仅 Cohere 发布帖 `260` 到 `261` 的一票之差，其余六行零漂移，本文一律用终值。

- 上线日复测同步（实测 `2026-12-10` `09:53` GMT+8，全树口径）：微软发布帖 `50780836` 涨到 `428/132`，Cohere 发布帖 `50799662` 分数停在 `444` 但全树回落到 `128`（条数减少为删评与隐藏所致，分数与条数非同步增减，只如实记录不强行归因），模型卡帖 `50795981` `22/5` 原地，相邻证据帖 `50766453` `77/41` 微涨——两个发布帖合计讨论 `260` 条，发布后两天仍在对表发酵，「裁判席」这条线没有随窗口关闭而停。以上冻结值按时刻存档不改写。

第四行必须单独摆：Artificial Analysis 的 MiniMax M4 独立页帖 `50766453` 为 `76` 分 / `40` 条，发布于 `12-04`（主窗下限外一天，属研究员「放宽一天并说明」的范围）。它是「评测机构本周还在场上」的相邻证据，**不是**对本期两个新模型的复测，不计入波强度。波内同素材的「本地模型够用了」帖（`50783316`）终版 `627` 分 / `490` 条，热度比两强都高，但它走的是本地推理取代云端订阅那条轴，本期不采。语音这个题材站内不是没碰过，但碰的都是别的轴：站内对 whisper 命中的三篇全部是智创简报（轮次接管专利、说话人分离专利、会议纪要本地部署），与本期榜单归属无关；站内检索「语音识别」「FLEURS」「MAI Transcribe」全部零命中（`grep -ril _posts/` 实测，口径说明见生态节）。

三件事本窗检索未见：第三方评测机构对 MAI Transcribe 2.5 或 Cohere Transcribe 2 的独立复测帖（零命中）、标准机构与监管动作（零命中）、本窗新建的爆款语音仓（零命中，见生态节）。这三项缺失决定了本期的写法是「两强加社区两层」，不是全行业浪潮。

![本期热度账与强度判定：三个计入强度的帖子与单列的相邻证据；实测 2026-12-08 10:46 GMT+8]({{ site.baseurl }}/assets/images/paradigm-radar-asr-benchmark-arena-week.svg)

口径还有两处要钉。第一，微软发布页标注日期 Dec 3, 2026，在调研窗之外，但 Hacker News 传播与社区对表全部落在 `12-06` 到 `12-08` 主窗内——本文以「社区何时开始用第三方场名互相复核」为波心时标，厂商页面日期如实标注，不冒充窗内发布动作。第二，可核性不对等：微软页存档完整（页内三句逐字命中，实测 `2026-12-08 09:50`）；Cohere 原站多次超时，存档为已接收字节截断所得（标注 partial，页内引文逐字可引，页面级描述只到「已存档部分逐字可引」为止）；Cohere 的 Hugging Face 模型卡直连与 API 均超时（实测 `2026-12-08 10:2x`），所以模型卡的一切参数（`2B`、`450M`、Apache 2.0）只引 Hacker News 帖 `50795981` 的标题逐字：「Cohere Transcribe 2.0 and Nano: Apache 2.0 ASR models (2B and 450M)」——这是**社区报告口径**，不是模型卡原文。三个口径全篇不混用。

## 换的是裁判席：两家发布页各引了哪个场名

先解释三个术语。**ASR**（automatic speech recognition，自动语音识别）就是把语音转成文字的那类模型；**WER**（word error rate，词错误率）是它的主评分，越低越好，通常以百分比表示；**榜单场**指任何人可访问、可逐项复核的公开评测页，本期出现两个：Hugging Face 维护的 Open ASR Leaderboard（场名 `hf-audio/open_asr_leaderboard`）和独立评测机构 Artificial Analysis 的模型口径页。

微软页引的是第二个。三句逐字（自述，存档 `official-microsoft-ai-transcribe25.html`，实测 `2026-12-08 09:50`）：

- 「MAI Transcribe 2.5 ranks first on FLEURS across 64 languages」——分母是 FLEURS 的 `64` 种语言，FLEURS 归 Google 所有，是公开多语语音集。
- 「delivering higher accuracy while running 7.5x faster than Scribe v3, 8.7 x faster than GPT-Transcribe, and 3.7x faster than Gemini 3.5 Transcribe」——速度对比的限定对象是 Scribe v3、GPT-Transcribe、Gemini 3.5 Transcribe 三个竞品。
- 「Speed comparisons are based on Artificial Analysis speed factors.」——这句是本期最关键的机制句：**厂商在自家发布页承认，速度对比的口径不由自己定义，而由 Artificial Analysis 的 speed factor 定义**（页面同时自带「internal measurements」字样）。所以 `7.5x`、`8.7x`、`3.7x` 三个倍数全部是「基于 Artificial Analysis speed factor 的厂商自述」，不能当独立实测引用。

Cohere 页引的是第一个。三句逐字（自述，partial 存档已接收字节）：

- 「Transcribe 2 is now the highest-ranked open-weight model on the Hugging Face Open ASR Leaderboard, across both English and multilingual evaluation tracks.」——第三方榜单名直接进标题级卖点，还划了英语、多语两条赛道。open-weight（开放权重）在本期只是**榜单参赛资格**：权重公开才能被榜单收进对比序列，本文不展开开源权重叙事。
- 「On the seven public English datasets, Transcribe 2 achieves a WER of 4.39% — a 1.87 percentage point reduction from the original Cohere Transcribe (03-2026) and 3.45 percentage points from open-source heavyweights like OpenAI Whisper large-v3.」——分母是七个公开英语数据集，两个降幅分别是 `1.87` 与 `3.45` 个百分点。
- 「released under Apache 2.0, with weights on Hugging Face」——许可证与权重位置自述。

Cohere 页最值得注意的是竞品表：表内逐格印着对手的成绩，包括「Microsoft MAI-Transcribe-2 2.79 2.92 2.59 3.14 2.22 2.42 3.42」、「NVIDIA Nemotron 3.5 Transcribe 3.65 …」、「OpenAI Whisper large-v3 4.50 …」。也就是说，**厂商把裁判席上的对手（含厂商 A 的上代模型）逐个印成了表**。两家动作形态不同（一个引口径、一个印表），指向同一件事：发布页里那格「我比谁强」的说明，不再由自家演示视频担任，而是交给一个别人维护、别人打分的场地。

![两家发布页各引哪个场名：微软引 Artificial Analysis 口径与 FLEURS 分母，Cohere 引 Open ASR Leaderboard 赛道与七个英语数据集；全部为厂商自述口径]({{ site.baseurl }}/assets/images/paradigm-radar-asr-benchmark-arena-venues.svg)

社区当场就接住了这个话头。微软帖 `50780836` 下面，`50782192`（作者 nshm）逐字：「those numbers are a bit outdated probably, latest leaderboard at https://huggingface.co/spaces/hf-audio/open_asr_leaderboard」——第三方场名由评论者甩出，且顺手否掉前一份表的时效。同帖 `50781301`（作者 paulirish）逐字：「Nvidia is cookin. Parakeet good. Canary better. Nemotron 3.5 great for streaming/realtime.」——开发者拿第三家公司（NVIDIA）的产品线给两家发布定位。需求侧的行为改变更小也更实在：`50781009`（killingtime74）逐字「I've really enjoyed using the previous version although I can only access it via open router and frequently the (open router) rate limit is reached.」，同作者 `50782653` 逐字「I would make a microsoft account (since the cost is so low) but i havent figured out how yet」，`50782891`（forsalebypwner）逐字「Same situation here, I am thrilled to see that the price is the same as version 2.」——按量低价把用户从聚合器限额推向直连注册，这是专用模态层独立计价的需求端佐证，不是计价单位本身。

## 社区自己开席：55 条对表评论与 52 位作者

第三方口径不是厂商给的，是社区先摆出来的。微软帖下 `50781433`（作者 yalok）逐字：「For English WER: Model Name Size English WER Edge0 ARK-ASR-0.6B 0.60B 5.53% Zipformer-cr-ctc-transducer-XL-290M 0.29B 5.56% Fluid Speech Pro 0.63B 6.06% Qwen3-ASR-0.6B 0.60B (~0.8B total w/ audio encoder) 6.31% NVIDIA Parakeet TDT 0.6B v2 0.60B 6.93% NVIDIA Parakeet TDT 0.6B v3 0.60B 7.04% NVIDIA Nemotron-0.6B Streaming ASR (batch) 0.60B 7.07%」——一张跨厂商英语 WER 表，**社区粘贴、非官方口径**，本文只按「社区报告」引用，绝不写成榜单原文。这张表被 `50782192` 当场判为过时，接棒的正是 Hugging Face 的榜单场名。

对表不是个别人的动作。两个发布帖的评论树里，点名跨厂商模型（Nemotron、Parakeet、Canary、Whisper、Qwen、Voxtral、Gemini）的评论去重后是 **`55` 条 / `52` 位独立作者**（脚本 `count-ecosystem.sh`，实测 `2026-12-08 10:3x`，可复跑）。`130` 条与 `93` 条里各有一到两成评论在做横向对比——社区没有接受任何一家的自述排法，而是自己拿第三方口径重排一次。这是「场地归属被争夺」的第二层证据：厂商换了裁判，社区连厂商递过来的记分方式也不接。

生态位上还得补一句：社区点名最多的第三家公司（NVIDIA）本窗仍在活跃提交——`NVIDIA-NeMo/Speech` 仓库 `18822` 星、pushed_at `2026-12-07T23:36:13Z`（GitHub API，实测 `2026-12-08 10:3x`）。也就是说，对表层不是围观者在起哄，被点名的三家都还在场上。

![对表层计数：两帖评论总数 130 与 93，其中点名跨厂商模型的对表评论 55 条 / 52 位作者；HN items API 全树脚本计数，实测 2026-12-08 10:3x]({{ site.baseurl }}/assets/images/paradigm-radar-asr-benchmark-arena-crossref.svg)

## 反方：新场上报的分数还能不能信

换裁判叙事的另一面，是对**榜单场可信度的清算**——对象是厂商发布时自报分数的可信度，不是产品行为改动，也不构成对任何厂商的行为定责。反方五条全部带 id（HN items API 归一化后逐字，弯引号按归一化规则转写为直引号，口径见 References）。

- **分数不可信**（评论 `50800331`，nxtfari）：「Automated speech transcription is a use case of mine, and so for those stress-testing these only so much as using them for dictation, I unfortunately have to say they're all benchmaxxed similarly to how a new Minimax or Stepfun model drops and you're like wow the scores are amazing — and they are - and then in practice they hallucinate catastrophically and still get beaten by gpt-oss - or in this use case, Whisper v3 - from like four years ago.」

  这条评论分两段引用（原评论即为一段长句，此处按语义拆开，逐字不改）。发方的使用场景是自己做语音转写；指控是两家的公开分同一套路，落地时仍被四年前的 Whisper v3 压住。
- **质疑直指评测机构**（评论 `50800441`，howunfortunate）：「Why do all the major benchmarking companies appear so helpless against benchmaxxing?」——两帖评论树内 benchmaxx 系评论去重共 `6` 条（id `50800331`、`50800441`、`50800544`、`50800551`、`50800979`、`50801772`，实测 `2026-12-08 10:3x`）。
- **对比对象被挑过**（评论 `50800116`，wahnfrieden）：「They only compare it against an outdated version of MAI-Transcribe. A refreshed comparison wont be so impressive for Cohere.」——直接指控 Cohere 的竞品表挑了对手的上代版本；这与表内印着「Microsoft MAI-Transcribe-2」而非 `2.5` 的事实相符，但「故意挑旧版」属指控，未经证实。
- **「open」定性被否认**（评论 `50801125`，lostmsu）：「The new one is not open. I thought SOTA of open is Nemotron 3.5 Transcribe and this model appears far ahead on benchmarks + it is much smaller.」——否认 Cohere 的开放权重定性，理由是它比社区心里的开放冠军跑分高太多、参数还更小。
- **体感与榜单脱钩**（评论 `50801194`，nostrebored）：「ASR models at ~2% WER feel much more like ~8-10% WER for us in practice.」——同一评论另有一句批评整个音频评测研究：「The research into audio is spectacularly bad.」

弯引号口径：本文所有英文引文按 items API 归一化规则转写（HTML 实体反解两次、标签转空格、连续空白折叠），原文中的弯引号一律转写为直引号，正文与 References 同此口径。

这里必须摆一个站内前例：`11-18` 那篇[《榜单第一可能是背出来的》]({{ site.baseurl }}/one-minute-read-paper-benchleaking-accelerating/)解读的论文《Benchleaking Is Accelerating》已经量化过同一族现象——ERNIE-5.5-Flash-Base 背出 `96.3%` 的 HumanEval 题目，判零后 `20` 个基准均分从 `85.17` 掉到 `68.55`，排名反转。所以「分数被应试化」不是本周新发现，本期新增的是**场地维度**：这类质疑头一回在两家大厂 ASR 发布帖的评论区成为主话题，而且矛头从模型转向了评测机构本身（`50800441`）。

折扣结论要写清。本期可核的部分：两厂商页逐字（Cohere 侧限于已存档部分）、热度与对表计数、GitHub 三个数字。悬着未决的部分：「开放权重定性是否成立」（反方四）、「对比表是否故意挑旧版」（反方三）、「两家的公开分在实际转写中是否成立」（反方一、五）。引用本期任何跑分数字时，这三条折扣必须一起带上。

![质疑层谱系：五条带 id 的反方与各自的折扣落点；评论 id 出自 50780836 与 50799662 全树，实测 2026-12-08]({{ site.baseurl }}/assets/images/paradigm-radar-asr-benchmark-arena-challenges.svg)

## 和《未解问题成为新量尺，验证边界印上出货单》不是一回事

本期最容易和上一期混，先把角度差钉死：`45` 那期量的是「任务集加形式化工件」，本期量的是「排名场地归属加分数可信度」，一期看随货工件、一期看别人维护的榜单场。`12-08` 那期[《未解问题成为新量尺，验证边界印上出货单》]({{ site.baseurl }}/paradigm-radar-unsolved-problems-shipping-manifest/)写的是数学侧：OpenAI 把 `736` 篇手稿连 Lean 形式化目标随货出货、腾讯混元用 `140` 个未解问题做评测轴，可复核物是**随货的形式化工件**，而且那一窗确实发生了厂商自己承认的验证边界。本期是语音侧：可复核物是**别人维护的榜单页与评测机构口径页**，主体动作是两家厂商各自把第三方场名写进自家发布页，外加社区两层对表与质疑。一期看工件随货，一期看排名场地归属与分数可信度，素材、主体、机制三者零交集。

顺带钉另外几条切割线。「清算」这个词，`12-02` 那期[《审查员的血统：17 个决策模型、一发补丁与没人记账的供应链》]({{ site.baseurl }}/paradigm-radar-decision-model-lineage/)一族写的是不可见干预引发的信任问题，清算对象是**运行中被悄悄改掉的产品行为**；本期被质疑的是**发布时自报分数的可信度**，一个是行为、一个是数字。`11-03` 那期写过模型配方摊开（权重谱系），本期 open-weight 只作为榜单参赛资格出现，不重复展开。`12-07` 那期写设备验签准入，本期无验签；`12-06` 那期写密码学保密优势，本期无密码攻击；同窗的「本地模型够用」帖走取代云端订阅那条轴，本期不采；`12-08` 的论文稿写运行时漂移监控，本期没有监控轴——nxtfari 那句「实际体感像 `8-10%`」只是体感对比，不写成监控题材。本窗未出现任何标准、监管动作。

## 生态位：四年前的老仓还在场上，新仓长在场外

生态层三个实测数字，各说一件事。

`openai/whisper`：**`114397` 星**，created_at `2022-09-16T20:02:54Z`，pushed_at `2026-08-31T17:19:19Z`，仓库描述逐字「Robust Speech Recognition via Large-Scale Weak Supervision」（GitHub API，实测 `2026-12-08 10:2x`）。一个 `2022` 年 `9` 月创建的仓库，四年后仍被两个发布帖的评论区当现役基线引用——nxtfari 的原话是拿 Whisper v3 去压新模型（「still get beaten by gpt-oss - or in this use case, Whisper v3 - from like four years ago」）。**旧基线未退位、新场地开席**，这两件事同时成立，正是本期生态读数。

`NVIDIA-NeMo/Speech`：`18822` 星、created_at `2019-08-05T20:16:42Z`、pushed_at `2026-12-07T23:36:13Z`（实测 `2026-12-08 10:3x`）——社区点名的第三家仍活跃。

新建仓侧：GitHub 搜索 `asr created:>2026-11-01` 返回 **`total` `2683`**（实测 `2026-12-08 10:3x`，存档 `github-search-asr-created-1101.json`），头部绝大多数是窗口外创建的垂直与语种微调仓（粤语、越南语、波斯语、台语微调等）。**波心在评测层，不在仓层**：本窗没有任何新建仓库成为爆款，长尾生态围着第三方开源权重自发生长，和榜单归属是两条线，本文不把它当波证据。

![生态位时间轴：Whisper 创建 2022-09-16（114397 星）到最近 push 2026-08-31，与 NeMo Speech push 2026-12-07、asr 新建仓 total 2683；GitHub API 实测 2026-12-08]({{ site.baseurl }}/assets/images/paradigm-radar-asr-benchmark-arena-eco.svg)

读这些数字时记三件事。星数和热度会动，引用必须带实测时刻；模型卡侧的一切参数是社区报告口径，别当厂商原文；本窗未见机构复测，所以任何「新模型已经超过旧基线」的说法目前只有厂商自述与社区粘贴两个来源。

## 你现在可以做的

范式一句话回顾：**语音识别模型的计价单位，正在从厂商自报对比表换成公开第三方榜单排名，而榜单可信度本身成了发布讨论的主战场。**以下五个动作今天就能做完，全部基于本文已核实的事实，不含效果承诺。

1. **读厂商发布页先找「口径由谁定义」**：微软页那句「Speed comparisons are based on Artificial Analysis speed factors.」是范本。找得到这句话，倍数与分数就按「厂商自述 + 指定口径」引用；找不到，整张表按厂商自述处理。
2. **看到「榜单第一」先核对赛道和分母**：Cohere 页的写法是「across both English and multilingual evaluation tracks」加「seven public English datasets」。三个字段缺一不可：哪个场名、哪条赛道、几个数据集。分母不同的两个分数不能互比。
3. **引用社区粘贴的表时降级口径**：yalok 那张表（评论 `50781433`）没有任何官方背书，且被同帖 `50782192` 判为过时。转述任何评论区表格时，写「社区报告口径」并附评论 id，别写成榜单原文。
4. **给「开放权重」这类定性词留反方案**：本期反方四（评论 `50801125`）否认 Cohere 的「open」定性，而模型卡本身不可达。遇到厂商定性词，正文同时带一条带 id 的反方案，并说明该定性能否独立核验——本期答案是不能。
5. **自建语音评测时先固定公开场**：如果你自己的产品要换 ASR 模型，先用一个公开榜单口径跑基线（Whisper 系至今仍是社区默认参照，`114397` 星为实测），再谈新模型的自报提升；这一步同时防住反方一和反方五那类「榜单 `2%`、体感 `8-10%`」的落差。

![行动清单：四道核对项与四类口径标签；数字全部出自本文白名单]({{ site.baseurl }}/assets/images/paradigm-radar-asr-benchmark-arena-actions.svg)


## References
- [Hacker News 帖 50780836：微软 MAI Transcribe 2.5 发布讨论主帖][links-1]
- [Hacker News 帖 50799662：Cohere Transcribe 2 发布讨论主帖][links-2]
- [Hacker News 帖 50795981：Cohere Transcribe 2.0 and Nano 模型卡帖（本期版本号与许可证唯一逐字来源）][links-3]
- [Hacker News 帖 50766453：Artificial Analysis 的 MiniMax M4 独立页讨论帖（相邻证据，不计波强度）][links-4]
- [微软发布页：MAI Transcribe 2.5（页面日期标注 Dec 3, 2026）][links-5]
- [Cohere 发布页：Transcribe 2（原站多次超时，本文引文出自已存档部分）][links-6]
- [Hugging Face 榜单场：hf-audio/open_asr_leaderboard（直连超时，存在性由厂商页自述与评论 50782192 双源支撑）][links-7]
- [Cohere 模型卡：CohereLabs/cohere-transcribe-2.0（直连与 API 均超时，全文按社区报告口径处理）][links-8]
- [HN 评论直链：50781433（yalok 粘贴的跨厂商英语 WER 表，社区报告口径）][links-9]
- [HN 评论直链：50782192（nshm 甩出第三方榜单场名并否定前表时效）][links-10]
- [HN 评论直链：50781301（paulirish 用 NVIDIA 产品线定位两家发布）][links-11]
- [HN 评论直链：50800331（反方一，nxtfari 的 benchmaxxed 指控）][links-12]
- [HN 评论直链：50800441（反方二，howunfortunate 质疑评测机构）][links-13]
- [HN 评论直链：50800116（反方三，wahnfrieden 指控对比对象挑旧版）][links-14]
- [HN 评论直链：50801125（反方四，lostmsu 否认 open 定性）][links-15]
- [HN 评论直链：50801194（反方五，nostrebored 的体感落差）][links-16]
- [HN 评论直链：50781009 / 50782653 / 50782891（需求侧接入行为三条）][links-17]
- [GitHub 仓库：openai/whisper（114397 星，created 2022-09-16）][links-18]
- [GitHub 仓库：NVIDIA-NeMo/Speech（18822 星，pushed 2026-12-07）][links-19]
- [GitHub 搜索：asr created:>2026-11-01（total 2683）][links-20]


[links-1]: https://news.ycombinator.com/item?id=50780836
[links-2]: https://news.ycombinator.com/item?id=50799662
[links-3]: https://news.ycombinator.com/item?id=50795981
[links-4]: https://news.ycombinator.com/item?id=50766453
[links-5]: https://microsoft.ai/news/mai-transcribe-2-5/
[links-6]: https://cohere.com/blog/transcribe-2
[links-7]: https://huggingface.co/spaces/hf-audio/open_asr_leaderboard
[links-8]: https://huggingface.co/CohereLabs/cohere-transcribe-2.0
[links-9]: https://news.ycombinator.com/item?id=50781433
[links-10]: https://news.ycombinator.com/item?id=50782192
[links-11]: https://news.ycombinator.com/item?id=50781301
[links-12]: https://news.ycombinator.com/item?id=50800331
[links-13]: https://news.ycombinator.com/item?id=50800441
[links-14]: https://news.ycombinator.com/item?id=50800116
[links-15]: https://news.ycombinator.com/item?id=50801125
[links-16]: https://news.ycombinator.com/item?id=50801194
[links-17]: https://news.ycombinator.com/item?id=50781009
[links-18]: https://github.com/openai/whisper
[links-19]: https://github.com/NVIDIA-NeMo/Speech
[links-20]: https://github.com/search?q=asr+created%3A%3E2026-11-01&s=stars&type=repositories
