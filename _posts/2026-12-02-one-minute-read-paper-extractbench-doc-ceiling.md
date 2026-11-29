---
layout: post
title: "一分钟读论文：《最强抽取器也抽不全四成页面》"
author: unbug
categories: [AI, OneMinuteRead]
image: assets/images/one-minute-read-paper-extractbench-doc-ceiling.svg
image_alt: "上栏：100 份文档、90 个生成器、2,622 页、144,141 个期望字段值、7 个领域、18 个系统（10 编码 agent + 8 抽取 API）；中栏：Claude Code Opus 5.5 完美抽出 61 份@41.2 ¢/页，Codex GPT-6 Astra 59 份，LlamaExtract Agentic Plus Max Effort 56 份@36.6 ¢/页，Grounding F1 编码 agent 最高 27.7%、抽取 API 至多 0.0%；下栏：一家 61%、两家 79%、三家 84%、18 家 91%，仍缺 9 份。数据来自 arXiv:2611.33791，LlamaIndex（run-llama.ai），ExtractBench Pro。限制：合成文档、难度由 pilot 抽取器筛选、每系统每文档只跑一次。"
tags: [LLM, AIAgents, Benchmark, Evaluation, Cost, document-ai]
description: "LlamaIndex论文用100份合成文档测18个系统：最佳Claude Code Opus 5.5仅完美抽出61份、每页41.2¢；三家叠加也只有84份。"
---

LlamaIndex（run-llama.ai）的论文[《ExtractBench Pro: The Long Tail of Document Extraction》][paper1-url]用 `100` 份合成文档测了 `18` 个系统，最强系统也只能把 `61%` 的文档一字不差地抽出来。

## 基准构成：100 份文档、18 个被测系统

ExtractBench Pro 测的是企业文档的结构化抽取：给定字段清单，把 PDF 抽成 JSON，`144,141` 个期望字段值全部抽对才算这份文档完美（论文称 perfect-document rate）。语料是 `90` 个生成器产出的 `100` 份 PDF，共 `2,622` 页，覆盖 `7` 个领域：金融、能源、政府、供应链、医疗、法律、房地产，分成 `6` 组挑战集。被测的 `18` 个系统分两类，`10` 个通用编码 agent 加 `8` 个抽取 API 配置，后者含 LlamaExtract 的 `4` 个商用档位，以及 Datalab、Extend、Pulse、Reducto 各家的旗舰抽取档位。评分同时看 Value F1（字段值层面的准确度）、perfect-document rate 和 Grounding F1（抽取值能否定位到页面正确位置），并记录每页成本与完成时间。

![抽取质量天花板与每页成本对照信息图]({{ site.baseurl }}/assets/images/one-minute-read-paper-extractbench-doc-ceiling.svg)

## 成本-质量前沿：便宜一档少抽五份

论文的总口径是「the top extraction systems on ExtractBench Pro extract at most 61% of documents perfectly: 61 by Claude Opus 5.5, 59 by Codex GPT-6 Astra, and 56 by LlamaExtract Agentic Plus Max」。按完美率排第一的 Claude Code Opus 5.5 完美抽出 `61%` 的文档，即 `100` 份里 `61` 份，成本为 `41.2 ¢/页`。

LlamaExtract 精度最高的一档 Agentic Plus Max Effort（这是该产品的商用档位名，不是论文提出的方法）完美抽出 `56` 份，每页 `36.6` 美分。论文把它与 Codex 的 `59` 份并列时写明，后者「at more than 2.5 times the cost per page」——这个 `2.5` 倍指的是 Codex 与 LlamaExtract 这一对，不适用于 Claude Code Opus 5.5。

便宜一档就少抽五份文档。通用编码 agent 在 perfect-document rate 与 Value F1 两项都超过专用抽取 API，代价是每页更贵；论文对自家档位的说法是 LlamaExtract「spans the lower-cost frontier」。

## 三家叠加仍缺 16 份，长尾没人能抽

论文对叠加系统的口径是「combined, 84 documents are extracted perfectly by at least one of the 3 aforementioned systems, and 91 by at least one of the 18 systems evaluated in this paper」。逐家加入时，完美覆盖从一家的 `61%` 升到两家的 `79%`、三家的 `84%`；「Across all 18 systems, at least one extractor is perfect on 91% of documents.」

`18` 个系统全用上，仍有 `9` 份文档没有任何一家能完整抽对，最强单家也还差 `39` 份。定位能力比抽取值本身更弱：长单页文档的文本框覆盖完整，Grounding F1 却很低，「the highest coding-agent score is 27.7%, and specialized extraction APIs reach at most 0.0%」。基准的选题目标写得很直白——「We target tasks that few or none of these systems extract perfectly and on which most systems fail」，量就是这条没人抽得动的长尾。

## 口径限制：出题人也是考生

利益相关要先说清：`5` 位作者全部隶属 run-llama.ai，被测对象里包含自家产品 LlamaExtract 的 `4` 个商用档位，这是评测方与被测产品同属 LlamaIndex 的自测，不是第三方独立评测。论文未声称自家第一，最强的是 Claude Opus 5.5 的 `61%`。

论文自述的限制有两条要跟着数字读。语料是合成文档，真实文档只作结构参考，作者写明「challenge-dense documents do not represent ordinary workloads」。难度还被 pilot 抽取器筛过，「Pilot performance influenced document selection, and some of those same extractors were then evaluated on the same dataset」，出题人兼考生；每个系统每份文档只跑一次，variability was not studied，没有方差和置信区间可报。

所以 `61%` 只能读作 ExtractBench Pro 这套 `100` 份合成文档上的完美率，不能读作生产环境准确率；这类高难度文档不代表日常业务文档分布。反过来，「最强系统抽不全四成页面」也不等于「AI 抽取不可用」，它说明的是这类任务的难度被普遍低估。ExtractBench Pro 本体在论文中未声明开源；同团队的前代基准仓库 run-llama/ExtractBench（`122` stars、Apache-2.0、`2026-08-07` 创建）真实存在，并被本篇论文的参考文献引用。站内[《文档抽取专利扎堆授权：先定位，再喂模型》]({{ site.baseurl }}/innovation-brief-document-intelligence-grant-wave/)写的是厂商在这一环节圈占专利（专利面），本篇量的是抽取质量天花板与每页均价（实证面）。

## References
- [ExtractBench Pro: The Long Tail of Document Extraction (arXiv:2611.33791)][paper1-url]
- [站内：文档抽取专利扎堆授权：先定位，再喂模型][links-1]
- [前代基准仓库：run-llama/ExtractBench（Apache-2.0）][links-2]


[paper1-url]: https://arxiv.org/abs/2611.33791
[links-1]: {{ site.baseurl }}/innovation-brief-document-intelligence-grant-wave/
[links-2]: https://github.com/run-llama/ExtractBench
