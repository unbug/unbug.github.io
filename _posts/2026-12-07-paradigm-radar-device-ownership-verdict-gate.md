---
layout: post
title: AI 范式雷达：《你的设备能不能用，谁在执行？》
author: unbug
categories: [AI, ParadigmRadar]
image: assets/images/paradigm-radar-device-ownership-verdict-gate-cover.svg
image_alt: "封面：上段为本周四条同轴独立行动的 HN 热度柱状图（Play Integrity 锁定替代操作系统主锚 818 分/全树 424 评、加州人工客服法案帖 652/387、macOS 权限闸门帖 362/264、二手路由器尾网残留帖 226/112，Hacker News items API 全树口径，实测 2026-12-06 12:55 GMT+8）；下段为跨月链条六站时间轴（2026-10-22 德国官方钱包 issue、11-06 ASN 银行、11-20 OEM 施压指控、12-02 社区报障密集、12-05 主锚登顶）；底注：原文不可达处一律为社区报告口径"
tags: [device-ownership, attestation, play-integrity, tailscale, platform-gatekeeping]
description: "同一周内苹果权限闸门改名、加州人工客服法案推进、二手路由器出厂仍绑前卖家尾网密钥；设备能否使用，正由验签结果、权限闸门与残留密钥这类机制决定，而不是条款文字。"
---
设备所有权的执行层，正从 EULA 条款文字迁移到验签结果、权限改名与出厂密钥残留：Google Play Integrity 锁死替代系统的条目冲上 HN 主锚 `818` 分，同周苹果改名老权限、加州推进人工客服法案、二手路由器出厂仍绑前卖家网络。

`2026-12-05`，一篇来自 Consumer Rights Wiki 的条目「Google Play Integrity locks out alternative operating systems」冲上 Hacker News 主锚，对应 HN 帖子 `50770970`（题内英文为原文），实测 `2026-12-06`（终版复跑 `12:55` GMT+8，下同）为 **818 分 / 全树 424 条评论**；`424` 条评论里有 `81` 条提到 bank（`43` 条提到 Graphene、`39` 条提到 attestation）。

同一周还有四个互不隶属的主体各自动了手：苹果在 macOS 27.3 把老权限改名成新闸门，加州推进要求企业开放人工客服通道的法案（HN 帖 `50771319`，实测 `2026-12-06` 为 `652` 分 / 全树 `387`，社区报告口径），巴西监管机构就 YouTube 假 AI 医生向 Google 开单（HN 帖 `50777949`，实测 `175` 分 / 全树 `68`），一名独立研究者买到一台二手 5G 路由器，发现它出厂就注册在前卖家的 Tailscale 网络里（HN 帖 `50772179`，实测 `226` 分 / 全树 `112`）。

把这条轴上五件事串起来的不是「哪家大厂又作恶」，而是一个机制层位移：你的设备能不能用某个 app、能不能退出某项服务，正从 EULA 条款文字迁移到密码学验签结果（verdicts）、权限闸门、出厂信任残留这些看不见的执行层。条款还可以谈判、可以仲裁，闸门只在毫秒级返回一个通过或不通过。本文把这五条同周证据和一条跨月链条逐条摆开，再摆出五条反方与折扣，最后给你五个今天就能做的自查动作。

![封面：本周同轴行动热度与跨月链条；实测 2026-12-06 12:55 GMT+8]({{ site.baseurl }}/assets/images/paradigm-radar-device-ownership-verdict-gate-cover.svg)

## 一周之内，五个不认识的主体各自动了手

范式判断的前提是「波」而不是「单帖」，所以先把同窗五条独立行动钉死，每条都标主体与口径。本文的范式转移可一句话摘录：**设备所有权的执行层，正从 EULA 条款文字迁移到验签结果、权限改名与出厂密钥残留**。

**苹果（厂商侧产品动作）**：macOS 27.3 把沿用多年的 Accessibility 权限第二次改名。第三方开发者 Wojciech Kulik 的博文（原文英文，标题逐字「macOS 27.3: New "Accessibility" Permission Warning Is Beyond Ridiculous」）逐字写道：「The permission itself has been renamed for the second time - for many years it was called "Accessibility", since 27.0 it's "Device Control and Data Access" (probably more accurate), and since 27.3 it'll be "System & App Protection Override", which sounds scary and confusing.」——改名与新增授权流程是 macOS 27.3 的可验证产品事实，「故弄玄虚」是作者的个人评价口径。博文撰写于 `2026-11-30`（窗口外），HN 帖 `50752861` 发布于 `2026-12-03`，实测 `362` 分 / 全树 `264`（实测 `2026-12-06`）。

**谷歌生态（社区基础设施 + 社区清算）**：`2026-12-05`，Wiki 用户 Sojourna 新建主锚条目并在同日连改 `6` 次，条目把机制讲得很干净（逐字）：「As the Play Integrity API relies on Google to certify devices, any applications requiring MEETS_DEVICE_INTEGRITY or MEETS_STRONG_INTEGRITY are only allowed on operating systems that Google allows.」需要说明：Google Play Integrity 这条线机构级收紧动作在窗口外，属于下一节的跨月链，本周部分是社区的集中清算——机制上它仍是这套执行层里最密码学化的一支，本文把它作为机制深潜支线并入。

**立法与监管（互不隶属主体）**：加州要求企业开放人工客服通道的法案在推进（HN 帖 `50771319`，`2026-12-05`）。原文页面被 Cloudflare 拦截，本文只能按**社区报告/HN 帖子称**口径转述，不写「法案规定」。同周巴西方面就 YouTube 假 AI 医生向 Google 开单，同样是社区报告口径（HN 帖 `50777949`）。

**用户侧清算串**：`2026-12-04`，一个 GCP 用户在 reddit 报告 AI 告警迟到 `10` 小时、账单冲到约 `76K` 美元、本人被送进催收（HN 帖 `50760520`，实测 `613` 分 / 全树 `344`，社区报告口径，不写「谷歌承认」）；`2026-12-05` 的 Ask HN「如何联系到 Microsoft 的真人解决问题（题面中文为转述）」（HN 帖 `50773852`，实测 `53` 分 / 全树 `31`）把同一情绪说成了公共问题。

**独立研究者（可复现实验）**：同一周，安全研究者发出第一人称实验（原文英文，标题逐字「My second-hand 5G router came with a Tailscale backdoor named after me」）：「When it showed up, I SSH'd in to see what was running and noticed it was already connected to someone else's Tailscale network — configured as an exit node , advertising my home LAN ( 192.168.1.0/24 ) as a subnet route, with key expiry turned off. The machine name in that tailnet was telstra-black- followed by my surname. The node was created on 25 November at 13:59 Czech time.」二手设备出厂即带着前卖家配的 exit node、密钥永不过期、tailnet 节点名甚至带上了**买家**的姓氏——「backdoor」是作者自己的定性，本文保持「作者称」口径。Tailscale 是一种尾网（tailnet）组网工具，这台路由器的出厂信任绑定随二手流转原样交给了陌生人，这是「设备-云信任绑定不可见」最具体的一次复现。

主体独立性核对：苹果（厂商）/ 社区基础设施（wiki）/ 加州议会与巴西监管（立法与监管）/ 云厂商用户清算串（社区报告）/ 独立研究者（实验）——互不隶属的机构级或可复现行动不少于三条，且分别落在产品变更、社区基础设施、监管、用户清算、个人实验五个不同层。

![本周同轴行动矩阵：五个主体、五条口径；实测 2026-12-06 12:55 GMT+8]({{ site.baseurl }}/assets/images/paradigm-radar-device-ownership-verdict-gate-week.svg)

## 机制深潜：从安全工具到准入闸门，是一条跨月链

主锚条目讲的机制值得单独拆开。**远程设备证明（remote attestation）**指设备向服务器用密码学手段证明「我是什么硬件、跑着什么系统」；Play Integrity API 是谷歌对该机制的商业实现，它返回一组判定（verdicts），app 服务端据此放行或拒绝。

按条目逐字的沿革：「In 2022, Google announced the deprecation of SafetyNet Attestation API and its replacement with Play Integrity API ; the former was fully turned down in January 2025.」——上一代 SafetyNet 在 `2025` 年 `1` 月完全关停，接替者把「设备是否被谷歌认可」变成了 app 准入的默认输入。这条线**不是本周发生的**。以下链条逐条标日期，跨月，绝不称本周（实测 `2026-12-06`）：

- `2026-10-22`：德国官方 EUDI 数字身份钱包安卓仓（de-eudi-wallet-android，实测 `39` stars、仓创建于 `2026-08-17`）开出 issue `#6`，标题逐字「[Feature Request]: Support GrapheneOS by accepting its published SELF_SIGNED verified boot keys」——政府身份软件的实际准入清单里，Google 认可成了默认门槛，社区请求放行官方签名密钥之外的启动链。
- `2026-11-06`：荷兰 ASN Bank 封锁非 Google Android（含 GrapheneOS），HN 帖 `50390124` 实测 `660` 分 / 全树 `441`（背景锚，窗口外）。
- `2026-11-20`：GrapheneOS 公开指控谷歌向 OEM 施压（逐字，出自 GrapheneOS 官方 Mastodon[links-34]）：「Google is sabotaging their OEM partners by making a growing number of features and updates exclusive to Pixels. At the same time, Google is trying to convince OEM partners not to support GrapheneOS or even bootloader unlocking. They're also trying to harm GrapheneOS directly.」同日报道来自 Android Authority（原文英文，标题逐字「GrapheneOS claims Google is now waging war against it, could lock Pixel bootloader」）。
- `2026-11-29`：PrivSec 社区跟踪仓出现 ASUS 对 previously free bootloader unlocking tool 开始收费的 wiki 条目编辑。
- `2026-12-02`：GrapheneOS 抱怨谷歌拖延 GPLv2 内核源码义务；同窗 PrivSec 跟踪仓社区报障开始密集。
- `2026-12-05`：wiki 新条目冲上 HN 主锚，叙事固化完成。

链条方向很清楚：闸门采纳（银行、政府身份、车企）逐月加码，反对与替代（GrapheneOS 的兼容指南、Volla 主导的 Unified Attestation）同步生长。**这是一个趋势链，不是浪潮**——所以本文把它当作「设备所有权被机制接管」的执行层样本，而不是「本周谷歌又动手」。

车企采纳侧的证据是二手口径，必须这样标注：**据 Consumer Rights Wiki 引大众支持邮件**，大众官方 app 拒绝 GrapheneOS，理由是设备需要「Android devices with supported operating system versions」、不支持「custom ROMs, e.g. GrapheneOS, LineageOS,」，因为它「relies on security-relevant system components and certified Android standards.」

替代方案侧同样要标口径。GitHub 上 Unified Attestation 组织共 `9` 个仓，创建时间集中在 `2026-01-26`（另有 `1` 个 `2026-02-01`、`1` 个 `2026-09-02`，实测 `2026-12-06`）——替代基础设施已存在超过十个月，不是本周产物。其官网**厂商自述**逐字：「Unified Attestation is a free, open-source alternative to Google Play Integrity. It delivers short-lived integrity tokens signed by a single backend, verified offline by app servers, and issued via a privileged Android system service.」而 GrapheneOS 对该方案的批评（wiki/社区口径）是它会「replace Google's gatekeeping with a new vendor-managed allow-list」——换看门人，不是拆闸门。另据 Consumer Rights Wiki 引 Motorola 公告：「in March 2026 Motorola announced a partnership with the GrapheneOS Foundation to build a future smartphone with GrapheneOS … though the companies committed to no release date.」

GrapheneOS 自己的主张也要带主体归属。其官方兼容指南逐字：「The only reason they aren't permitting it is because we do not license Google Mobile Services (GMS) and these apps are enforcing Google's business interests rather than security.」经 Android Authority 转述的引语更激烈：「We expect Google will begin bootloader locking Pixels, continue heavily pushing the illegal Play Integrity API and trying to make forks of AOSP non-viable. Many of their actions are clear violation of US criminal law.」——注意：**「illegal」「clear violation of US criminal law」是 GrapheneOS 的主张**，经媒体转述，至今没有任何机关认定谷歌违法，引用必须带归属。

![Play Integrity 准入机制解剖：请求、verdicts、服务端放行；跨月链条逐站标日期]({{ site.baseurl }}/assets/images/paradigm-radar-device-ownership-verdict-gate-chain.svg)

## 反方与折扣：四条反方加一条争议中的主张

只摆一条叙事的稿子不合格。以下五条反方/折扣全部带评论 `id` 与作者（Hacker News items API 全树，实测 `2026-12-06`）。

**反方一（诉求本身被批评）**：评论 `50771395`，作者 Spivak（主锚帖）：「I mean it's not exactly the strongest case when the argument from GraphineOS is "let me in the exclusive club" instead of attestation being fundamentally user hostile and supporting software's ability to control users by disallowing modification.」——在他看来，GrapheneOS 的诉求只是「让我也进俱乐部」，而不是指控证明机制本身对用户敌对；一旦承认硬件证明与签名白名单有用，就总得有人做认证。原文中 GraphineOS 为原作者拼写错误，按原文保留。

**反方二（替代方案也是新看门人）**：评论 `50772514`，作者 izacus（主锚帖）：「Last I checked GrapheneOS was very much against building an independent attestation database (essentially "safe, audited ROM releases" DB) that they'd be beholden to. So they practically want every app to add their keys specifically as an exception (which obviously doesn't include other opensource ROMs).」——这与上节 GrapheneOS 对 Unified Attestation 的批评形成镜像：谁签发白名单，谁就是新的 gatekeeper。

**争议中的合规主张**：评论 `50772003`，作者 cowlevel：「For example, attestation is mandatory by law for banking apps in the EU. Given that, why shouldn't GrapheneOS be on the list?」——但这条「欧盟法律强制银行 app 用 attestation（转述）」在同树被 izacus（`50772512`）质疑并要求给出法规出处，又被 holgerschurig（`50773988`）直接指为「This untrue.」。**它是帖内未证实主张，本文只呈现争议两侧，不采信任一侧。**

**反方三（证明与安全脱钩）**：评论 `50773201`，作者 realusername（主锚帖）：「Play Integrity in practice just means "Google approved"」——机制输出的从来不是「安全」，是「已获批准」。

**反方四（政府侧同样没开门）**：评论 `50772714`，作者 riedel（主锚帖）：「Germany also does not support GrapheneOS yet」并附德国官方钱包仓链接——该仓真实存在（实测 `39` stars、创建 `2026-08-17`），其 issue `#6` 创建于 `2026-10-22`，社区评论与官方仓互证：政府身份软件也没为替代 OS 开门。

还有一个必须如实记录的时间口径：独立博客作者 Gonçalo Valério 的《第三 OS 必要论》（原文英文，HN 帖 `50776982`，实测 `172` 分 / 全树 `133`）**撰写于 `2026-10-25`**（页面 datetime 元数据实证），`2026-12-05` 被重新提交 HN 而重浮，不是本周新文。其逐字观察倒一直白：「Even app developers and companies are incentivized to lock their apps to only these 2 systems for "security" reasons; alternative ROMs are being blocked .」

![五条反方与折扣：每条带评论 id 与作者；合规主张标注为争议中]({{ site.baseurl }}/assets/images/paradigm-radar-device-ownership-verdict-gate-discounts.svg)

## 这条轴不是「服务到期」，也不是「密码被破」

读者如果常看本站，会认出几个熟面孔。这条轴和四个近邻母题各差在一个机制层上，这里逐条钉死。

它和「买断件被云端熄火，到期体检成了小生意」那篇（[《买断件被云端熄火，到期体检成了小生意》]({{ site.baseurl }}/innovation-brief-purchases-reclaimed-from-cloud/)）最容易混。那篇的轴是**服务依赖**：你买断的内容因为云端停止支持而失效，落点是到期与取回。本篇的轴是**设备控制权的技术执行层**：落点钉在 verdicts、签名、残留密钥这类机制上——你不是「东西到期了」，而是你的设备从出厂起就没被完整交到你手里：路由器的 tailnet 注册不因转卖而消失，app 的放行不因你是机主而改变。路由器残留出现在本文，是因为它是密码学化的所有权问题（key expiry 关闭的密钥绑定），不是因为它是「旧东西失联」。

它和「AI 把密码学的保密优势抽干了」那篇（[《AI 把密码学的保密优势抽干了》]({{ site.baseurl }}/paradigm-radar-nobs-assumption-drained/)）共享「密码学」一词，叙事轴完全不同：那篇讲的是**算法可信性与披露激励**（谁能宣布你的加密被破了）；本篇里密码学只是执行手段——attestation 签名、tailnet 密钥——叙事轴是设备准入。本文不碰密码攻击、不碰披露制度、不碰后量子时间表。

它和「GPU 的能力分配第一次有了可审计替代层」那篇（[《GPU 的能力分配第一次有了可审计替代层》]({{ site.baseurl }}/paradigm-radar-clean-room-gpu-driver/)）的区别：那篇的主体动作是第三方用净室重写闭源实现（供给侧替代），本篇的主体动作是平台用不可见闸门收缩设备控制权（准入机制漂移）。替代实现再多，闸门照排。

它和「Agent 订阅按壳与身份重新计价：4 倍燃烧与全账号爆炸半径」那篇（[《Agent 订阅按壳与身份重新计价：4 倍燃烧与全账号爆炸半径》]({{ site.baseurl }}/paradigm-radar-custom-agent-quota-shell/)）的区别：那几期是 agent 作为主体为访问权付费、被平台按壳计价连坐；本篇是终端用户的设备被 app 排除在外，没有 agent、没有计价层、没有席位。同族的[《不可见干预的信任清算：模型、能力包与服务器三层同时摊牌》]({{ site.baseurl }}/paradigm-radar-invisible-intervention-trust-reckoning/)清算的是内容/模型层的隐形改动，本篇清算的对象是设备所有权。共同词汇只有「准入」与「清算」，机制层无重叠。

![三条切割线：到期叙事、密码攻击叙事、计价叙事的轴对照]({{ site.baseurl }}/assets/images/paradigm-radar-device-ownership-verdict-gate-boundaries.svg)

## 数字怎么读：热度、词频与跟踪仓

本节的数字全部实测 `2026-12-06`，口径先行，避免互串。

Hacker News 全部为 items API 递归 children 全树口径（不是侧栏 Firebase 口径、也不是 search API 的 num_comments 字段口径），终版复跑 `12:55` GMT+8：主锚 `50770970` 为 `818` 分 / `424` 条（侧栏同时显示 `435`，两口径不混用；另一次实测为 `819`，漂移 `+1` 以内）；加州法案帖 `652` / `387`（复测 `654`，漂移 `+2` 以内）；GCP 催收帖 `613` / `344`；macOS 权限帖 `362` / `264`；第三 OS 帖 `172` / `133`；巴西开单帖 `175` / `68`；Ask HN `53` / `31`。

主锚评论词频（全树按评论 id 去重、text 字段小写子串匹配）：bank `81`、Graphene `43`、attestation `39`、Play Integrity `23`、Volkswagen `6`、Germany `4`。`81` 条谈到 bank，说明社区自己已经把「证明=准入」连到了银行场景——这是判断这条轴热度的最好侧写。

GitHub 侧：PrivSec-dev/banking-apps-compat-report 跟踪仓（仓描述逐字「Report and track banking app compatibility with GrapheneOS, including which workarounds may be required.」）实测 `383` stars，`2026-11-29` 至 `2026-12-04` 新增 `5` 个 issue（`#1180` 至 `#1184`，全部为社区报障，报障主体是个体用户；例如 `#1181`「Transactions declined on Android 16」由 DeHaos 于 `12-02` 创建，逐字：「I can't pay with RaiPay using NFC in all store terminals. Getting transaction declined while physical card work fine.」）。星数与分数都是可变值，引用一律带实测日期。

![数字怎么读：评论词频、热度口径与跟踪仓；实测 2026-12-06]({{ site.baseurl }}/assets/images/paradigm-radar-device-ownership-verdict-gate-numbers.svg)

## 你现在可以做的

范式落到个人，就是五个今天能做完的自查动作，全部基于本文已核实的事实，不含任何效果承诺。范式转移一句话回顾：**能不能用你的设备，决定权已从条款文字移到了验签与出厂残留手里。**

1. **给二手网络设备做一次「出厂状态」自查**：路由器、随身 WiFi、带远程运维的 IoT 设备，入手后先恢复出厂设置并重新配置管理员账户；留意 WAN 侧是否出现你没配置过的出站连接、远程组网软件是否已注册到陌生账号。那位研究者的实验证明：前卖家的尾网注册可以在你插电的那一刻就活着，节点名甚至用了他的姓氏（作者称）。
2. **检查远程组网工具的密钥过期设置**：如果你自己在设备上跑 Tailscale 这类组网工具，确认 key expiry 是开启的、设备转卖或退役前先从 tailnet 移除。路由器实验里被点名的问题就是 key expiry turned off。
3. **把社区 wiki 和跟踪仓当台账用，但记住二手口径**：Consumer Rights Wiki 条目和 PrivSec 银行兼容性跟踪仓（实测 `383` stars）能告诉你「哪个 app 在哪个系统上被拒」。引用时注意它们的内容多为二手引述与社区报障，本文所有相关句子都已按「据 Consumer Rights Wiki 引……」「社区报告」标注；你自己转述时也带上归属。
4. **如果你在用 GrapheneOS 这类第三方系统，管理好预期**：把「银行、官方钱包、车企 app 不支持」当作由验签机制执行的现状（verdicts、签名白名单），而不是某个厂商本周的新决定；跨月链显示这条路是逐月收紧的。反方同样成立——Spivak 与 izacus 的评论提醒：要求「让我也进白名单」本身就是一种诉求方向的选择。
5. **给「联系到真人」留一条备用通道**：账号被封、账单异常时，纯自动渠道可能长时间无人应答（Ask HN `50773852`、GCP 社区报告都属于这一串）。关键账号保留人工申诉入口、账单告警设成即时触达而非每日摘要，是这类清算串里反复出现的教训。

一句话判别器留给读者：**当你的设备能不能用一个 app 取决于一次毫秒级的验签返回，验签结果由谁签发，你的设备准入实际上就由谁决定——自查要从机制层开始，不是从用户协议开始。**

## References
- [Hacker News 主锚帖 50770970：Google Play Integrity locks out alternative operating systems][links-1]
- [Consumer Rights Wiki 条目：Google Play Integrity locks out alternative operating systems][links-2]
- [Hacker News 帖 50752861：macOS 27.3 权限改名讨论][links-3]
- [Wojciech Kulik 博文：macOS 27.3: New "Accessibility" Permission Warning Is Beyond Ridiculous（原文英文）][links-4]
- [Hacker News 帖 50772179：二手 5G 路由器的 Tailscale 残留][links-5]
- [blog.euhe.eu 原文：My second-hand 5G router came with a Tailscale backdoor named after me（原文英文）][links-6]
- [Hacker News 帖 50771319：加州人工客服法案（社区报告口径）][links-7]
- [calmatters 报道页（Cloudflare 拦截，原文不可达）][links-8]
- [Hacker News 帖 50760520：GCP 告警迟到与催收（社区报告口径）][links-9]
- [Hacker News 帖 50773852：Ask HN 如何联系微软真人][links-10]
- [Hacker News 帖 50777949：巴西就假 AI 医生向 Google 开单（社区报告口径）][links-11]
- [Hacker News 帖 50776982：第三 OS 必要论重浮][links-12]
- [Gonçalo Valério 博文：The need for at least a third mobile OS option（撰写于 2026-10-25）][links-13]
- [Hacker News 帖 50390124：荷兰 ASN Bank 封锁非 Google Android（背景锚）][links-14]
- [Hacker News 帖 50570479：谷歌向 OEM 施压讨论][links-15]
- [GrapheneOS mastodon：OEM 施压指控原帖（JSON）][links-16]
- [GrapheneOS mastodon：GPLv2 内核源码抱怨原帖（JSON）][links-17]
- [Android Authority：GrapheneOS claims Google is now waging war against it, could lock Pixel bootloader（原文英文）][links-18]
- [itsfoss：GrapheneOS Accuses Google of Kneecapping Android Partners With Pixel Exclusives（原文英文）][links-19]
- [GrapheneOS 官方兼容指南：Attestation compatibility guide][links-20]
- [Unified Attestation 官网源码（Website 仓 index.html）][links-21]
- [GitHub 组织：unifiedattestation（9 仓）][links-22]
- [GitHub 仓：PrivSec-dev/banking-apps-compat-report][links-23]
- [GitHub 仓：german-national-wallet/de-eudi-wallet-android（issue #6）][links-24]
- [Hacker News 评论直链：Spivak 50771395][links-25]
- [Hacker News 评论直链：izacus 50772514（反方二）][links-26]
- [Hacker News 评论直链：izacus 50772512（质疑方，要求给出法规出处）][links-36]
- [Hacker News 评论直链：cowlevel 50772003（争议中主张）][links-27]
- [Hacker News 评论直链：realusername 50773201][links-28]
- [Hacker News 评论直链：riedel 50772714][links-29]
- [站内：买断件被云端熄火，到期体检成了小生意（切割线联动）][links-30]
- [站内：AI 把密码学的保密优势抽干了（切割线联动）][links-31]
- [站内：GPU 的能力分配第一次有了可审计替代层（切割线联动）][links-32]
- [站内：Agent 订阅按壳与身份重新计价：4 倍燃烧与全账号爆炸半径（切割线联动）][links-33]
- [GrapheneOS 官方 Mastodon 帖（11-20 指控声明原文，发布于 2026-11-19 UTC）][links-34]
- [站内：不可见干预的信任清算：模型、能力包与服务器三层同时摊牌（切割线联动）][links-35]


[links-1]: https://news.ycombinator.com/item?id=50770970
[links-2]: https://consumerrights.wiki/w/Google_Play_Integrity_locks_out_alternative_operating_systems
[links-3]: https://news.ycombinator.com/item?id=50752861
[links-4]: https://wojciechkulik.pl/blog/macos-27-3-new-accessibility-permission-warning-is-beyond-ridiculous/
[links-5]: https://news.ycombinator.com/item?id=50772179
[links-6]: https://blog.euhe.eu/posts/second-hand-router-backdoor/
[links-7]: https://news.ycombinator.com/item?id=50771319
[links-8]: https://calmatters.digitaldemocracy.org/bills/b-29278
[links-9]: https://news.ycombinator.com/item?id=50760520
[links-10]: https://news.ycombinator.com/item?id=50773852
[links-11]: https://news.ycombinator.com/item?id=50777949
[links-12]: https://news.ycombinator.com/item?id=50776982
[links-13]: https://blog.ovalerio.net/archives/3359
[links-14]: https://news.ycombinator.com/item?id=50390124
[links-15]: https://news.ycombinator.com/item?id=50570479
[links-16]: https://grapheneos.social/@GrapheneOS/117645038299496084
[links-17]: https://grapheneos.social/@GrapheneOS/117718998797502202
[links-18]: https://www.androidauthority.com/grapheneos-google-war-pixel-bootloader-3624918/
[links-19]: https://itsfoss.com/news/grapheneos-google-pixel-exclusives/
[links-20]: https://grapheneos.org/articles/attestation-compatibility-guide
[links-21]: https://raw.githubusercontent.com/unifiedattestation/Website/main/index.html
[links-22]: https://github.com/orgs/unifiedattestation/repositories
[links-23]: https://github.com/PrivSec-dev/banking-apps-compat-report
[links-24]: https://github.com/german-national-wallet/de-eudi-wallet-android/issues/6
[links-25]: https://news.ycombinator.com/item?id=50771395
[links-26]: https://news.ycombinator.com/item?id=50772514
[links-27]: https://news.ycombinator.com/item?id=50772003
[links-28]: https://news.ycombinator.com/item?id=50773201
[links-29]: https://news.ycombinator.com/item?id=50772714
[links-30]: {{ site.baseurl }}/innovation-brief-purchases-reclaimed-from-cloud/
[links-31]: {{ site.baseurl }}/paradigm-radar-nobs-assumption-drained/
[links-32]: {{ site.baseurl }}/paradigm-radar-clean-room-gpu-driver/
[links-33]: {{ site.baseurl }}/paradigm-radar-custom-agent-quota-shell/
[links-34]: https://grapheneos.social/@GrapheneOS/117645038299496084
[links-35]: {{ site.baseurl }}/paradigm-radar-invisible-intervention-trust-reckoning/
[links-36]: https://news.ycombinator.com/item?id=50772512
