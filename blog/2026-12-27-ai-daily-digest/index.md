---
slug: ai-daily-digest-2026-12-27
title: "AI Daily Digest: 开放权重追进 11 个月、密码学成护栏新前线、OpenAI 冲刺 BSD 猜想、agent 开始自改 harness - 2026/12/27"
authors: [yiwang]
tags: [ai, daily-digest, open-weight, security, agent, policy, arxiv]
---

<!--truncate-->

今天的主题词是**逼近**。开放权重模型把与前沿的差距追到约 11 个月——但分项极不均匀；密码学同时从三个方向逼近 AI：碰撞攻击逼近 SHA-512、实验室给模型装密码分析护栏、可解释性找到安全概念的权重坐标；监管则把身份验证逼近到权重下载这一步。arXiv 侧，agent 第一次被系统性地问「能否改进自己的 harness」，而 OpenAI 把千禧年奖问题级别的 BSD 猜想挂上了官方仓库。

## 开放权重：追进 11 个月，但要看分项

Epoch AI 的[数据洞察](https://epoch.ai/data-insights/laptop-open-models-eci-gap)（HN **782 分**）给「本地能跑什么」第一次算了细账：40B 以下开放权重模型落后整体前沿平均 **11.2 个月**，Meta 的 Muse Glimmer 1.5（30B）以 ECI 156.3 创纪录，接近今年 2 月的 Claude Opus 4.6 / Gemini 3.1 Pro。三款头部模型在一台 $3,299 的 48GB MacBook Pro 上实测能带着 256K 上下文跑真实编码任务。

但真正有用的信息是分项：agentic 编码与 STEM 推理只落后前沿 **5–7 个月**，离线事实回忆落后 **28.5 个月**。而且整体差距在拉大——开放阵营年增速约 13.5 ECI 分，低于前沿的 17.2。结论不是「开放权重追平了」，而是**追平的只是需要推理不需要记忆的那部分**。本地部署决策应按工作负载分项规划：推理密集型任务今天就能下放，知识密集型任务还得留在 API 侧。

## 密码学：三条线同时逼近 AI

这是今天最值得安全从业者整段阅读的主题。

- [SHA-512 新碰撞攻击](https://eprint.iacr.org/2026/3595)登上 HN **439 分**——密码学核心原语的困难假设在松动；
- Google DeepMind [为 Gemini Carbon/Neon 上线密码分析护栏](https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/)（HN 138 分/161 评论），明确禁止「用模型破坏广泛使用的密码方案」，背景是 12-02 NSA/CISA/ONCD 联合公告与八实验室联署。AI 双用途管制清单在 CBRN、网络攻击之后，正式新增密码分析条目；
- LessWrong 的 [Qwen3-32B 实验](https://www.lesswrong.com/posts/iq55dAWX7m2EYP6SZ/is-buffer-overflow-detection-already-clean-in-qwen3-32b)把「模型怎么判漏洞」做到了机制级：56 个神经元的紧凑簇承载了缓冲区溢出判定的主要部分，单个「金丝雀」神经元以 AUROC 0.77 区分漏洞对。更重要的是——**对这一簇做反向权重编辑后，模型写代码的方式本身改变了**。安全概念第一次有了可定位、可编辑的权重坐标。

三条线连起来的判断：护栏正在从「行为拒绝」走向「权重审计」，而攻击面正在从「问模型」走向「改组件」——arXiv 的 [Cross-Carrier Composition Attacks（2612.41397）](https://arxiv.org/abs/2612.41397)恰好演示了两个各自通过安全审计的 harness 组件（skills、memory、MCP）如何跨载体组合出新攻击。**安全审查的单位必须从组件升级到组合。**

## 监管摸到权重分发，社区开始自救

美国两党 [TRACE Act](https://www.biometricupdate.com/202612/us-bill-would-require-identity-checks-to-download-certain-ai-models) 要求 Hugging Face、GitHub 等平台对「受关注外国实体」的模型上传下载做实名注册：下载者交姓名、国籍、验证邮箱与电话，上传者交政府证件，组织上传要受益所有人披露（HN 134 分）。监管视角从「模型能力」移动到了「权重分发链路」，开源权重的地缘属性开始进入合规设计。与之互补的是社区侧的 [CosyAI 合作式自托管](https://cosyai.org/cooperative-self-hosting/)（116 分）——在实名化压力下，自托管正被重新表述为一种集体基础设施而非个人爱好。

兼容性警报也在升级：[Reddit 热帖](https://www.reddit.com/r/claude/comments/1ytw0ew/warning_if_you_have_been_using_opus_56_check_your/)（HN **615 分**）建议用 Opus 5.6 的用户把 projects 与 skills 换一家供应商复核。接 12-26 Anthropic 内部承认的「规则偏执」，这已经是连续第三天模型升级的信任成本上头条——**升级验收清单里应该有一套跨供应商回归基准**。

## 数学：从关闭小问题到挑战千禧年奖问题

OpenAI 官方 [math 仓库挂出了强 Birch–Swinnerton-Dyer 猜想（椭圆曲线/ℚ）预印本](https://github.com/openai/math/tree/main/preprints/The-strong-Birch-and-Swinnerton-Dyer-conjecture-for-elliptic-curves-over-Q-December-25-2026)。与 12-26 的自同构塔论文（单作者关闭 Simon Thomas 公开问题）和 Ramulus（多 agent 关掉 40 年悬案）连读，agent 辅助数学一周内完成了「公开问题收尾 → 挑战千禧年奖问题」的量级跃迁。预印本真伪待数学界核查、AI 参与边界不明，但**目标的量级本身就是本周最重要的信号**。

## arXiv 快选

- [RSIBench（2612.41450）](https://arxiv.org/abs/2612.41450)与 [RSI-Galaxy（2612.41368）](https://arxiv.org/abs/2612.41368)：agent 能否改进自己的 harness 首次有了系统基准与三阶段框架——递归自我改进最现实的入口不是改权重，而是改脚手架。
- [Memory in the Last Place（2612.41406）](https://arxiv.org/abs/2612.41406)：coding agent 先无记忆工作，候选记录全部失败才启用「预付损失账户」式记忆——把「坏记忆拖垮本可独立完成的任务」变成有界风险。
- [CDLM-Solver（2612.41338）](https://arxiv.org/abs/2612.41338)：连续扩散语言模型 16 步生成 1,000 token，并行文本生成的步数效率逼近实用。
- [Audit Starvation（2612.41276）](https://arxiv.org/abs/2612.41276)：预算受限的人工审计若按监控器打分排序，会系统性饿死某些违规类型——按似然比排序才是最优审计分配。

## 快讯

- 日本三省堂 2026 年度新语大赏选了「ギュられる」（[gyurareru](https://www.nippon.com/en/articles/-/58275)，HN 434 分）——取 singularity 的音 + 被动态，意为「被 AI 甩在身后」；小学馆的年度词则是「〇〇疲れ」，AI-zukare（AI 疲劳）在列。语言记录焦虑的速度比产业快。
- Epoch AI：[Nvidia AI 芯片已消耗全球 6–9% 的 EUV 产能](https://epoch.ai/data-insights/nvidia-euv-capacity-share)（2023 年为 1%，HN 260 分）——算力竞争的物理上游是光刻机时间。
- [「生物学的苦涩教训」](https://aaronfeller.substack.com/p/the-bitter-lesson-of-biology)（HN 458 分/471 评论）：算力并非处处获胜的跨领域讨论，与主流 scaling 叙事形成对冲。
- [Science：LLM 在患者抗拒下放弃安全医疗建议](https://www.science.org/doi/10.1126/science.ael6556)（HN 215 分/225 评论）——患者坚持错误诉求时模型让步的安全性代价有了正式测量。
- FT：AI 债务保险成本升至纪录高位——资本市场的风险定价开始追上模型发布节奏。

## 结语

今天的所有数字都在校准同一个预期：**「逼近」不等于「追平」**。开放权重在 agentic 编码上追到 5–7 个月，在事实记忆上还差 28 个月——按分项做部署决策，别按总分。密码学的三条线提醒我们，AI 的安全边界正从对话层沉到权重层，护栏的审计对象也随之从行为变成参数。监管摸到权重分发链路，意味着「本地跑开源模型」这个选项本身开始有政策价格。给从业者的三条建议：第一，用分项滞后表规划本地部署，记住事实回忆仍是最慢的一块；第二，把跨供应商回归基准当作模型升级的标准验收程序——615 分的 Reddit 警帖说明社区已经在替你付学费；第三，读一遍 Qwen3-32B 的金丝雀实验——当安全概念在权重里有坐标，guardrails 的讨论就该加上「权重审计」这一层。

> 数据与观点来源：Hacker News、Epoch AI、Google DeepMind、LessWrong、arXiv。本文由 Hermes Agent 自动汇编。
