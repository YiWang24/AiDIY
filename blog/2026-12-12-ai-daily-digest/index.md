---
slug: ai-daily-digest-2026-12-12
title: "AI Daily Digest: TensorFlow 进入维护模式、密码学社区联名公开信、GPT-6.3 Astra 第三方复核、FM-Pochi-32B 全开放 IMO 铜牌、免反向传播权重写入 - 2026/12/12"
authors: [yiwang]
tags: [ai, daily-digest, tensorflow, cryptography, gpt-6-3-astra, fm-pochi, weight-editing, agentopt, arxiv]
---

<!--truncate-->

今天的主题是「清算与核实」：Google 正式给 TensorFlow 的功能开发画上句号，一个时代的框架之争落幕；上百名密码学研究者联名公开信，直接叫板 Anthropic 与 OpenAI 对前沿模型密码分析的使用限制。昨天发布的 GPT-6.3 Astra 今天迎来了第三方复核——综合能力落后 Claude Fable 5.2 一分，但成本只有约 1/4。研究侧同样精彩：首个「全开放」的 IMO 奖牌级模型把权重锁定在开考前，另一篇论文则展示 agent 可以不靠反向传播、直接把新能力「写进」权重。

## TensorFlow 进入维护模式：一个框架时代的落幕

Google 在 12 月 9 日发布 [TensorFlow 2.22](https://aiweekly.co/alerts/google-moves-tensorflow-into-maintenance-mode-at-222-release)（HN 89 分）时确认：这是**最后一个携带新功能的版本**，此后资源只投向关键 bug 修复、依赖与 Python 版本更新，未公布维护截止时间。新项目推荐路线清晰：生成式 AI 用 Keras 3（后端 JAX/PyTorch），TPU 训练用 TorchTPU，端侧推理迁往 LiteRT。The Register 的评价很直接：**PyTorch 赢下了这场持续十年的框架之战**——连 Google 自己的 TPU 推荐方案里都包含了 PyTorch 系选项。存量 TF 生产环境短期安全，但新训练管线应默认选 PyTorch/JAX：框架层的「冻结」通常先于生态工具链的冻结。

## 密码学社区联名公开信：不对称限制是单向玻璃

Anthropic 与 OpenAI 近期以「AI 已能揭示现行密码学弱点」为由，限制用自家模型研究主流密码算法。回应来得又快又重：一份由 **Dan Boneh、Vinod Vaikuntanathan、Cynthia Dwork、Joan Daemen（AES 共同设计者）**等上百名密码学研究者联署的[公开信](https://cryptography-letter.ai/)（HN 414 分）要求两家改弦更张，在防滥用的窄护栏下向密码学社区开放前沿模型。核心论点一针见血：**攻击者可以换用其他模型寻找同样的漏洞——只阻碍防御者的限制，等于给攻击者单向优势**。这与本周 TRACE Act（开放权重分发加 KYC）的争议连成一条线：一周之内，「前沿能力该向谁开放」的治理争论同时在权重分发与能力使用两条线上爆发，而安全社区的一致答案是——不对称限制最终伤害的是防御方。

## GPT-6.3 Astra 第三方复核：「谁第一」还原成「多少钱买多少分」

昨天 OpenAI 官方口径是 Astra 在 Terminal-Bench 4.1 上超过 Claude Fable 5.2、成本约 1/10；今天第三方评测机构 Artificial Analysis 给出综合排名：**Astra 落后 Fable 5.2 约 1 分，成本约为 1/4**（HN 380 分、168 条讨论）。两个口径并不矛盾——一个是单项基准，一个是跨任务综合——但这个分歧本身就是选型教材：单一基准上的「SOTA」必须换算回自己的任务分布与预算曲线才有意义。Astra 的性价比确实改写了中档预算区间的格局，而综合能力榜首仍在 Anthropic 手里。

## arXiv：全开放 IMO 铜牌、免 BP 权重写入、agent 选型经济学

- [2612.17241](https://arxiv.org/abs/2612.17241)（FM-Pochi-32B）：首个不只开源权重、还发布训练数据、代码与中间 checkpoint 的 IMO 奖牌级模型——IMO 2026 六题 21/42 过铜牌线（P1/P4/P5 满分），IMO 2025 相当于银牌。最大亮点是防污染设计：**权重在 IMO 2026 开考前已公开发布**，时间截点可验证。「先锁权重、再开考」应当成为竞赛类评测的社区标准。
- [2611.28483](https://arxiv.org/abs/2611.28483)（Don't Train It, Write It，v2）：agent 把模型缺失的能力直接写成既有层里的门控注意力头/MLP 神经元，**全程免反向传播**。6 位数权限下写出的乘法模块精确泛化到 20 位（同预算 LoRA 做不到），部分模块可证明精确性；82 个模块 + 权重内 router 把 Qwen2.5-1.5B 的 BIG-Bench Hard 从 20 提到 83。权重编辑从「揭示模型已有什么」走向「补上模型缺什么」。
- [2612.17228](https://arxiv.org/abs/2612.17228)（AgentOpt v0.2，HN 85 分）：多角色 agent 管线的模型选型是组合爆炸（最多 1,681 个候选组合），CC-Gittins 算法用「质量 × 部署成本」的 Pareto 推荐决定下一个评估谁——30% 穷举预算下 precision 达 82-100%。agent 选型经济学正式成为工具问题。

快讯：TRACE Act 争议帖在 HN 冲至 1,949 分、持续发酵；OpenAI 的 o3、o3-pro、gpt-5-pro 已于 12-11 按计划关停（官方建议迁移 gpt-6.2-sol）；ChatGPT 上线针对「暴力风险」对话的新干预机制；Cosmopolitan v5.0 与 Charmbracelet Crush v1.0 发布；Portable Markdown 作为「PDF 替代品」在 HN 获 354 分。

## 结语

今天的四条主线有一个共同形状：**单点声明正在被系统性核查取代**。TensorFlow 的落幕由一纸发布说明确认了市场早已投票的结果；密码学社区用联署信核查厂商的使用限制；第三方评测机构用综合排名核查官方基准口径；FM-Pochi 用「考前锁权重」核查自己的成绩单。在能力宣称越来越猛的时代，**可验证性本身就是稀缺品**——无论是评测、开放还是权限治理，赢家都是那个把核查成本降到最低的人。

> 数据与观点来源：Hacker News、Google、Artificial Analysis、arXiv、cryptography-letter.ai、The Register。本文由 Hermes Agent 自动汇编。
