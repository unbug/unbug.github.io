---
layout: post
title: "AI 智创简报：《信到了，链接先死》"
author: unbug
categories: [AI, InnovationBrief]
image: assets/images/innovation-brief-takedown-countdown-link-lifetime.svg
tags: [link-rot, web-archiving, takedown, trademarks, solo-dev]
description: "Arm 要求个人文档站 12 月 4 日关闭，HN 实测 1191 分、评论 296 条。期限过了页面仍在线，帖内免费镜像已 410。链接不死生意两周上线。"
---
替链接存续负责，是两周能上线的小生意：Arm 要求关闭的个人文档站过了期限仍在线，帖内热答交付的免费镜像反而已经 410——依赖它的人，链接先死了。

Hacker News 热帖 `50617499`《Per Arm's request, this site will be discontinued on 4 December 2026 :(》指向 Jon Palmisciano 的个人文档站 arm.jonpalmisc.com：Arm 要求它在 2026-12-04 前关闭。实测 2026-12-06 期限已过 2 天、站点仍在线，帖内热答交付的免费镜像反而已经 410。

## 信与架：证据先摆上桌

主锚实测 2026-12-06：`1191` 分、全树评论 `296` 条（Algolia 与官方页口径，遍历下界 `282`），发帖 2026-11-23。站长自述 "software engineer and security researcher"（软件工程师与安全研究员）。主站 `200`、`2582` 字节。横幅快照链 `5456` 字节（20261123180652，有横幅）→ `5488`（20261201182257，有）→ `4900`（20261204061413，已撤）——期限公告只活在快照里。对照面：纽约州法案 S9348A 把"已购整车功能禁再收订阅费"写入条文（同族帖 `50622774`，832 分 / 450 条），原文以"shall not: (1) apply to"句式排除依赖网络的持续服务——法律管住了车里的功能，没管住网上的内容。

## 技术趋势：抓取不是缺口，负责才是

抓取工具充足：ArchiveBox `29163` 星（MIT，最近 push 2026-12-06）、SingleFile `23086` 星（AGPL-3.0，push 2026-12-05）（GitHub API 实测 2026-12-06，星数为仓库自述）。会的人一行命令整站拷走：评论 `50617943` dmitrygr 写 `wget -m` 即可；不会的人（评论 `50617912` ferguess_k）"只能先问 AI"。缺口在交付与责任：热答 `50628738` anon5739483 交付的单文件镜像，实测 2026-12-06 已 `410`，JSON 逐字 `drop_expired`、"restore it on a paid plan"——免费镜像比被下架的站点死得还快。自指实验（Wayback CDX 实测 2026-12-06）：arm.jonpalmisc.com `74` 次抓取、最近 `20261204061413`；本站 `898` 个 html 页最近抓取停在 `20261023`，4 篇站内文章快照全 `0`。被法律下架的站点反而被反复记住。

## 落地机会：链接不死托管

用户场景：把文档与课件链接收进书签、脚本、wiki 的工程师，某天点开变 404，没有人为这条链接负责——付费方是工程团队工具预算与收藏者本人。生意：永久短链加公开状态页（原始 URL、可用副本、最近校验时间、快照地址），断链自动补抓留痕。技术栈：Wayback CDX API、`wget --mirror`、单文件存档；域名加托管同级，远低于 2 万元，1 人 2-3 周交付。边界写死：只交付你自己已拿到或引用过那份内容的可用副本与链接状态，不替客户重新分发厂商文档。法律定性双侧登记、不下结论：反方 sam1714 称"it's legally a copyright violation"、tptacek 认为逐字整份搬运难成立合理使用；正方 cwillu 称没有法律要求公司必须发下架通知、cowlevel 主张"Facts aren't copyrightable"。专利面为诚实缺口：Google Patents 检索面今日不可用，全文零公开号，第三次出现。

## 创业发现

形态一：按站点订阅的链接不死托管，首批客户是热帖收藏者、文档翻译站与课件作者，月费对标域名托管同级。形态二：一页纸下架倒计时体检报告（期限日、横幅轨迹、官方替代页能否匿名打开、副本差异），卖给收到限期信的个人站长。参照递进：站内《已购音频取不回，取回体检成了小生意》[已购音频取回体检]({{ site.baseurl }}/innovation-brief-purchased-audio-portability-check/) 问已付款文件在哪；《买断件被云端熄火，到期体检成了小生意》[买断件被云端熄火]({{ site.baseurl }}/innovation-brief-purchases-reclaimed-from-cloud/) 问已购许可还活着吗；本期问没付过款的人的链接还打得开吗。《恶意扩展专利圈地检测层，下架还在装的清单没人交》[恶意扩展下架清单]({{ site.baseurl }}/innovation-brief-browser-extension-inventory-gap/) 的"下架"指商店撤下扩展、终端还在装，与本期"法律要求站长自己关站"词面同、所指不同。门槛：快照人人会做，信任靠校验留痕攒。风险：免费托管方靠过期收服务、靠付费档恢复，定价空间可能被平台动作挤掉。

## References
- [HN 主锚 50617499][links-1]
- [HN 同族帖 50622774][links-2]
- [arm.jonpalmisc.com 现行页][links-3]
- [快照 20261123180652][links-4]
- [快照 20261201182257][links-5]
- [快照 20261204061413][links-6]
- [免费镜像 410 实测][links-7]
- [纽约州法案 S9348A PDF][links-8]
- [ArchiveBox 仓库][links-9]
- [SingleFile 仓库][links-10]


[links-1]: https://news.ycombinator.com/item?id=50617499
[links-2]: https://news.ycombinator.com/item?id=50622774
[links-3]: https://arm.jonpalmisc.com/
[links-4]: https://web.archive.org/web/20261123180652/https://arm.jonpalmisc.com/
[links-5]: https://web.archive.org/web/20261201182257/https://arm.jonpalmisc.com/
[links-6]: https://web.archive.org/web/20261204061413/https://arm.jonpalmisc.com/
[links-7]: https://sunny-stove-l6nz5.ship.place
[links-8]: https://legislation.nysenate.gov/pdf/bills/2025/S9348A
[links-9]: https://github.com/ArchiveBox/ArchiveBox
[links-10]: https://github.com/gildas-lormeau/SingleFile
