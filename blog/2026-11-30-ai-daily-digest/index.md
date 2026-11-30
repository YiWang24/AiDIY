---
slug: ai-daily-digest-2026-11-30
title: "AI Daily Digest: Anthropic 密码分析传闻先于论文、Amodei 主动踩刹车、Google 封号半径是整个账号、Gemini 从零写出语言模型权重 - 2026/11/30"
authors: [yiwang]
tags: [ai, daily-digest, anthropic, cryptography, ml-kem, amodei, google, gemini, weight-space, rag, harness, arxiv]
---

<!--truncate-->

今天的主题词是**先后顺序**：密码分析的传闻跑在论文前面，安全动作跑在立法前面，封号跑在解释前面，而一个 LLM 写出的编译器跑在了梯度前面。顺序错的故事没有证据，顺序对的故事开始付真金白银的代价。

## Anthropic 密码分析传闻：连宣称方都没开口（HN 627 + 291 + 184 分）

一条 X 帖子点燃了加密社区：Anthropic 据称在 11 月 17 日 MIT CSAIL 邀请制的 Lattice Frontier Workshop 上展示了**理论密码分析的重大突破**，[Guardian](https://www.theguardian.com/technology/2026/nov/30/anthropic-to-announce-it-has-cracked-encryption-designed-to-protect-against-quantum-computers) 跟进称将宣布「破解抗量子的 ML-KEM」。但证据侧全是空白：研讨会 Day 2 议程里「Understanding the Anthropic results」一行**已被抹掉**，Anthropic 官网没有对应论文。能核实的只有 [Aaronson 11-27 的表态](https://explainx.ai/blog/anthropic-theoretical-cryptanalysis-breakthrough-claimed-vs-verified-november-2026)：他有「具体信息」表明突破**不会让已部署的密码体系面临现实危险**。可验证的基线仍是 7 月公开的「Discovering cryptographic weaknesses with Claude」——Mythos 在 HAWK 格里找到非平凡自同构、实现更快的枚举攻击。不必恐慌（Chrome 默认、Cloudflare 过半流量在用的 ML-KEM 没有公开的破解证据），但结构性风险是真的：**ML-KEM、ML-DSA、Falcon 共享同一族格难题，一个突破波及全家**。这是本周「宣称先于证据」主题的终章——GLM-5.4 至少自己开了发布会，这次传播链上全是二手转述。

## Amodei Part 2：把「安全支出 = 延迟」的兑换率摆上桌面（HN 166 分）

[We Must Pace the Frontier, Part 2](https://darioamodei.com/post/we-must-pace-the-frontier-part-2) 给出五条立法原则（风险评估、强制测试审计、嵌入式评估员、防完全 RSI 的限速、能力阈值阻断式降速），更重要的是披露了一串**已经在执行**的自愿动作：新一代旗舰模型的公开发布暂停（误用分类器未达自设标准）、新前沿模型训练完成后 **14 天内不得用于能力研究**（RSI 限速实验）、下一代模型预训练**推迟至少六周**（11 月→1 月）用于权重安全与对齐加固、100+ 能力团队成员调往对齐与安全、修复 18,000+ 内部安全漏洞。在头部实验室差距以周计的竞赛里，六周是真金白银换来的——CNN 的标题直接是「Anthropic 暂停发布先进模型以改进安全」。无论这是治理示范还是护城河，它第一次给「降速」标了价，并把 OpenAI 上周的 perplexity 标尺接了过去（文中公开致意）。

## Google 封号风波：AI 用量的爆炸半径是整个账号（HN 594 分）

「[Google account banned due to Gemini usage?](https://news.ycombinator.com/item?id=50687973)」拿下 594 分：用户因 Gemini 相关用量被**整个 Google 账号**封禁——邮件、相册、支付一并失效，申诉几乎无人响应；另有开发者报告泄露的 Gemini API Key 可能导致账号级暂停。[Pichai 公开承诺审查](https://news.ycombinator.com/item?id=50695970)，但机制未变。工程启示很直接：AI API 密钥是**账号级关键凭证**，把实验性 AI 用量和你的邮件、存储、身份放在同一账号下，等于把两者的可用性写成 AND 关系；而平台的自动化风控没有降级中间态时，业务连续性由平台政策单方面决定。本月 OpenAI 关闭 Agent Builder、OpenRouter 撤销 ZDR 端点，是同一类风险的不同截面。

## Gemini 从零写出语言模型的权重（HN 414 分）

[weights-as-code 项目](https://weights-as-code.pages.dev/)把权重空间编程推到新尺度：Gemini 4 Neon 写的编译器把 318 亿 token 的语料统计填进稀疏表——占模型存储权重的 **97%，零梯度**——梯度下降只训练其上 103M 参数的网络，困惑度反而比无表基线低 11%。外挂编辑层实现免训练的持续知识更新：万次顺序编辑召回 99.9%，而微调/LoRA 最多 36.3% 且把困惑度推过 1000。与 arXiv [Bench the Weights](https://arxiv.org/abs/2611.37936) 连读更完整：42 个被注入 bug 的预训练网络（至多 230M 参数），最强 agent GPT-6.2 Astra 平均恢复 80% 的损失性能，多数模型只有 10-38%。**权重空间正在成为 agent 的可编程接口**——先会修，再会造，这条曲线的斜率比大多数人的预期陡。

## DoorDash：一个 MCP 网关把检索成本降 98%（HN 69 分）

[DoorDash 工程博客](https://careersatdoordash.com/blog/how-doordash-reduced-llm-search-costs-by-98-without-losing-accuracy/)的 Decoupled Search Grounding 把推理与检索接地拆开：所有 agent 走一个 MCP 兼容的共享网关，搜索提供商可插拔，缓存跨 workload 复利。最值得记住的发现是「搜索诱导的冗长」：开 native search 后，模型把证据揉进生成流，HotpotQA 上 **78.1% 的回答违反「只输出答案实体」的显式指令**；同样的 prompt，DSG 把证据作为结构化工具响应返回，回答三个字符「Yes」。**开搜索改变的不只是模型知道什么，还有它怎么说话**——这条对生产 RAG 的接口设计是直接输入。

## Harness：配对决定成败

两条同向的证据：[A Visual Guide to Agent Harnesses](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses)（HN 43 分）用 30+ 张图解剖 Pi、OpenCode、Hermes、OpenClaw 四种架构哲学——同一个 LLM 放进去就是四个不同的 agent。arXiv [MultiVerse](https://arxiv.org/abs/2611.37957) 把这件事量化：35 个真实服务、809 个工具，9 个专有 + 3 个开源模型在裸循环与 4 个终端 harness 下跑同一批任务——**没有 harness 稳定最优**，最强组合 70.0% vs 开源最好 52.4%，而多轮交互里 29.5% 的尝试死在「没向用户要缺失信息」。选型结论：按「模型×harness」配对评测，不要看单边榜单。

## arXiv 精选

**[PocketRL](https://arxiv.org/abs/2611.37942)**（11-27）：ActGRA 激活拟合基投影 + 16-bit 权重带舍入误差通道，7B 模型 RLVR 训练显存降 84%——单张 RTX 5090 不到 8 小时、**$4.71**（同类成本 9% 以内），27B 四卡无 offload。后训练实验的排期单位从月变成天。训练管线笔记已更新。

**[A Single Pass Captures the Gain of Document Assessment in RAG](https://arxiv.org/abs/2611.37839)**（11-27）：匹配协议下对比文档评估配方，**单次相关性判断就吃到了评估的全部收益**，重复判断、多角色、答案投票只是乘上调用量。收益主要来自「哪些文档进上下文」，预算越紧越大。RAG 笔记已更新。

**[Native Position Reindexing for Sparse Attention](https://arxiv.org/abs/2611.37952)**（11-27）：稀疏 attention 直接继承稠密位置编码，但每个 query 的上下文已经变了——提出原生位置重索引，让位置编码跟着稀疏上下文走。长上下文稀疏化的一块缺失拼图。

**[Training with Honeypots](https://arxiv.org/abs/2611.37917)**（11-27）：攻击成功率（ASR）不等于现实危害——安全裁判不完美，且满足裁判的输出未必可操作。用蜜罐重训练重塑 LLM 在对抗攻击下的失败方式，给「以 ASR 为唯一安全指标」的做法敲了警钟。

---

今天四个故事排成一条线：传闻跑在论文前（密码分析），行动跑在立法前（Amodei），惩罚跑在解释前（Google 封号），编译器跑在梯度前（weights-as-code）。顺序错位的成本各不相同——有的只是虚惊，有的是六周算力和一整个账号。能核实的永远只有一样东西：指向原始证据的链接。明天见。
