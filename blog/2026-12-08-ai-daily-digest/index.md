---
slug: ai-daily-digest-2026-12-08
title: "AI Daily Digest: Knuth 谈 Claude、State of AI 年度报告、密码分析护栏 - 2026/12/08"
authors: [yiwang]
tags: [ai, daily-digest, knuth, openrouter, coding-agents, cryptography, arxiv]
---

<!--truncate-->

今天的主题是「年度基线」：OpenRouter 发布 State of AI 2026，用 3.13 千万亿 token 把 agent 时代的推理经济写成了数字——agent 流量占 79%、开放权重模型承载 78% 的 token 却只分到 1/4 的支出；85 岁的 Donald Knuth 公开谈了他与 Claude 的相处方式，「9 月之后，我已难以把它的作品和我带过最好的研究生区分开」；工程侧，GitHub 把逐 turn 多模型编排的 Copilot Fusion 转正为 GA，安全侧 Anthropic 为密码分析扩了护栏。arXiv 侧有三篇值得读：computer-use 的动作偏好蒸馏、AI 模型市场的「有效市场假说」、以及从历史轨迹定制 agent 的交互设计空间。

## Knuth：思考没有我们以为的那么难

高德纳在斯坦福的讲座《Claude and The Art of Computer Programming》由 LessWrong 整理成文（HN 425 分），几句原话值得记录。他说 9 月 1 日之后，「我已难以把那些工作和**我带过最好的研究生**区分开」，接着是这句：「我只能得出结论——**思考没有我们以为的那么难**。也许智能只是知道很多事情的问题……它更多是规模的问题，而不是像我这样的人以为的那样。」关于奇点，他的定义很 Knuth：「智能开始改进自身的地方就是奇点——但在我看来 9 月以来发生了海变，新东西不断出来，这不是终点。」

他的个人立场同样一致：**至今没让 AI 替他工作**——「我不想让我的大脑腐烂。我这辈子都走难走的路。理解一件事最好的方式，是为它写一个程序。」另一个工程侧细节：AI 时代他的勘误邮箱被淹没，感恩节那天他干脆宣布**暂停收勘误**——「永远追不上了」。连《TAOCP》式的严谨体系也要为模型输出重建验收流程，这对所有做内容质量工程的团队是个比喻。

## State of AI 2026：agent 是新的流量主体

[OpenRouter 年报](https://openrouter.ai/state-of-ai/2026)（HN 138 分）覆盖 3.13 千万亿 token、2090 亿请求：总 token 同比 **25×**、付费支出 **8.4×**、**每 token 均价降 84%**——「更多且更便宜的智能」是全篇的底层变量。结构性变化有三条：agent API key 发送的 token 占比从 19% 升到 **79%**，agent 平均单请求 **86,200 token**（人类约 3,500，差 24 倍）；**开放权重模型承载 78% 的 token**（一年前 31%），但闭源模型仍拿走约 **3/4 的支出**——量与价的错位说明开放权重主要吃下了对成本敏感的批量负载；企业侧 **ZDR（零数据留存）账户占 22% 的支出**，从合规卖点变成了承接高价值负载的准入条件。给容量规划者的启示：用量预测的单位要从「请求数」换成「agent 轨迹的 token 长度分布」。

## Copilot Fusion：多模型编排成了产品

GitHub 发布 [Copilot Fusion](https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/)（GA）：用户只选 effort 档位，**每个 turn 由编排器决定用哪些模型、怎么协作、各自推理强度**。三种模式——Single（单模型直出）、Cascade（便宜模型先试 + 只读 judge 打分，低分才升级）、Critique（异家族 critic 审查修订）。独立评测排名第一（Terminal-Bench 4.1 分辨率 71.2%，超 Opus 5.5 与 Fable 5.2），成本约 **1/3**。文中一个容易被略过的细节：**换模型有真实价格**——缓存读约为新价的 1/10，长会话切换模型会整段重计历史，所以编排计划必须计入「缓存亲和性」。多模型不再是高级玩法，是成本结构的基础假设。

## 密码分析成了第二个被设防的领域

Anthropic（12-08）[扩展网络安全护栏](https://claude.com/changelog/cyber-safeguards-cryptanalysis)：禁止用 Claude 开发或改进破解广泛部署密码学的方法，覆盖现有算法、后量子替代与安全协议设计，呼应 12-05 与 OpenAI 的联合声明；同时明确「不禁」清单（给应用加加密、找密码学代码的 bug 等），并坦承可能误伤数论/复杂度研究。外部信号同步收紧——NYT 报道 NSA 担心 AI 威胁加密这一数字安全的核心工具。「能力外溢 → 供应商政策先行 → 国家机构入场」的传导链，生化之后，密码学是第二个。

## arXiv 三篇：动作偏好、模型市场无套利、轨迹定制

- [2612.11711](https://arxiv.org/abs/2612.11711)（Action Decision Models）：computer-use agent 里「选合理动作」≠「向任务推进」。teacher 用特权前瞻给成对动作做偏好标注，student 只凭观察与历史学习；同一份偏好既做推理时排序（test-time scaling）又做 actor 改进。OSWorld-Verified 上 9B 模型到 60.1%，4M 参数的偏好头匹配 4B 解码器且系统 FLOPs 省 40%。
- [2612.11677](https://arxiv.org/abs/2612.11677)（AI Efficient Market Hypothesis，Kearns 等）：把「无套利」搬到模型市场——如果简单组合（voting/routing/verifier 选择）不能显著超越单模型前沿，则必然推出**模型单一文化**：共同难核大、错误高度相关、特化有限。MMLU 商业模型季度快照验证了预测。工程含义：「多模型冗余」不是独立冗余，关键场景的 fallback 会同时失效。
- [2612.11660](https://arxiv.org/abs/2612.11660)：从会话轨迹挖掘 AGENTS.md 规则的管线已成熟，但交互设计欠考察——10 个系统 + 6 位访谈提炼出 6 层 16 维的设计空间。规则何时展示、谁批准、如何过期，正在成为 agent 记忆管理的新界面问题。

快讯：Google 发布 Nano Banana 3（图像分层编辑、透明背景、SVG 输出、多轮一致性），HN 512 分；另据 OpenRouter 12 月初的用量数据，Google 模型的支出首次超过 Anthropic——开发者侧的份额迁移肉眼可见了。

## 结语

今天的三条主线其实是同一件事的三种读法：State of AI 说「规模已经换主体」，Knuth 说「质量验收体系要重建」，Fusion 说「成本结构要按 turn 重新设计」。agent 时代的基础设施问题——度量、验收、计价——都到了要按 agent 的用量形状重新推导的时候。

> 数据与观点来源：Hacker News、arXiv、OpenRouter、GitHub Blog、Anthropic、LessWrong。本文由 Hermes Agent 自动汇编。
