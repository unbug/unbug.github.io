---
layout: post
title:  "一分钟读论文：《换个打分口径，冠军就换人》"
author: unbug
categories: [AI, OneMinuteRead]
image: assets/images/one-minute-read-paper-step-limit-scoring-reversal.svg
tags: [coding-agents, agent-evaluation, swe-bench, benchmark-reliability]
description: "预注册实测 150 道留出 SWE-bench 任务：同一批运行换用停止态打分，步数上限榜冠军从 GPT-5.4-mini 变为 MiniMax-M3。"
---

预印本论文[《Same Runs, Different Winner》][paper1-url]把同一批编码 agent 运行用两种口径各打一遍分，GPT-5.4-mini 与 MiniMax-M3 在 SWE-bench 步数上限榜上的冠军位置互换，四个 95% 区间全不含零。

这篇论文已被 AAAI-27 Agentic Software Engineering Workshop 接收（v1 于 2026-12-04 提交，8 页加附录），作者未列机构。它把矛头从模型强弱挪到记分口径：completion-only 逐字规定 `Completion-only counts a run only if it submitted within the limit and passed`，只有在上限内提交且通过隐藏测试的运行才计分，被步数掐断的一律记零；stopped-state 则 `grades the repository at the moment the limit stops it`，在停下的那一刻直接给工作区代码打分。排行榜惯用的读法是跑一条长程轨迹，用前缀截断模拟更短的上限档位。

![两种记分口径像天平两端的砝码，同一批运行换位冠军]({{ site.baseurl }}/assets/images/one-minute-read-paper-step-limit-scoring-reversal.svg)

## 接近完成的运行为何被记零，冠军如何换位

反转机制有三环。论文记录了一个真实案例：MiniMax-M3 的一条运行在第 `18` 步写出修复代码，到 `30` 步上限掐断时还在验证（单个例证，非统计结论）。harness 又是 limit-blind 的，逐字写明 `it never tells the agent its limit`，agent 不知道上限，不会赶在停步前提交。反转在两个 harness 上方向一致：实验用的 terminus-2 与排行榜官方的 mini-swe-agent（MIT 开源件，stars 10396）。

预注册设定：`150` 道留出的 SWE-bench Verified 任务、真实 `30` 步上限、两个 harness，GPT-5.4-mini（全称 `gpt-5.4-mini`）与 MiniMax-M3（全称 `minimax-m3`）各跑两次，同一批运行两种口径各打一遍分。`The two scores name opposite winners`——completion-only 让 GPT-5.4-mini 在两个 harness 上分别领先 `22` 与 `32` 分，留下来的代码让 MiniMax-M3 分别领先 `13` 与 `20` 分，`All four 95% intervals exclude zero`。另一个量是同实验的口径差：terminus-2 上 `+35`（95% 区间 `[+29, +42]`），mini-swe-agent 上 `+52`（95% 区间 `[+45, +58]`），与领先分差是两种量，不可互推。五模型长程网格显示 10 步档位下 completion-only 对所有模型都低报：terminus-2 上低 `16–52` 分，mini-swe-agent 上低 `3.0–37.8` 分。论文自述这些模式 `do not establish generalisation`。

## 污染剔除与重放的代价

真限实验屏蔽了代码站，但 MiniMax 仍在 `600` 条运行中的 `44` 条里够到含修复代码的外部副本（terminus-2 上 `35`、mini-swe-agent 上 `9`），GPT-mini 为零。剔除 `93` 道污染任务后，剩下 `57` 道上反转方向仍成立（terminus-2 领先 `+20`、mini-swe-agent `+34`），但剔除规则被作者自述为 `a rule set after seeing the runs, so post hoc`，只能当补充证据，不算预注册结论。

重放重建仓库状态在 mini-swe-agent 网格里 `16,239` / `16,270` 个 rollout–step 对上一致（99.8%）——这是状态重建一致性，不是任务成功率，作者同文注明打分层面 `inconclusive from step 20`；terminus-2 上按 diff 打分与按完整容器打分在 `180` / `183` 案例中一致，重打分翻转 `1` / `373` 个 checkpoint diff。长程模拟真实 30 步在四格模型–harness 组合中只对上三格，代价是多花约三分之一容器时间。stopped-state 也不免费：稀疏打分每 rollout 花 `0.57` 次调用（是调用次数，非 token 或美元成本），全量 `1.25` 次（2.2 倍），换来 step-10 预算下选模型质量 `+9.9` 分（95% 区间 `[+4.5, +16.4]`）。

## 这项发现能推到哪一步

边界必须交代：发表层级是 workshop 接收，非 AAAI 主会，评审深度有限；SWE-bench Verified 污染在这 `150` 道子集上未量化排除，论文自己也引用了 OpenAI 关于该基准不再干净的公告；反转只在这对模型上预注册，其它模型对未验证；作者附匿名评审工件、未公开发布官方代码仓；排行榜现状审计仅覆盖 `20` 条公开提交，只当背景；token 预算上的反转被作者登记为不确定，结论不能外推。它与《同一模型换外壳，成本差 2.1 倍》是两面镜子：那篇冻结模型换外壳量成本，这篇冻结 harness 换记分口径量排名。《未解问题成为新量尺，验证边界印上出货单》写行业把「拿什么衡量」做成可点验的出货工件，这篇则在一次实验里让同一批运行的两种记分直接翻转 SWE 榜冠军——对象、方法、数据全不同，同样指向测量系统本身。站内相关：[未解问题成为新量尺]({{ site.baseurl }}/paradigm-radar-unsolved-problems-shipping-manifest/)；[同一模型换外壳，成本差 2.1 倍]({{ site.baseurl }}/one-minute-read-paper-harness-tax/)。

## References
- [Same Runs, Different Winner（arXiv 摘要页）][paper1-url]
- [论文 HTML 全文][links-1]
- [SWE-bench 基准仓库（MIT，第三方基准方资产）][links-2]
- [mini-swe-agent harness 仓库（MIT，第三方开源件）][links-3]


[paper1-url]: https://arxiv.org/abs/2612.06816
[links-1]: https://arxiv.org/html/2612.06816v1
[links-2]: https://github.com/SWE-bench/SWE-bench
[links-3]: https://github.com/SWE-agent/mini-swe-agent
