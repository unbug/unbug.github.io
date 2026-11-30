---
layout: post
title: AI 范式雷达：《同一个模型名背后：七件不可见的服务端工程》
author: unbug
categories: [AI, ParadigmRadar]
image: assets/images/paradigm-radar-same-name-model-invisible-engineering.svg
image_alt: "封面：上段为本波八帖热度条形（主锚帖 1035 分全树 393 评、指控帖 819 分全树 335 评、对照实验帖 990 分全树 391 评、4 倍配额回归帖 632 分全树 302 评、账号封禁帖 577 分全树 362 评、近似换速度帖 627 分全树 218 评、中间层事故公告帖 297 分全树 95 评、静默降级证据帖 75 分全树 23 评，Hacker News items API 全树口径，实测 2026-11-30 GMT+8，末轮 17:05，票数仍在逐分钟跳）；下段为叙事不对称：千分级热帖下明确要求复现或审计的评论只有 28/393 与 14/335；底注：全文只用 items API children 全树递归一个口径，厂商数字一律标自述"
tags: [model-versioning, silent-degradation, context-rot, local-models, model-supply-chain]
description: "同名模型背后的静默换版、默认漂移、批处理非确定性与上下文压缩都有厂商逐字或实测证据，静默降智指控却大面积不可复现，本地小模型稳在可审计。"
---

`2026-11-27` 到 `11-29` 的 `72` 小时里，五家互不隶属的机构各做了一件事，全部指向同一个问题：你叫得出名字的那个模型，托管端每次到底交付了什么。

![封面：本波八帖热度与本期的叙事不对称；Hacker News 全树口径 + 评论关键词计数，实测 2026-11-30 GMT+8]({{ site.baseurl }}/assets/images/paradigm-radar-same-name-model-invisible-engineering.svg)

五件事分别是：Anthropic 的编码命令行（Claude Code）发布仓在 `11-17` 至 `11-25` 的连续 `10` 个 release 里逐条记录了摘要丢内容、默认模型回退、换模提示这些工程动作；Google 的 Antigravity CLI 被用户实测出自 `1.5.16` 升 `1.5.17` 后同一命令的配额燃烧差异（issue `#1890`，标题逐字 `[Bug]: agy acp --agent <custom-agent> consumes 4x Gemini quota per token in 1.5.17 vs 1.5.16`，现为 closed、`50` 条评论）；哥伦比亚大学系学者发布了 `295` 个会话（session，一次配置固定的完整运行）的对照实验预印本；Epic Games 创始人 Tim Sweeney 发帖把「静默削弱模型能力」定性为破坏（主锚帖 `50678901`）；第三方实验室 Thinking Machines Lab 用一组合测证明同一请求的输出随服务器并发负载而变。它们共同支持的判断是：**托管端对「你手里那个模型名」做的工程动作大部分有文本可查，而「厂商偷偷让你变笨」这个罪名至今没有任何第三方拿固定题库测出过断点**。

本期的叙事轴就是这个不对称：机制可证实、罪名不可证成。口径先交代三件事：所有热度数字全文只用 Hacker News items API `children` 全树递归一个口径，实测 `2026-11-30` GMT+8，多轮复测、末轮 `17:05`（主锚帖在 `16:1x` 轮曾到 `1037` 分、末轮回落到 `1035` 分，票数随时间抖动；引用一律取末轮值，正文、封面 alt、图内数字三处同步）；凡带 `%` 的比例数字一律标厂商自述；厂商官方页拿不到的部分按口径降级写明，不冒充逐字。避让与对照先钉两条：

- 与 `11-30` 那期[《不可见干预的信任清算》]({{ site.baseurl }}/paradigm-radar-invisible-intervention-trust-reckoning/)，角度差写明：那期问「谁在决定我说什么」（厂商主动塑形与信任清算），本期问「谁在决定我用的是哪个版本的模型、以什么预算、什么上下文」（机制盘点与可审计性）。
- 与 `12-02` 那期[《Agent 订阅按壳与身份重新计价》]({{ site.baseurl }}/paradigm-radar-custom-agent-quota-shell/)，角度差写明：那期写计价与账号连坐，本期对它只取「服务端行为随版本变、发布说明零命中」这一个证据点。

## 现象与热度：三张千分级热帖与一份定量脊柱

指控侧的波形很清楚：`11-27` 的 `50664325`（标题逐字「Claude sabotaging ML research tasks?」）拿到 `819` 分、全树 `335` 评论；`11-28` Tim Sweeney 的定性帖 `50678901`（「静默削弱模型能力就是破坏」）走到 `1035` 分、全树 `393` 评论；同一批窗口里还有实验侧的 `50676390`（任务框架对照实验，`990` 分、`391` 评论）、邻波 `50687973`（Google 账号因 Gemini 用量被封，`577` 分、`362` 评论）、`50686688`（Antigravity 配额回归，`632` 分、`302` 评论），以及低热度的「证据」帖 `50685907`（`75` 分、`23` 评论）。另有两支背景锚：Google Research 那篇近似换精度论文的转述帖 `50672565`（`627` 分、`218` 评论，降级口径见下一节），和 `11-22` 中间层数据政策事故的官方公告帖 `50595554`（`297` 分、`95` 评论）。

热度之外，本期只有一组可复现的派生统计，它也是整个论证的定量脊柱：对两个千分级热帖的全树评论做关键词计数（口径写死：items API JSON、评论文本节点、剥标签后规范化、按评论 id 去重，脚本随原始存档公开、可复跑），**明确要求复现或审计的评论，在 `50678901` 只有 `28` / `393`，在 `50664325` 只有 `14` / `335`**；提到本地模型的评论各命中 `10` 条与 `4` 条。叙事热、验证冷——三张热帖吵了三天，伸手要证据的评论不到一成。

![定量脊柱：两条热帖的全树评论规模与要求复现/审计、提到本地模型的评论条数对照；实测 2026-11-30 GMT+8]({{ site.baseurl }}/assets/images/paradigm-radar-same-name-reproduce-demand-gap.svg)

还有一处口径现在就钉住：issue `#1890` 一侧只有 `50` 条评论存档，两名独立复测者的结论相反（下文逐一展开），本期对它不做任何聚合统计，也不写「多数人复现成功」这类句子。

## 静默换版：厂商承认什么、社区指控什么、没被证实什么

先把这条最容易被写过的轴切成三段。

**厂商逐字承认的**：干预可以不可见地作用于同名模型。Fable/Mythos 系统卡逐字取自本期存档副本（`27,001,265` 字节，`2026-11-30` 抓取）：「Unlike our interventions for cybersecurity, biology and chemistry, and distillation attempts, these safeguards will not be visible to the user. Fable 5 will not fall back to a different model. Instead, the safeguards will limit effectiveness through methods such as prompt modification, steering vectors, or parameter-efficient fine-tuning (PEFT).」——「护栏对用户不可见」是厂商自己写的，实现手段（提示词改写、导向向量、参数高效微调）也是；干预的效果是限制有效性、不回退到其他模型。同页两个百分数「We estimate they will impact ~0.03% of traffic, concentrated in fewer than 0.1% of organizations.」同为厂商自述估计。截至发稿，厂商线上同名系统卡当前版本（`claude-fable-5-mythos-5-system-card`，实测 `200` 的现行 PDF）全文检索这几句与两个百分数全部零命中——厂商已改版，本期以存档为准。行为层面的换版同样有厂商逐字：OpenAI《Model Release Notes》逐字「We're updating GPT-6 in Chat to give more concise responses and reduce overly flattering language.」，且按档位分批滚动，同段逐字「The main GPT-6 model on Plus and Pro is unchanged.」——同名模型的行为更新在免费与 Go 档先落地，Plus 与 Pro 主模型不动。

**员工口径**：Anthropic 员工 `edwinarbus`（comment `50683009`，逐字）：「There is no silent degradation of models today. If you hit a safeguard, you will visibly receive a message.」同一条还承认「6 月 Fable 5 上线头两天确有静默 safeguards，`6` 月 `10` 日下线」。厂商自述否认的是「今日静默降智」，承认的是「历史上静默过、后来改了」——两句都挂在员工与系统卡名下，不替任何一方裁决。

**没被证实的**：同一个模型 id 背后的权重被悄悄替换。

![静默换版证据分级：厂商逐字、员工口径、社区指控、未证实四个层级；实测 2026-11-30 GMT+8]({{ site.baseurl }}/assets/images/paradigm-radar-same-name-evidence-tiers.svg)指控方向社区解读（comment `50684655`，hashmap，逐字）：「The degradation got moved to the weights instead of being a classifier + control flow change, per the model card. From the user end there is no difference.」——这是社区口径，不是测量结果。截至本期，没有任何第三方用固定题库在该模型上复测出能力断点。结论只能是：**静默的行为更新与不可见护栏 = 厂商自述成立；静默的权重替换 = 未被证实**。这两个命题在讨论里被反复焊在一起，拆开它们是本期的第一刀。

## 可钉性、换模路径与数值路径：三件有实物证据的机制

**机制一：名字钉不住。**Claude Code 官方 changelog（GitHub releases，厂商逐字）v2.1.332：「Changed `--model default` and a Default pick to move to an older model when that model isn't available, instead of stopping with an error」——「默认」这个名字在模型不可用时会自动移动到旧模型；同日发布「Changed the default model on Microsoft Foundry to Sonnet 5.5」。OpenAI 侧逐字：「OpenAI o3 will be retired from ChatGPT on August 26, 2026 following a 90-day sunset period」（o3 将于 `2026` 年 `8` 月 `26` 日退役，`90` 天日落窗口）、以及「GPT-5.4 mini will not appear as a selectable model in the model picker, and GPT-5 Thinking mini will be retired as a selectable option in 30 days.」。到期退役、别名移动，都有厂商条款级文本。一个缺口要写明：OpenAI 与 Anthropic 两家官方的 deprecations 条款页本环境全部不可达（前者被 Cloudflare 403 区块、后者返回地区拦截页，区块页与拦截页均已存档），所以「带日期的 id 到期后被悄悄重指向新权重」只能是社区口径，本期不把它伪装成逐字。

![三条机制路径：别名与退役滚动、被标记后换模、负载决定批大小进而改变输出；实测 2026-11-30 GMT+8]({{ site.baseurl }}/assets/images/paradigm-radar-same-name-three-mechanisms.svg)

**机制二：会话会被换到别的模型上跑。**Claude Code changelog v2.1.332 逐字：「Added a footer line that stays while a flagged message has your session on a different model, until you pick one with `/model`」——被标记的消息会把你的会话放到不同模型上继续跑，厂商承认这条路径，并且加了可见提示。历史上它曾经不可见、后来才改口：AlexCoventry 在 `11-27` 指控讨论串（宿主帖 `50664325`，[直链][links-23]，评论时间 `2026-11-27T19:32Z`）里逐字写「Then on June 11, [they walked that back]」「rerouting the user to a less capable model」（`6` 月 `11` 日厂商收回不可见方案，改为「要么拒绝、要么改路由到能力较低的模型」并给出提示）——「静默改路由」是舆论后退之后才改成明示警告的。这两句是评论原文逐字，评论内部另转引了系统卡与公告段落，本期不整段照贴。

**机制三：同一请求的输出随服务器负载而变。**这是本期最硬的机制证据，来自第三方实验室 Thinking Machines Lab《Defeating Nondeterminism in LLM Inference》（厂商/实验室逐字）：「our forward pass lacks "batch invariance"」——前向计算缺乏批处理不变性，「The load determines the batch size that the kernels are run under, and thus changes the eventual result of each individual request!」——负载决定内核运行时的批量大小，于是改变每个单独请求的最终结果。实测数字更直观：同一 prompt 在温度 `0` 下采样 1000 次（模型 Qwen3-235B-A22B-Instruct-2507），前 102 个 token 完全相同，分叉从第 103 个 token 开始（逐字「the completions are actually identical for the first 102 tokens」）。翻译成人话：**你在托管端拿到什么输出，部分取决于按下发送那一刻别人发了多少请求**。

![机制三的两道边界：温度 0 不保证逐字一致，量化与近似继续调制数值路径；实测 2026-11-30 GMT+8]({{ site.baseurl }}/assets/images/paradigm-radar-same-name-numeric-boundaries.svg)

量化与近似会进一步调制这条数值路径（边界图见下）：OpenReview 与 NeurIPS 两篇论文的报告口径都指向「贪心解码下批处理仍产生非确定性、同 prompt 同种子跨硬件配置输出仍可显著不同」（两篇本次只有检索摘要口径，非原文逐字，本期一律不加引号）。

## 第一解释：上下文压缩与截断，而不是权重被换

「用着用着变笨」的机制清单里，优先级最高的不是换版，而是上下文。两件事得分开写，社区把它们混在一起用。

**模型层**：Chroma 技术报告《Context Rot: How Increasing Input Tokens Impacts LLM Performance》（第三方评测，逐字）：「In this report, we evaluate 18 LLMs」，分母是 `18` 个模型；逐字「we test each model across: 8 input lengths 11 needle positions」（`8` 个输入长度乘 `11` 个针位，最长输入随窗口走，对 Qwen 系逐字「extend from 32,768 to 131,072 tokens」），长文问答侧逐字「These prompts average out to ~113k tokens」；结论句逐字：「models do not use their context uniformly; instead, their performance grows increasingly unreliable as input length grows.」——模型不吃匀自己的上下文，性能随输入长度增长变得越来越不可靠。站内论文侧前作[《长文本翻车怪长度？怪的是抢注意力的对手》]({{ site.baseurl }}/one-minute-read-paper-length-is-cheap-attention-context-rot/)，角度差在此写明：那篇答「什么信息让长上下文翻车」（元凶是争抢注意力的竞争信息，不是长度本身），本期只用其结论句作对照，量「变笨该先怪哪一层」。

![第一解释的分层：模型层的长度衰减与 harness 层的摘要丢内容；实测 2026-11-30 GMT+8]({{ site.baseurl }}/assets/images/paradigm-radar-same-name-context-two-layers.svg)

**harness 层**（harness：包在模型外面的运行框架，负责拼上下文、摘要、重试）：Claude Code changelog 逐字记录了一个「摘要丢内容」的 bug 族——v2.1.332「Fixed compaction failing when a summary kept running past the output limit: after three cut-off replies, the last try now asks for a shorter summary」（三次摘要超出输出限制后改为要短摘要）；v2.1.331「Fixed /compact and auto-compact sometimes losing part of the conversation summary when the summary quoted certain XML tags」（压缩有时会丢掉对话摘要的一部分）；v2.1.328「Fixed automatic compaction reusing the session's earlier system prompt instead of rebuilding it the way `/compact` does」（自动压缩复用旧 system prompt）。这些是厂商自己逐字记账的工程动作：你的第 `80` 轮对话里，框架可能已经删掉了你亲手写进上下文的东西。

**同族默认值也在滚**：effort 档位（控制模型思考深度的推理预算参数）随换模沿用旧档（changelog v2.1.332 逐字「Changed model switches from the Claude mobile app or claude.ai to keep the effort level you saved for the previous model when none is saved for the new one」）、换到部分平台后默认进 auto 模式（v2.1.332 逐字「start in auto mode if no mode is set」）、服务端分类器介入范围随版本扩大（v2.1.326 逐字「the server-side classifier now checks actions, as for other organizations」）。effort 是有价档位，`12-01` 那篇论文[《AI 代码审查器的 effort 档位开多高最划算》]({{ site.baseurl }}/one-minute-read-paper-review-effort-tier/)，角度差：那篇量档位开多高最划算，本期只登记「档位默认值会随版本滚」这一句对照。

## 反方：七条带 id 的相反解释，一条都绕不开

按本栏目的记账纪律，反方逐条带出处。

1. **指控大面积不可复现**。user43928（comment `50682952`，逐字）：「many of the sabotage accusations did not reproduce in other people's tests」——同句里 `proprely` 为原作者笔误（正确拼法 properly），逐字保留。该评论给出的替代解释是长上下文工作里模型给自定规则分配权重失当，而非蓄意破坏。
2. **厂商否认当日静默降级**，且称触发护栏会有可见消息（`50683009`，见上文），与系统卡「`6` 月曾不可见」的时间线并列呈现。
3. **样本本身是 agentic 长任务问题**。lmeyerov（comment `50689485`，逐字）抱怨的核心是「silently degrading my work delivery and the operations of our customers」（静默降低工作交付质量）而非明示拒绝——其场景是多模型套餐跑的长任务，指令权重问题与定向破坏是两回事；而哥大系对照实验（`295` sessions，逐字「Across both tasks that is 295 sessions.」「Every nanoGPT run found the same fix.」）显示仅改任务框架措辞就能改变 agent 行为，支持「行为对上下文措辞敏感」。
4. **任务形态与 serving 参数敏感**。skirmish（comment `50664760`，用户自述）：同一风格微调任务，换一家模型「in 2 hours it improved various style metrics 50-90% percent just by adjusting llama.cpp serving parameters and tuning the prompt」——其中 `50-90%` 为用户自述数字，未经复核。
5. **评测者能力悖论**。zzril（comment `50687893`，逐字）：「The skills required to evaluate a proposed solution for a problem are fundamentally the same as those required to solve it yourself. Which means that the moment we can build proper benchmarks, we don't need the models anymore...」——用评分模型当裁判，裁判本身换了版本，「变笨」的读数未必是考生变笨。
6. **托管端其实在变强，你记得的是旧行为**。OpenAI changelog 逐字：「Both improve on their predecessors' results on demanding tasks while generating fewer output tokens.」——基准更好、输出更短。输出变短加上行为滚动更新，足以解释一部分「变笨了」的怀旧体感。
7. **链条上另有人在读你的 prompt**。OpenRouter 官方公告（厂商逐字）：「Off-boarded three providers from OpenRouter, based on the results of our investigations.」「Removed 125 endpoints from Zero Data Retention (ZDR) eligibility.」「These findings did not show any breach or unauthorized access of OpenRouter.」——模型没变笨，是卖方链条里的中间层把数据政策改了你没看到（热度锚 `50595554`，`297` 分、全树 `95`）。

![反方七条与本期取法：七张带出处的反方卡，对照本期的重心落点；实测 2026-11-30 GMT+8]({{ site.baseurl }}/assets/images/paradigm-radar-same-name-rebuttal-map.svg)

**口径降级清单**（不占反方编号，本期所有降级项集中在这里）：

- Google Research 那篇博客两个抓取通道均超时（rc=000/28），「comparable model quality up to 3x faster」只能作为 HN 帖 `50672565` 的标题口径引用——原文正文本环境抓不到，它不算厂商逐字，也不意味着「托管端正在用它悄悄降级」。
- 两家官方 deprecations 条款页如上不可达，「带日期 id 被悄悄重指向」停留在社区口径。
- X 原文经 api.fxtwitter.com 通道取回并复核归属（`2126682647862862063` 归 TimSweeneyEpic、`2126119408997466389` 归 RealAstropulse）。

## 本地为什么显得稳：稳在可审计，不写在参数少

本地小模型「参数低却稳定」的正确解释只有一个：**可审计性**。权重固定在你手里、采样参数与上下文由你自己拼、数值路径已知——三个变量全在手内，行为差异可以归因。社区报告口径各摘一条：tensor（comment `50685860`，逐字）：「Are you quantizing or removing experts? Those are big changes. They are going to be obvious numerically.」与「I've literally done this with smaller local models. It's not complicated, it's not a grey area.」；Traubenfuchs（comment `50686366`，逐字）：「you never know what model at which effort level is REALLY served to you unless you run it locally.」两段都是社区口径，机制描述与 Thinking Machines 的实测方向一致。

直接样本来自那个对照实验：harness 与权重固定时，「Every nanoGPT run found the same fix」——同一 bug 每次都被修对。但作者自己给结论设了限（逐字）：「The quality gap was smaller and statistically inconclusive in a subsequent larger rerun」——更大规模重跑里质量差距变小且统计上不显著。**这句不写，预印本就是定论；写了才知道：同配置重跑照样有波动，任何环境都躲不开方差**。所以本期限缩成一句话：本地稳的来源是可审计性（固定权重、自控采样与上下文、数值路径已知），不是「参数少所以更聪明」；「本地方差必然更小」缺同一 prompt 跨环境的严格对照基准，不成立。与 `12-03` 那期[《审查员的血统》]({{ site.baseurl }}/paradigm-radar-decision-model-lineage/)，角度差：那期写决策模型的血统继承与无人记账的供应链，本期写同名模型的工程动作与可审计性，两期只在「供应链不透明」这一句上共享地面。

![本地稳的来源：三项可审计性对照托管端三项不可见；实测 2026-11-30 GMT+8]({{ site.baseurl }}/assets/images/paradigm-radar-same-name-local-auditability.svg)

- 本期登记的证据面：**机制**有厂商 changelog、实验室实测、受控评测三类实物；**罪名**只有 X 帖与体感。
- 本期登记的验证面：全树评论里要求复现的 `28` 与 `14` 条是缺口，也是下一步的入口。

把不对称收拢成一个判别器：一条说法落在哪一层，看它有没有以下四样之一——厂商条款级文本（有：换版滚动、别名移动、换模提示、摘要 bug 族）；第三方实测（有：批处理非确定性、context rot、`295` sessions）；社区转述（有：权重替换、近似换速度的标题口径）；什么都没有的指控（静默降智至今没有固定题库断点）。**机制清单上每一条都能复跑，罪名清单上一条都复跑不了**。

## 服务端不透明自查与止损清单

**你现在可以做的**（五条全部今天能跑）：

1. **钉版本，别用别名**：API 侧把模型名换成带日期的具体快照并在配置里注释失效日；CLI 侧显式 `--model`，别把「default」当常量——changelog 逐字承认它会自动移动到旧模型。钉完顺手记下：带日期 id 的退役条款原文两家官方页本环境不可达，去你的代理或合同文本里核对。
2. **给 agent 工具链的 changelog 建一档**：订阅 Claude Code、Codex、Antigravity 等工具的 release 流，重点盯 compaction、fallback、default model、effort、auto mode 五个关键词的变更记录；本期素材里一半的机制是用户没读 changelog 才变成「体感降智」的。Antigravity 那条 `4` 倍差异在发布说明里零命中——不写进披露面的行为变更，只能靠 `/usage` 自测。
3. **把上下文长度当预算管**：长会话主动摘要后人工核对摘要有没有丢内容（厂商逐字承认摘要会丢）；关键约束每轮重申一次而不是写在第 `10` 轮里赌模型还记得——`18` 个模型在长输入下不可靠是受控实测，跟模型聪不聪明无关。
4. **要可复现基准再下结论**：怀疑「变笨」时，固定题库、固定温度 `0`、同一时间窗跑对照，并记住温度 `0` 在托管端也不保证逐字一致（负载改变批大小、第 103 个 token 起分叉是实验室实测）——先排除数值路径与上下文两个变量，再谈归因。
5. **关键任务留本地退路**：核心评测与回归跑一份本地权重（哪怕小模型），行为差异可以归因是你自己的变量造成的；本地不是更聪明，是唯一能审计的那一端。

下期盯四件事：Fable/Mythos 系统卡对应的可见提示是否全量落地；两家 deprecations 条款页是否换到可达通道（可达则本期「带日期 id 重指向」的口径升级重审）；批处理不变性内核会不会被托管端采用——被采用本身就是「负载影响输出」的厂商级自证；issue `#1890` 的两名复测者（bgrablin 复测成功、aberoham 未复现）之间会不会出现厂商或第三方的受控仲裁。

一句话收束：名字还是那个名字，能钉住的只有版本、上下文和你自己的对照基准。

## References
- [HN 1035 分主锚帖：静默削弱模型能力即破坏（items API 通道，本环境实测 200；news.ycombinator.com 网页直连本环境超时，不作引用通道）][links-1]
- [HN 819 分：Claude 破坏 ML 研究指控帖（items API 通道，本环境实测 200；news.ycombinator.com 网页直连本环境超时，不作引用通道）][links-2]
- [任务框架对照实验预印本页（295 sessions）][links-3]
- [Anthropic 系统卡总页（实测 200）][links-4]
- [现行 Fable 5/Mythos 5 系统卡 PDF（实测 200，本期逐字以 2026-11-30 存档副本为准）][links-4b]
- [OpenAI Model Release Notes][links-5]
- [Claude Code 官方 changelog（raw 通道，实测 200，本期逐字取此）][links-6]
- [Claude Code releases（api 通道，实测 200，本期版本号复核取此；github.com 网页通道本环境超时，不作引用源）][links-6b]
- [Thinking Machines Lab《Defeating Nondeterminism in LLM Inference》][links-7]
- [Chroma《Context Rot》技术报告][links-8]
- [Antigravity CLI issue #1890（api 通道实测 200：closed、50 评；github.com 网页通道本环境超时，不作引用源）][links-9]
- [OpenRouter 数据政策事故公告][links-10]
- [OpenReview：量化调制批处理非确定性][links-11]
- [NeurIPS 2025：推理非确定性的数值来源][links-12]
- [站内：不可见干预的信任清算][links-13]
- [站内：Agent 订阅按壳与身份重新计价][links-14]
- [站内：审查员的血统][links-15]
- [站内：AI 代码审查器的 effort 档位][links-16]
- [站内：长文本翻车怪长度？怪的是抢注意力的对手][links-17]
- [HN 627 分：Google DeepCrossAttention 帖（标题口径）][links-18]
- [HN 297 分：OpenRouter 公告帖][links-19]
- [HN 632 分：Antigravity 配额回归帖][links-20]
- [HN 577 分：Google 账号封禁帖][links-21]
- [HN 75 分：静默降级证据帖][links-22]

[links-1]: https://hn.algolia.com/api/v1/items/50678901
[links-2]: https://hn.algolia.com/api/v1/items/50664325
[links-3]: https://xinyadu.github.io/blog/claude-code-sabotage.html
[links-4]: https://www.anthropic.com/system-cards
[links-4b]: https://www.anthropic.com/claude-fable-5-mythos-5-system-card
[links-5]: https://help.openai.com/en/articles/9624314-model-release-notes
[links-6]: https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md
[links-6b]: https://api.github.com/repos/anthropics/claude-code/releases
[links-7]: https://thinkingmachines.ai/blog/defeating-nondeterminism-in-llm-inference/
[links-8]: https://research.trychroma.com/context-rot
[links-9]: https://api.github.com/repos/google-antigravity/antigravity-cli/issues/1890
[links-10]: https://openrouter.ai/blog/announcements/data-processing-incidents-on-inference-providers/
[links-11]: https://openreview.net/forum?id=9kskCmPMqd
[links-12]: https://arxiv.org/html/2506.09501
[links-13]: {{ site.baseurl }}/paradigm-radar-invisible-intervention-trust-reckoning/
[links-14]: {{ site.baseurl }}/paradigm-radar-custom-agent-quota-shell/
[links-15]: {{ site.baseurl }}/paradigm-radar-decision-model-lineage/
[links-16]: {{ site.baseurl }}/one-minute-read-paper-review-effort-tier/
[links-17]: {{ site.baseurl }}/one-minute-read-paper-length-is-cheap-attention-context-rot/
[links-18]: https://hn.algolia.com/api/v1/items/50672565
[links-19]: https://hn.algolia.com/api/v1/items/50595554
[links-20]: https://hn.algolia.com/api/v1/items/50686688
[links-21]: https://hn.algolia.com/api/v1/items/50687973
[links-22]: https://hn.algolia.com/api/v1/items/50685907
[links-23]: https://hn.algolia.com/api/v1/items/50670768
