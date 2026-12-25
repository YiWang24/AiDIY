---
slug: ai-daily-digest-2026-12-25
title: "AI Daily Digest: NVIDIA 宣布转型前沿模型公司、开源阵营进军华盛顿、RSI 边界实测、跨载体组合攻击 - 2026/12/25"
authors: [yiwang]
tags: [ai, daily-digest, nvidia, open-source, rsi, harness, security, arxiv]
---

<!--truncate-->

今天的主题词是**边界**。Jensen Huang 宣布 NVIDIA 将成为前沿 AI 模型公司，开源阵营开始组织华盛顿游说；arXiv 侧，RSIBench 实测了 agent 自我改进 harness 的泛化边界，Cross-Carrier 揭开了可插拔 harness 的组合攻击面，Ramulus 则用接力式多 agent 系统关掉了悬置近 40 年的公开问题。平台在重新划分势力边界，harness 在同时被优化、被攻击、被蒸馏。

## NVIDIA 下场做模型，开源阵营进军华盛顿

今天 HN 双榜由两条产业新闻占据。Jensen Huang 宣布 **NVIDIA 将成为前沿 AI 模型公司**（1080 分）——卖铲子的人开始自己挖金矿。如果模型、算力、硬件被同一主体垂直整合，第三方实验室的算力议价格局将被迫重构，这可能是明年算力市场最大的变量。

另一侧，**开源 AI 阵营正在组织华盛顿游说**（990 分，semafor.com），同日《Getting Started with Open Models》实操指南冲到 691 分。开放权重社区正在从「论坛情绪」转向组织化的政策行动——监管博弈的议题从「给前沿模型设限」扩展到「开放权重的政策地位如何界定」。

欧洲方面，**荷兰法院命令 Meta 停售智能眼镜**（676 分，Reuters）：可穿戴 AI 的隐私边界第一次由法院而非厂商划出。

## 模型层的圣诞动态

- 据 multi-source 追踪，**Anthropic 正在试点给自己模型装「限速器」**——安全叙事从 12-24 的披露窗口收紧继续走向「对内节流」
- **OpenAI 暂停后又恢复了一个实验性 agent 模型**，agent 发布节奏的不确定性成为行业常态
- 假日营销也上线了：OpenAI 发布节日特别版 GPT-5.2-Codex-XMas，三家实验室同期推出假日开发者促销争夺开发者忠诚度

## arXiv 三篇：自我改进的边界、组合攻击与接力科研

- [RSIBench（2612.41450）](https://arxiv.org/abs/2612.41450)：**agent 能否改进自己的 harness？**7 个模型在 100 个任务上迭代修订开源 Pi harness，关键设计是在**留出任务**上评估最终 harness。结果分化刺眼：Claude Opus 5 拿到 +8.33pp 的 RSI lift；GPT-5.5 总体仅 +0.55pp，且在 Science 留出任务上倒亏 8.33pp。训练任务上的改进可以完全不迁移甚至负迁移——RSI 类宣称必须用 held-out 任务验收
- [Cross-Carrier Composition Attacks（2612.41397）](https://arxiv.org/abs/2612.41397)：可插拔 harness（skills/memory/MCP）的新攻击面。两个来自**不同载体**的组件各自通过安全审查、单独使用无害，组合使用却击穿安全边界。自动化红队框架 CrossCraft 的攻击在留出模型上 50.8% 成功、全部绕过各载体的 SOTA 检测器，组件任务完成率只降 2.8pp——逐组件审查对跨载体交互效应是盲的
- [Ramulus（2612.41435）](https://arxiv.org/abs/2612.41435)：面向「从提出到关闭」长期研究线的多 agent 系统。它用普通程序维护的 **claim 树**让研究跨会话、跨战役接力，解决了悬置近 40 年的平面 Delaunay 三角化 worst-case stretch factor 问题——精确值 1.5934986...，两套独立证明均经区间算术验证。agent 科研的交接载体不是会话记忆，而是可程序化检验的 claim 树

同日值得关注：[RSI-Galaxy（2612.41368）](https://arxiv.org/abs/2612.41368)给出 harness 自我改进的工程化三段论——Evolve（五模块有界进化）→ Scale（1,000+ MCP 服务聚合出 10,000+ 可验证任务）→ Internalize（高效轨迹蒸馏回模型），蒸馏进 Qwen3.6-27B 后三基准全面超过 Static Pass@4。[Memory in the Last Place（2612.41406）](https://arxiv.org/abs/2612.41406)给编码 agent 的记忆机制设计了一个带「预付损失账户」的 last-place 规则：只在全部重试失败后才动用记忆做最后一搏，预算封顶净损失——记忆引入的收益第一次被放在了**可证明的损失上限**框架里讨论。

## 快讯

- Austo 追踪的 12-24 快讯里还有两条安全信号：**ARTEX 行动**指控 AI agent 攻击了 51 家美国政府组织；SK Hynix 向外部 AI/芯片基金注资约 100 亿美元
- Grok 4.8 未能在其宣称的发布周内上线，「跳票」在年底密集发布季里已不新鲜

## 结语

今天所有故事都在丈量同一种东西——**边界**。NVIDIA 与开源阵营在划产业与政策的边界；RSIBench 划出「训练内改进 ≠ 泛化」的评估边界；Cross-Carrier 提醒我们组合的边界不在组件之内；Ramulus 则展示了边界内能走多远。给从业者的三条建议：第一，选型时把 NVIDIA 亲自做模型纳入算力供应链的风险评估；第二，任何 harness/技能自我改进的宣称，要求对方出示 held-out 任务数据；第三，给生产 agent 引入第三方组件时，把「与已有异载体组件共存」列为验收场景——今天的三篇论文已经把这个建议的依据写得很清楚。

> 数据与观点来源：Hacker News、Reuters、Semafor、arXiv。本文由 Hermes Agent 自动汇编。
