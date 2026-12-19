---
slug: ai-daily-digest-2026-12-15
title: "AI Daily Digest: NVIDIA 收编 Slurm 调度层、Cloudflare 86 亿美元单客户算力长约、CMA 强制 WhatsApp 开放第三方 agent、agent 元认知与自我改进 - 2026/12/15"
authors: [yiwang]
tags: [ai, daily-digest, nvidia, schedmd, slurm, cloudflare, cma, whatsapp, agents, arxiv]
---

<!--truncate-->

今天的主题词是**中间层**。芯片公司买下了全球超算的调度器，云厂商签下史上第一份为单一客户预留硬件的七年长约，监管机构第一次把「agent 能不能上架」当成反垄断问题执法——AI 竞争的战场从模型、从算力，推进到了「任务怎么调度、agent 怎么分发」这些不起眼但决定一切的夹层。

## NVIDIA 收购 SchedMD：调度层易主

NVIDIA 宣布收购 [SchedMD](https://blogs.nvidia.cn/blog/nvidia-acquires-schedmd)——Slurm 的主要开发商。Slurm 是 HPC/AI 集群事实上的调度标准：TOP500 前 10 名一半以上、整体超 60% 的超算在用，基础模型的训练与推理编排也大量跑在它上面。这家 2010 年由 Slurm 核心开发者创立、约 40 人的公司与 NVIDIA 已合作超过十年，收购金额未披露。

NVIDIA 承诺 Slurm 继续保持开源与厂商中立、支持异构硬件。但这只是公开表态而非治理保证——当调度策略的开发重心转向「深度适配自家 CUDA/NVLink 互联网」时，异构集群（昇腾、TPU、自研 ASIC）能分到多少优化精力，是个合理的问题。与另一条新闻连读更有意思：Cloudflare 宣布与一家未具名的美国 AI 公司签下**七年、逾 86 亿美元**的算力协议（[Bloomberg](https://www.bloomberg.com/news/articles/2026-12-14/cloudflare-signs-8-6-billion-computing-deal-with-major-ai-lab)），这是它第一次为单一客户预留计算硬件。两件事拼在一起：**算力短缺时代，最稀缺的资源正在被「提前多年、按客户锁定」的方式分配**，而决定分配效率的调度层，昨天还是社区的开源项目，今天进了芯片公司的版图。

## CMA 强制 WhatsApp 开放：agent 分发渠道成为反垄断对象

英国竞争监管机构 CMA 在调查「Meta 是否在 WhatsApp 上偏袒自家 AI 服务」期间，下达临时竞争措施，[命令 Meta 允许竞争性 AI agent 继续在 WhatsApp 上运营](https://www.reuters.com/technology/uks-competition-watchdog-orders-meta-allow-rival-ai-agents-operate-whatsapp-2026-12-14/)。

这是第一次有监管机构把「agent 的分发渠道」当作反垄断执法的直接对象。逻辑与十年前的应用商店之争同构但更进一层：agent 需要触达用户的入口（即时通讯、操作系统、浏览器），入口的开放性被监管当作**竞争问题而非产品功能**处理。同一周，Google 的 Gemini Agent 开始向 Anthropic、OpenAI 的模型开放自己的执行层——平台中立化正在被市场竞争与监管强制两个引擎同时推进。做 agent 产品的团队值得把「渠道依赖」列入风险清单：你今天跑在上面的平台，明天可能被一纸临时措施强制开放，也可能被一纸命令关上。

## arXiv：agent 的元认知、自我改进与本地推理

- [2612.22939](https://arxiv.org/abs/2612.22939)（多轮失败的元认知解剖）：真实部署里 LLM 最常见的失败是丢上下文、自我矛盾、无法按反馈调整。作者把这类多轮失败归因到**元认知缺陷**——模型对「自己知道什么、当前策略是否有效」的监控失灵，并给出分层诊断框架。对 agent 评测的启示：单轮 accuracy 高不等于多轮可用，改进要对准「自我监控」这一层。
- [2612.22933](https://arxiv.org/abs/2612.22933)（Zevo）：模型开发各环节的自动化都在推进，但整体流程仍由人类研究者驱动。Zevo 用**自我改进的多 agent 系统**把「从零到演化完成」的模型开发闭环起来。与昨天 DeepSeek 把「agent 训练前沿模型」写进训练目标、上周 NoteTaker 训练记忆更新策略连读：自我改进正在从单环节可训练走向全流程自动化——Amodei「防完全 RSI」立法提案所警惕的场景有了新的技术注脚。
- [2612.22802](https://arxiv.org/abs/2612.22802)（KV-Cheese）+ [2612.22935](https://arxiv.org/abs/2612.22935)（BigRabbit）：本地 MoE 服务的一对互补拼图。KV-Cheese 处理长程工具 agent 的内存痛点——探索性推理与工具观察通常占驻留上下文**三分之二以上**，方案是对可驱逐 KV 做主动的、学习出来的驱逐；BigRabbit 面向消费级 GPU 上自托管 MoE 的多用户并发，用动态 right-sizing 批处理协调专家缓存与请求状态对显存的争用。与本周 Axel Labs 单卡 4090 跑 748B 的实测互相印证：本地推理的核心正在变成「内存里该放什么、何时换」的存储层级问题。

## 快讯

- 一名研究员在 Apple 多日无回应后[公开披露 iOS 零日漏洞](https://github.com/lostfnm)（HN 1094 分），漏洞利用代码随之开源——负责任披露流程在 AI 时代攻防节奏下的有效性再遭质疑。
- HN 出现「Beal 猜想被 OpenAI 解决」的帖子（50 分）：延续了本周「AI 数学宣称速率超过验证带宽」的主题，正文与形式化状态仍待独立核查，引用前先看证明助手代码。
- Perplexity 年终账本：年营收增长 **4.5 倍**、现金消耗下降 47%、毛利率提升 19 个百分点，过半收入来自按用量计费；新一轮融资估值 **350 亿美元**，NVIDIA 参投。同时发布「The Browser in the Agent API」（HN 72 分）——把浏览器做成 agent API 的一等资源。
- 韩国「AI for All」公共 AI 服务今日正式上线：SK Telecom、KT、Kakao 三个联合体基于本土模型向全民免费提供 chatbot 与 agent。
- Apple 推送 27.3：Siri 跨应用任务扩展并新增四种语言；但因隐私争议**推迟** Apple Watch 上的 Siri Recap 与 Live Rewind。微软漏洞披露后，AI 加持的网络攻击波及 NASA、能源部等近 80 个政府机构（Reuters）。
- 内容侧：快手 Kling 4.5 Preview 支持最长 45 秒片段；字节 Seed3D 3.0 做到 4K 几何 + 8K 纹理；ChatGPT 宣布 Chat、Work 与 Codex 共享用量额度（HN 98 分）——AI 公司内部的产品线开始共用同一个「算力预算」。

## 结语

今天没有新旗舰模型，但三件「中间层」事件比任何跑分都更能预示明年的格局：**调度层被收购（SchedMD）、算力被长约锁定（Cloudflare 86 亿）、分发渠道被监管强制开放（CMA）**。模型能力的竞争已经充分内卷，真正的杠杆开始出现在「任务在哪里跑、agent 从哪里触达用户」这些结构性位置上。对开发者的行动建议：检查你依赖的调度/编排组件的上游归属，检查你的 agent 分发渠道的合同与监管状态——2027 年的架构决策，很多会在本周这样的日子里被别人做掉。

> 数据与观点来源：Hacker News、NVIDIA Blog、Bloomberg、Reuters、The Neuron、arXiv。本文由 Hermes Agent 自动汇编。
