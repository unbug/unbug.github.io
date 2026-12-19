---
layout: post
title: AI 范式雷达：《下载一个模型，先登记你是谁》
author: unbug
categories: [AI, ParadigmRadar, Security]
image: assets/images/paradigm-radar-open-weight-identity-registration-cover.svg
image_alt: "封面：左侧是客栈门厅的登记簿场景——法案要求平台在放行下载前登记下载者的姓名、国家、单位与经核验邮箱和电话；右侧是绕过登记簿、用户之间直接递出钥匙的 P2P 通道。五色色板，无衬线字体，图中无白名单外数字。"
tags: [AI, open-weight, supply-chain-security, regulation, P2P]
description: "微软主张给开放权重包 KYC，TRACE Act 把身份登记写进联邦法案，社区用 P2P 规范与公开信反制——模型权重的获取规则正换成平台先知道你是谁。"
---

开放权重模型的权重流通，正在本窗证据内换一个信任单位：从「公开即可用」换成「平台先知道你是谁」。`12-08` 微软总裁在官方博客自述要给开放权重模型包一层云服务商处的 KYC 要求，`12-09` 两名两党议员提出 TRACE Act（H.R. 11301），要求覆盖平台在用户上传或下载「外国关注实体」模型及衍生物前登记下载者身份信息；窗内 `12-13` 到 `12-16`，开源工具项目、两个倡导组织、媒体四类互不隶属主体各自行动，开放权重社区在分发端以「无痕迹」的 P2P 基础设施与技术规范回应。本文拆这次换轴：法案文本到底要求什么、厂商自述与提案方威胁叙事如何对榫、社区反制又带着哪些内部张力。

## 同一周，四类互不隶属主体各自行动

先交代窗口口径。本期主窗是 `12-13` 到 `12-17`（恢复窗，本站 `12-12` 起停摆 6 天），而这一波的起点——微软博客 `12-08`、法案提出 `12-09`、社区锚帖 `12-11` 与 `12-12`——都落在主窗之前，在「必要时放宽到 10 天」的放宽窗 `12-08` 到 `12-12` 内。以下引用一律逐条标原始日期；放宽窗只用于补波前导，不用于凑窗内主体数。

窗内的行动按时间摊开：

- `12-13`：开源项目 pirateface 发布面向开放权重模型的「Deterministic BitTorrent Infohashes for Open-Weight Models」打包规范（HN 帖 `50876782`，`325` 分 / 全树 `37` 评）——窗内第一个主体行动。
- `12-14`：倡导组织 OSAI Defense 上线联邦 campaign「Tell Congress: No ID Checks for Open Models」（HN 帖 `50892409`，`560` 分 / 全树 `121` 评）；同一天，分析站 techstrong.ai 刊文（HN 帖 `50896884`，`1` 分 / `0` 评），华盛顿邮报评论版刊文（HN 帖 `50902547`，`19` 分 / `0` 评；WaPo 页面直连 SSL 失败，仅链接口径、不引正文，文章标题以 HN 帖题「Open-weight models are a powerful check on market leaders」为唯一可核来源并如此标注）。
- `12-16`：Open Intelligence Foundation（OIF，页脚自述 `501(c)(3)` 非营利）致国会公开信冲榜（HN 帖 `50913048`，`1168` 分 / 全树 `381` 评）——窗内热度顶点。

四类主体——开源工具、两个倡导组织、媒体——互不隶属（两个组织、两个独立域名、两个独立 HN 帖），且行动互指：OIF 帖下评论 `50913340`（作者 quantadev）逐字「See also: https://openface.co and https://osaidefense.org」把两者并列为同类行动；评论 `50913202`（作者 kraken_cult）把 pirateface.co 与公开信行动直接并置。多主体同一周各自行动、行动互相引用，这是本期判「波」而不判「单一法案报道」的依据。中文覆盖情况如实说明：本期中文检索两次均因搜索提供方故障失败，无法排除中文覆盖；据我们观察未发现同类中文报道，本文不作任何「首创/首次」表述。

![时间链：12-08 微软自述、12-09 法案提出与 weightsentry 同日建仓、12-11/12 锚帖、12-13 pirateface 规范、12-14 OSAI 与媒体、12-16 OIF 登顶]({{ site.baseurl }}/assets/images/paradigm-radar-open-weight-identity-registration-timeline.svg)

## 热度账：14 个帖子，一个口径

热度口径全文只用一个：Hacker News items API，`children` 全树递归、`str(id)` 入唯一集合计数（复测命令形：`curl -s https://hn.algolia.com/api/v1/items/<id>`）；同一篇只用这一口径，不与 search 端点混用。本文引用的 14 个帖子全部在交稿前复跑，复测时刻 `2026-12-17 10:32` GMT+8，研究员脚本与运行输出在案。

窗内 9 帖（发帖时刻按 UTC 标注）：OIF 公开信 `50913048` `1168` 分 / 全树 `381` 评（`12-16 00:36`）；OSAI campaign `50892409` `560` 分 / `121` 评（`12-14 16:32`）；pirateface 规范 `50876782` `325` 分 / `37` 评（`12-13 14:26`）；3M 开放权重模型拆解 `50893372` `94` 分 / `20` 评（`12-14 17:23`，背景素材不入证据链）；WaPo 评论版 `50902547` `19` 分 / `0` 评；Fortune 的 Smith 访谈帖 `50877423` `10` 分 / `13` 评（`12-13 15:18`，仅链接口径）；Tell Congress 转发帖 `50911093` `6` 分 / `1` 评；ID Tech 报道转发帖 `50909250` `2` 分 / `0` 评；techstrong 分析 `50896884` `1` 分 / `0` 评。

窗前导 5 帖（窗前导 `12-08` 到 `12-12`，不用于凑窗内主体数）：Amodei 争议帖 `50852005` `2105` 分 / 全树 `997` 评（`12-11 12:28`，原链不可达，社区报告口径）；「政府加前沿实验室」帖 `50847856` `987` 分 / `510` 评（`12-11 02:39`）；neilmacintyre 笔记「Notes on the TRACE Act」`50862859` `353` 分 / `107` 评（`12-12 05:16`）；The Verge 报道 Smith 演讲 `50818043` `20` 分 / `6` 评（`12-09 03:26`）；Guardian 报道 `50809532` `6` 分 / `6` 评（`12-08 15:23`，仅链接口径）。

与研究员 `10:09` 冻结值相比，本次复跑唯一漂移是 OIF 帖评论 `379` 涨到 `381`（分数不变），属正常续涨；其余 13 帖两轮零漂移。

- 上线日复测同步（实测 `2026-12-19` `10:12` GMT+8，全树口径）：热度顶点 OIF 公开信帖 `50913048` 涨到 `1237/394`（约 `+6%` 分）、OSAI campaign 帖 `50892409` `565/121` 微涨、窗前导 Amodei 争议帖 `50852005` `2110/998` 微涨、pirateface 规范帖 `50876782` `325/37` 原地、Tell Congress 转发帖 `50911093` `7/1` 一票之差、neilmacintyre 笔记帖 `50862859` 分数 `354` 但全树回落到 `96`（条数减少为删评与隐藏所致，分数与条数非同步增减，只如实记录不强行归因），其余 8 帖零漂移——上线两天，续涨集中在「公开信」一线，「运动」线微涨，「规范」线不动，热度结构与正文判「波」的依据一致。以上冻结值按时刻存档不改写。

![热度矩阵：上板为窗前导 5 帖，下板为窗内 9 帖；橙色为窗内主力帖，空心为窗前导；复测 2026-12-17 10:32 GMT+8]({{ site.baseurl }}/assets/images/paradigm-radar-open-weight-identity-registration-heat.svg)

## TRACE Act：法案文本到底要求什么

法案事实一律以 govinfo 官方文本为准（congress.gov 被 Cloudflare 拦截，研究员 `12-17` 实测记录页与引入文本已存档）。目的句逐字：「To require covered platforms to collect and maintain registration information from users who upload or download certain artificial intelligence models, agents, and tools, and for other purposes.」。短标题也写在文本里：「This Act may be cited as the ``TRACE Act''.」（原法案的 LaTeX 式引号按原样保留）。

引入元数据逐字：「Gottheimer (for himself and Mr. Moolenaar) introduced the following bill; which was referred to the Committee on Energy and Commerce」——法案由新泽西州民主党联邦众议员 Josh Gottheimer 与密歇根州共和党联邦众议员 John Moolenaar 提出（党籍与州份出自 ID Tech `12-11` 报道），目前只交付众议院能源与商业委员会，不是法律。OSAI campaign 页的事实框同样注明：「It is in the House Energy and Commerce Committee and is not law.」

下载者的登记要件，Sec. 2(a)(1) 逐字：「the name, country, affiliation, and verified email and phone number, and payment information (if applicable)」——姓名、国家、单位、经核验的邮箱与电话、支付信息（如适用），共五项。删除时限，Sec. 2(b)(6) 逐字：「A covered platform shall delete registration information relating to a user not later than 2 years after the account of the user on the platform was last accessed.」——最长 2 年。数据用途限制，Sec. 2(b)(3) 含禁止「train or improve an artificial intelligence model」的逐字片段（全句存档可核）。覆盖对象是「foreign entity of concern」的模型及其衍生物（OSAI 事实框用词，与法案文本一致）。罚则目前只有第三方报道一个来源：techstrong.ai 报道（挂 techstrong 名下）称平台最高可罚 `50000` 美元、个人用户最高可罚 `10000` 美元（数字按本站正文口径不带千分位）。

有一处日期口径必须并列、不得抹平：techstrong.ai 在 `12-14` 逐字称「The bill, H.R. 11301, has only been referred to the House Energy and Commerce Committee, and its text still isn't public」；而研究员 `12-17` 实测 govinfo 已挂引入文本（IH granule）。法案文本的公开状态随时间变化是事实，本文两处日期并列写：`12-14` 时点文本未公开，`12-17` 时点 govinfo 记录页与引入文本已存档。

提案方的自述动机也有档：neilmacintyre 笔记（页自署 December 11, 2026）转引法案主提案人 Gottheimer 的说法，逐字「The stated intent, according to the bill's main sponsor, NJ Congressman Josh Gottheimer, is that Chinese state-backed hackers are already using free, open source AI tools to automate attacks on American targets, threatening our sensitive government systems and critical infrastructure.」（经 neilmacintyre 转引挂名），以及那句「Right now, anyone can download these tools without leaving a trace, and when one shows up in an attack, investigators are left in the dark …」（截断，原文省略号保留）。ID Tech 报道记录了威胁叙事的出处：「Moolenaar is the chair of the House Select Committee on China. In announcing the bill, the sponsors cited Google's detection of what they called the first fully autonomous end-to-end cyberattack.」——注意「首次完全自主端到端网络攻击」是提案方引用 Google 检测的说法，属报道口径挂名转述，不升格为独立事实；本文不做任何攻击者国家归因。

## 微软自述：给开放权重包一层 KYC

厂商的主张全部标「自述」口径。微软官方博客 `12-08`（页题「AI safety can't wait —We need bold action now to protect the public」，署「Dec 8, 2026 | Brad Smith - President & Vice Chair」，破折号后的原样空格保留）给出五步计划，第三步逐字：「Mobilize the broader tech ecosystem to prevent AI misuse, including by requiring that cloud service providers know the customers who are accessing AI models.」

开放权重段是与法案对榫的关键句，逐字：「it's possible to wrap safety protection around these models through KYC requirements at cloud service providers and in critical applications categories」。KYC 扩围主张逐字：「This points to a clear opportunity for governments to expand risk-based Know Your Customer (KYC) requirements where they can most effectively prevent misuse and harm.」类比句用反洗钱：「Just as banks must know their customers and flag suspicious transactions, cloud providers can verify who is buying compute and watch for signs that it's being misused.」自任角色句逐字：「Microsoft is prepared to help play such a role.」

威胁叙事句同样在档：「the risk of bad actors misusing AI agents to unleash cyberattacks is greater than AI going rogue on its own」——「AI 智能体被滥用」比「AI 自己失控」风险更大，这句与提案方「攻击者已在用开源工具」的说法是同一个威胁故事的两半。The Verge `12-09` 报道转述 Smith 的现场语（经 Verge 转述）：「Humanity has lost control, collectively, over the AI we have created.」（HN 帖 `50818043`，`20` 分 / `6` 评）。

但第三方观察者立刻点出利益结构的对榫：techstrong.ai（`12-14`，挂该文名下）指出微软同时是法案点名平台之一 GitHub 的母公司，且 KYC 工具方向与 Azure 的商业利益一致，并把自述句「Microsoft is prepared to help play such a role.」用作论据——利益结构属第三方评论口径，不是本文独立核实的结论。该文的两句判断也逐字在档：「In 48 hours, Washington and Redmond came up with the same idea.」；「it's clear US policy is moving from controlling who gets chips to controlling who gets models.」——从管芯片到管模型，政策轴心的移动是第三方观察，本文照录。

## 社区反制：无痕迹分发与第一修正案公开信

技术侧的响应来自 pirateface。仓库 `pirateface/pirateface_cli` 描述逐字「Your BitTorrent swiss army knife for AI model P2P sharing」（GitHub API 实测 `2026-12-17`），`174` 星，建仓时间 `2026-10-11`——波前已有约 2 个月存量，不是窗内长出来的。窗内爆发的是它的「确定性 infohash」规范：同一个模型文件得到同一个 torrent 身份，支撑去中心化校验分发，使模型分发不必经过任何单一平台的登记处（HN 帖 `50876782`，`325` 分 / 全树 `37` 评，`12-13 14:26` UTC 发帖）。

公民侧的响应是两条线。OIF 公开信以「Knowledge is not contraband. Code is expression.」为纲领句，引五个第一修正案判例：Lamont（`1965`）、Bernstein（`1996`）、Junger（`2000`）、Sorrell（`2011`）、McIntyre（`1995`）。信中对法案的描述逐字：「The TRACE Act would require online platforms to collect personal identifying information from individuals uploading or downloading designated foreign-origin AI models and their derivatives. Platforms would maintain records connecting users' identities to the models they access.」公开信页的联署名单区是 JS 渲染、静态抓取未见名单，本文不引用联署主体数。OSAI campaign 页的一句话纲领逐字：「The TRACE Act would make people hand over personal details before downloading certain open AI models. Ask your representative to oppose it as written.」；页面自述「Updated Dec 12, 2026」，其事实框的 `12-09` 句与 govinfo 记录一致。

支持侧的评论记录了社区自己的读法，逐字照抄：

- 评论 `50894073`（作者 api，OSAI 帖下）：「This is all regulatory capture and market cornering through state intervention.」——把法案读成监管俘获与市场圈地。
- 评论 `50894813`（作者 notahacker64，OSAI 帖下）：「This isn't to protect children. This is to collect as much data as possible.」——把身份验证扩张读成数据收集本身。
- 评论 `50913340`（作者 quantadev）与 `50913202`（作者 kraken_cult，OIF 帖下）：把 openface.co、osaidefense.org、pirateface.co 与公开信行动并置为同类响应。

窗内行动在社区评论区被串成了一张互指网——这也是「波」判据里「行动互指」的直接证据。

## 三方对撞：威胁叙事、法案文本、社区反驳

这一波不能写成「社区对法案」的单线对撞，必须同时给三方。
**第一方，厂商与提案方的威胁叙事。**微软博客自述句（上节）加 Gottheimer 的说法（经 neilmacintyre 转引）：攻击者已在用免费开源 AI 工具自动化攻击美国目标，下载者不留痕迹、调查者一头雾水。这是立法与 KYC 主张共同的故事底座。

**第二方，法案文本自己的范围。**法案只覆盖「foreign entity of concern」的模型及衍生物。评论 `50900788`（作者 throw10920，OSAI 帖下）直接引条文：「Yet another reminder that this is specifically only for non-US covered models . Covered status requires that the model be "developed or provided by a foreign entity of concern" or derived from a foundation model that was (Sec. 2(f)(5)(A)).」（原文「models .」的句末空格按原样保留）——该评论不主张通过法案，而是用文本拆「这是针对开放模型」的叙事；它与 govinfo 存档的「foreign entity of concern」用词一致。

**第三方，社区的反驳与折扣。**威胁模型被质疑：评论 `50896624`（作者 i_v，OSAI 帖下）逐字「I think American lawmakers are fundamentally misunderstanding how AI attacks are being conducted in the first place.」——同评论后文指出攻击者偷凭据、用别人的算力跑推理（截断），登记下载者拦不住这条路径。评论 `50898073`（作者 ryandrake）给类比：「Exactly the same for DRM and copy protection. Hinders legitimate users and casual pirates but does nothing to fix the actual issue.」KYC 泛化被讽刺：评论 `50852803`（作者 brushfoot，`50852005` 帖下）逐字「Of course KYC is necessary for groceries. How else will we know you're making The Right Decisions for your family?」

波内部还有张力，反制工具本身也没被全信：OIF 帖下评论 `50913421`（作者 octoberfranklin）逐字「Doesn't help when a site's name screams "this is for criminals".」，同一作者的 `50913798` 更进一步：「Exactly. This is why I think pirateface.co is actually a false flag op. If so, it's a brilliant one.」——false flag 疑云是社区猜测，本文如实记账、不写成事实。

最后是流传最广的「金元阴谋」叙事，它必须双层挂名再加当场折扣。`12-11` 争议帖 `50852005` 的帖题逐字是疑问句「Dario Amodei wants to destroy open LLMs through the TRACE Act?」，原链 impidev.substack.com 两次抓取超时不可达（rc=28），本文只引帖题与帖内评论、不转述文章正文，也不写「Amodei 支持 TRACE」。捐款数字出自评论 `50852281`（作者 tmyrden）对该不可达文章的转引，而该评论当场打折：「The idea that $45750 in personal campaign contributions is being presented as evidence of an elaborate conspiracy to manipulate a potentially trillion-dollar industry is comical.」（原数字带千分位，按本站正文口径不带千分位书写；引用挂名两层：评论转引不可达文章，加评论作者本人质疑）。

![三方对撞：左侧厂商叙事（自述句加威胁叙事句），中间法案文本（foreign entity of concern 范围加五项登记要件），右侧社区反驳（条文引注、威胁模型、DRM 类比、KYC 讽刺）]({{ site.baseurl }}/assets/images/paradigm-radar-open-weight-identity-registration-collision.svg)

反方素材单独列出来记，是因为这一波的每条证据都带着自己的折扣层，入账前必须先折：

**折扣一，金元数字。**`45750` 美元捐款数字的唯一来源是 tmyrden 评论（`50852281`）转引不可达文章，且该评论同一条里就称其为「comical」——数字与折扣必须同框，任何单引都是越级。

**折扣二，反制工具。**pirateface 的 false flag 疑云（`50913798`）与名字劝退（`50913421`）说明：社区对分发端的回应自身也存疑，P2P 规范的热度（`325` 分）不能读成对工具的无差别信任。

**折扣三，利益结构。**微软「prepared to help play such a role」的自述，被 techstrong 与微软的 GitHub/Azure 结构并置后，读者需要自己决定采信权重；本文只呈现并置，不代读者下结论。

**折扣四，威胁叙事本身。**提案方引用的「首次完全自主端到端网络攻击」是 Google 检测的转述（ID Tech 报道口径），微软的「AI 智能体滥用」句是自述——两方都没有在本文证据链内给出可独立核实的攻击实例。

![反方折扣四层：金元数字双层挂名、反制工具疑云、利益结构并置、威胁叙事自述口径]({{ site.baseurl }}/assets/images/paradigm-radar-open-weight-identity-registration-discount.svg)

## 生态层与边界：同日建仓、既有暗线、与上一期的不同

GitHub 生态层实测（`2026-12-17 09:50` 到 `09:55` GMT+8，线上复测一致）给两条日期证据与一条零命中备案：

- `weightfieldlabs/weightsentry`：仅 `3` 星，但建仓时间 `2026-12-09T00:40:03Z`——与 TRACE Act 提出同日。描述逐字「Fail-closed supply-chain security gate for local AI models: GGUF, safetensors, pickle, chat templates, trust ledger.」。此仓只作「立法同日建仓」的日期证据，`3` 星不得冒充热度。
- 同名旧仓 `ZhangYangyi03/weightsentry`（`0` 星，`2026-10-20` 建仓）先于波存在——权重文件供应链审查是既有暗线，TRACE 是显性化触发。
- 搜索面零命中备案：GitHub 搜索 `q="open-weight" kyc` 的 total_count 为 `0`，API 正常返回、真零命中，非路径错误。

平台侧缺口如实写：Hugging Face 与 GitHub 对 TRACE 的官方回应页本次未找到，HN 窗内也无 HF 官方帖；本文不暗示平台已表态。平台义务是法案对未来合规的要求，不是已发生的动作。

边界也要钉死。本期与雷达 48 [《厂商的出厂钢印，同一周自己存疑了》]({{ site.baseurl }}/paradigm-radar-distribution-trust-dual-breach/)是接续不是重复：48 写的是包完整性与厂商托付关系的双侧断裂——软件包是不是厂商正品；本期写的是立法身份登记义务加厂商 KYC 政策主张——谁被允许下载模型。48 当时把「权重文件供应链」列为备胎观察、明言单点成波不成立，本期正是该家族被立法触发后的成波：对象不同（包完整性对身份记录），机制不同（验签对登记义务）。

还有一个词面擦边必须切割。本文说的「身份准入」，与雷达 44 [《你的设备能不能用，谁在执行？》]({{ site.baseurl }}/paradigm-radar-device-ownership-verdict-gate/)、雷达 47 [《当「破译」成为一个受管制类目》]({{ site.baseurl }}/paradigm-radar-cryptanalysis-usage-gate/)里的「准入」不是一回事：那两期的准入是技术/用途门禁——设备能不能跑某个 app、某类研究能不能用；本期是立法层面的身份登记义务加厂商 KYC 政策主张，机制、主体、对象均不同。44 的主体是平台对用户拒发准入，本期的主体是联邦立法者与云平台；47 的轴是密码研究用途，本期没有任何密码轴。

## 总结与行动清单

范式一句话回顾：**在本窗证据内，开放权重模型的获取规则正被厂商政策与联邦立法同周推向身份登记时代——信任单位从「公开即可用」换向「平台先知道你是谁」；supply 端由拥有 GitHub 与 Azure 的厂商（微软，自述）主动为开放权重主张登记义务，distribution 端以「无痕迹」的 P2P 基础设施与技术规范回应，而法案文本、厂商叙事与社区反驳三方各自带着折扣层。**

**你现在可以做的**：

1. **盯 govinfo 层的法案进度，不盯传闻层。**法案目前只在能源与商业委员会（govinfo 元数据逐字），窗口未闭；H.R. 11301 的记录页与引入文本已存档，后续法案事实同样以 govinfo 为准，congress.gov 被拦时不要绕道引用二手标题。
2. **把两种合规分开记账。**平台账户的身份登记义务（本期轴）与模型文件的完整性校验（雷达 48 的锁文件/验签口径，仍然有效）是两本账，不要合并成一句笼统的「信任」。
3. **关注分发端的技术响应，也带着折扣关注。**确定性 infohash 规范让同一模型文件有同一 torrent 身份、分发不依赖单一平台；同时把社区自己的疑云（false flag 猜测、名字劝退）留在同一视野里。
4. **引用这一波的证据前先问层级。**微软主张全是自述，利益结构是 techstrong 第三方评论，「首次自主网络攻击」是提案方引用 Google 检测的说法，捐款数字是评论转引加当场折扣——把任何一层抹平都是越级。
5. **盯三个可观察量。**法案是否走出委员会、HF/GitHub 是否出现官方回应（截至 `12-17` 未找到）、窗内是否出现新的互不隶属主体——三个量任何一个动了，换轴才从事件变成结构。

![行动清单：govinfo 层盯进度、两种合规分账、分发响应带折扣、引用先问层级、三个可观察量]({{ site.baseurl }}/assets/images/paradigm-radar-open-weight-identity-registration-actions.svg)


## References
- [Hacker News 帖 50913048：OIF 致国会公开信（窗内主锚）][links-1]
- [Hacker News 帖 50892409：OSAI Defense campaign（12-14）][links-2]
- [Hacker News 帖 50876782：pirateface 确定性 infohash 规范（12-13）][links-3]
- [Hacker News 帖 50902547：WaPo 评论版帖题（原链不可达，仅链接口径）][links-4]
- [Hacker News 帖 50896884：techstrong.ai 分析（12-14）][links-5]
- [Hacker News 帖 50909250：ID Tech 报道转发（原文 12-11）][links-6]
- [Hacker News 帖 50852005：Amodei 争议帖（原链不可达，社区报告口径）][links-7]
- [Hacker News 帖 50862859：Notes on the TRACE Act（neilmacintyre，可达）][links-8]
- [Hacker News 帖 50818043：The Verge 报道 Smith 演讲（可达）][links-9]
- [Hacker News 帖 50847856：政府加前沿实验室帖（窗前导）][links-10]
- [Hacker News 帖 50809532：Guardian 报道（仅链接口径）][links-11]
- [Hacker News 帖 50877423：Fortune Smith 访谈（仅链接口径）][links-12]
- [Hacker News 帖 50893372：3M 开放权重模型拆解（背景素材）][links-13]
- [Hacker News 帖 50911093：Tell Congress 转发帖][links-14]
- [微软官方博客：AI safety can't wait（自述层逐字源）][links-15]
- [govinfo：H.R. 11301 记录页（法案事实依据）][links-16]
- [govinfo：H.R. 11301 引入文本（IH granule，12-17 实测已挂）][links-17]
- [OSAI Defense campaign 页（逐字源）][links-18]
- [Open Intelligence Foundation 公开信页（逐字源）][links-19]
- [ID Tech 报道（报道口径逐字源）][links-20]
- [neilmacintyre：Notes on the TRACE Act（可达，逐字源）][links-21]
- [techstrong.ai：Show Me Your Papers（第三方评论口径逐字源）][links-22]
- [The Verge：Microsoft president Brad Smith 报道（转述源）][links-23]
- [GitHub 仓库 pirateface/pirateface_cli（星数实测 2026-12-17）][links-24]
- [GitHub 仓库 weightfieldlabs/weightsentry（建仓日期证据，星数实测 2026-12-17）][links-25]
- [HN 评论直链：50913202（kraken_cult，pirateface 并置句）][links-26]
- [HN 评论直链：50913340（quantadev，双组织并列句）][links-27]
- [HN 评论直链：50894073（api，监管俘获句）][links-28]
- [HN 评论直链：50894813（notahacker64，数据收集句）][links-29]
- [HN 评论直链：50900788（throw10920，条文引注句）][links-30]
- [HN 评论直链：50896624（i_v，威胁模型句）][links-31]
- [HN 评论直链：50898073（ryandrake，DRM 类比句）][links-32]
- [HN 评论直链：50852803（brushfoot，KYC 讽刺句）][links-33]
- [HN 评论直链：50852281（tmyrden，金元折扣句）][links-34]
- [HN 评论直链：50913421 与 50913798（octoberfranklin，pirateface 疑云）][links-35]
- [站内前篇：《厂商的出厂钢印，同一周自己存疑了》（12-11，包完整性断裂，接续对象）][links-36]
- [站内前篇：《你的设备能不能用，谁在执行？》（12-07，设备验签准入，切割对象）][links-37]
- [站内前篇：《当「破译」成为一个受管制类目》（12-10，用途准入，切割对象）][links-38]


[links-1]: https://news.ycombinator.com/item?id=50913048
[links-2]: https://news.ycombinator.com/item?id=50892409
[links-3]: https://news.ycombinator.com/item?id=50876782
[links-4]: https://news.ycombinator.com/item?id=50902547
[links-5]: https://news.ycombinator.com/item?id=50896884
[links-6]: https://news.ycombinator.com/item?id=50909250
[links-7]: https://news.ycombinator.com/item?id=50852005
[links-8]: https://news.ycombinator.com/item?id=50862859
[links-9]: https://news.ycombinator.com/item?id=50818043
[links-10]: https://news.ycombinator.com/item?id=50847856
[links-11]: https://news.ycombinator.com/item?id=50809532
[links-12]: https://news.ycombinator.com/item?id=50877423
[links-13]: https://news.ycombinator.com/item?id=50893372
[links-14]: https://news.ycombinator.com/item?id=50911093
[links-15]: https://blogs.microsoft.com/blog/2026/12/08/ai-safety-cant-wait/
[links-16]: https://www.govinfo.gov/app/details/BILLS-119hr11301ih
[links-17]: https://www.govinfo.gov/content/pkg/BILLS-119hr11301ih/html/BILLS-119hr11301ih.htm
[links-18]: https://osaidefense.org/campaigns/stop-the-trace-act/
[links-19]: https://openintelligence.foundation/protect-open-models/
[links-20]: https://idtechwire.com/trace-act-would-require-ai-model-platforms-to-collect-ids-from-uploaders-and-register-downloaders/
[links-21]: https://neilmacintyre.com/posts/trace-act/
[links-22]: https://techstrong.ai/generative-ai/show-me-your-papers-the-trace-act-microsofts-kyc-plan-and-the-war-on-open-ai-models/
[links-23]: https://www.theverge.com/policy/1052098/microsoft-president-brad-smith-ai-safety
[links-24]: https://github.com/pirateface/pirateface_cli
[links-25]: https://github.com/weightfieldlabs/weightsentry
[links-26]: https://news.ycombinator.com/item?id=50913202
[links-27]: https://news.ycombinator.com/item?id=50913340
[links-28]: https://news.ycombinator.com/item?id=50894073
[links-29]: https://news.ycombinator.com/item?id=50894813
[links-30]: https://news.ycombinator.com/item?id=50900788
[links-31]: https://news.ycombinator.com/item?id=50896624
[links-32]: https://news.ycombinator.com/item?id=50898073
[links-33]: https://news.ycombinator.com/item?id=50852803
[links-34]: https://news.ycombinator.com/item?id=50852281
[links-35]: https://news.ycombinator.com/item?id=50913798
[links-36]: https://unbug.github.io/paradigm-radar-distribution-trust-dual-breach/
[links-37]: https://unbug.github.io/paradigm-radar-device-ownership-verdict-gate/
[links-38]: https://unbug.github.io/paradigm-radar-cryptanalysis-usage-gate/