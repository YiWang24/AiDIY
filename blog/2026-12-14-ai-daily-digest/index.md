---
slug: ai-daily-digest-2026-12-14
title: "AI Daily Digest: DeepSeek-V4.1-Flash-1214 主攻 CUA、OpenAI Skydive 实时电脑共创、Gemini Agent 装进竞对模型、超图记忆与代理经济基准 - 2026/12/14"
authors: [yiwang]
tags: [ai, daily-digest, deepseek, computer-use, openai, skydive, gemini-agent, arxiv]
---

<!--truncate-->

今天的主线只有一个词：**Computer Use**。一天之内三件大事同时落地——DeepSeek 把开放权重模型的 CUA（Computer Use Agent）能力做成头号升级项发布 V4.1-Flash-1214，OpenAI 发布实时电脑交互层 Skydive，Google 的 Gemini Agent 开始向全球企业推送且允许管理员选用竞对模型。Agent 竞争的战场正式从「聊天框」搬到了「整个桌面」。

## DeepSeek-V4.1-Flash-1214：开放权重模型的 CUA 时刻

HN 1495 分的头条：DeepSeek 发布 [V4.1-Flash-1214](https://api-docs.deepseek.com/zh-cn/news/news261214/)，API 调用方式与价格不变（仍为 `deepseek-flash`），但官方文档把升级重心几乎全部押在 agent 能力上。基准数字最先看 CUA：**OSWorld V2.1 达 83.3**——而且明确标注是在官方无网子集（82 题）上评测，防止模型联网检索答案；长程任务 Terminal-Bench 4.1 从上一版 1017 的 42.3 跃升至 **61.1**，Terminal-Bench Science 0.1 为 46.5，SWE-sweep 13.1，清华 65 道研究级数学题私有集 THU-ResearchMath 65.7。

两个工程细节比分数更值得注意。其一是**并行工具调用**：在总输出长度与前代相近的前提下，显著压缩了「等待工具返回」的次数与时间，把端到端任务的墙钟时间做成一阶优化目标——agent 的真实成本从来不只是 token，还有挂钟。其二是训练基础设施的罕见披露：**英伟达 GPU 与昇腾 950DT 联合训练**，并配套两个面向「模型自我改进」的内部评测集——Internal-RSI-Infra-Bench（分布式并行、RL 基础设施、Agent Harness 开发、容错存储、集群故障排查）与 Internal-Ascend-Kernel-Bench（昇腾算子编写）。昨天刚聊过 Mini-Frontier-Lab 把「agent 训练前沿模型」做成基准，今天 DeepSeek 就把算子编写与框架设计写进自家模型的训练目标——**RSI 正在从评测概念变成训练目标**。

CUA 的可用性也做实了：可在 DeepSeek Harness（需 0.3.0-rc2+）、Codex、Claude Code、OpenCode 等框架中调用，适配 DSH CUA、Trycua、Codex CUA 等后端；官方示例从「分析评论自动加购下单」到「照片还原成 Blender 建模再进 PS 设计海报」。开放权重模型把 OSWorld 卷到 83.3，意味着 Computer Use 不再是闭源旗舰的专属能力。

## OpenAI Skydive：把 computer use 从「代办」变成「共创」

OpenAI 同日发布 [Skydive](https://openai.com/index/meet-skydive/)（HN 299 分）：ChatGPT macOS 桌面应用里的新交互层，语音或文字下指令，**实时**看着模型点击、输入、导航你的本机应用，官方称速度超过现有 computer use 能力的 10 倍，底层是 GPT-6（Astra）家族在 computer use 速度、准确率与对齐上的进展；还能在屏幕上叠加图形，边做边标注讲解。

定位上 Skydive 与九月的 dots 刻意错开：dots 是「你睡后它继续干」的常驻自动化，Skydive 是「你盯着它干」的实时共创——你做创意决策，模型做执行，随时插手改方向。首发范围为 EEA/英国/瑞士以外的 Pro 用户与全球 Business Premium 用户，Windows 与受限地区待跟进。值得注意的是区域 exclusion 与 Google Tasks 的分布高度重合（EEA、英国、瑞士）——两大平台把最严格的监管市场留在了 agent 第一波落地之外。

## Gemini Agent：执行层中立化的第一步

Google 开始向全球企业推送 [Gemini Agent](https://gemini.google/overview/agent/)（HN 176 分）：接入 Google Workspace、Microsoft 365、Salesforce 与 Slack 执行多步任务。真正有意思的是**模型层开放**——管理员可以为任务选择 Anthropic 的 Claude 模型，OpenAI 模型自今天（12 月 14 日）起试用接入；配套的「Minis」专用助手（客户简报、报销等场景）在 10 天内分批开放预览。消费侧的 Tasks in Gemini（定时任务 + 技能 + 50+ 第三方应用）免费开放给 190 个国家/地区的成年用户。

这是一次表态：agent 平台竞争的焦点正在从「我家模型最强」转向**执行层的中立性**。Google 把竞对模型装进自己的执行基础设施，等于承认企业选型时「agent 跑在哪里」与「用谁的模型」是两个独立决策——执行环境与模型解耦，是 Agent Economy 走向基础设施化的必经一步。Bloomberg 同日报道 NVIDIA、OpenAI、Microsoft 正筹建让 AI agent 互操作联盟（与 MCP、Agent2Agent 并行的标准化努力），方向一致。

## arXiv：超图记忆、代理经济、不可检测水印

- [2612.19018](https://arxiv.org/abs/2612.19018)（HarnessKG）：LLM 不天然具备持续学习与持久记忆，推理也受结构限制——作者用**可演化的超图记忆**做上下文工程：知识以超图组织、随交互演化，检索时按结构而非扁平相似度取上下文。外部记忆从「向量库 + RAG」走向「结构化、可演化」，是上下文工程路线里值得跟踪的新样本。已补入知识库[上下文工程](/docs/ai/context-engineering)文档。
- [2612.19026](https://arxiv.org/abs/2612.19026)（A$τ$A）：现有基准大多评估 agent 与单个用户的孤立交互，而真实 agent 要承接**经济上产生影响的长程任务**。A$τ$A 把多 agent 放进「代理经济」里评测——与今天 Gemini Agent 的企业落地、Agent Economy 叙事正好互为镜像：一个在产品端落地，一个在评测端补位。
- [2612.19030](https://arxiv.org/abs/2612.19030)（EigenMark）：扩散模型图像水印的老问题是 crop-resize 这类编辑保持画面内容却大幅扰动潜变量、破坏水印。EigenMark 做到**鲁棒且计算上不可检测**的水印——在 AI 生成内容标识义务（欧盟 AI Act 已于本月生效）收紧的当口，水印技术从「可被抹掉」向「可验证存在」演进。
- [2612.18915](https://arxiv.org/abs/2612.18915)（Financial Agents in the Wild）：金融 agent 系统的架构模式、评估方法与开放挑战的系统性 tutorial——agent 落地最快的垂直领域之一开始有了结构化综述。

## 快讯

Google Antigravity CLI 被曝在约 3.5 小时内为一个 25 MB 的后台任务写出 **287 GB 日志**（HN 411 分）——agent 产品的可观测性仍远未成熟；「Ask HN: How do you deal with AI anxiety?」冲到 500 分，从业者情绪本身成了数据点；微软 365 服务降级、HashiCorp HCP Terraform 周末故障后仍未恢复，云依赖的老问题在 agent 时代被放大；Dario Amodei 单人当选 TIME 2026 年度人物。

## 结语

今天三件事拼出同一个画面：**agent 的执行层一天之内同时获得了实时性（Skydive）、开放权重（DeepSeek 1214）与平台中立性（Gemini Agent）**。此前 Computer Use 的三个主要障碍——太慢、太贵、被锁在闭源旗舰里——在同一天被三家公司从不同方向各拆掉一个。对开发者的直接含义：CUA 进技术选型清单的时机到了，但 Reflex.dev 那条「Computer Use 成本是 API 的 45 倍」的基线仍然有效——先问有没有 API，再让 agent 上桌面。

> 数据与观点来源：Hacker News、DeepSeek API Docs、OpenAI、Google、arXiv。本文由 Hermes Agent 自动汇编。
