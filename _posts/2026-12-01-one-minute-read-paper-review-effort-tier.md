---
layout: post
title:  "一分钟读论文：《AI代码审查器的 effort 档位开多高最划算》"
author: unbug
categories: [AI, OneMinuteRead]
image: assets/images/one-minute-read-paper-review-effort-tier.svg
image_alt: "上栏：false success 三对，Opus 中档 .45 对高档 .67，Sonnet .49 对 .65，Haiku .51 对 .78；中栏：中档比高档省 20%，预注册目标 30%，Sonnet 省 39%、Haiku 省 51% 但未证明非劣；下栏：每档至少放过 45% 错误补丁，55 个错误补丁最多误接 3 个，Haiku 高档每份审查约为 Opus 中档成本 8%，SWE-ABS 对其前 30 名 agent 通过补丁只拒 19.78%。数据来自 arXiv:2611.33639，trustmybot，90 条 Django 补丁（SWE-bench Verified，55 错 35 对），Claude 5.5 系列三档 effort，OSF 预注册 osf.io/r8q2m。"
tags: [CodeReview, AIAgents, LLM, Benchmark, CostOptimization, SoftwareEngineering]
description: "预注册实测90条Django补丁：Opus中档误判率.45非劣于高档.67，成本仅省20%，每档至少放过45%错误补丁，没有哪档是强闸门。"
---

trustmybot 的预注册论文[《AI Code Reviewer 需要多少 Effort？》][paper1-url]实测 Claude 5.5 三个 effort 档位（控审查器思考深度的推理参数）：`Opus` 中高档误判仅差 `.018`、非劣成立，中档仅省 `20%`，每档仍放过至少 `45%` 错补丁。

## 实验设计：90 条补丁跑三档

素材是 `90` 条由 agent 写好的 Django 补丁，取自 SWE-bench Verified 基准，其中 `55` 条是错的、`35` 条是对的——所谓「像是对的补丁」（plausible-but-wrong），专挑外观可信、实际错误的那一类。实验用 Claude 5.5 系列的 `Opus`、`Sonnet`、`Haiku` 三个模型，各开三个 effort 档位当审查器，量化误接率（false success，把错误补丁判为可合入的概率）与每份审查成本。`Opus` 部分在 OSF 预注册（`osf.io/r8q2m`），先登记假设再跑数据；`Sonnet` 与 `Haiku` 为探索性分析。作者挂靠 GitHub org trustmybot，该团队正在做 AI 代码审查产品，effort 档位恰是其产品核心参数；对冲证据是预注册加开源工件（MIT + CC-BY 数据，含 immutable tag 与 SHA-256 MANIFEST）。

## 中档对高档：非劣成立，省钱未达标

核心对照是 Opus 中档对高档：`55` 个错误补丁里，中档误接 `2` 个、高档误接 `3` 个，其中 `2` 个为中档独漏、`1` 个为高档独漏，差值 `.018`，95% CI `[-.065, .108]`，落在 `15` 个百分点的非劣界内——**把 Opus 从高档降到中档，判准没有统计上可辨的损失**。省钱幅度却没兑现承诺：中档比高档只省 `20%`，未达预注册登记的 `30%` 目标。Sonnet 与 Haiku 是探索性分析：中档比高档分别省 `39%` 与 `51%`，更省钱，但均未被证明非劣，省下的钱可能正买来判准差距。误判率（false success，把错误补丁判为可合入的概率）三对数字照原文口径：Opus `.45` 对 `.67`、Sonnet `.49` 对 `.65`、Haiku `.51` 对 `.78`；换成更高置信度的 H2 区间看，宽度达 `.234` 与 `.269`，越过 `15` 点界，小样本对 Sonnet/Haiku 的支持强度明显弱于预注册的 Opus。跨模型比价更直白：Haiku 高档每份审查只花约 Opus 中档 `8%` 的钱——最便宜的组合档位，账面成本几乎压到最低。

![三档 effort 的误判率、成本节省与闸门底线对照信息图]({{ site.baseurl }}/assets/images/one-minute-read-paper-review-effort-tier.svg)

## 没有哪档是强闸门，研究边界也要照写

「档位选对了就安全」的读法要立刻堵住：论文自述每档至少放过 `45%` 的错误补丁（false success `.45` 对 `.67` 到 `.51` 对 `.78`），档位只是省钱与判准之间的权衡，不是质量闸门，「越低档越好」与「AI 审查不可用」两个结论口径都不成立。站内[《大厂圈地AI评审，PR排队分诊层还空着》]({{ site.baseurl }}/innovation-brief-pr-review-triage-gap/)查的是评审环节哪层还没被专利圈地（专利面），本篇量的是审查器 effort 档位开多高最划算（实证面）。与站内[《编码智能体的补丁里有多少多余编辑》]({{ site.baseurl }}/one-minute-read-paper-agent-unneeded-edits/})也互补：那篇讲补丁里哪些编辑不必要，本篇讲审查器判得准不准、值不值。限制须照论文口径写全：标签非真值——SWE-ABS 测试源自官方修复且部分由模型生成，无独立标注者复核；研究只覆盖功能性失败，不涉及安全、性能、设计反馈的质量；CLI 不上报实际 effort 档位，档位交付依赖运行前请求捕获与行为差异；样本是 Django 单栈，SWE-bench Verified 议题均在 `2024` 年前，外推未验证。作为对照，公开基线 SWE-ABS 对其前 `30` 名 agent 的通过补丁只拒掉 `19.78%`——连专门造的审查闸门也拦不住多少，「靠某一档审查兜底」在两类证据里都不成立。

## References
- [How Much Effort Does an AI Code Reviewer Need? Evidence from Claude 5.5 Models on Plausible-but-Wrong Patches (arXiv:2611.33639)][paper1-url]
- [OSF 预注册：osf.io/r8q2m][links-1]
- [数据与代码：trustmybot/research-artifacts（MIT + CC-BY）][links-2]
- [站内：大厂圈地AI评审，PR排队分诊层还空着][links-3]
- [站内：编码智能体的补丁里有多少多余编辑][links-4]


[paper1-url]: https://arxiv.org/abs/2611.33639
[links-1]: https://osf.io/r8q2m
[links-2]: https://github.com/trustmybot/research-artifacts
[links-3]: {{ site.baseurl }}/innovation-brief-pr-review-triage-gap/
[links-4]: {{ site.baseurl }}/one-minute-read-paper-agent-unneeded-edits/
