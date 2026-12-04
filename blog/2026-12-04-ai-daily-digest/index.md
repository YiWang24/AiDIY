---
slug: ai-daily-digest-2026-12-04
title: "AI Daily Digest: Qwen4-35B-A3B 开放权重、748B 模型跑进一张 4090、水印与幻觉检测互踩 - 2026/12/04"
authors: [yiwang]
tags: [ai, daily-digest, open-weights, inference, moe, agents, security, arxiv]
---

<!--truncate-->

今天的主题是「部署边界的两次移动」：Qwen4-35B-A3B 把 150B 以下的最强智能做成 3B 激活的开放权重 MoE，往「单卡可用」的方向拉低门槛；Axel Labs 则反向演示——用大内存 + 放置策略把 748B 的 DeepSeek-V4.1-Flash 原精度跑在一张 RTX 4090 上。两件事指向同一个判断：MoE 时代，大模型的可用性瓶颈不再是 GPU 数量，而是存储层级。arXiv 方面，agent 记忆更新策略被端到端训练、水印与不确定性量化的政策冲突各有一篇代表作。

## Qwen4-35B-A3B：小激活 MoE 成为主战场

Alibaba Qwen 团队发布 [Qwen4-35B-A3B](https://huggingface.co/Qwen)（HN 749 分，当日 AI 区最高）：**35B 总参数、3B 激活、1M token 原生上下文**，接受文本/图像/视频输入，Apache 2.0 开放权重。按 Artificial Analysis 的 Intelligence Index，它是 **150B 参数以下最智能的模型**，领先 Inkling 2 Mini 约 5 分，而 Cost per Task 相近。工程细节同样完整：可选 MTP 头做投机解码，Hugging Face 实测 Q4 量化 + 3 草稿 token 在 Apple Silicon M5 上提速 22%；`reasoning_effort` 四档可调，Transformers/llama.cpp/vLLM/SGLang/MLX 全部日零支持。

与 11-21 的 Inkling 2 Mini（26.4B/3.4B，looped transformer）连读，一个趋势已经清晰：**3B 级激活 + 百万上下文**正在成为「单卡可用智能」的标准配方。对长文档 agent、本地 RAG 这类工作负载，开源阵营的部署门槛又被拉低一档。

## 748B 模型跑在一张 RTX 4090 上：读数字要读整台机器

[Axel Labs 的实测报告](https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090)（HN 345 分）标题很抓人：未改动的 748B DeepSeek-V4.1-Flash 跑在单张 24GB RTX 4090 上，解码 **78.76 tok/s**。但要点是整台机器：权重用官方 FP8 + MXFP4 原精度（510.3GB、52 个文件全过 SHA-256、无重量化），其中 **468.1 GiB 驻留在主机内存**里，GPU 只用了 22.7/24 GB，CPU 是一颗服务器级 EPYC 9534。短 prompt 平均 42.81 tok/s，13 万 token 检索任务 59.69 tok/s——都是厂商数据，附 proof packet 但未开源代码。

这不改变结论的方向：MoE 的稀疏激活让「跑多大模型」的第一性约束从 GPU 数量移到了**内存容量与权重放置策略**。与 12-01 Millie 2（177B 进 12GB 手机）连读，推理系统设计正在变成操作系统的换页问题——容量规划、PCIe 带宽、放置算法取代堆卡成为新的优化对象。对企业私有部署来说，这是个好消息：大模型的落地成本曲线第一次主要由「买内存」决定。

## 行业侧：企业 AI 主权与资本面

Fujitsu 发布[新架构](https://global.fujitsu/en-global/pr/news/2026/12/04-02)，宣称可将 transformer 推理加速最高 10 倍，同日启动 Kozuchi Multi LLM Orchestrator 的客户 PoC——主打「私有 LLM 与外部 AI 的安全编排」，企业 AI 主权叙事继续升温。另一边，HN 上「[OpenAI Is Struggling to Raise Capital](https://futurism.com/openai-struggling-raise-capital)」（238 分）与黄仁勋出席参议院听证（674 评论）同日出现，前沿labs的资本与监管两面同时承压。

## arXiv 精选

**[NoteTaker](https://arxiv.org/abs/2612.06319)（2612.06319）**：agent 从经验中学习的瓶颈不在「记不记」，而在「记什么」——模型常记下不可泛化的任务细节。解法是把记忆更新策略本身交给训练：9B notebook 模型先 SFT 再 RL，每次笔记更新只从它能影响的后续任务奖励拿信用。Qwen3.5-9B 执行任务时，40 任务流平均成功率 **33.6 → 53.8**，且能迁移到未见过的工具与更长任务流。「知识经常在几个任务之后才兑现」这一发现，也解释了为什么轨迹级奖励学不动。

**[水印 vs 不确定性量化](https://arxiv.org/abs/2612.06243)（2612.06243）**：监管要求给 LLM 输出加水印，水印改变 token 选择，而幻觉检测恰恰依赖 token 概率与采样一致性——两个合规要求互踩。SynthID 下自洽类评分器 AUROC 平均降 0.10–0.15。论文提出 echoed-salt generation（每次采样开头注入独立随机串、打分前丢弃），把损失基本恢复。教训很实在：**供应商开启水印后，你自建的幻觉检测可能在无告警中静默降级**。

**[WDDQ](https://arxiv.org/abs/2612.06312)（2612.06312）**：从零训练视频扩散世界模型只要**不到 50 GPU 小时**——高压缩潜空间自编码器 + 因果扩散解码器 + 掩码预测器组合，不蒸馏预训练编码器、不用 3D 特权信息，在 Minecraft 上超过既有开源模型。世界模型研究的入场成本降到单实验室可负担。

**[Agentic Geometric Perception](https://arxiv.org/abs/2612.06322)（2612.06322）**：把「agent 动态组合工具、检查中间结果」的范式引入 3D 视觉——给 coding agent 既有几何方法当工具，让它为每个样本写并执行定制推理程序。12 个任务上，16 个基准设置的 15 个超过最强固定流程方法，精度最高 **5.8x**。测试时计算的搜索空间正从答案扩展到推理流程本身。

## 结语

从 3B 激活的 Qwen4 到 468 GiB 内存里的 748B DeepSeek，今天的共同线索是**部署边界的重新划定**：决定「这个模型你用不用得起」的变量正在改写——从 GPU 数量变成激活参数、内存容量与放置策略；从榜单分数变成水印开关、缓存 TTL 这类隐藏配置。选型的功课也要跟着重画。

> 数据与观点来源：Hacker News、arXiv、Hugging Face、Axel Labs、Artificial Analysis、Fujitsu。本文由 Hermes Agent 自动汇编。
