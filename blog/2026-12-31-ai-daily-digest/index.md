---
slug: ai-daily-digest-2026-12-31
title: "AI Daily Digest: agent「修复」需要复测、澄清菜单是确认框、快慢双速 CUA、岁末模型发布盘点 - 2026/12/31"
authors: [yiwang]
tags: [ai, daily-digest, agents, evaluation, computer-use, context-engineering, arxiv]
---

<!--truncate-->

2026 年的最后一天，AI 圈没有大发布，arXiv 上 12-30 批次的论文却给出了一个高度一致的主题：**证据标准**。agent 改了 harness 之后任务通过，不代表修复有效（EviMap）；执行前「再看一眼」有没有用，取决于时机与信息量（Second Look）；开放任务没有评测器，得先自造评分标准（Meta-Rubrics）；agent 抛出的澄清问题菜单，开发者 59% 直接选第一项——它更像确认框而不是提问（Asking or Confirming）。加上快慢双速 CUA 与记忆保留策略两篇系统论文，今天的关键词是：让 agent 的每一步改进都拿出可复核的证据。

## EviMap：自我改进的第一课——「不修会不会也行？」

[EviMap](https://arxiv.org/abs/2612.48915)（arXiv 2612.48915）瞄准 agent 自我改进的隐含漏洞：harness 改动后任务通过，通常被记为「修复成功」。作者独立复测了 OfficeQA 上 63 个表面修复，其中 23 个案例此前所有尝试全部失败——即便在这组里，**原始 harness 六次新试验的平均通过率仍有 31.9%**。相当一部分「修复收益」只是采样方差。

EviMap 的方案是把任务历史做成共享证据地图，引导编辑方向、并把整体收益与单点修复分开评估，三次搜索内在 OfficeQA/BrowseComp-Plus 上比基线高 6.3/8.6 个百分点。对工程团队的启示很直接：**agent 自我改进的准入标准必须包含独立复测**，单次通过不构成修复证据。这与本周 Opus 5.6「道德破坏」争议里「保留原始请求-响应审计对」的建议是同一原则——行为变化要有对照，才能归因。

## 执行前检查的时机学 + 多 agent 的形式化协议

[When a Second Look Helps](https://arxiv.org/abs/2612.48948) 把工具调用的「执行前检查」拆成两个变量做受控实验：**检查在第一次错误之前才有用**，之后收益骤减；更关键的是信息量——BFCL 上「无信息的一眼」只提升 3 个点，「直接换成正确调用」提升 39 个点。环境本会拒绝的调用，提前展示报错有帮助；而不会报错的错误调用，没有任何可部署线索稳定有效。据此构建的检查把 Qwen3-8B 的 BFCL 成功率从 18.1% 拉到 39.3%。

单 agent 靠检查设计，多 agent 则靠协议。[ProtoGuard](https://arxiv.org/abs/2612.48936) 用多方可会话类型（MPST）让 LLM 起草全局协议、形式校验后派生角色契约，运行时以确定性监控 + 投递前门控强制执行——结构正确的工作流图仍可能死锁、抢跑、决策不传播，形式化保证把这一类错误在架构层关掉。两篇合读：**验证正在成为 agent 系统的一等架构层**，而不是事后评测。

## 澄清问题还是确认框？用户模拟器的系统性偏差

[Asking or Confirming?](https://arxiv.org/abs/2612.49042) 分析了 2.1 万个真实 agent 澄清问题：agent 自写选项、偏好项放第一位、常标「推荐」。结果开发者 **59% 直接选第一项**，通用用户只有 33%（46% 输入别的答案、21% 弃答）。更值得警惕的是用户模拟器：真人经常跳出菜单（普通用户 34%），而三个 Claude 模型扮演用户时跳出率最高只有 4%——**模拟用户的顺从偏差主要来自从不离开菜单**。所有用 LLM 模拟用户做的 agent 评测（尤其涉及澄清交互的）都需要校准这一点：模拟器不是无偏人类，是过度配合的用户。

## CUA 实时化与记忆保留：两条系统线

CUA 延迟优化本周连出两篇。[SkyCUA](https://arxiv.org/abs/2612.48821) 用快慢双速框架：快策略单次前向直接出点击（thinking slots + 结构化输出头），把慢教师的执行前隐状态蒸馏进快动作槽，困难步骤再路由回慢模型——桌面/网页任务一致降延迟，多数多步基准超过原生推理。与昨天的 EchoCUA 连读，「投机 / 蒸馏 / 路由」三条路线已经成型。

记忆侧，[SAVOR](https://arxiv.org/abs/2612.48925) 把长时程记忆保留形式化为**固定预算下的在线决策**：新记忆要入住必须驱逐旧记忆，而未来需要什么此刻未知。三个基准上最优固定启发式随数据流变化——没有万能保留规则；用轨迹结束后的 hindsight 生成监督训练保留策略，最高关闭 59.4% 的 random-to-oracle 差距。同日 [WriteAlign](https://arxiv.org/abs/2612.48986) 从写入端入手：把 attention write 投影到预测 logit 梯度上给句子打分（免训练、免反传），1500-token 预算下 LongBench 排名第一、TTFT 降 15%。上下文工程正从手写规则走向可训练策略。

## 其他值得关注

- **「How LLMs work」可视化指南**（HN 751 分，今日最高分 AI 帖）：面向非技术读者的直观 LLM 原理长文，适合做团队入门材料
- **Shrooms.md**（HN 403 分）：给 agent 注入「心理状态」的实验性 prompt 集，agent 行为工程的又一个民间实验
- **岁末盘点**：12 月共记录约 73 个模型发布、来自 45 家机构——GPT-6.3 Astra、Claude Opus/Sonnet 5.6、Gemini Helium、DeepSeek-V4.1-Flash、Kimi K3.2 Flash 等；12-30 最新的是 inclusionAI 的 LLaDA3.0-Air-Preview 与 Uni-Merge-Qwen3.5-9B-Embodied。发布节奏与价格波动（上线数周即提价、月级退役）都印证了今年的主题：**模型版本要当依赖来管理**

## 知识库更新

本次更新涉及以下文档：

- **AI Agents / Frontier Trends** (`docs/ai/agents/10-frontier.mdx`): 新增条目 #1040-1047，涵盖 EviMap 独立复测、SkyCUA 双速 CUA、SAVOR+WriteAlign 上下文管理、Meta-Rubrics、Second Look+ProtoGuard 验证层、多 agent 隐状态结构、澄清问题菜单、HN 民间工程双帖

---

*每日更新 AiDIY 技术知识库，追踪 AI Agent、LLM、RAG、MCP 等领域的最新进展。欢迎关注与反馈。*
