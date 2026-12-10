---
layout: post
title: AI 范式雷达：《厂商的出厂钢印，同一周自己存疑了》
author: unbug
categories: [AI, ParadigmRadar, Security]
image: assets/images/paradigm-radar-distribution-trust-dual-breach-cover.svg
image_alt: "封面：a 面板为供给侧家族热度条形（主锚帖 50807594 为 798 分/全树 346 评、升级帖 50825254 为 432/147、需求侧帖 50827884 为 450/161、TDF 自述帖 50810194 为 355/97；Hacker News items API 全树递归口径，复测 2026-12-10 12:08 GMT+8）；b 面板为出厂钢印的两本账对照——供给侧：厂商自有管道失守（CI 系统 12-05 发现恶意活动、12-09 HCP Terraform 停服）；需求侧：用户改投行动（TDF 自述月下载 11 月逼近 600 万、同比 +61.6%）；底注：签名密钥被盗为第三方与媒体层级、当事方未确认外泄，TDF 曲线为基金会自述无第三方复测，The Register 两链按社区报告口径"
tags: [AI, AI-Agent, supply-chain-security, CI-CD, trust]
description: "HashiCorp 自述 CI 凭据疑外泄并停掉整个托管服务，同一周 LibreOffice 自述下载与捐赠创纪录：官方渠道这根出厂钢印，供给与需求同周各裂一道。"
---

`2026-12-05` 到 `12-10` 的这一周，「官方渠道发出来的东西就是正品」这条默认假设同时挨了两刀：HashiCorp 自述 CI 系统遭恶意活动、发布环节凭据疑被未授权访问并直接停掉整个托管服务；The Document Foundation 同周自述下载与捐赠创纪录，用户在评论区自述紧急退订。四条线合起来的范式落点：**分发信任的计价单位，正在从「渠道身份」换成「可自查的工件」——锁文件钉版本、避开自动升级、给托付关系加停服变量；厂商背书第一次在主流基础设施工具上不再是充分条件，而下载量这类旧信任信号，本身也被拉上了审判席。**本期写的就是这个「双侧同周断裂」：与 `10-30` 那期[《官方渠道沦陷之后》]({{ site.baseurl }}/paradigm-radar-toolchain-poisoning/)角度不同——那期写攻击者把恶意包混进市场收录的安装包、市场平台没做发布者身份核验；本期写厂商自有构建/签名/托管管道失守后的处置透明，本期没有任何已确认的「用户拿到的包被篡改」事实。供给侧：HashiCorp 在安全公告 HCSEC-2026-64 里自述 `12-05` 发现 CI 系统遭恶意活动、正在评估与软件「构建、签名、分发」流程相关的凭据是否被未授权访问，`12-09` 又自述 HCP Terraform 环境遭未授权访问并直接暂停整个托管服务；第三方安全公司 Aikido Security 比厂商公告早约 `8` 小时披露「被盗的 HashiCorp 发布密钥把 Terraform 和 Vault 用户置于险境」。需求侧：The Document Foundation（TDF，LibreOffice 开发基金会）同周自述月下载从 7-8 月近 `400` 万涨到 11 月逼近 `600` 万、同比 `+61.6%`，捐赠 11 月超 `22000` 笔，同批 Hacker News 评论区当场出现「我们正作为客户紧急退出」的逐字退订自述。

![封面：供给侧家族热度与出厂钢印两本账对照；热度为 Hacker News items API 全树递归口径，复测 2026-12-10 12:08 GMT+8]({{ site.baseurl }}/assets/images/paradigm-radar-distribution-trust-dual-breach-cover.svg)

## 热度账与降级线：先钉口径再谈断裂

热度口径全文只用一个：Hacker News items API，`children` 全树递归、`str(id)` 唯一集合计数（复测命令形：`curl -s https://hn.algolia.com/api/v1/items/<id>`）。八个帖子里，四个主力帖全部发布于 `12-08` 至 `12-09`：**官方公告主锚 `50807594` 为 `798` 分 / 全树 `346` 条**（`12-08` 发帖，简报四轮零漂移，实测 `2026-12-10 11:22` GMT+8）；**停服升级帖 `50825254` 为 `432` 分 / 全树 `147` 条**、**需求侧报道帖 `50827884` 为 `450` 分 / 全树 `161` 条**（两行为本文交稿前按简报 §2 命令形复拉的最新值，复测时刻 `2026-12-10 12:08:35` GMT+8；简报 `11:22` 冻结值为 `424/146` 与 `432/154`，票还在涨）；**TDF 自述帖 `50810194` 为 `355` 分 / 全树 `97` 条**（`11:22` 快照，零漂移）。三个 `12-07` 前导帖——Aikido 披露帖 `50793412` `94/6`、The Register 前导帖 `50796275` `22/3`、Infosecurity Magazine 帖 `50802140` `12/2`——属**窗口边缘前导**，引用一律带 `12-07` 标注（均为 `11:22` 快照值）；status 页事件帖 `50824594`（`12-09`）`44/2` 同口径。

![八帖热度账：橙色为 12-08 起主力帖，空心为 12-07 窗口边缘前导；两个复测行标注复测时刻，其余沿用简报 11:22 快照]({{ site.baseurl }}/assets/images/paradigm-radar-distribution-trust-dual-breach-week.svg)

派生统计把「本周在动」钉死：HashiCorp 供给侧家族同题帖 `13` 帖（`12-07` 至 `12-10`，objectID 去重口径）合计 `1426` 分 / 全树 `505` 评（研究员脚本与运行输出在案，口径就是「13 帖合计」）；其中 `12-08` 及以后新建的同题帖有 `6` 帖——`50807594`、`50825254`、`50824594`、`50831129`、`50812523`、`50809600`。**同一事件在 72 小时内被社区反复推榜 `6` 次**，这不是旧闻回潮。

三条降级线必须先钉，否则后面全歪。**第一，The Register 两条报道链（`12-07` HashiCorp、`12-08` LibreOffice）直连均返回站内反爬验证页**（页标题逐字「Are we human?」，存档仅 2101 字节壳页，非文章正文）——本期所有 The Register 内容一律**社区报告口径**，只引 HN 帖标题，不伪装逐字。**第二，「签名密钥被盗」整条叙事的来源层级是第三方研究 + 媒体转述**：当事方公告从未确认密钥外泄（后节逐字），两层口径差全文保留、不合并。**第三，TDF 下载与捐赠曲线是基金会自述**，分母为官网下载点击，无第三方复测；捐赠口径为交易笔数非金额。另有两处用词不一致是事实、不抹平：公告写「Signore1 signing key」，Aikido 更新段写「the Signore signing key」（无「1」）；Aikido 说凭据外流的仓库时用的是「at least six」「very likely」这类估计词，不得写成定数。

## 供给侧时间链：第三方抢跑 8 小时 36 分，厂商公告自己写下「暂停自动升级」

先解释三个术语。**CI 系统**是持续集成系统，厂商编译、打包、签名软件用的那套自动化流水线；**发布签名密钥**是给软件制品盖「厂商出厂钢印」的私钥——用户装机时验的就是这枚钢印；**锁文件**（dependency lock file）是把依赖钉死到具体版本与校验和的清单文件，工件对不对，锁文件可以自己 diff，不依赖渠道口头担保。时间链按当事方与第三方各自文本摊开：

- `12-05`：HashiCorp 公告自述「On December 5, 2026, HashiCorp identified malicious activity involving our CI systems.」——**事后自述的发现日**，不是社区观测日。
- `12-07 10:15` UTC：Aikido 研究页以 HN 帖 `50793412`（`94` 分，`12-07` 窗口边缘前导）抢跑，标题逐字「Stolen HashiCorp release keys put Terraform and Vault users at risk」。事件句逐字：「On 5 December, two HashiCorp bot accounts, hc-github-team-secure-vault-core and hashibot-web , pushed branches to 12 hashicorp repositories with GitHub Actions workflows and Go tests that steal CI/CD secrets and cloud identity tokens.」——bot 账号被盗后推恶意分支为**第三方认定**；账号如何被接管，Infosecurity 逐字补了一句：「Aikido did not say how the accounts were taken over.」
- `12-07 15:21`：The Register 跟进帖 `50796275`（`22` 分，`12-07` 窗口边缘前导，反爬拦截、社区报告口径）。
- `12-07 18:51` UTC：官方公告首版在 discuss.hashicorp.com 发出（discourse 元数据实测）——**比第三方披露晚约 8 小时 36 分**。披露时序本身就是素材：先是外人替你宣布你的管道出事。
- `12-08 12:57`：公告帖登顶主锚（`798/346`）。
- `12-09`：公告更新（页面 Updated Date 逐字「Updated: December 9, 2026」）。同页新增两件事：一是对 Signore1 密钥的取证结论句，二是 HCP Terraform 停服句（下一节逐字）。同日 status 页帖 `50824594`（`44/2`）与升级帖 `50825254`（复测 `432/147`，`12:08` 时刻）双双上线。

![供给侧时间链：12-05 发现自述、12-07 第三方抢跑、12-07 18:51 公告首版、12-08 主锚登顶、12-09 停服更新]({{ site.baseurl }}/assets/images/paradigm-radar-distribution-trust-dual-breach-supply.svg)

评论区的两条技术观察给这条链加了注脚。评论 `50798168`（作者 jsiepkes）逐字：「So it seems Hashicorp had long lived static credentials which sat in GitHub Actions secrets instead of short lived OIDC federated tokens by using Vault. The irony is kinda thick here.」——长期静态凭据躺在 CI 里、而不是用自家 Vault 换短期 OIDC 联邦令牌，讽刺点是社区自己点破的。评论 `50809537`（作者 maxrecursion）逐字：「It has almost always been CICD pipelines that were the cause of the breach.」——钢印被打穿的位置，从来不在编译出来的制品上，在盖钢印的那台机器上。

## 三本账分开记：当事方逐字、第三方估计、媒体或然句

「签名密钥被盗」是本期流传最广的说法，但把它拆开，三层来源各说各的话，**口径差必须保留**。这一节全部逐字，标注照抄。

**第一层，当事方公告（HCSEC-2026-64，当事方自述）。**身份句逐字：「Bulletin ID: HCSEC-2026-64 Publication Date: December 7, 2026 Updated Date: December 9, 2026」。范围评估句逐字：「Our investigation includes assessing whether credentials associated with our software build, signing, and distribution processes were accessed without authorization and evaluating any potential impact on published software releases.」——注意动词：assessing whether，**「正在评估是否被访问」，不是「确认被盗」**。停服两句逐字：「HashiCorp has identified unauthorized access within the HCP Terraform environment (previously known as Terraform Cloud, Terraform SaaS).」+「An investigation is underway in accordance with our established incident response process and steps have been taken to contain the activity, including suspending HCP Terraform services.」——**暂停整个托管服务为当事方自述**，且公告同时给出未受影响清单：「Self-managed and on-premises products including Vault, Terraform, Packer, Boundary, Consul and Nomad are not impacted by the unauthorized access and out of scope.」自保指令两句是本期实操落点的锤：「Pin Terraform dependencies using Terraform dependency lock files」+「Temporarily avoid automated upgrades of Terraform, providers, and other HashiCorp software while our investigation and security validation continue.」——当事方亲口把「钉锁文件、暂停自动升级」写进官方建议。密钥结论句（`12-09` 更新段）逐字：「Our investigation into the exposure of the Signore1 signing key is complete and did not identify evidence that the key was compromised or exfiltrated.」——但限定对象是这个单密钥的取证，且同页自认：整体调查**未结**。第三方免责句同样关键：「Third-party, community and partner providers that are not maintained or released by HashiCorp do not participate in our CI or signing processes and are considered out-of-scope.」——第三方 provider 根本不在厂商签名链条里，这是「钉了锁文件也未必全受保护」的官方文本依据。

**第二层，第三方研究（Aikido Security，`12-09` 更新）。**外流句逐字：「Credentials left the CI/CD environment of at least six repos (Vault, Packer, dev-portal, and the AWS, Google and Azure providers), and very likely the HCP provider too.」——「at least six」「very likely」全是估计词。`12-09` 更新句逐字：「It also says it didn't find evidence that the Signore signing key was exfiltrated, and that it has verified its published releases and its own Terraform providers.」——注意这句是 Aikido 转述 HashiCorp 口径、挂在 Aikido 名下，用词还没有「1」。

**第三层，媒体转述（Infosecurity Magazine，二手）。**风险定性句逐字：「Attackers have taken credentials capable of signing and publishing HashiCorp software from the company's build systems, raising the risk that a future Terraform or Vault release could be tampered with, according to Aikido Security.」清单句逐字：「The exposed material appeared to include release signing keys, signing service credentials and tokens for the artifact repository and Terraform Registry.」——**「appeared to include」是或然句，不是实锤清单**；风险定性也停在「未来某次发布*可能*被篡改」。

status 页是另一份当事方文本：状态行逐字「Investigating · Full outage」，时间戳逐字「Thu, Dec 10, 2026, 12:13 AM ( 10 hours ago)」，受影响组件列逐字「HCP Waypoint HCP Terraform」（实测 `2026-12-10 10:36` GMT+8 抓取）。同一份存档（`11:22` GMT+8 复抓）里还有一条 `12-10 00:46` UTC（北京时间 `12-10` 上午）新开的事件「HCP Registry Availability」，更新句逐字「Terraform Registry is degraded, with some requests receiving 5xx responses. This may cause some customer `terraform init` operations to fail.」——停服的余波已经溢到制品仓这一侧。把三层并排放在一起，本期的核心张力就清楚了：**第三方说得最狠但全是估计词，当事方说得最保守但直接停了服，媒体把第三方的话转写得像已经发生**。任何把三层合并成一句「签名密钥被盗」的写法，都是口径越级。

![口径差对照：当事方评估句、第三方估计句、媒体或然句三层各说各话；Signore1 与 Signore 用词不一致分别标注]({{ site.baseurl }}/assets/images/paradigm-radar-distribution-trust-dual-breach-gap.svg)

![口径差对照：当事方评估句、第三方估计句、媒体或然句三层各说各话；Signore1 与 Signore 用词不一致分别标注]({{ site.baseurl }}/assets/images/paradigm-radar-distribution-trust-dual-breach-gap.svg)

## 需求侧：下载量曲线与它的折扣句必须同框

需求侧的证据链同样同周到齐：`12-07` TDF 官方博客发文（作者逐字 Italo Vignoli），`12-08 16:11` UTC 上 HN（帖 `50810194`，`355/97`）；`12-08` The Register 以「欧洲对美国科技日益警惕」角度报道（社区报告口径）；`12-09 19:55` 主帖 `50827884`（复测 `450/161`）。两条线主体互不隶属——一边是厂商发布管道失守，一边是用户改投动作，同一周各自到位。

曲线句逐字：「Downloads, which were already approaching 4 million per month in July and August, comfortably exceeded 4.5 million in September, and 5.5 million in October and November, when they neared 6 million.」百分比句逐字：「In percentage terms, growth stood at 45.6 per cent quarter-on-quarter (September–November 2026 compared with June–August 2026), and 61.6 per cent year-on-year (September–November 2026 compared with September–November 2025).」捐赠句逐字：「In October, they rose further to exceed 20,000 transactions, and in November they exceeded 22,000 transactions.」，环比 `35.8%`、同比 `71.4%`；同页明写口径为「the number of transactions rather than their value」——**笔数，不是金额**。归因句（基金会立场）逐字：「rising interest in open-source software, open standards and digital sovereignty sparked by the global geopolitical landscape」——**「数字主权」是当事方自述立场，不是独立测量**。

![需求侧：自述下载曲线与百分比、捐赠笔数并列，折扣句与归因句必须同框]({{ site.baseurl }}/assets/images/paradigm-radar-distribution-trust-dual-breach-demand.svg)

曲线旁边的折扣句同样逐字。评论 `50831320`（作者 mogwire，帖 `50827884`）：「People need to take this with a grain of salt. This is people going to the website and clicking downloads? Does this include updates? Ignores the same IP downloading multiple times?」——同一评论还给了一段发布者第一人称经历：「We would release an update every week, even if it didn’t fix anything just so that we could say to potential buyers that we had an X number of downloads per week and they were growing.」——**下载量这个指标，被卖过软件的人当场承认可以靠发版频率灌水**。归因折扣来自评论 `50831852`（作者 rzwitserloot）：「I'm guessing the number of users who know how good (or bad) LibreOffice is versus Word (which surely isn't some pinnacle of perfection either), and have changed their word processor because of this knowledge, is 0」；tofflos（`50831027`）则对基金会叙事姿态直接反感：「Does anyone else find the blog post from the LibreOffice representative annoying?」。还有一条 dissenting story 需要如实记账：「破纪录」叙事年内已反复冲榜——`11-14` 有「LibreOffice actually works 365 days a year」（帖 `50486482`，`960` 分），`09-08` 有「宣布无 AI 功能后下载破纪录」（帖 `49610538`，`722` 分），本期主帖是该叙事第三次冲榜，旧帖只作背景不入证据链。需求侧最硬的一条反而不是曲线，是客户行动：评论 `50828750`（作者 peterldowns，帖 `50825254`）逐字「I say this as a fan of terraform itself — Hashicorp Cloud Platform / HCP had already seemed creaky, and due to this incident and the way it has been handled, we are now urgently leaving as customers.」+ 同评论逐字「This has been handled incredibly poorly.」——**口径限定：单条评论自述，无第二家交叉验证**，作行动证词成立，作统计不成立。

## 反方折扣：换供应商这个动作，先被四句话打折

「出事了，换一个」听起来是理性反应，评论区先递上四条折扣（逐字与出处齐全）。

**折扣一，自证清白折扣。**同一家卖防攻击工具的公司自己失守，它的「未受影响」文本天然要打折：评论 `50809460`（作者 numbsafari）逐字：「There also hasn't been much discussion about how these bots were induced to push branches with malware. There's a lot more to this story than just leaked credentials and none of it looks good for Hashicorp, a company that, as you point out, ostensibly sells tools to help prevent these kinds of attacks.」**折扣二，指标折扣。**mogwire 那句（前节）直接砍在需求侧自述上。**折扣三，动机折扣。**rzwitserloot 那句（前节）主张换软件与被说服无关。**折扣四，生态与攻击面折扣。**评论 `50831183`（作者 9x39）逐字：「It's far more than some desktop apps. The MS ecosystem and its subscriptions are a lever for policy and org control and a safe & easy outsourcing of a complicated commodity.」——换掉桌面应用不等于脱离生态；评论 `50808629`（作者 vbezhenar）逐字：「You probably can't realistically secure it.」——把「换供应商」进一步打折成「换了攻击面」。

![反方折扣四组：自证、指标、动机、生态，每条带评论 id 与作者逐字]({{ site.baseurl }}/assets/images/paradigm-radar-distribution-trust-dual-breach-discount.svg)

![反方折扣四组：自证、指标、动机、生态，每条带评论 id 与作者逐字]({{ site.baseurl }}/assets/images/paradigm-radar-distribution-trust-dual-breach-discount.svg)

折扣之外，帖内还有三条「换轴方向」的证词：评论 `50828258`（作者 ThePhysicist）逐字「Damn, not surprised as this essentially provides a golden key to so many other infrastructures.」——IaC 托管状态的凭据是一根开向别人基础设施的金库钥匙；评论 `50826895`（作者 JohnMakin）逐字「Being locked into a single company's cloud is not a situation I enjoy without a lot of benefits attached」；评论 `50829721`（作者 insanitybit）逐字「We need end to end chain of trust.」；主权换轴的本质句来自评论 `50829049`（作者 fhdkweig，只取本句，该评论前段为无关背景）：「Everyone is coming to the stark revelation that just because you pay for something doesn't mean you will be able to use it when you need it.」另有一处必须钉死的口径：「forced them to make a disclosure」（被逼披露）只是 HN 用户 Puts 的评论口径（评论 `50801669`），**不是任何当事方或 Aikido 的声明，不得升格**。外圈佐证一句话记账：同周社区对基础设施信任的焦虑不止这一个帖——专栏作者 Bruce Soghoian 的加密标准长文（帖 `50826306`，`774` 分 / `287` 条，原链可达）写的是加密锁该由谁来造，属另一条轴的素材，本文只作同周焦虑氛围的旁证，不展开。

## 和站内前三篇切割：验签方向相反、离线只是单侧、市场收录另是一物

这是本文的切割声明，三组互斥逐项钉死。`12-07` 那期[《你的设备能不能用，谁在执行？》]({{ site.baseurl }}/paradigm-radar-device-ownership-verdict-gate/)写的是**准入验签**：设备能不能用某个 app，主体是平台对用户拒发准入，撞上的是出厂信任残留。本期写的是**发布完整性签名**：软件包是不是厂商正品，主体是厂商自证发布物未改，用户质疑的恰恰是这个自证本身——**方向相反（平台拒入对厂商自证清白），机制层不同**；「被盗 CI 凭据」与「出厂密钥残留」也是两条轴，不串用。`11-15` 那期[《他们把设备搬回局域网》]({{ site.baseurl }}/paradigm-radar-offline-sovereignty/)写的是需求侧单侧离线化——设备与服务退出云端订阅；本期需求侧（换办公软件、自述退订 HCP）与它相邻，但本期主轴是**双侧同周断裂**：供给端发布管道与需求端改投同时到位，且多出「厂商自述自保指令」这一层，31 期没有。`10-30` 那期[《官方渠道沦陷之后》]({{ site.baseurl }}/paradigm-radar-toolchain-poisoning/)的切割段首已述：机制（市场收录注入对厂商自有管道失守）、证据对象（带后门的安装包对安全公告与停服声明）、主体（攻击者加市场对当事厂商、第三方安全公司、基金会、退订客户）三类全部互斥。本期没有任何已确认投毒事实——官方逐字给的是发布版未见篡改证据：status 页逐字「We have not identified any evidence of compromise to published community or enterprise product releases.」。攻击者归因同样禁止：Aikido 与官方均未说 bot 账号如何被接管，本文不写「某国/某组织所为」。

## 这轮只是处置波：生态层没有长出替代品

GitHub API 实测给这轮定性：**这是事故驱动的处置/行为波，不是开源运动**。存量基盘（实测 `2026-12-10 10:57` GMT+8）：`hashicorp/terraform` `50537` 星（`2014` 年建仓）；`opentofu/opentofu` `31143` 星——这个 fork 已达主仓约 `62%` 量级，「换分发主体」在 IaC 层早有存量，但那是 `2023` 年就开始的旧事，不是本周长出来的。窗内新增（同实测日，`created:>2026-11-25` 检索）：`supply chain security` `total_count=131`、`ci supply chain` `total_count=41`、`artifact signing` `total_count=81`——**窗内新建仓库全部不超过 `4` 星**。典型相关仓描述逐字：`ai-avimiot/buildfence`（`12-03` 建）「Egress firewall for GitHub Actions: allowlist every outbound connection your CI/CD pipelin…」、`priyanshkk/workflowguard`（`11-26` 建）「Offline GitHub Actions linter for supply-chain pins, token scope, script injection, pwn-re…」、`osty-dev/supply-chain-benchmark`（`11-30` 建）「Open 15-scenario adversarial supply-chain security benchmark and 9 TLA+ safety models with…」。长尾在动，但无量级：无超过 `10` 星的窗内新仓——**任何用 star 数冒充社区浪潮的写法，在本期都是错的**。替代托管层还在「评论区清单推荐、仓库存量零散」阶段：评论 `50829217` 列了 Terrapod/Terrakube/OTF/OpenTaco 等候选，属社区自荐清单、未经审查，本文不核验、不推荐。一次定向检索（`terraform state created:>2026-11-25`）返回的 top 结果全部不超过 `1` 星，无「HCP 托管替代品」相关高星新仓（请求成功、真零命中）。

## 总结与行动清单

范式一句话回顾：**同一周里，供给侧的出厂钢印自己存疑（厂商自述 CI 凭据疑外泄、直接停掉整个托管服务），需求侧用下载量和退订行动重新计价信任；分发信任的单位从「渠道身份」换向「可自查的工件」，而下载量这个旧信号自己也被拉上审判席。**

**你现在可以做的**：

1. **给 Terraform 依赖上锁文件钉死。**厂商公告逐字建议「Pin Terraform dependencies using Terraform dependency lock files」——把「该拿哪个制品」钉成可自查、可 diff 的清单；渠道和密钥都可能换，先钉住的工件先受保护。
2. **暂停自动升级，改人工放行。**公告逐字「Temporarily avoid automated upgrades of Terraform, providers, and other HashiCorp software」——当事方亲口建议暂停自动升级。这条建议适用于所有你在自动吃的发布物，不止这一家。
3. **读任何安全公告先分三层来源。**当事方「正在评估」、第三方「估计清单」、媒体「appeared to include」是三个层级：把任何一层写成「已确认密钥被盗」是越级；反过来把「未见外泄证据」写成「没有被盗」同样是越级。
4. **给托付关系加一个停服变量。**status 页状态行逐字「Investigating · Full outage」（实测 `2026-12-10 10:36` GMT+8）。评估任何 SaaS 状态仓时，把「厂商可随时整体停服」写进风险表——停服公告可见不等于影响可见，本次自述未受影响也不等于结案，公告自己写着调查未结。
5. **引用任何自述曲线必带同帖折扣句。**TDF 的 `+61.6%` 旁边必须站着 mogwire（评论 `50831320`）的口径折扣；盯三个可观察量：HCP Terraform 何时恢复、公告调查是否收口、GitHub 替代层新仓是否破 `10` 星（截至 `2026-12-10 10:57` GMT+8 全部不超过 `4` 星）。三个量任何一个动了，才说明这轮断裂在从事故变成结构。

![行动清单：锁文件钉死、暂停自动升级、三层来源分级、停服变量、三个可观察量]({{ site.baseurl }}/assets/images/paradigm-radar-distribution-trust-dual-breach-actions.svg)


## References
- [Hacker News 帖 50807594：Security Update Regarding HashiCorp CI Systems（主锚，官方公告可达）][links-1]
- [Hacker News 帖 50825254：HashiCorp has identified unauthorized access to HCP Terraform（停服升级帖）][links-2]
- [Hacker News 帖 50827884：LibreOffice downloads and donations surge as Europe grows wary of US tech（原链反爬拦截，社区报告口径）][links-3]
- [Hacker News 帖 50810194：Record number of downloads and donations for LibreOffice（TDF 官方博客，可达）][links-4]
- [Hacker News 帖 50793412：Stolen HashiCorp release keys put Terraform and Vault users at risk（Aikido，12-07 窗口边缘前导）][links-5]
- [Hacker News 帖 50824594：HashiCorp has identified unauthorized access within the Terraform Cloud（status 页事件帖）][links-6]
- [Hacker News 帖 50796275：HashiCorp's keys to the kingdom allegedly nicked in GitHub raid（12-07 窗口边缘前导，原链反爬拦截，社区报告口径）][links-7]
- [Hacker News 帖 50802140：HashiCorp CI Breach Exposes Signing Keys for Terraform and Vault（Infosecurity Magazine，12-07 窗口边缘前导）][links-8]
- [HashiCorp 安全公告 HCSEC-2026-64（当事方自述，逐字源）][links-9]
- [HashiCorp status 页事故页（当事方自述，逐字源）][links-10]
- [Aikido Security 研究页（第三方，逐字源）][links-11]
- [Infosecurity Magazine 报道（二手媒体，逐字源）][links-12]
- [The Document Foundation 官方博客（基金会自述，逐字源）][links-13]
- [GitHub 仓库 hashicorp/terraform（星数实测 2026-12-10）][links-14]
- [GitHub 仓库 opentofu/opentofu（星数实测 2026-12-10）][links-15]
- [GitHub 搜索：supply chain security created:>2026-11-25（实测 2026-12-10）][links-16]
- [HN 评论直链：50798168（jsiepkes，静态凭据讽刺句）][links-17]
- [HN 评论直链：50809537（maxrecursion，CI/CD 归因句）][links-18]
- [HN 评论直链：50809460（numbsafari，自证折扣句）][links-19]
- [HN 评论直链：50831320（mogwire，指标折扣句）][links-20]
- [HN 评论直链：50831852（rzwitserloot，动机折扣句）][links-21]
- [HN 评论直链：50831183（9x39，生态折扣句）][links-22]
- [HN 评论直链：50808629（vbezhenar，攻击面折扣句）][links-23]
- [HN 评论直链：50828750（peterldowns，客户退出自述）][links-24]
- [HN 评论直链：50828258（ThePhysicist，金库钥匙句）][links-25]
- [HN 评论直链：50826895（JohnMakin，锁定成本句）][links-26]
- [HN 评论直链：50829721（insanitybit，端到端信任链句）][links-27]
- [HN 评论直链：50829049（fhdkweig，主权换轴本质句）][links-28]
- [HN 评论直链：50801669（Puts，forced disclosure 仅为该用户口径）][links-29]
- [站内前篇：《官方渠道沦陷之后》（10-30，市场收录投毒，切割对象）][links-30]
- [站内前篇：《你的设备能不能用，谁在执行？》（12-07，准入验签，切割对象）][links-31]
- [站内前篇：《他们把设备搬回局域网》（11-15，单侧离线化，切割对象）][links-32]
- [HN 帖 50826306：Soghoian 加密标准长文（同周焦虑外圈佐证，另一条轴）][links-33]


[links-1]: https://news.ycombinator.com/item?id=50807594
[links-2]: https://news.ycombinator.com/item?id=50825254
[links-3]: https://news.ycombinator.com/item?id=50827884
[links-4]: https://news.ycombinator.com/item?id=50810194
[links-5]: https://news.ycombinator.com/item?id=50793412
[links-6]: https://news.ycombinator.com/item?id=50824594
[links-7]: https://news.ycombinator.com/item?id=50796275
[links-8]: https://news.ycombinator.com/item?id=50802140
[links-9]: https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844
[links-10]: https://status.hashicorp.com/incidents/01M9DS6RZCX399J3JDHHHVJ65W
[links-11]: https://www.aikido.dev/blog/stolen-hashicorp-release-keys-users-at-risk
[links-12]: https://www.infosecurity-magazine.com/news/hashicorp-ci-breach-signing-keys/
[links-13]: https://blog.documentfoundation.org/blog/2026-12-07/record-number-of-downloads-and-donations-for-libreoffice/
[links-14]: https://github.com/hashicorp/terraform
[links-15]: https://github.com/opentofu/opentofu
[links-16]: https://github.com/search?q=supply+chain+security+created%3A%3E2026-11-25&s=stars&type=repositories
[links-17]: https://news.ycombinator.com/item?id=50798168
[links-18]: https://news.ycombinator.com/item?id=50809537
[links-19]: https://news.ycombinator.com/item?id=50809460
[links-20]: https://news.ycombinator.com/item?id=50831320
[links-21]: https://news.ycombinator.com/item?id=50831852
[links-22]: https://news.ycombinator.com/item?id=50831183
[links-23]: https://news.ycombinator.com/item?id=50808629
[links-24]: https://news.ycombinator.com/item?id=50828750
[links-25]: https://news.ycombinator.com/item?id=50828258
[links-26]: https://news.ycombinator.com/item?id=50826895
[links-27]: https://news.ycombinator.com/item?id=50829721
[links-28]: https://news.ycombinator.com/item?id=50829049
[links-29]: https://news.ycombinator.com/item?id=50801669
[links-30]: https://unbug.github.io/paradigm-radar-toolchain-poisoning/
[links-31]: https://unbug.github.io/paradigm-radar-device-ownership-verdict-gate/
[links-32]: https://unbug.github.io/paradigm-radar-offline-sovereignty/
[links-33]: https://news.ycombinator.com/item?id=50826306
