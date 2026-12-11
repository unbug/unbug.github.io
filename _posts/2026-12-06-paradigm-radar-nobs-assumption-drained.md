---
layout: post
title: AI 范式雷达：《AI 把密码学的保密优势抽干了》
author: unbug
categories: [AI, ParadigmRadar]
image: assets/images/paradigm-radar-nobs-assumption-drained-cover.svg
image_alt: "封面：上段为本周热度矩阵（主锚帖 NSA 公告 2763 分/全树 1268 评，Hacker News items API 全树口径，实测 2026-12-05 09:56 GMT+8）；下段为 GitHub 新建 PQC 仓库按创建日聚类（两天 169、三天并集 172，Search API 并集 top-100 口径）；底注：NSA 原文 Access Denied，公告措辞全部为厂商二手引述"
tags: [post-quantum-cryptography, trust-infrastructure, ai-discovery, webpki, responsible-disclosure]
description: "NSA 公告、八家联署与一周内的时间表改写共同作废了密码学的 NOBUS 假设：AI 产出的攻击并不实用，但披露制度反转让保密不再等于安全。"
---
美国国家安全局（NSA）的 `2026-12-02` 公告没有点名任何算法，也没有给出可复现的攻击细节；真正让这一周成为范式事件的，是围绕它的一连串动作：八家厂商同日联署、Cloudflare 把全面后量子的时间表从 `2029` 拉到 `2027`、Chrome 给出 `2027-03-15` 的硬日期。

`2026-12-02`，美国国家安全局（NSA）发布了一份公告，标题逐字是「NSA advises immediate transition to post-quantum cryptography」。它在 Hacker News 上对应的帖子 `50730738`，实测 `2026-12-05 09:56` GMT+8 为 **2763 分 / 全树 1268 条评论**——本周全站第一。。

Tailscale 本周交付 v1.106 抗量子密钥协商（OpenSSH 则是 `10.1` 起对非抗量子连接告警，其抗量子默认早在 `10.0`/`2025-04` 就已落地）、GitHub 上三天内冒出上百个 PQC 相关仓库。

把这些动作串起来的那根线，不是「量子计算机快来了」，也不是「AI 破了密码」。本文的因果链只有三段，每一段都有逐字证据：**AI 产出了密码学结果 → 结果本身不实用（两个独立第三方已定性）→ 但披露制度反转了，一个支撑了十年的假设被作废**。第三段才是范式变化本身。

![封面：本周热度矩阵与 GitHub 建仓聚类；实测 2026-12-05 GMT+8]({{ site.baseurl }}/assets/images/paradigm-radar-nobs-assumption-drained-cover.svg)

## 先钉死口径：这一周到底发生了什么，NOBUS 又是什么

写任何密码学新闻之前，先把四件事钉死，否则后面全都会歪。

**第一，NSA 原文不可达。** 公告页面（nsa.gov）在研究员与本文作者两次抓取中均返回 Access Denied（Akamai 拦截，存档 `off_nsa.html` / `off_nsa2.html`），Wayback Machine 两种形式均超时或为空。因此本文所有 NSA 措辞一律是**二手逐字引述**：只引用 Tailscale、Mozilla、Cloudflare 文内已经过校验的转述句，绝不出现「NSA 官方说」后面接自造句子。

**第二，公告说了什么。** 据 Tailscale 文内逐字（Q-TS2）：「The NSA stated that frontier AI labs privately disclosed "recent discoveries that impact the security of some cryptographic systems currently in use." The release did not say which cryptography is affected.」——前沿 AI 实验室向政府私下披露了影响在用密码系统安全的近期发现，但公告没说哪些密码受影响。Mozilla 的转述（Q-MZ1）进一步逐字引用了 NSA 建议的「immediate transition」。Cloudflare 则引用了联署声明的两句话（Q-CF7）：新发现「impact the security of some cryptography currently in use」，而政府的当前评估是这些进展「do not present an immediate and widespread threat to that cryptography」。

**第三，「十年假设」是什么。** Tailscale 文内逐字（Q-TS4）：「The NSA's statement builds on a general recommendation that has been in place for at least a decade: transition away from RSA and elliptic-curve cryptography and toward PQC, by the end of 2030.」——离开 RSA 与椭圆曲线、在 `2030` 年底前迁往抗量子密码（PQC），这个建议已经存在至少十年。十年没人动，不是因为大家不知道，而是因为两个没说出口的假设一直成立：其一，**NOBUS 假设**（No One But Us，「只有我们」）——如果 NSA 真的在后门曲线里藏着弱点，全世界几万个密码学家早就找到了，所以公开算法大概率没有后门；其二，**量子时间尺度假设**——CRQC 还在几十年外，迁移可以从缓。本周，这两个假设一个被作废，一个被重写。

**第四，热度口径。** 本文所有 Hacker News 数字均为 items API 全树口径（递归 children 计数），实测 `2026-12-05 09:56` GMT+8；GitHub 数字为 Search API 实测并标注口径与时刻。星数、分数是可变值，引用时一律带实测日期。

## NOBUS：一个没人写进论文的假设，本周被两次击穿

NOBUS 这个词在密码学文献里长期处于「大家都懂但不好明说」的状态。它的逻辑很朴素：公开标准（NIST 的 P-256、Curve25519）之所以敢用，是因为如果里面藏着 NSA 的后门，以全球密码分析社区的能力，后门迟早会被发现；没被发现，就大概率不存在。这个假设支撑了整个 WebPKI 的信任基础——你浏览器里那把锁，信任链的尽头就是这些公开曲线。

本周，这个假设被从两个方向同时击穿。

第一个方向是 **Anthropic 的格密码论文**。据 Cloudflare 文内逐字（Q-CF1）：「On November 30, Anthropic published four math papers about lattice-based cryptography , along with their Lean formalization.」——`2026-11-30`，Anthropic 发布了四篇关于格密码的数学论文及 Lean 形式化验证。注意日期：这是 `11-30`，比 NSA 公告（`12-02`）早两天，本站同日上线的[《423 次回现论文，只成两成半》]({{ site.baseurl }}/one-minute-read-paper-agent-paper-reproduction/)讲的是另一件事（agent 能不能重现已有论文），两者不是一回事，本文也不混用。

第二个方向是 **NSA 公告本身的行为**。一个机构公开要求全世界离开某类算法，这个动作本身就是信息：它等于承认「继续用下去的风险已经大于保密的收益」。密码学家 Filippo Valsorda 在他的解读文章（Q-FV3，个人判断口径）里逐字写道：「The news is specifically something disclosed by AI companies. This, to me, says this is a classical attack」——披露方是 AI 公司，这指向一次经典计算攻击，而不是量子攻击。

![NOBUS 假设的两次击穿：论文披露与公告行为；引语均经逐字校验]({{ site.baseurl }}/assets/images/paradigm-radar-nobs-assumption-drained-nobus.svg)

## AI 产出的结果本身并不实用——两个独立第三方的定性

这是全文最重要的一节，也是 CEO 门禁锁定的第一条附加条件：**不得把本周写成「AI 破了密码」**。

Anthropic 的格密码攻击到底意味着什么？两个互不隶属的第三方给出了几乎一致的定性。

**CIRG（Cryptography Incident Review Group）**——一个由 `21` 位密码学家以**具名个人身份**发表的复核小组（其官网逐字免责声明：「Members serve in a personal capacity; affiliations are listed for identification only.」，不得写成任何机构官方立场）。其声明（Q-CIRG2）逐字：「At present, when applied to NIST's structured-lattice standards (currently ML-KEM and ML-DSA), Anthropic's attack algorithm requires vastly more computation than the best previously known attacks.」——就现在而言，把该攻击算法用到 NIST 的格密码标准上，所需计算量远大于此前已知的最佳攻击。声明还逐字（Q-CIRG3）写明：「The significance of the new attack is asymptotic : it says that if these standards were scaled up in a certain way, their quantum security would increase much more slowly than previously believed.」——新攻击的意义是**渐近的**：它说的是如果这些标准以某种方式放大，其量子安全性会比原先认为的上升得慢得多。

**Cloudflare** 的定性更直接（Q-CF2）：「This research is purely theoretical, and does not impact the security of deployed cryptosystems.」——纯理论，不影响已部署密码系统的安全。Cloudflare 还给了量级（Q-CF11，注意原文上标被去标签打平，`2 x` 实为 `2^x`）：「the actual complexity to attack ML-DSA would be of the order of 2 x , for values of x greater than a thousand, whereas the target security level is 2 128 for the smaller ML-DSA instance.」——攻击 ML-DSA 的实际复杂度是 `2^x` 量级、`x` 大于 `1000`，而目标安全等级是 `2^128`。

所以因果链的第一段到此为止：**AI 确实产出了新的密码学结果，但这个结果今天破不了任何真实系统**。两个独立第三方（一个是具名个人组成的复核组，一个是厂商）都这么说。真正改变工程决策的，不是这个攻击本身，而是它被披露的方式。

## 披露制度反转与行动阈值重写：保密不再等于安全，时间表同周被改

这是范式变化的核心，也是本文与「又一个安全公告」报道的区别所在。

过去，一个实验室或机构发现了在用密码系统的弱点，它的理性选择是**吞下去**：披露等于自毁信任，也等于把弱点送给所有对手。于是「没人披露」被默认为「没有弱点」——NOBUS 假设的另一半就建立在这个沉默上。

本周，这个等式断了。NSA 公告把「前沿 AI 实验室负责任地披露」这件事本身，登记成了一个**新的国家安全议题**。据 Tailscale 转述的 NSA 措辞（Q-TS2），披露的主体是 frontier AI labs；Valsorda 的读法（Q-FV3）点破了关键：这是经典攻击、由 AI 公司披露。

Hacker News 上，安全工程师 tptacek（评论 `50763052`，宿主帖 `50762585`）逐字写道（H-1）：「There is no such thing as a legally binding "gag order" on non-nuclear secrets; NSA has no mechanism to "gag" a frontier lab about cryptography releases, though there's obviously lots of social and commercial pressure they can exert.」——对非核机密不存在有法律约束力的保密令，NSA 没有任何机制能「封住」一个前沿实验室关于密码学发布的嘴。这句话把制度反转说透了：**当披露成为默认动作，「没人披露」就不再携带任何信息量**。

CIRG 的声明（Q-CIRG4）甚至反过来呼吁更多披露：「Finally, we urge frontier AI labs to work with the cryptographic community to assess the systems we rely on today and those we may rely on tomorrow, and to share their findings -- including what they tried, which systems resisted attack, and how much effort they devoted to each.」——要求实验室分享他们试了什么、哪些系统抗住了攻击、各自投入了多少努力。

这是**信息经济学的反转，不是技术突破**。弱点一直都在，变的是「发现弱点之后怎么办」的制度环境。

披露制度反转的直接后果，是行动阈值（action threshold）被重写：以前要等「可复现的实用攻击」出现才动手，现在「AI 让发现变快了」本身就足以提前动手。证据是一周内至少六个互不隶属的主体各自改了时间表或交付了实现——注意，这不是同一次会议协调的结果，是各自独立决策。

- **Cloudflare**（Q-CF3）：「Earlier this year we announced we planned to be fully post-quantum by 2029. We are accelerating that plan to complete the work next year, 2027.」——从 `2029` 提前到 `2027`。它还给了理由（Q-CF4）：「When we started upgrading to post-quantum cryptography in 2016, the reason was quantum computers. AI-accelerated research has given us a second reason, and a reason to move faster.」
- **Chrome**（Q-CR1）：「As of March 15, 2027, Chrome intends to stop trusting Certification Authority (CA) keys using ECDSA P-256 (secp256r1).」——`2027-03-15` 起不再信任使用 ECDSA P-256 的证书授权（CA）密钥。注意：这是 **CA 密钥**的信任，不是站点的 P-256 服务器密钥，两者不要混。
- **Mozilla**（Q-MZ1）：「we are accelerating our post-quantum deployment timeline and taking interim measures to protect our users today.」——加速部署时间表并采取临时措施；它还会把更强的 P-384 曲线提到 X25519/P-256 之前（Q-MZ3）。其进度数字为 **Mozilla 自述**（Q-MZ2）：「Firefox has supported post-quantum encryption in TLS since October 2024 and 52% of all Firefox-initiated TLS handshakes are already protected.」
- **Tailscale**（Q-TS3 / Q-TS5）：v1.106 的握手「adds an ephemeral ML-KEM-768 key agreement step」，明确对标「harvest now, decrypt later」攻击。
- **OpenSSH**（Q-OS1）：「OpenSSH 10.1 started warning users when connections use cryptography that is not safe against quantum computers.」——`10.1` 起对非抗量子连接告警；其页面逐字记载 `mlkem768x25519-sha256` 在 `10.0`（`2025-04`）成为默认方案。
- **WireGuard**（Q-WG1）：协议作者 Jason Donenfeld 在邮件列表逐字写道「I've already begun investigating updating the protocol for a WireGuard v2.」（署名归属依据：邮件落款逐字为 "Jason"，页脚逐字为 "WireGuard is a registered trademark of Jason A. Donenfeld"。）

还有一个必须单独说的反例，否则就是事实错误：**英国 NCSC 不在「集体提速」之列**。它的逐字（Q-NC1）是重申已有时间表——「working towards the NCSC's advised timelines to post-quantum cryptography (PQC) migration , with a particular focus on completing the highest priority actions by 1st January 2031.」——高优先动作的截止日是 `2031-01-01`，方向与 Cloudflare 的提前相反。写稿时若把它归入「同周集体提速」，就是错的。

![行动阈值重写：六家主体各自的时间表与交付；NCSC 单列为重申而非提速]({{ site.baseurl }}/assets/images/paradigm-radar-nobs-assumption-drained-timeline.svg)

## 生态层：GitHub 三天冒出的不是新算法，是审计工具

波不只在厂商博客里。按 GitHub Search API 实测（`2026-12-05 09:40` GMT+8，口径：`q=pqc+in:name,description+created:>2026-12-02` 与 `post-quantum` 同式取并集 top-100），NSA 公告（`12-02`）后两天内新建了 **169 个** PQC 相关仓库（`12-03 = 105` + `12-04 = 64`），三天并集共 **172 个**（含 `12-05 = 3`，截至实测时刻）。作为对照，公告前一周（`created:2026-11-25..2026-12-01`，同 query 形式）的 total_count 是 pqc=152、post-quantum=369；同一批重测（`2026-12-05 10:21` GMT+8，存档 `gh_baseline_remeasure.txt`）的 12 月窗已漂到 pqc=210、post-quantum=474——无论取哪一组同批数字，**公告后三天的增量都超过了前一周整周**（210>152、474>369）。这是教科书级的「同日 created_at 聚类」波形证据。

最有信息量的是这 172 个仓长什么样：**59 个**命中 readiness/checker/audit/inventory 类关键词，**15 个**直接做成了 coding-agent skill（`count_gh_pqc.py` 输出，关键词判定大小写不敏感、不去重词干）。也就是说，这波长出来的不是「新密码算法」，而是**大量「查你自己哪里还在用旧算法」的审计工具**。两个 repo description 字段逐字（Q-GH1 / Q-GH2）：

- 「Agent skill (SKILL.md) and read-only OpenSSL 3.5+/4.x prober to audit any web, DB, worker, desktop, or mobile stack for Post-Quantum Cryptography (PQC / X25519MLKEM768) readiness.」
- 「Agent skill: check your app against NSA's Dec 2026 immediate actions for post-quantum cryptography」

这里必须与雷达 `38`/`39` 两期的「接入权计价」切割清楚：那些期讲的是 agent 访问被单独计费，是**计费层**；本期这批 skill 是**免费开源的合规检查器**，不是计费层。两者唯一的表面交集是「agent skill」这个形态，机制完全不同。

![GitHub 建仓聚类与工具形态：两天 169 / 三天并集 172 仓、59 审计类、15 agent-skill；实测 2026-12-05]({{ site.baseurl }}/assets/images/paradigm-radar-nobs-assumption-drained-github.svg)

## 反方与折扣：三条必须摆出来的硬折扣

一篇只讲范式变化不讲反方的稿子是不合格的。本周有三条硬折扣，全部有逐字证据。

**折扣一：「AI 破了密码」这件事本身没破任何东西。** 上一节已给——CIRG 定性为 asymptotic / galactic（Q-CIRG2/Q-CIRG3），Cloudflare 定性为 purely theoretical（Q-CF2）并给出 `2^x, x>1000` vs `2^128` 的量级（Q-CF11）。

**折扣二：「P-256 已被破」是推测，不是事实。** Valsorda 自己写的是「likely broken or significantly weaker than we thought」（Q-FV1），而且他自陈这是一篇「hastily drafted, sorry」的文章。Hacker News 上 mikece（评论 `50734994`，宿主帖 `50734452`）直接质疑证据链（H-5）：「This infers a classical break of 256-bit ECC purely from what the NSA left off its inventory list. What's the strongest alternative reading of that list, and is there any independent evidence (a paper, a disclosure, a vendor statement) for a practical attack on P-256 or Curve25519?」free_bip（评论 `50735393`）则定性为恐慌（H-6）：「There is no real evidence, it's the exact same flavor of fearmongering that preceded the physically impossible quantum attacks on lattice encryption.」独立博客 Unmitigated Risk 也唱反调（Q-UR3）：「I read the same list with less confidence. The NSA's earlier guidance already specified P-384 and RSA with keys of at least 3072 bits, so I'd expect to see those choices in this advisory with or without a new attack.」

**折扣三：NSA 原文不可达，所有 NSA 措辞都是二手。** 已在第一节钉死。本文不出现任何自造的 NSA 逐字句。

还有一条中间立场值得记录：perrygeo（评论 `50736305`，H-7）逐字写道「But the timing, the "Immediate" tone, and explicit omission of 256 bit ECC is a strong signal that something is up.」——公告本身没说任何新威胁，但时机、「立即」的语气、以及对 256-bit ECC 的刻意省略，本身就是强信号。这正是 NOBUS 假设被作废后，社区的真实心态：**不知道具体破了什么，但知道「保密即安全」这个前提没了**。

![三条硬折扣与中间立场：每条折扣的逐字证据与提出者；引语均经逐字校验]({{ site.baseurl }}/assets/images/paradigm-radar-nobs-assumption-drained-discounts.svg)

## Cloudflare 的两篇博文：结论没变，行动阈值变了

本期最好的成稿素材，是 Cloudflare 在同两周内发了两篇结论相反的博文。

`12-01` 一篇题为「Post-quantum cryptography is still safe」（后量子密码仍然安全），逐字（Q-CF6）：「AI doesn't change whether a cryptographic system is secure. It changes how quickly we understand its exact security level, against classical and quantum attacks.」——AI 不改变一个密码系统是否安全，它改变的是我们多快理解它的确切安全等级。

`12-03` 一篇题为「Project Quantum Leap: Cloudflare will be fully post-quantum in 2027」，宣布时间表提前（Q-CF3）。它顺带给了两个迁移进度数字，均为 **Cloudflare 自述口径**、引用时必须照抄原句二选一：浏览器侧逐字（Q-CF8）「73% of browser-generated connections to Cloudflare are post-quantum encrypted today」，人工连接侧逐字（Q-CF9）「Today, 73% of human connections to Cloudflare's network use post-quantum encryption」——两个口径文中并存，本文只登记不合并。而它在旧文顶部追加的更新说明（Q-CF10）逐字是：「Dec. 3, 2026: Based on our own risk analysis and the NSA's joint statement, we have accelerated our timeline to be fully post-quantum from 2029 to 2027. The results we discuss below are still accurate.」——**我们讨论的结果仍然准确，但我们提前了行动**。

这句话把整个范式变化压缩成了一句：**结论没变，行动阈值变了**。Cloudflare 没有说自己的分析错了，它说的是「在 AI 加速研究的新世界里，同样的分析要对应更快的行动」。这正是 NOBUS 假设作废后的标准反应——当「没人披露 = 没有弱点」不再成立，理性的做法就是把行动提前到不确定性被消除之前。

![Cloudflare 两篇博文：结论与安全定性不变、行动阈值提前；引语经逐字校验]({{ site.baseurl }}/assets/images/paradigm-radar-nobs-assumption-drained-cloudflare.svg)

与相邻各期的切割线也在这里写明。这一期跳出了雷达 `36`–`42` 连续七期的 agent/经济层家族，是七期以来第一次：

- **vs 雷达 42（[《GPU 的能力分配第一次有了可审计替代层》]({{ site.baseurl }}/paradigm-radar-clean-room-gpu-driver/)）**：两期唯一交集词是「可审计」。但 42 审的是**驱动行为**（把别人的闭源实现重写一份变成可审计的），本期盘点的是**自己系统里的算法清单**。42 属「开源替换」家族，本期不属。
- **vs 雷达 41（[《同一个模型名背后：七件不可见的服务端工程》]({{ site.baseurl }}/paradigm-radar-same-name-model-invisible-engineering/)）**：41 的不透明主体是**模型供应商对使用者**；本期的「不透明」主体是**情报机构对全世界**，且本周的动作是反向的——把藏着的东西登记进国家安全议程。机制层不同。
- **vs 论文 12-06（[《423 次回现论文，只成两成半》]({{ site.baseurl }}/one-minute-read-paper-agent-paper-reproduction/)）**：同日上线、必须互链切割。ReproBoundary 管「AI 能不能**重现**已有知识」，本期管「AI 能不能**产出**新知识并改变工程决策」。一个测复现边界，一个测发现冲击。
- **vs 雷达 38/39（接入权计价）**：本期的 agent-skill 审计工具是免费合规检查器，不是计费层，见上一节切割。

agent 在本期只以两个**邻接角色**出现，都不作主选：一是 DeepMind 用 Gemini 4 agent 团队 + Lean 形式化验证寻找更快量子算法（Q-DM1/Q-DM2，其 `11.8×` 与 `5,650→4,338` qubits 均为 **DeepMind 自述**，且分母限定对象是惯性约束聚变的单个量子线路，不是通用加速）；二是上面那批 PQC 审计 skill。这两个角色只说明「AI 在密码学侧的配套动作」，不构成范式主体。

## 你现在可以做的

范式变化最终要落到你手里能做的事上。本周的行动阈值已经重写，以下五件事今天就能做，全部可核：

1. **盘点你的算法清单（inventory）**：这是本期最核心的可操作物。用上一节那批免费审计工具（或 `openssl s_client`、`ssh -Q kex`）列出你系统里还在用的密钥协商与签名算法，标出哪些是 RSA / 256-bit 椭圆曲线、哪些已经是 ML-KEM / X25519MLKEM768。先知道自己在哪，再谈迁移。
2. **查你的证书链里有没有 P-256 CA**：Chrome 的 `2027-03-15` 硬日期针对的是 **CA 密钥**。如果你运营的站点证书链到 ECDSA P-256 的 CA，那天之后用户会看到整页警告。现在就用浏览器开发者工具或 `openssl verify` 查链条，提前和 CA / 托管商换证。
3. **把 TLS 密钥协商切到混合模式**：X25519MLKEM768 这类混合握手在 WireGuard 与经典算法同时被攻破前都安全（Tailscale 逐字 Q-TS6：「The resulting encryption keys remain safe as long as either WireGuard or ML-KEM-768 is immune to cryptographic attack.」）。你的服务端和客户端若支持，优先开混合。
4. **升级 OpenSSH 并消掉告警**：`10.1` 起会对非抗量子连接告警。看到告警不是小事——它意味着对端没提供 `mlkem768x25519-sha256` 或 `sntrup761x25519-sha512` 之一。把两端都升上去。
5. **把「自述」当默认怀疑位**：转发本周任何数字（Cloudflare 的 73%、Mozilla 的 52%、DeepMind 的 11.8×、各家时间表）时，检查出处是厂商自述还是第三方实测。本文所有厂商数字都已标注「自述」，你引用时也请带上这个标签——这正是披露制度反转后社区最该养成的习惯：**对每个结论都问一句「证据是什么」**。

一句话判别器留给读者：**这一周变的不只是时间表，是「保密还能不能等于安全」这个前提。当 AI 让发现变快、让披露成为默认动作，理性的工程决策就不是等一个可复现的实用攻击出现，而是先把不确定性买下来。**

## References
- [Hacker News 主锚帖 50730738（NSA 公告，标题逐字、全树热度）][links-1]
- [Hacker News 帖 50762585（an.dywa.ng ECC 讨论，反方评论宿主）][links-2]
- [Hacker News 帖 50734452（Valsorda 解读讨论，mikece/free_bip/perrygeo 评论宿主）][links-3]
- [NSA 公告页（Access Denied，二手引述依据；存档 off_nsa.html）][links-4]
- [Cloudflare Blog：Project Quantum Leap（2029→2027）][links-5]
- [Cloudflare Blog：Post-quantum cryptography is still safe（12-01，12-03 追加更新）][links-6]
- [Mozilla Blog：Accelerating Mozilla's post-quantum cryptography transition][links-7]
- [Chrome / Google Security Blog：Keeping HTTPS Connections Safe in Chrome][links-8]
- [Tailscale Blog：Post-quantum key exchange in Tailscale v1.106][links-9]
- [OpenSSH：Post-Quantum Cryptography 页][links-10]
- [WireGuard 邮件列表：Post Quantum WireGuard, WireGuard v2（Jason Donenfeld）][links-11]
- [UK NCSC：NCSC advises urgent action on migration to post-quantum cryptography][links-12]
- [CIRG：Initial Assessment of Anthropic's Findings on Lattice Cryptography][links-13]
- [Valsorda：What to Make of the NSA Advisory][links-14]
- [Unmitigated Risk：Why the NSA wants you to hurry][links-15]
- [an.dywa.ng：Did AI rediscover a cryptographic attack NSA had known since 2015?][links-16]
- [Google DeepMind：Finding faster quantum algorithms with agents and formal verification][links-17]
- [OpenAI：Joint statement on transition to post-quantum cryptography（八家联署）][links-18]
- [Hacker News 评论直链：tptacek 50763052][links-19]
- [Hacker News 评论直链：mikece 50734994][links-20]
- [Hacker News 评论直链：free_bip 50735393][links-21]
- [Hacker News 评论直链：perrygeo 50736305][links-22]
- [站内：423 次回现论文，只成两成半（论文 12-06，ReproBoundary）][links-23]
- [站内：GPU 的能力分配第一次有了可审计替代层（雷达 42）][links-24]
- [站内：同一个模型名背后：七件不可见的服务端工程（雷达 41）][links-25]


[links-1]: https://news.ycombinator.com/item?id=50730738
[links-2]: https://news.ycombinator.com/item?id=50762585
[links-3]: https://news.ycombinator.com/item?id=50734452
[links-4]: https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/
[links-5]: https://blog.cloudflare.com/project-quantum-leap/
[links-6]: https://blog.cloudflare.com/pq-is-still-safe/
[links-7]: https://blog.mozilla.org/en/mozilla/post-quantum-transition/
[links-8]: https://blog.google/security/keeping-https-connections-safe-in-chrome/
[links-9]: https://tailscale.com/blog/pqc-key-exchange
[links-10]: https://www.openssh.org/pq.html
[links-11]: https://lists.zx2c4.com/pipermail/wireguard/2026-December/009817.html
[links-12]: https://www.ncsc.gov.uk/news/ncsc-advises-urgent-action-on-migration-to-post-quantum-cryptography
[links-13]: https://cirg.org/statements/1/
[links-14]: https://words.filippo.io/nsa-advisory/
[links-15]: https://unmitigatedrisk.com/2026/12/why-the-nsa-wants-you-to-hurry/
[links-16]: https://an.dywa.ng/ecc.html
[links-17]: https://deepmind.google/blog/finding-faster-quantum-algorithms-with-agents-and-formal-verification/
[links-18]: https://openai.com/index/joint-statement-post-quantum-cryptography/
[links-19]: https://news.ycombinator.com/item?id=50763052
[links-20]: https://news.ycombinator.com/item?id=50734994
[links-21]: https://news.ycombinator.com/item?id=50735393
[links-22]: https://news.ycombinator.com/item?id=50736305
[links-23]: {{ site.baseurl }}/one-minute-read-paper-agent-paper-reproduction/
[links-24]: {{ site.baseurl }}/paradigm-radar-clean-room-gpu-driver/
[links-25]: {{ site.baseurl }}/paradigm-radar-same-name-model-invisible-engineering/