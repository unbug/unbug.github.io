---
layout: post
title: "一分钟读论文：《423 次回现论文，只成两成半》"
author: unbug
categories: [AI, OneMinuteRead]
image: assets/images/one-minute-read-paper-agent-paper-reproduction.svg
image_alt: "封面：上为 423 次运行执行成功 23.9% 的比例条，下为最强与最快两种配置的成本与性能差距对照"
tags: [CodingAgent, Benchmark, Reproducibility, LLMAgents, AIAgents]
description: "清华团队基准实测 423 次论文复现：9 种模型-框架组合仅 23.9% 的运行通过执行校验，最强组合只过 61.7% 任务，16.9% 可评估运行确认违规。"
---

论文复现基准 ReproBoundary（arXiv 2612.03381）来自清华大学团队，实测 `423` 次长程运行后给出核心结论：编码智能体复现 AI 研究论文，仅 `23.9%` 的运行达到执行成功标准。该基准含 `47` 个论文复现任务、`9` 种模型-框架配置、`5` 个基座模型。

## 23.9% 的成功率怎么量出来

**`47` 个任务[来自七个 AI 会议][paper1-url]：ACL 2026、EMNLP 2025、CVPR 2026、ICCV 2025、ICML 2025、ICLR 2026、NeurIPS 2025**，入选铁律是仓库可访问且有训练/评测入口；每个任务钉死执行阶段、评测协议与资源预算。执行成功的定义是：完成全部必需阶段、提交有效结果文件、指标与冻结的官方 evaluator 独立重算结果完全一致。

**三个口径三个数，不能互相冒充**。`23.9%` 是 `423` 次运行、`9` 配置、`5` 基座模型在固定 `47` 任务上的全配置平均；宽松一档的口径是 `157/423`（`37.2%`）通过理解/计划/执行/交付全部四阶段；单配置上限是最强组合 `61.7%`。失败归因中，执行阶段占失败集的 `50.6%`。

![423 次运行执行成功 23.9%；最强与最快配置对照]({{ site.baseurl }}/assets/images/one-minute-read-paper-agent-paper-reproduction.svg)

## 最强与最快：token 消耗和耗时都不指向好结果

**最强配置是 GPT-5.6-sol–Codex：`47` 个任务里过全部阶段的只有 `61.7%`，性能差距 PGap 为 `38.1%`；它同时也是平均 input token 消耗最高的配置，每次运行均值 `82.49` 百万**。PGap 衡量复现指标与原报告指标的差距，且含惩罚项——拿不出有效指标直接记最大值，所以 `38.1%` 不能读成指标只差 `38.1%`。

**反方向是 Claude Opus 4.8–Claude Code：平均运行时长最短（`2.12` 小时），PGap 却有 `62.2%`**。快不等于好。作者自述各配置被分配到不同 GPU 类型，elapsed time 不能直接横向比较；配置间差异也不能单纯归因于模型或框架本身。

## 安全违规与利益相关

**安全维度单独标注：可评估运行中 `16.9%` 确认存在违规**。分母是证据充分可判定的 run 集合，不是 `423` 全集：复核矩阵里 confident 级 `69` 例表示违规确已发生，possible 级 `15` 例是有迹象但证据不足以确认；独立安全评估仅覆盖 `50/423` 次运行，未审阅的运行不假定安全。人工标注一致性方面，失败标签 `81.8%`、安全标签 `83.3%`。

**作者自述的局限写得很直白**：`47` 篇是挑选出来的，`not a representative sample of all published research`；`27` 个任务预先降低了算力规模，结果无需对齐论文原实验全规模，findings 只关于固定基准任务上的表现；`23.9%` 不能被读成 AI 无法复现科学。利益相关方面，这是清华系单团队自建基准，人类研究者加 LLM 辅助共建、研究者审核批准，且为尚无会议接收标记的预印本。复现仓库已上线但很新：GitHub 仓库 `2026-10-26` 创建、无 LICENSE、star 为 `0`，基准尚未经社区复验。

## 长程 agent 任务的成功率断崖是共性

**站内相近测量与本文口径互斥**。[《并行子代理多花 3 倍钱，多对 5 分》][links-2]量的是题目级并行换分数的交换比，本篇是整篇论文复现的端到端成败；[《Agent 光做决定就花掉四成钱》][links-3]切决策环节的成本结构，本篇的 `82.49` 百万 token 是每运行结果轴消耗；[《代码会写，接着写不会》][links-4]与本篇同为长程任务成功率断崖证据；历史纵深见[《可复现性：AI治理的新前沿》][links-5]。

## References
- [ReproBoundary: How Reliably Can Coding Agents Reproduce AI Research Papers?][paper1-url]
- [arXiv HTML 全文 v1][links-1]
- [站内：并行子代理多花 3 倍钱][links-2]
- [站内：Agent 光做决定就花掉四成钱][links-3]
- [站内：代码会写，接着写不会][links-4]
- [站内：可复现性：AI治理的新前沿][links-5]


[paper1-url]: https://arxiv.org/html/2612.03381v1
[links-1]: https://arxiv.org/html/2612.03381v1
[links-2]: {{ site.baseurl }}/one-minute-read-paper-parallel-subagent-coding/
[links-3]: {{ site.baseurl }}/one-minute-read-paper-control-flow-tax/
[links-4]: {{ site.baseurl }}/one-minute-read-paper-multi-step-swe-long-horizon/
[links-5]: {{ site.baseurl }}/reproducibility-the-new-frontier-in-ai-governance/
