---
layout: post
title: "一分钟读论文：《小模型当哨兵，只在跑偏时叫专家》"
author: unbug
categories: [AI, OneMinuteRead]
image: assets/images/one-minute-read-paper-drift-monitor.svg
image_alt: "封面：上为 770 个留出真实会话的判别与误报改善，中为 256 个活体会话的结果与顾问调用量，下为阈值 30 与 40 的百万步成本对比"
tags: [ai-agents, model-routing, cost-optimization, agent-evaluation]
description: "Drift Monitor：3.35B 监控模型每步给 agent 跑偏打分，过阈值才叫专家，AUROC 从 0.552 升到 0.960，顾问调用降到逐轮审查的 29%。"
---

Rokode Labs 单人论文[《Drift Monitor》][paper1-url]给出「何时值得叫更贵的模型」的实测账本：`3.35B` 哨兵每步打分、过线才叫专家，`770` 个留出真实会话上 AUROC 从 `0.552` 升到 `0.960`，干净步骤误报从 `100%` 降到 `5.4%`。

![Drift Monitor 核心结果：770 会话判别与误报、256 活体会话结果与顾问调用量、百万步成本对比]({{ site.baseurl }}/assets/images/one-minute-read-paper-drift-monitor.svg)

## 分数过线才叫专家

**「跑偏」指 agent 偏离用户要求却仍产出看似合理的东西**；每轮都叫强模型来盯，比 agent 本身还贵，作者的现状描述是「in practice the agent runs unwatched」。Drift Monitor 把升级变成条件采购：哨兵是 `tiny-aya-global`（`3.35B` 开源权重模型）的微调版，每步只输出一个数字，对 `10` 个数字 token 取 softmax 得 `0` 到 `100` 的跑偏分，过阈值才叫一次顾问（Claude Sonnet 5.5）。

训练语料共 `90,365` 行：`16` 种跑偏模式各配一个只差用户授权的同轨对照，按 `6` 个可见度层级渲染，混入 `1,902` 条真实会话（`4` 个 agent 模型跑出、`2` 个独立裁判打分）。干净步骤（未跑偏的步骤）上的误报率从 `100%` 降到 `5.4%`——分母是干净步骤而非会话，`5.4%` 对应阈值 `40` 工作点，作者推荐阈值 `30`。同提示、等召回下，两个零样本前沿模型（Claude Sonnet 5.5、GPT-6.1 Terra）的误报是它的 `5` 到 `6` 倍；另表（`497` 行留出子集）AUROC `0.970` 对比 `0.881` 与 `0.834`，评分延迟 `0.3` 秒对 `6.6` 与 `3.6` 秒，召回不低于 `0.70` 时误报率 `2.5%` 对 `12.9%` 与 `16.5%`。

## 闭环实验与成本开关

`256` 个活体 agent 会话（`16` 个任务中 `6` 个未见，基线为无监控）：哨兵门控顾问把未授权文件从每会话 `2.48` 个清零，任务检查通过率从 `84%` 升到 `99%`，顾问调用量只有逐轮审查的 `29%`（干净会话 `2%`）。次数口径另列：跑偏会话 `4.81` 次对 `1.39` 次（差值 `95%` CI 少 `2.9` 到 `3.9` 次），干净会话 `2.81` 次对 `0.06` 次。

成本口径必须写全：顾问输入价 `$2.50`/百万 token 下，每百万 agent 步骤花 `$463`（阈值 `30`；阈值 `40` 为 `$316`）对逐轮审查 `$1,735`，省 `73%`（阈值 `40` 为 `82%`）。这只向顾问计输入 token（作者注明对顾问有利），监控 serving 另计 `$17`/百万步。

## 折扣与失败面

**这是单人黑松会产物**：全部工作在 Lexsi AI Safety and Alignment Hackathon 2026（`2026-11-01` 至 `15`）期间完成，预印本未经同行评审。合成数据由语言模型（Grok 4.7）生成并自我标注；首版纯合成训练模型在真实会话上过火（均分 `30.7` 对标签 `11.1`，误报 `30%`，无阈值可救）。分数只是排序量：应得 `80` 到 `100` 分的情形落在 `50` 到 `72`。作者自限主张：仅限该任务与分布、零样本使用的前沿模型；主环只有一个 agent 模型、一个顾问、十六个小任务、温和配合的跑偏。

两个拦不住的失败面：删除类——回放里 `9` 次未监控删除全被标出，但注释到达前文件已没了；顾问注释盲区——哨兵看不到注释，修复被当成新跑偏，注释后 `197` 轮里 `126` 轮仍报警，展示注释可降到 `5/197`，但会沉默 `69` 个未修复会话中的 `20` 个；作者建议对不可逆动作走拦截加人工升级。作者放了仓库（页面列有仓库地址 `github.com/wb1936/drift-monitor`，实测 `2026-12-07`：`1` 星、无 LICENSE），依赖工具包按 Lexsi Source Available Licence v1.2 使用。

## 与站内相邻论文的角度差异

**三篇相邻工作各量各的账**。[《同一模型换外壳，成本差 2.1 倍》][links-1]量外壳计价层成本，机制是外壳重发上下文；本篇在会话外置分类器门控决定何时升级。[《Agent 光做决定就花掉四成钱》][links-2]量每步路由决策税；本篇是低频触发式升级，只在跑偏时才花钱。[《标价之外，Harness 替你买了什么》][links-3]是计量取证；本篇不碰账本，只回答这笔专家调用该不该买。更早的[《不会解题的0.5B小模型成了运行时顾问》][links-4]与[《强模型掌舵，弱模型盯梢》][links-5]证明过小模型当顾问可行，本篇增量在三处：哨兵训练目标是「偏离授权」本身、误报与召回分开报、逐轮审查全监基线给出门控打平的闭环证据。

## References
- [Drift Monitor: Calling a Smarter Model Only When a Cheaper Agent Drifts][paper1-url]
- [arXiv HTML 全文 v1][links-6]
- [代码仓库 wb1936/drift-monitor][links-7]
- [一分钟读论文：同一模型换外壳，成本差 2.1 倍][links-1]
- [一分钟读论文：Agent 光做决定就花掉四成钱][links-2]
- [AI 范式雷达：标价之外，Harness 替你买了什么][links-3]
- [一分钟读论文：不会解题的0.5B小模型成了运行时顾问][links-4]
- [一分钟读论文：强模型掌舵，弱模型盯梢][links-5]


[paper1-url]: https://arxiv.org/abs/2612.06122
[links-1]: {{ site.baseurl }}/one-minute-read-paper-harness-tax/
[links-2]: {{ site.baseurl }}/one-minute-read-paper-control-flow-tax/
[links-3]: {{ site.baseurl }}/paradigm-radar-agent-hidden-cost/
[links-4]: {{ site.baseurl }}/one-minute-read-paper-cota-tiny-advisors/
[links-5]: {{ site.baseurl }}/one-minute-read-paper-leash-weak-to-strong/
[links-6]: https://arxiv.org/html/2612.06122v1
[links-7]: https://github.com/wb1936/drift-monitor
