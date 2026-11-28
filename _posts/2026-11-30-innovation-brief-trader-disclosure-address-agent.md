---
layout: post
title: "AI 智创简报：《商店要挂你家住址，商用地址成了小生意》"
author: unbug
categories: [AI, InnovationBrief]
image: assets/images/innovation-brief-trader-disclosure-address-agent.svg
image_alt: "上：Apple 官方 DSA 页可逐字核对，Google Play 帮助页四条路径均超时；中：HN 帖 50662322 为 179 分、99 评论（实测 2026-11-28）；下：价格锚 $10/月自述与 $20/月评论转述均待核；结论：商用地址加电话代理 1 人 2-4 周可上线"
tags: [Compliance, Subscription, solo-dev, DSA, Patent]
description: "欧盟DSA强制商店公示牟利商户地址电话，Google Play执行照做引发社区热议；不想挂家庭住址的接单开发者，催生商用地址加电话代理的一人订阅生意。"
---

合规地址成了接单开发者的新成本。欧盟《数字服务法》（Digital Services Act，即 DSA）要求商店公示"牟利商户"（trader）的地址电话，Apple 官方页可逐字核对，Google 侧只有社区口径。不想挂家庭住址的开发者，愿花小钱换"可送达、可追责，仅不暴露住址"的商用地址加电话代理——这是 1 人 2-4 周上线的订阅生意。

## 专利信号

- **纸面专利连死第三天，正文零公开号**：Google Patents 检索面 2026-11-28 本机实测仍 `rc=28/http=000`（公开号页同样超时），9 个替代入口全部不可用——Espacenet `403`、USPTO `404`、PATENTSCOPE `403`、PatentsView 解析失败、Lens 需凭证、CIPO 进不了检索、J-PlatPat 维护中、CNIPA 无结果。数不出件数与申请人，这是诚实缺口。
- **信号改从监管落地面取证**：主锚是 Apple 官方 DSA 页[（原文）][apple-dsa]（2026-11-28 实抓二次验证）与 HN 帖 50662322[（讨论帖）][hn-post]（`179` 分、`99` 评论，实测 2026-11-28）。
- **口径纪律**：Apple 页逐字写着 "Articles 30 and 31 of the Digital Services Act (DSA) require Apple to verify and display trader contact information"，覆盖 "any of the 27 territories of the EU"；Google Play 帮助页 `answer/17594752` 四条路径全超时（研究员与本机确认），"solo 开发者被公示"与 2027 下架均走社区口径。

## 技术趋势

监管从法条沉到商店页，账单落在开发者头上。DSA 自 2022-11-16 生效，Apple 页写明公示含 "an address, phone number, and email address"；个人可用 "Address or P.O. Box"，组织账号显示 D-U-N-S 关联地址。是否算 trader 看首条自判据：有无内购、付费或广告；同页留退路，hobbyist 无商业化意图 "may not be considered a trader"。42 期《一周两记配额重锤，用量账房成了新活计》（[站内链接]({{ site.baseurl }}/innovation-brief-usage-quota-gateway/)）是同一只手：配额收紧压长尾的用量账，本期压合规的地址账，平台都不掏钱。本期不同：Google 侧是否全球适用、不合规时间表，只有社区转述（评论 `50662633` 称 2027 年起未更新应用将被全部下架，未引官方原文，待核）。

## 落地机会

**用户场景**：在 itch、Gumroad、Play 卖过几款小工具的开发者，应用挂着 `0.99` 内购或 AdMob 广告；申报 trader 时勾"是"，商店页就把家庭住址手机号亮给全球用户。他在意这句自述："someone knowing where my family and I sleep."（评论 `48915077`）。他能接受的只有：小钱换可送达商用地址，加一个转接进手机、不暴露号码的号码。

**一个人能做的那一层**："商店合规上架包"订阅：自查问卷（按 Apple 自判据判定 trader）、商用地址与邮件扫描转发、号码转接、投诉信箱托管。上游地址号码批发自虚拟办公与邮件转发商（Anytime Mailbox、iPostal1 等系转述）；读者赚集成与合规解释权的交付壳，不转售地址、不碰法律服务。已有人自搭：LLC 加邮件转发加第二条号码，"This ends up costing about $10/month depending where you live."（评论 `48915053`）。起步：地址批发价、号码月租、域名收款，远低于 2 万元，1 人 2-4 周上线。

**反方冲突原样呈现**：过审无定论——评论 `50663412` 称两家拦信箱、终会显示住址，评论 `50663572` 称审核要水电单和租约；评论 `50666005` 反证："Apple allowed me to use a PO box."另三面：评论 `50662438` 主张公示就是目的（"We should want people who make things to be honest and unafraid of identifying themselves!"），同作者评论 `50670298` 称信箱多数场景不可用、要能收发邮件的雇员，代理地址带着绕规标签；评论 `50662729` 称受影响只是自认 trader 者（原文 "this isn't all developers"），付费人群或更小；规则来自监管而非平台单边（评论 `50662499`）；定位锁在"可送达、可追责，仅不暴露住址"。

## 创业发现

- 形态一：托管式合规上架包，按月订阅，首批客户就是 HN 帖 `50662322` 与 App Store Connect 抱怨帖发帖人。价格锚两根：自述 $10/月（评论 `48915053`）、转述 $20/月（评论 `50663542`，原文 "A virtual office costs as little as $20/m"）；报价页不可直连核验，均标待核，不写收益承诺。
- 形态二：trader 自查工具加上架模板一次买断，在 Gumroad 或 Fiverr 交付，顺带导流订阅；开场引评论 `48905509`："you really need an LLC with a mail forwarding service and a cheap second phone line"。
- 门槛是地址号码供应稳定，上游拒供即失效；风险是被认定协助规避商户公示，页面须锁死"可送达、可追责，仅不暴露住址"定位；"公示就是目的"的道德成本让订单来得安静。

## References

- [Apple 官方 DSA 页][apple-dsa]
- [HN 帖 50662322][hn-post]
- [HN 帖 48869989 开发者自述][hn-old]
- [站内：42 期《一周两记配额重锤》][b42]


[apple-dsa]: https://developer.apple.com/help/app-store-connect/manage-compliance-information/manage-european-union-digital-services-act-trader-requirements
[hn-post]: https://news.ycombinator.com/item?id=50662322
[hn-old]: https://news.ycombinator.com/item?id=48869989
[b42]: {{ site.baseurl }}/innovation-brief-usage-quota-gateway/

