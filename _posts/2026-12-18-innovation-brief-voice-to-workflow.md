---
layout: post
title: "AI 智创简报：《一开口，鼠标自己动了》"
author: unbug
categories: [AI, InnovationBrief]
image: assets/images/innovation-brief-voice-to-workflow.svg
image_alt: "上：专利信号，US12693890B2 登记数字自动化生命周期治理 claim；中：主锚帖 50895017 实测 1689 分、全树 1474 条评论，语音指令经同传层变成一句话工作流；下：工作流盘点 runbook 与 RPA 老自动化迁移两个一人可交付物"
tags: [VoiceAI, ai-agents, DevTools, solo-dev]
description: "OpenAI 发布用语音操作电脑的 Skydive，把无 API 老软件里的重复笨活翻成一句话工作流，是雇主付钱的同传层小生意。"
---

2026 年 12 月 14 日，OpenAI 发布用语音操作 Mac 的 Skydive（厂商自述：向欧洲经济区、英国、瑞士之外的 Pro 用户与全球 Business Premium 用户开放）；主帖 `50895017` 实测 `1689` 分、全树 `1474` 条评论（12-17 10:44 GMT+8，全树 str(id) 唯一集合口径）。产品只到「能操作」为止，把无 API 老软件里的笨活翻成一句话工作流，是雇主付钱的同传层小生意。

## 专利信号

- 本期唯一公开号：**`US12693890B2`**《System and method for digital automation governance》，受让人 Verizon Patent and Licensing Inc（详情页 meta 逐字），公开日 2026-07-28，申请号 `US:17/405,704`，优先权 2021-05-31 印度临时申请。
- claim 覆盖数字自动化的生命周期治理：接收客户端设备的请求、判定自动化类型、取回对应工作流并管理该自动化的生命周期（详情页摘要，自述）。
- 2021 年的老申请 2026 年才公开，页面不点名任何产品，只登记为信号：电信巨头已在数字自动化生命周期治理界面占住 claim。

## 技术趋势

- 产品边界（全部厂商自述）：仅 macOS ChatGPT 桌面端，`Skydive requires macOS 26 or later.`，Windows 上升级计划也拿不到；工时成为计量单位——消耗既有 ChatGPT 与 Codex 配额，Pro 100 每周 `5 hours`、Pro 500 Default 每周 `25 hours`，用掉一半即暂停询问是否继续。
- 隐私自述：`The images, videos, and audio from the Skydive app are never stored or retained.`；例外是安全标记触发时留存文本转录、屏幕摘要与动作记录。
- 同窗旁证：Google Gemini Agent 帖 `50893169` 实测 `633` 分、全树 `323` 条（12-17 10:44 复测），两大厂同周各推「AI 操作电脑」；主锚树关键词账（12-17 09:48 口径，分母 `1474` 条有文本评论）：privacy `72`、job `52`、hour `34`、trust `22`。

## 落地机会

- 用户场景：财务、会计员工天天被无 API 定制老软件卡住。评论者 jillesvangurp（`50902009`）算账：`500$/month is a lot. But not if it cuts the amount of work somebody costing 5000/month by a meaningful amount.`（评论者口径）。
- 谁付钱：买 Business Premium 席位的雇主与高薪个人，不是点鼠标的终端用户。
- 一人可做的两层：一是工作流盘点 runbook——访谈员工、盘点重复任务、写成 Skydive 可稳定执行的脚本集，按自述工时配额折算「每周省几小时、值多少钱」；二是 RPA 老自动化迁移——rexreed（`50921290`）称老 RPA 服务与维护成本约为许可证费的 10 倍（评论者口径），脚本资产可翻成语音会话工作流。
- 切割：站内[《封顶开关放出来了，没人替你把闸门接上》]({{ site.baseurl }}/innovation-brief-spend-cap-gatekeeper/)的闸门管账单，本期管工时；[《厂商封禁 AI 智能体订票，授权出票口成了接单位》]({{ site.baseurl }}/innovation-brief-agent-booking-channel-check/)管交易准入，本期管劳动翻译。

## 创业发现

- 形态一：runbook 服务，按流程收费；首批客户是买了 RPA 没用好、或被笨活泡着的中小团队；起步成本为服务器加域名量级，1 人 2-4 周可出首个样例。
- 形态二：无障碍语音改造——发布页点名 The Good Bad Things 的两位创始人 Danny Kurtzman 与 Steve Way 在用 Skydive（厂商自述）；对行动障碍与 RSI 用户，「说」是唯一入口，付费方是雇主便利预算或个人。
- 门槛与风险：门槛在行业流程知识与指令调校；风险是平台单栈（暂仅 macOS）与部分客户不把电脑交给云端厂商——开源替代 Opensky 帖 `50920909` 树内（`441` 分/全树 `114` 条，12-17 10:44 复测），leojuriolli7 直言 `I don't trust OpenAI or Anthropic enough to give them full access to my computer`。
- 切割：站内[《大厂圈地AI操作层，逐单批准还空着》]({{ site.baseurl }}/innovation-brief-agent-operation-permission-gap/)的批准层管「能不能做」，本期的翻译层管「怎么把活做成」。

## References
- [HN 主锚帖 50895017（1689 / 1474，全树 str(id) 唯一集合口径，实测 2026-12-17 10:44）][hn1]
- [OpenAI 发布页 meet-skydive（双口径 200，自述句出处）][announce]
- [OpenAI 帮助页 Using Skydive on your Mac（双口径 200）][help]
- [Google Patents US12693890B2 详情页（代理 200，284190 字节，无 Sorry）][patent]
- [HN 旁证帖 50893169 Google Gemini Agent（633 / 323，12-17 10:44 复测）][hn2]
- [HN 旁证帖 50920909 Opensky 开源替代（441 / 114，12-17 10:44 复测）][hn3]
- [站内：《封顶开关放出来了，没人替你把闸门接上》][b49]
- [站内：《厂商封禁 AI 智能体订票，授权出票口成了接单位》][b50]
- [站内：《大厂圈地AI操作层，逐单批准还空着》][b1121]


[hn1]: https://news.ycombinator.com/item?id=50895017
[announce]: https://openai.com/index/meet-skydive/
[help]: https://help.openai.com/articles/20001745
[patent]: https://patents.google.com/patent/US12693890B2/en
[hn2]: https://news.ycombinator.com/item?id=50893169
[hn3]: https://news.ycombinator.com/item?id=50920909
[b49]: {{ site.baseurl }}/innovation-brief-spend-cap-gatekeeper/
[b50]: {{ site.baseurl }}/innovation-brief-agent-booking-channel-check/
[b1121]: {{ site.baseurl }}/innovation-brief-agent-operation-permission-gap/