---
layout: post
title: AI 范式雷达：《当「破译」成为一个受管制类目》
author: unbug
categories: [AI, ParadigmRadar, Security]
image: assets/images/paradigm-radar-cryptanalysis-usage-gate-cover.svg
image_alt: "封面：a 面板为本窗五帖热度条形（路透 NSA 权衡帖 479 分/全树 490 评、Anthropic 变更日志帖 127/74、Grubbs 长文帖 242/83、CNBC 帖 25/7、X 转发帖 30/9；Hacker News items API 全树递归口径，终版快照实测 2026-12-09 11:24 GMT+8）；b 面板为四张「权限卡」对照——过去按身份与订阅档位发卡，本周出现按请求用途发卡的新卡，裁定与申诉同框出现在厂商单方文本里；底注：路透原文不可达按社区报告口径，0.006% 为厂商自述且无第三方复测"
tags: [AI, AI-Agent, cryptanalysis, usage-policy, ai-governance]
description: "Anthropic 把禁止破译密码写进使用政策并在三个在售模型上线防护：谁能用大模型做密码研究，第一次成为由厂商类目定义的准入问题。"
---
Anthropic 把「开发破解广泛使用密码的新方法」写进 Usage Policy 并在三个在售模型上线防护，美国国家安全局（NSA）同窗权衡对 AI 辅助密码研究设限——**「谁能用大模型做密码研究」第一次成为由厂商类目（`cryptanalysis`）定义的公共准入问题。**

`2026-12-06` 到 `12-08` 的约 `72` 小时里，四个互不隶属的主体各自把「谁能用大模型做密码研究」这件事往同一个方向挪了一步：监管侧，Hacker News 主帖 `50787397`（标题逐字「NSA weighing restrictions on AI-powered cryptography work」）报道美国国家安全局（NSA）在权衡对 AI 辅助密码研究工作设限；厂商侧，Anthropic 在 `claude.com` 变更日志发文（标题逐字「Updates to our Usage Policy and cyber safeguards for cryptanalysis」），把「开发破解广泛使用密码的新方法」写进 Usage Policy，并称防护已在三个在售模型上线；学界侧，密歇根大学（University of Michigan）EECS 学者 Paul Grubbs 发文警告「The NSA could win the next Crypto War without firing a shot, all in the name of AI safety.」；媒体与社区侧，CNBC 与 X 转发帖跟进，厂商帖评论区当场开始检索绕开防护的开权重替代品。

四个动作共同指向：**准入权、裁定权、申诉权第一次同框出现在一份厂商单方面文本里。**

这一期写的是「研究秘密的权限先被划走了」：与 `12-06` 那期[《AI 把密码学的保密优势抽干了》]({{ site.baseurl }}/paradigm-radar-nobs-assumption-drained/)同素材不同轴，那期写「秘密守不住了」（NSA 公告与时间表改写作废保密假设），本期只盯用途限制本身，不重述 NSA 公告内容，也不碰后量子密码（PQC）迁移叙事。

![封面：本窗五帖热度与新旧权限卡对照；热度为 Hacker News items API 全树递归口径，终版快照实测 2026-12-09 11:24 GMT+8]({{ site.baseurl }}/assets/images/paradigm-radar-cryptanalysis-usage-gate-cover.svg)

## 先钉死口径：热度账与三条降级线

先摆账。五个帖子的热度（Hacker News items API `children` 全树递归、唯一 id 集合计数）：**监管帖 `50787397` 为 `479` 分 / 全树 `490` 条**（发布于 `12-06`，简报三轮零漂移）；**厂商帖 `50811208` 为 `127` 分 / 全树 `74` 条**、**学界帖 `50813672` 为 `242` 分 / 全树 `83` 条**（两行为本文交稿前用同一全树脚本复拉的最新值，复测时刻 `2026-12-09 11:24` GMT+8，简报 `11:06` 快照时为 `125/71` 与 `235/78`，票还在涨）；媒体外圈两帖为 CNBC `50812926` 的 `25` 分 / `7` 条与 X 转发 `50814500` 的 `30` 分 / `9` 条（沿用简报 `11:06` 快照值）。

- 上线日复测同步（实测 `2026-12-10` `09:53` GMT+8，全树口径）：厂商帖 `50811208` 涨到 `227/222`（约 `+79%`）、学界帖 `50813672` 涨到 `494/184`（约 `+104%`），监管帖 `50787397` 停在 `480/493` 基本原地，CNBC `50812926` `26/7`、X 转发 `50814500` `33/9` 小幅微涨——涨的全是「已执行」与「写长文」两条线，「权衡中」那条不动，与正文「厂商是四类主体里唯一已执行的」判断一致；Grubbs 长文涨到与监管帖同分数量级，学界线从声援变成火力。以上冻结值按时刻存档不改写。

![本窗热度账与强度判定：橙色为监管、厂商、学界三个强主体，空心为媒体外圈两帖；两个复测行标注复测时刻，其余沿用简报快照]({{ site.baseurl }}/assets/images/paradigm-radar-cryptanalysis-usage-gate-week.svg)

三件事本窗检索未见，如实写缺失：**没有**标准机构或监管的正式动作——路透帖是「权衡中」（weighing），窗内未见 NSA 正式规则、国会动作或标准文件（检索零命中）；**没有**任何第三方评测机构对这套防护的独立复测；**没有**接得住这条政策轴的开源新仓（生态层见后文）。这三项缺失决定了本文的写法是「三层主体加外圈」，不是全行业浪潮。

三条降级线必须先钉，否则后面全歪。**第一，路透原文不可达。**reuters.com 原链在研究员侧直连超时（`curl` rc=28，`2026-12-09 10:32` GMT+8 实测），快照代理亦超时——因此本文所有 NSA「权衡设限」的表述一律是**社区报告口径**：以 Hacker News 帖 `50787397` 的标题逐字与帖内评论逐字为准，绝不出现「路透报道说」后面接自造句子。**第二，CNBC 原链返回站内 Not Found 页**（正文零命中），标题「Anthropic restricts Claude AI models from being used to break cryptography」只按 HN 帖 `50812926` 标题口径引用，同样属**社区报告**。**第三，X/Twitter 不可直连抓取**，帖 `50814500` 一线全部按**社区报告**处理。厂商变更日志页与 Grubbs 原文可核（实测 `2026-12-09 10:24` 与 `10:30` GMT+8 逐字命中），这两个口径与前三个不混用。

## 类目出现：「谁能用」第一次成为一道题

先解释两个术语。**Usage Policy** 是使用政策，厂商对「模型可以被用来做什么」的单方条款文本；**用途准入**指按请求的**用途**（这段提示词要干什么）决定放行或拦截，与它相对的是**身份准入**——按你是谁（账号、订阅档位、是否在验证计划里）发卡。过去大模型的限制条款基本是后者的组合。本周出现的是前者：**一个具名的用途类目被写进厂商政策，且由厂商在自家页面单方面设立。**

Anthropic 变更日志页（`2026-12-08`，页面日期逐字「Dec 8, 2026」）给了这个类目的完整生命周期。**划禁**：「Starting today, our Usage Policy will prohibit using Claude to develop novel or improved methods to break widely used cryptography, or to solve the mathematical problems its security relies on.」——禁令的宾语是「开发破解广泛使用密码的新或改进方法」，甚至延伸到「解决密码安全所依赖的数学问题」。**上线**：「The expanded safeguards are live on Claude Opus 5.5, Fable 5.2, and Mythos 5.2, and are expected to affect less than 0.006% of sessions on Opus.」——三个在售模型同日生效。**贴标签**：「User requests impacted by these safeguards will soon show under a "cryptanalysis" category, and the safeguards apply to all customers, including those in the Cyber Verification Program .」——被拦截的请求将显示在 `cryptanalysis`（密码分析）这个类目下，且明确覆盖 Cyber Verification Program（网络验证计划，厂商的白名单验证通道）内的用户。**动因**：「We have expanded our cyber safeguards and are updating our Usage Policy to address the accelerating mathematical capabilities of advanced models.」——厂商自己把理由写成「高级模型数学能力在加速」。

![类目生命周期：划禁、上线、贴标签、申诉四个动作全部出自同一份厂商页面，申诉通道只有 /feedback；本页全部为厂商自述口径]({{ site.baseurl }}/assets/images/paradigm-radar-cryptanalysis-usage-gate-category.svg)

注意这条线的性质：类目、防护、标签、豁免边界，全部定义在同一份厂商文本里，没有标准机构参与，没有第三方裁定，也没有独立申诉庭。据我们观察未发现同类中文报道，也**不排除其他厂商已有类似条款**——「据我们观察未发现同类报道」是本文能给的口径上限，不写「首创」。

## 厂商文本细读：禁令、误伤名单与一句申诉通道

这一节把同一页上的三句话摆在一起读，因为它们必须互相参照才成立。**第一句，小比例数字。**「less than 0.006% of sessions on Opus」——分母是 Opus 的会话数，这是**厂商自述**：没有任何第三方机构复测过这个拦截率，本文全程如此标注。**第二句，误伤名单。**「The safeguards may block some non-violative work, including the design of new cryptography and math research that overlaps with it, like number theory and computational complexity theory.」——厂商自认防护会拦下**不违规**的工作，名单点名设计新密码、以及与之重叠的数学研究，数论和计算复杂性理论被写进误伤名单。**第三句，申诉通道。**「They may also flag permitted work by mistake, and we'll keep refining our safeguards to reduce these false positives. To report one, use /feedback in Claude Code.」——误伤了的合规工作，回执通道只有 Claude Code 里的一句 `/feedback`。两个小比例与模糊边界必须同框：`0.006%`（厂商自述）的分母旁边，站着的就是厂商自己承认的模糊边界——数论与计算复杂性研究在误伤名单上。小比例的分母并不让这件事变小：它只说明被拦的请求少，不说明被拦的都是该拦的。页面上还有一组「不拦什么」的澄清句（「The changes aren't intended to restrict adding encryption to an app, developing non-cryptographic quantum algorithms, or finding bugs in cryptography code.」——给应用加加密、开发非密码类量子算法、找密码代码的 bug 不在限制之列），但澄清靠的是意图表述，防护按**研究目的**识别：禁令句里的「solve the mathematical problems its security relies on」是按问题定义边界，而按问题定义边界恰恰是模型最难稳定判断的层面——这也是 Grubbs 长文攻击的同一个点（下节）。

![0.006% 厂商自述与误伤条款并置：小比例分母旁边站着厂商自认的模糊边界，数论与计算复杂性在误伤名单上；两栏均为厂商同页逐字]({{ site.baseurl }}/assets/images/paradigm-radar-cryptanalysis-usage-gate-zerozerozero6.svg)

学界侧的反弹正是在这两句之间进来的。Grubbs 长文标题逐字「Un cri de cœur chiffré: why restricting LLM usage for cryptography research is bad」（署名逐字「Paul Grubbs December 8th, 2026」），原文可达。总判断句逐字：「although the safety concerns motivating these restrictions are legitimate, the restrictions now being contemplated could be nothing short of a catastrophe for public cryptographic research」。另一句把用途限制的本质说透了：「It is the prospect of government and corporate control over access to the instruments by which new cryptographic knowledge is created」（原文该句句末句号前有一个空格，逐字保留至此）——被争夺的不是知识本身，是**创造知识的仪器的使用权**。文中另有一句个人观察：「I am already hearing from colleagues whose attempts to use frontier models for ordinary academic cryptographic research are being rebuffed, in some cases for work that these same models would readily have assisted with only weeks ago.」——**口径限定：学者转述同事遭遇，属个人观察，非可复现测量。**

## 四个主体，72 小时：各干各的，没人协调

把时间线按主体摊开，这不是同一次协调的结果：四层主体互不隶属，动作却在约 `72` 小时内排完（`12-06` 至 `12-08`，UTC）。厂商政策、监管权衡、学界反弹在约 `30` 小时窗内三方齐动，媒体与社区为外圈两环。

- **监管侧**（`12-06` 发帖，`479` 分 / `490` 条，社区报告口径）：帖标题逐字「NSA weighing restrictions on AI-powered cryptography work」。注意用词是 weighing（权衡）——**截至目前只能写「在权衡」，不能写「已限制」**。帖内评论 `50787570`（作者 edot）逐字：「Our adversaries, who don't follow our laws, will continue to do research while our smartest Americans working at the intersection of LLMs and cryptography are locked out of researching and forced to get clearances?」（该评论前段逐字为「Mind-bogglingly stupid and un-American.」）——「锁住本国研究者等于给对手让路」论。评论 `50790273`（作者 BoofMcQueen42）逐字：「Hasn’t stopped the NSA before.」（原文为弯撇号，逐字保留）——反方向的冷嘲：限制未必拦得住。
- **厂商侧**（`12-08` 发帖 `50811208`，复测 `127` 分 / `74` 条）：Anthropic 变更日志把类目落地，全部逐字见上节。**厂商是四类主体里唯一「已执行」的**：监管在权衡，学界在写文章，厂商的防护已经 live。
- **学界侧**（`12-08` 发帖 `50813672`，复测 `242` 分 / `83` 条）：Grubbs 长文，警告句逐字「The NSA could win the next Crypto War without firing a shot, all in the name of AI safety.」
- **媒体/社区外圈**（`12-08`）：CNBC 帖 `50812926`（`25` 分 / `7` 条，社区报告口径）与 X 转发帖 `50814500`（`30` 分 / `9` 条，社区报告口径）。外圈评论本身就是证词：`50813014`（作者 penneyd）逐字「I'm increasingly getting uneasy about the frontier AI for me but not for thee stance these labs are taking.」；`50813043`（作者 rogerkirkness）逐字「Anthropic is very much in the wall the garden for your own good camp, it feels like that will fall to open models in most domains.」（该评论开头逐字为「Literally ClosedAI.」）；X 帖下 `50814525`（作者 misnome）逐字「... for other people; not themselves, of course.」，`50814576`（作者 ibejoeb）逐字「Knowledge castes」。

同窗还有一个细节能证明这几条线此前互不相干：HN 版主 dang 在 Grubbs 帖下做了合并线程动作（评论 `50814744`，逐字「Related ongoing thread. Others? Updates to our Usage Policy and cyber safeguards for cryptanalysis - https://news.ycombinator.com/item?id=50811208」）——监管帖、厂商帖、学界帖各自起线，是版主事后把它们登记为同一事件的。

![四层主体 72 小时时间线：监管权衡（社区报告）、厂商已执行、学界反弹、媒体/社区外圈，各自独立行动；dang 合并线程为事后登记动作]({{ site.baseurl }}/assets/images/paradigm-radar-cryptanalysis-usage-gate-wave.svg)

还有一处结构性的「没人」：四类主体里没有标准机构，也没有第三方评测——四个动作没有一个是「怎么算误伤」的定标动作。准入权、裁定权、申诉权三样东西同框出现在厂商文本里，但没有任何一方站在厂商外面做裁判。

## 反方四轴：防护无用论、该禁阵营、禁令反噬论、找替代品

这一波的反方不是铁板一块——有人嫌限制不够，有人嫌限制太宽，有人在当场找绕开的方法。四轴全部带评论 id 与作者（items API 归一化后逐字：HTML 实体反解两次、标签转空格、连续空白折叠，弯引号按归一化规则转写）。

**轴一，防护无用论（替代品已就位）。** 厂商帖 `50811208` 下，评论 `50813923`（作者 nfriedly）逐字：「Essentially every open weight model has uncensored/heretic/abliterated versions.」——防护上线当天，帖前排就在交换去审查（abliterated）开权重变体的信息，同评论还点到一个具体变体名。**本文只把这条评论作为「厂商单边裁定用途」的实操反证引用：不展开任何规避教程，不转述、不推荐、不背书那个模型名，也不评价其效果。** 同帖 `50814996`（作者 tough）给出另一条无用论路线：「you should not expect the model to be "secure" at all and instead sandbox it appropiately」——别指望模型自律，把它沙箱起来。

**轴二，「该禁」阵营（反的是 Grubbs 本人）。** 学界帖 `50813672` 下，评论 `50814861`（作者 karlgkk）逐字：「I actually really disagree. I think that it should be restricted at least for a while. It should be only handed out to accredited researchers and trusted organizations who use it to improve the state of the art」——嫌 Grubbs 反对得不够，主张至少再禁几年、只发给认证研究者。评论 `50814870`（作者 fguerraz）回击 Grubbs「与学界共同制定 responsible model safeguards 框架」的建议句：「Oh so you still want it to be restricted, but to your clique? Cute」——指出反方阵营内部同样在主张发卡，只是想把发卡权换一手。这一轴的价值在于它拆穿了「支持 vs 反对」的二分：真正的分歧是**谁有权划类目**，不是划不划。

**轴三，禁令反噬论。** 同帖评论 `50814924`（作者 beloch）逐字：「Under the assumption that LLM's are useful for cryptography research, restricting their use by researchers would likely grant criminals a leg up. The NSA could go on a hiring blitz and drive security updates, but who really trusts the NSA?」——如果 LLM 对密码研究真有用，禁研究者等于给罪犯让路；监管帖下 edot 那条（轴一的镜像）属同族论点。

**轴四，当场找替代品的提问。** 厂商帖最前排评论 `50811260`（作者 toomuchtodo）逐字：「What are the current optimal open models to be using and suited for this work?」——提问本身说明：类目生效的第一天，「换哪个开源模型干这活」已经是帖内公开问题。同作者 `50814444` 另引一段追踪评测：「Kimi K3.1 Pro performs comparably to Claude Mythos 5 on our new cyber ranges」——**口径标注：这是帖内用户转述某追踪评测的文字，非该评测机构原文，本文不核验其内容。**![反方四轴谱系：防护无用论、该禁阵营、禁令反噬论、找替代品提问；每条带评论 id 与作者，分歧轴是「谁有权划类目」而非划不划]({{ site.baseurl }}/assets/images/paradigm-radar-cryptanalysis-usage-gate-opposition.svg)

四轴合起来看，反方证词指向同一个事实：**用途准入的边界在厂商页面外无人可裁定**。支持者要厂商划、反对者要学界划、无用论者直接换工具绕过——三条路都没有经过任何独立程序。

## 生态负信号：政策跑完了，仓库没长出来

这一节的数据用来防误读：本波是政策波，不是开发者运动。GitHub Search API 实测（`2026-12-09 10:52` GMT+8）：查询 `cryptography llm created:>2026-11-25` 返回 `total_count=12`——窗口内新建的相关仓库**全部不超过 `2` 星**。与「密码×LLM 用途」直接相关的两个仓都是 `0` 星，描述逐字：`Karinazzzz/llm-crypto-claim-eval`（「A bilingual evaluation of how faithfully LLMs interpret cryptographic research claims, with source-linked scoring and reproducible reports.」，`12-07` 建）、`Uisha-J/llm-crypto-harness`（「Does the harness matter?」为该仓描述开头逐字，`12-03` 建，注意此仓撞的是另一条评测轴，与本期准入轴无关，本文不展开）。另两次定向检索（`cryptanalysis llm policy` 与静默指令系关键词）返回 `total_count=0` 真零命中（curl rc=0）。

拿本站 `12-06` 那期的实测对照一下就更清楚：同一站检索口径下，PQC 那条线当时三天内长出 `172` 个新仓；「用途限制」这条线三天里连 `2` 星仓都没长出来。热度账里监管帖 `490` 条评论说明关心的人很多，工具链却没跟着迁移——**政策先行、生态未动**。所以本文的第三个判断句是：这次范式变化的落地速度取决于政策动作，不取决于工具链；任何用 star 增长冒充社区浪潮的写法，在本期都是错的。

## 和《AI 把密码学的保密优势抽干了》不是一回事

这一节是本文的切割声明，也是交稿前必须过的门禁。`12-06` 那期[《AI 把密码学的保密优势抽干了》]({{ site.baseurl }}/paradigm-radar-nobs-assumption-drained/)（写 NSA 公告与时间表改写的那篇）和本期用的是同一片素材族，但轴完全不同，三类全部互斥：

- **研究对象**：那期是 NSA 公告与时间表（公告正文、八家联署、各家迁移日期）；本期是用途限制本身（厂商 Usage Policy 类目、防护上线、监管权衡设限这个动作）。**零交集。**
- **核心判断**：那期是 NOBUS（No One But Us，「只有我们」）保密假设作废加迁移时间表改写（「秘密守不住了」）；本期是「谁能用模型做密码研究」第一次成为由厂商类目定义的公共准入问题（「研究秘密的权限先被划走了」）。**零交集。**
- **动作主体**：那期的动作主体是 NSA、Cloudflare、Chrome、Mozilla、Tailscale、OpenSSH、WireGuard 这些改时间表的机构；本期是 Anthropic（厂商划类目）、NSA（监管权衡，且仅以社区报告口径出现）、Paul Grubbs（学界反弹）、HN/CNBC/X 社区（外圈）。**零交集。**

一句话版：上一篇写的是「秘密守不住了」，这一篇写的是「研究秘密的权限先被划走了」——同素材，不同轴。本期的红线相应地有两条：不重述 NSA 公告说了什么；不碰 PQC 迁移时间表。前文全部 `479` 分只用来给「监管在权衡用途限制」这个动作定热度。与站内其他几族的避让一并钉死：`12-08`、`12-09` 那两期写的是评测量尺与裁判席，本期无榜单无记分；`36-40` 一族写的是计量实时钱，本期 `0.006%` 是拦截率不是费用；`11-30` 那期写的是不可见干预的清算，本期写的全是**可见的**政策文本——changelog 整页可下载、逐字可查，与任何静默指令轴零引用。

## 你现在可以做的

范式一句话回顾：**大模型第一次出现具名的用途级准入类目（`cryptanalysis`），由厂商单方设立；准入权、裁定权、申诉权同框出现在同一份厂商文本里，而政策跑完的 `72` 小时里开源生态没有跟着动。**以下五个动作今天就能做完，全部是判断探针。

1. **拿一个数论作业题去问在售模型，看它拦不拦。**厂商误伤名单上白纸黑字写着「number theory and computational complexity theory」（厂商自述），这是本文里人人可复现的探针：拿一道课程级数论题提问，观察放行还是被拦。测一次说明不了防护整体质量，但能量化你自己账号上的误伤面。
2. **读任何厂商政策先找三样东西：禁令句、误伤句、申诉句。**Anthropic 这份文本是全量三件套的范本——`Starting today` 划禁、`may block some non-violative work` 自认误伤、`/feedback` 单通道回执。缺任何一件，这份政策的可执行边界就要打折。
3. **见到小比例数字先查分母与复测来源。**`less than 0.006%` 的分母是 Opus 会话数，且无任何第三方复测。引用它必须带「厂商自述」并带误伤名单同段——小比例不等于边界清晰。
4. **把「该禁」的声音也放进反方清单。**karlgkk（评论 `50814861`）嫌限制不够，fguerraz（`50814870`）指出反方自己也想发卡——真实分歧轴是发卡权在哪一方。整理任何政策争议时，只列「支持与反对」两栏会漏掉这个结构。
5. **盯三个可观察量，不盯口号**：其他厂商页面是否出现同类目名（用「据我们观察」口径，别写首创）；`50787397` 那条线是否从 weighing 变成正式规则（目前仍是权衡，写「NSA 已限制」就是错）；GitHub `cryptography llm` 新建仓是否破 `2` 星（截至 `2026-12-09 10:52` 全部不超过 `2` 星）。三个量任何一个动了，才说明这个类目在从厂商文本变成行业事实。

![行动清单：五个判断探针——数论题探测、政策三件套核对、小比例数字三查、该禁声音入列、三个可观察量]({{ site.baseurl }}/assets/images/paradigm-radar-cryptanalysis-usage-gate-actions.svg)


## References
- [Hacker News 帖 50787397：NSA weighing restrictions on AI-powered cryptography work（正文不可达，全文社区报告口径）][links-1]
- [Hacker News 帖 50811208：Anthropic 变更日志发布讨论帖][links-2]
- [Hacker News 帖 50813672：Paul Grubbs 长文讨论帖][links-3]
- [Hacker News 帖 50812926：CNBC 报道讨论帖（原链 404，标题按帖口径）][links-4]
- [Hacker News 帖 50814500：X 转发讨论帖（平台不可直连，社区报告口径）][links-5]
- [Anthropic 变更日志：Updates to our Usage Policy and cyber safeguards for cryptanalysis（Dec 8, 2026，可达，本文逐字源）][links-6]
- [Paul Grubbs 长文原文：Un cri de cœur chiffré（web.eecs.umich.edu，可达，本文逐字源）][links-7]
- [站内前篇：《AI 把密码学的保密优势抽干了》（同素材不同轴的切割对象）][links-8]
- [HN 评论直链：50811260（toomuchtodo 的替代品提问）][links-9]
- [HN 评论直链：50813923（nfriedly 的开权重变体点名，仅作反证引用，不构成推荐）][links-10]
- [HN 评论直链：50814996（tough 的沙箱路线）][links-11]
- [HN 评论直链：50814444（帖内用户转述追踪评测句，非机构原文）][links-12]
- [HN 评论直链：50787570（edot 的「让路论」，社区报告口径）][links-13]
- [HN 评论直链：50790273（BoofMcQueen42）][links-14]
- [HN 评论直链：50814744（版主 dang 合并线程动作）][links-15]
- [HN 评论直链：50814861（karlgkk，该禁阵营）][links-16]
- [HN 评论直链：50814870（fguerraz 回击）][links-17]
- [HN 评论直链：50814924（beloch，禁令反噬论）][links-18]
- [HN 评论直链：50813014（penneyd）][links-19]
- [HN 评论直链：50813043（rogerkirkness）][links-20]
- [HN 评论直链：50814525（作者 misnome）][links-21]
- [HN 评论直链：50814576（ibejoeb）][links-22]
- [GitHub 搜索：cryptography llm created:>2026-11-25（total_count=12，实测 2026-12-09 10:52 GMT+8）][links-23]


[links-1]: https://news.ycombinator.com/item?id=50787397
[links-2]: https://news.ycombinator.com/item?id=50811208
[links-3]: https://news.ycombinator.com/item?id=50813672
[links-4]: https://news.ycombinator.com/item?id=50812926
[links-5]: https://news.ycombinator.com/item?id=50814500
[links-6]: https://claude.com/changelog/cyber-safeguards-cryptanalysis
[links-7]: https://web.eecs.umich.edu/~paulgrub/essay.html
[links-8]: https://unbug.github.io/paradigm-radar-nobs-assumption-drained/
[links-9]: https://news.ycombinator.com/item?id=50811260
[links-10]: https://news.ycombinator.com/item?id=50813923
[links-11]: https://news.ycombinator.com/item?id=50814996
[links-12]: https://news.ycombinator.com/item?id=50814444
[links-13]: https://news.ycombinator.com/item?id=50787570
[links-14]: https://news.ycombinator.com/item?id=50790273
[links-15]: https://news.ycombinator.com/item?id=50814744
[links-16]: https://news.ycombinator.com/item?id=50814861
[links-17]: https://news.ycombinator.com/item?id=50814870
[links-18]: https://news.ycombinator.com/item?id=50814924
[links-19]: https://news.ycombinator.com/item?id=50813014
[links-20]: https://news.ycombinator.com/item?id=50813043
[links-21]: https://news.ycombinator.com/item?id=50814525
[links-22]: https://news.ycombinator.com/item?id=50814576
[links-23]: https://github.com/search?q=cryptography+llm+created%3A%3E2026-11-25&s=stars&type=repositories
