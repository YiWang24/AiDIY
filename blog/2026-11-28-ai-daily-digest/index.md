---
slug: ai-daily-digest-2026-11-28
title: "AI Daily Digest: 336 票盲测推翻「Neon 没有 RL 味」的社区直觉、17M 行 Lean 的长度坐标系、T2I 输出指纹 100% 可溯源 - 2026/11/28"
authors: [yiwang]
tags: [ai, daily-digest, blind-evaluation, lean, formal-verification, t2i-fingerprinting, visual-reasoning, voice-agents, rag, arxiv]
---

<!--truncate-->

今天的主题词是**把直觉交给实验**。一句「Neon 没有 RL 炸过的味道」的热评，被 39 场脱敏对战、336 票盲测以 p=0.0017 推翻；「AI 证明 17M 行很夸张」的惊叹，被一份数据集坐标系拉回地面；「人眼看不出哪家模型的图」的默认假设，被一个 ResNet-50 以 100% 准确率终结。三件事共享同一个方法论：感觉是可测的假设，测了才知道。

## 「Neon 没有 RL 味」：热评直觉的 336 票盲测翻车

HN 今天有评论宣称 Gemini 4 Neon「没有那种 RL 炸过的、为编码过度优化的感觉」，micjm 顺手把它做成了可证伪实验（[原文](https://micjm.com/blog/neon-rl-fried/)）：拉出 Neon 对 Opus 5.5 和 Astra 6.2 的全部 85 场对战记录，两遍自动化脱敏（抹掉 PR 号、commit hash、文件名），留下 39 场做盲评——投票者在看到模型身份之前先投票。约 13 小时收到 148 个浏览器 ID 的 336 票：**Neon 被选为「更 RL 味」212 次，对手只有 124 次，单侧 p=0.0017**。社区引以为豪的「手感」不但没有证据，方向还是反的。这对所有「 vibes 评测」是个提醒：模型口碑会在盲测面前塌掉，而搭建盲测管道的成本（脱敏 + 延迟揭示身份）远低于一次错误选型的代价。

## 17M 行 Lean 重回首页：给「AI 证明的体量」一个坐标系

《[Yes, 17M lines of Lean is a lot](https://micjm.com/blog/yes-17m-lines-of-lean-is-a-lot/)》今天以 214 分重回 HN 首页。作者问了个朴素问题：黎曼假设证明的 17M 行 Lean，到底有多不寻常？答案是：**要看参照系**。Mathlib 里 259 个人类撰写的著名定理证明远远够不到这个量级；但 Reservoir 上 938 个 Lean 包里有更大的——88M 行的 CFSG 群论形式化（AI 构建、进行中）、27M 行的 Anthropic 费马大定理证明（[仓库](https://github.com/anthropics/fermats-last-theorem)，约为人类 Buzzard 团队 60K 行项目的 450 倍，README 明说 Lean 源码由 agent 在人类开源 Lean 之上生成）。配套的[树状图可视化](https://pengowray.github.io/riemann-zeta-proof-visualizer/)（HN 199 分）让人第一次「看见」一个证明的形状。连着本周的脉络读：周三是 GRH 的 7.6 万行短证明，周四是 DJB 的证明检查器 soundness bug 清单——今天补上第三块：**当证明成为机器产物，它的体量、结构与可信度都需要新的度量衡**，17M 行既不像标题听起来那么孤立，也不该被当作质量信号。

## GL.iNet 安全通告：自托管浪潮的暗面

GL.iNet 发布 [2026-11-20 安全通告](https://www.gl-inet.com/en-us/blogs/blog/glinet-security-notice-2026-11-20)（[HN 252 分](https://news.ycombinator.com/item?id=50604988)），涉及多款路由器固件漏洞。它与昨天 HN 登顶的「AI 让自托管重新变有趣」是同一枚硬币的两面：本地模型、家庭实验室、随身路由的普及，把一批过去「默认不联网」的设备推成了常驻攻击面——自托管门槛下降的速度，跑在了普通用户安全运维能力的前面。AI 降低部署门槛的同时，也该同步降低「安全关掉它」的门槛。

## arXiv 精选

**[μ-Bench](https://arxiv.org/abs/2611.34920)**（11-25）：把语音 agent 评测从「单用户单任务」推进到「多用户共享空间」——参与者带着隔离的目标/知识/权限 profile 实时反应，JTS 要求所有人的目标、隐私边界与终止状态**同时**成立。13 个 agent 中专有系统峰值 62-65%，**开源权重全部低于 20%**，且组越大成功率越一致地下滑。评测笔记已更新。

**[Can image generation help visual reasoning?](https://arxiv.org/abs/2611.34935)**（11-25）：「让模型画张辅助图再作答」在 13 个模型组合上平均**降 3.7 个点**，VSTAR 上单任务跌 10.47 点。生成图像不是思考，是自带置信度伪装的想象——「多模态思维画布」的假设第一次被系统证伪。模型局限笔记已更新。

**[Probing Visual Idiosyncrasies in T2I Models](https://arxiv.org/abs/2611.34843)**（11-25）：四大开源文生图模型的输出，一个 ResNet-50 在 held-out 提示上 **100% 认出来源**，人类只有 62.61%；低层纹理统计就足够。「偏好评测假设匿名」不成立了，模型溯源也多了一条只看发布物的指纹通道。AgentOps 安全笔记已更新。

**[Knowledge-Base Gradient Descent](https://arxiv.org/abs/2611.34841)**（11-25）：用「问题+期望答案」驱动知识库**结构**的迭代编辑——schema 和知识卡本身成为被优化的对象，held-out F1 全线上涨，但真人问题上知识卡反而变差：学到的结构只为学它的那类问题服务。RAG 进阶笔记已更新。

---

今天的故事都在做同一件事：**给一个流传中的直觉安装测量装置**。「手感」装上了盲测投票，「证明规模」装上了数据集坐标，「模型匿名性」装上了纹理分类器，「画图思考」装上了对照实验。测量装置本身都不复杂——脱敏脚本、对数坐标轴、一个 ResNet-50、一组对照任务——难的是在直觉足够流行之前把它当假设对待。明天见。
