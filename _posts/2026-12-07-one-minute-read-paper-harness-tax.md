---
layout: post
title: "一分钟读论文：《同一模型换外壳，成本差 2.1 倍》"
author: unbug
categories: [AI, OneMinuteRead]
image: assets/images/one-minute-read-paper-harness-tax.svg
image_alt: "封面：上为 Claude Fable 5 跑 Terminal-Bench 4.0 的三格对照（成功率差异不可测、成本 2.1 倍、轮数 1.3 倍），中为 Codex 开 subagents 成本 3.0 倍成功率无改善，下为 Pi 四工具站上四基准帕累托前沿"
tags: [ai-agents, cost-optimization, coding-agents, agent-evaluation]
description: "HarnessTax 实测 7092 次运行：同一模型换编码外壳，成功率无统计可测差异，成本却差到 2.1 倍，贵在每轮重发的系统提示与工具定义。"
---

加州大学伯克利分校团队的预印本论文[《HarnessTax》][paper1-url]实测 `7092` 次运行：同一模型换外壳，成功率无统计可测差异，成本却能动到 `2.1` 倍。

## 外壳税是什么，2.1 倍从哪来

**「外壳税」指 coding agent 外壳（harness，包在模型外层，负责系统提示、工具定义与上下文管理的运行框架）自身产生的推理成本**，是论文自造术语而非业界既有名词。实验规模：`8` 个模型、`3` 个生产外壳（Claude Code、Codex、开源 Pi）、`4` 个基准（SWE-bench Lite、Terminal-Bench 2.0 与 4.0、Terminal-Bench Science 0.1），合计 `7092` 次运行。`2.1` 倍只指一个口径：`Claude Fable 5` 跑 Terminal-Bench 4.0，Claude Code 相对 Pi 成本 `2.1` 倍、成功率 no statistically detectable gap（无统计可测差异）；turns（对话轮数）只差 `1.3` 倍——轮数几乎不动，成本能动一倍，贵在每轮 token 体量而非步数。

**贵的来源被作者点名到逐 token 级**：「Much of the extra cost comes from the system prompt, tool definitions, and accumulated context that the harness re-sends with every model call, including definitions of tools the model never calls」。注意 Much of 是「大部分」，作者未做全量归因；固定前缀在短小调用上占比最大。另一口径：`Claude Fable 5` 跑 SWE-bench Lite，Claude Code 成本约为 Pi 的 `2` 倍、成功率只高 `1.1%`，与 Terminal-Bench 4.0 的 `2.1` 倍是两笔账。

![同一模型换外壳：成功率差异不可测、成本 2.1 倍、turns 1.3 倍；Pi 四工具站上帕累托前沿]({{ site.baseurl }}/assets/images/one-minute-read-paper-harness-tax.svg)

## 组件单变量实验：subagents 与压缩两臂

**Codex 开 subagents 是最干净的加钱实验**：Terminal-Bench 2.0 上开启后成本 `3.0` 倍、成功率不改善；摘要级口径 `3.0` 倍是 high effort（高推理档）口径，max effort 下达 `10–24` 倍，两口径不可互推。这个 `3.0` 倍仅限 Codex 加 TB2，不能外推到 Claude Code 的 subagents。另有降本实验：绕开 Codex 的 code mode 直接调小工具集，`12` 组对比 `10` 组降本（`4` 组统计可测）。

**压缩实验的两臂方向相反，不能拼接成「压缩都有害」**。收紧压缩阈值：成本 `1.47–1.70` 倍、成功率降 `13–24%`；「永不压缩」（改用 `1M` token 窗口）：对耗时、成本、成功率均无统计可测影响，平均耗时反而短 `28%`。

## 哪些折扣压在结论上

**五项折扣必须带足**。其一，预印本 v1（`2026-12-03` 提交），未经同行评审。其二，成本全按作者固定牌价（Appendix G.2）折算，牌价不等于用户实际支出。其三，作者自述基准污染：「All four benchmarks are public, so models may have seen their tasks in training, which could hide differences between harnesses」，并自述未测用户体验、安全与真实用户会话——「成功率不动」必须带这条折扣，不能写成「外壳不影响成功率」。其四，论文未开源：abs 页无仓库链接，GitHub 检索无官方仓，`7092` 次运行无法外部重放。其五，组件级置信带宽：「the 90% bands still allow a single change of up to 15.5%」。

**Pi 的位置要说准**：`4` 个工具站上四个基准全部的成本-成功率帕累托前沿。Pi（github.com/earendil-works/pi）是被评测的第三方开源外壳，不是论文作者的作品，前沿结论也仅限本文四基准。**成本来源的反直觉点**：外壳每轮重发的内容里，包含模型从未调用过的工具定义——作者点名 Much of 的额外成本正来自系统提示、工具定义与每轮重发的累积上下文。

## 与站内三篇的角度差异

**三篇同题工作研究问题、方法、数据源三项互斥**。[《Agent 光做决定就花掉四成钱》][links-1]量决策请求本身占标价多少，用 Talkdesk 的 `480` 次文档工作流运行；本篇冻结模型只换外壳做单变量干预，量总成本与成功率变化，用 `7092` 次跨四基准运行。[《Agent 订阅按壳与身份重新计价：4 倍燃烧与全账号爆炸半径》][links-2]讲订阅侧配额燃烧；本篇在推理调用侧算外壳开销。[《423 次回现论文，只成两成半》][links-3]比复现成败；本篇不比模型能力，只比外壳开销。

## References
- [HarnessTax: How Much Does the Harness Matter for Coding Agents?][paper1-url]
- [arXiv HTML 全文 v1][links-4]
- [站内：Agent 光做决定就花掉四成钱][links-1]
- [站内：Agent 订阅按壳与身份重新计价][links-2]
- [站内：423 次回现论文，只成两成半][links-3]


[paper1-url]: https://arxiv.org/abs/2612.05657
[links-1]: {{ site.baseurl }}/one-minute-read-paper-control-flow-tax/
[links-2]: {{ site.baseurl }}/paradigm-radar-custom-agent-quota-shell/
[links-3]: {{ site.baseurl }}/one-minute-read-paper-agent-paper-reproduction/
[links-4]: https://arxiv.org/html/2612.05657v1
