---
layout: post
title: "AI 智创简报：《已购音频取不回，取回体检成了小生意》"
author: unbug
categories: [AI, InnovationBrief]
image: assets/images/innovation-brief-purchased-audio-portability-check.svg
image_alt: "上：主锚讨论帖 50676723 为 1484 分、全树评论 555 条（2026-11-30 实测）；中：点名取回工具的评论 60 条，占 555 条的 10.8%（脚本复算）；下：Libation 6541 星 GPL-3.0、audible-cli 827 星（GitHub API 实测 2026-11-30）；结论：取回体检与通道监控起步远低于 2 万元，1 人 4 周内可交付"
tags: [DigitalRightsManagement, ContentPortability, Subscription, Audiobooks, IndieHacker]
description: "Audible 首页仍自述积分已购永久保留，用户实测取回通道按订阅档而异；点名取回工具的评论占全树 10.8%，取回体检与通道监控是一人可交付的小生意。"
---

Hacker News 帖 `50676723`《Audible removes download option for purchased audiobooks》`1484` 分、全树评论 `555` 条（实测 2026-11-30）。首页仍写永久保留，用户实测的却是付过全款的东西能否搬回自己机器，落差里长出小生意。

![已购音频取回面信息图]({{ site.baseurl }}/assets/images/innovation-brief-purchased-audio-portability-check.svg)

## 专利信号

- **零公开号**：Google Patents 检索面今日不可用。直连超时（`rc=28`、`25.002s`），代理口径 `200` 但只有 `4168` 字节 JS 壳、零结果节点，XHR 端点 `3` 发中 `2` 发 TLS 失败（`rc=35`），本期不出现任何公开号。
- **替代取证同样有缺口**：存档回退超时（Wayback 两发 `rc=28`），官方与普法页 `3` 发为 404、403、404，全文不写任何监管逐字句，信号改从厂商首页、社区统计与 GitHub API 取证（实测 2026-11-30）。
- **滞后**：变更发生在 2026-08-11（社区 Wiki 转述 Good e-Reader 首发，该页本期同 URL 一小时内先 403 后 200），热度爆在 2026-11-28，隔约 3.5 个月，不是本周新政。

## 技术趋势

厂商逐字只有两句，出自 Audible 美站首页 FAQ（厂商营销页自述，2026-11-30 抓取）：`All titles purchased with a credit are yours to keep forever.` 与 `As a Standard member, you can select 1 audiobook a month from our entire collection. You can listen to your selected audiobooks for as long as you're a member, and purchase additional audiobooks for the full price.`（整句已归一化：U+2019 → U+0027）。并列即分层：永久承诺只挂在会员点数那一档。

条款页与帮助中心取不到逐字（200 但正文前端注入；帮助文章重定向回站点壳；德英站 `503`），AudibleSync 与条款三版差异一律按社区 Wiki（consumerrights.wiki，自述最后编辑 2026-11-27）转述。用户的切割更硬：jamesLOL（`50679178`）`a download that only the vendor app will open is not the same artifact as a file`。相反事实同时成立：snailmailman（`50680792`）与 WesBrownSQL（`50684722`）自述按钮还在，同一人说低价档本就没按钮、那是设计如此；sandreas（`50678751`）自述先撤 6.90 基础档、9.90 档仍有。

## 落地机会

**用户场景**：手里攒着几百本已购音频的人（自述：300+ 本 swozey `50677718`、367 本 jaldert `50680114`、400+ 本 WesBrownSQL `50684722`），换区或断网就听不了——moeadham（`50686990`）自述换 Apple 区域后丢光已购影音。他要一份答案：哪些是文件、哪些是通道。

需求密度可复算：555 条里命中任一工具名 `60` 条、占 `10.8%`，词频 `Libation` 34、`Audiobookshelf` 28、`Downpour` 9、`OpenAudible` 7、`Calibre` 6（口径：全树 JSON、只取 text、不区分大小写、按评论去重）。与 42 期（[站内链接]({{ site.baseurl }}/innovation-brief-usage-quota-gateway/)）不同：那期是用量被计费，本期是已购副本取不取得回来。

- **生意一：取回体检报告**。读账号出报告：哪些能取回原始文件、哪些只能在厂商 App 内播、哪些依赖在线授权。工具已免费且 `6541` 星（`rmcrackan/Libation`，GPL-3.0，push 2026-11-18），卖的是判断与复验，按账号一次性收费。
- **生意二：取回通道监控**。每月自检按钮、批量限制、授权刷新频率，变化就催取；纯监控，不下载不解密不托管。
- 不做去壳工具本身：`Libation` 已 `6541` 星、`mkb79/audible-cli` `827` 星、`inAudible-NG/audible-activator` `1078` 星已停（push 停在 2024-06-11），个人开发者无位置。

## 创业发现

- 首批客户就在帖里：swozey（`50677718`）自述一周下完 300+ 本并退订、十年付 `$10-15` 量级；jaldert（`50680114`）自述 12 年会员当天退订，下一程是让自家服务器向 Apple Watch 稳定串流——自建成本在这一步，不在下载。
- 价盘全为用户自述：`$24.99` 两本/月（TylerE，`50685143`）、促销档 3 个月 `$1/ea`（snailmailman，`50680210`）、libro.fm `$23.99` 两点数（rebeccafe，`50688023`）、Thalia 8€/月（i5heu，`50678737`）。同价位两个相反结论并列：TylerE（`50685143`）算出替代品更贵；Wowfunhappy（`50687673`）说那是拿订阅价比非订阅价、libro 胜在拥有且额度不清零；rebeccafe（`50688023`）说 libro 有同款订阅。硬边界：miki123211（`50686645`）称多数书除 Audible/Kindle 无处合法可买，libro 目录小。
- 48 小时内同串出现退订（award_，`50684501`）、迁移（guar47，`50689304`）、新入场者自荐（aramndrt，`50686860`，公告页实测可达后的自述）三种行为。起步为域名与服务器费量级，远低于 2 万元，1 人 4 周内可交付；门槛是账号授权读法与条款再变，风险是工具失效、通道关窗。

## References

- [HN 主锚 50676723（1484 分 / 全树 555，items API 全树口径，2026-11-30）][hn1]
- [同题对照 HN 50670757（679 分 / 全树 491，同口径）][hn2]
- [consumerrights.wiki 条目（oldid=72961，自述最后编辑 2026-11-27）][wiki]
- [Audible 首页 FAQ（厂商自述两句，2026-11-30 抓取存档）][aud]
- [rmcrackan/Libation][lib]、[mkb79/audible-cli][cli]、[inAudible-NG/audible-activator][act]（GitHub API 实测 2026-11-30）
- [Good e-Reader 首发报道（本期 403→200，内容按 Wiki 转述）][ger]
- [站内：44 期 Gmail 搬家][b44]、[站内：42 期 用量账房][b42]


[hn1]: https://news.ycombinator.com/item?id=50676723
[hn2]: https://news.ycombinator.com/item?id=50670757
[wiki]: https://consumerrights.wiki/w/Audible_removes_download_option_for_purchased_audiobooks
[aud]: https://www.audible.com/
[lib]: https://github.com/rmcrackan/Libation
[cli]: https://github.com/mkb79/audible-cli
[act]: https://github.com/inAudible-NG/audible-activator
[ger]: https://goodereader.com/blog/electronic-readers/audible-has-removed-the-download-button-from-their-website
[b42]: {{ site.baseurl }}/innovation-brief-usage-quota-gateway/
[b44]: {{ site.baseurl }}/innovation-brief-gmail-send-as-exodus/
