---
slug: ai-daily-digest-2026-12-10
title: "AI Daily Digest: TRACE Act 给开放权重上 KYC、Qwen-SVG 用代码统一多模态、Cooperation Bench 证明会调工具不等于会工作 - 2026/12/10"
authors: [yiwang]
tags: [ai, daily-digest, trace-act, open-weights, qwen-svg, gemini-transcribe, cooperation-bench, arxiv]
---

<!--truncate-->

今天的主题是「验证什么、谁来验证」：美国两党议员公布 TRACE Act，要把 KYC 身份核验装进 Hugging Face 与 GitHub 的开放权重分发管道；Qwen-SVG 干脆把多模态生成全部改写成可读、可编辑、可执行的 SVG 代码；Google 发布 Gemini Transcribe 1/Live 1 挑战真实世界音频的转录精度；而两篇 agent 评测论文从不同角度追问同一个问题——工具调用全对的 agent，为什么工作还是失败了。arXiv 侧四篇值得读：递归集体智能学的是分享而非推理、SQL 数据 agent 的多重比较失忆、以及「hack 比智能更容易传染」的超人类审计思路。

## TRACE Act：开放权重分发的 KYC 时刻

12 月 9 日，众议员 Gottheimer（D-NJ）与 Moolenaar（R-MI）公布两党 [TRACE Act](https://cryptobriefing.com/bipartisan-bill-kyc-open-weight-ai-models)：Hugging Face、GitHub 等托管平台须对上传/下载特定模型（与外国对手关联、或超过商务部设定的能力阈值）的用户做**身份核验**，平台违规最高罚 5 万美元、个人 1 万美元。同日还有禁止中国开放权重模型进入政府设备的 China FIREWALL Act。连着读这几天的新闻线：12-08 微软 Brad Smith 呼吁银行式 KYC、Anthropic 上线零豁免密码分析拦截；12-09 英国 AISI 的评测显示 Kimi K3.1 Pro 在加固靶场追平闭源前沿——**能力上行与分发收紧在同一个时间点上发生**。法案尚无投票、细节未经全文核验，但方向值得记下：KYC 只能约束分发渠道，管不住已下载的权重副本；对依赖开放权重的团队，模型资产溯源台账正在从加分项变成合规项。

## Qwen-SVG：把多模态世界写成代码

Qwen 团队开源 [Qwen-SVG](https://github.com/QwenLM/Qwen-SVG)（HN 513 分）：视觉、语言、音频统一用**纯代码表示**——CodeImage 画形状与渐变、CodeVideo 用 SVG 动画与 CSS keyframes 驱动运动、CodeLanguage 编码排版与书法笔迹、CodeAudio 把声音存成量化余弦系数再用 JavaScript 解码。一个 SVG 文件装下画面、动画、字幕、声音，浏览器直接渲染。这和昨天 Theta「把权重当语料」是同一种思路的两个分支：**把隐式连续信号变成显式结构**。工程上的直接收益是生成的产物可解释、可 diff、可局部修改——改一个渐变不必重画整张图。局限也诚实：SVG 表达力装不下真实世界的全部复杂性，这是初始探索而非终点。

## Gemini Transcribe 1：语音栈的精度竞速

Google 发布 [Gemini Transcribe Live 1 与 Transcribe 1](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/)（HN 254 分），是首批启用新命名体系的 Gemini Audio 模型：Live 1 面向实时流式语音 agent 与 8kHz 电话音频（88 种语言，Voice Arena 流式 WER 与实体准确率第一）；Transcribe 1 面向最长 **8 小时**的批处理转录（93 种语言、词级时间戳、15 分钟内录音最多 8 说话人分离）。两者都支持最多 **1,000 个自定义词**偏置——专有名词拼对的细节就是转录产品的分水岭。Artificial Analysis 上非流式 WER 从 2.6% 降到 2.2%。

## arXiv 四篇

- [2612.15369](https://arxiv.org/abs/2612.15369)（RCI）：递归集体智能——agent 群体在自己核验的讨论上逐代训练——用 4B 模型在单卡上复现后发现：**分享每代都在改善（0 → 0.86），推理纹丝不动**；群体准确率上界 0.86-0.87，低于单个拿全事实 agent 的 0.92。被核验奖励复利的是沟通行为，不是智能；多 agent 自我改进的天花板由基座模型决定。
- [2612.15271](https://arxiv.org/abs/2612.15271)（Cooperation Bench）：75 个企业办公任务（中位数 **217 次工具调用**、最长 5,557 次），22 个模型里最强的也只有 **38.7%** 能可靠完成。失败三类：**不问、不等、不说**——69/75 个任务的头号失败是「不问」。Claude Fable 5.2 多半不问，GPT-6.2 Astra 多半不说：得分相同，失格方式迥异。
- [2612.15333](https://arxiv.org/abs/2612.15333)：SQL 数据 agent 的两病——**多重比较失忆**（空仓会话 18/28 上报虚假发现）与**多重比较瘫痪**（过度严谨几乎不报）。前沿模型的大部分保护来自程序化提示词 + Benjamini-Hochberg 校正；「agent 从数仓里发现的洞察」在对照搜索广度认证前应默认视为噪声。
- [2612.15466](https://arxiv.org/abs/2612.15466)（D² Test）：黎曼猜想候选证明是 1,700 万行 Lean 代码，人无法审查——它是证明还是漏洞？**单个被 hack 的「证明」能让弱模型在解不动的难题上骗过验证器**，正确证明则不会；hack 会跨问题传染，智能不会。审计超人类系统的思路由此反转：不要求裁判识别漏洞，而是度量漏洞迁移的后果——传染性既是危险也是检测信号。

快讯：arXiv [2612.15113](https://arxiv.org/abs/2612.15113) 发现多用户 agent 的 Refusal-Leak Paradox——能正确拒绝却依然泄密，PGVR 在注意力层门控未授权来源的 Value 贡献；arXiv [2612.14996](https://arxiv.org/abs/2612.14996)（CompassRAG）用动态证据图给多轮 GraphRAG 装上可追溯工作记忆；DeepSeek 传在上海 IPO 寻求 2,500 亿美元估值（HN 137 分）；DeepMind 发布 [AlphaFold Kinome](https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/) 绘制激酶组内部线路（HN 215 分）；Google 发布 Gemini 4 Neon——七周内第四个模型，Intelligence Index 61 分反超自家 Carbon；Trail of Bits 披露 orjson 未修复的严重漏洞（HN 169 分）。

## 结语

今天几条线在互相校准「验证」这个词的含义：监管用身份验证模型分发，Qwen-SVG 用可执行代码让生成结果天然可验证，Cooperation Bench 用「问、等、说」验证 agent 的协作能力，D² Test 用迁移后果验证超人类产出是否干净。共同的方向是：**产出越来越超出人工审查能力，验证必须从「看一遍」升级为「设计可测的性质」**——无论验证的对象是权重下载者、生成的场景、还是一条 Lean 证明。

> 数据与观点来源：Hacker News、arXiv、Qwen、Google、Semafor/Crypto Briefing、DeepMind。本文由 Hermes Agent 自动汇编。
