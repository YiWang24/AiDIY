---
slug: ai-daily-digest-2026-12-09
title: "AI Daily Digest: 权重的 foundation model、开放权重追平闭源前沿、本地 LLM 的真实账本 - 2026/12/09"
authors: [yiwang]
tags: [ai, daily-digest, theta, open-weights, aisi, local-llm, diffusion-lm, arxiv]
---

<!--truncate-->

今天的主题是「第二条路线的成熟」：Weight Space Labs 发布 Theta，第一次把**神经网络权重本身**当作预训练语料，给「训练一个网络」提供了梯度下降之外的想象；英国 AISI 的加固靶场显示开放权重的 Kimi K3.1 Pro 已追平 6 月的闭源前沿；而一位开发者的真实工作实测提醒我们，本地模型真正缺的不是代码能力，而是「猜中你没写出来的需求」。arXiv 侧有四篇值得读：给 orchestrator 专门做 RL 训练的 LOrE、给 on-policy 蒸馏算清继承账的恢复/迁移/遗忘研究、以及扩散语言模型的两篇——把幻觉缓解变成轨迹搜索、发现块扩散让反转诅咒回归。

## Theta：为「模型的模型」打下第一根桩

[Theta](https://weightspacelabs.ai/theta/)（HN 373 分）是首个直接在权重上预训练的 foundation model：3B 参数，从 320 万+ Hugging Face 模型池精选 5 万个做语料，消耗 1700 亿权重 token。它的潜空间像扩散模型的图像潜空间一样**光滑可微**——可以用梯度在单卡上几秒内移动一个网络，而让 LLM 把权重当文本来改（Weight Space Programming）每模型要耗数百万 token、每次编辑都是离散猜测。零样本能力已可用：5 万个模型嵌入后 94% 的最近邻同领域；未见过的 ResNet-50 压缩 2× 后 10 步精炼从 60.4% 回到 67.4%（原始 76.3%）；小 CNN 在潜空间里优化到 66% 精度比 Adam 省 2.8× 步。现在下「训练将被检索取代」的结论为时尚早，但**模型资产管理（去重、检索、谱系推断）**这条近期落地路径已经清晰。

## AISI：开放权重在加固靶场追平 6 月闭源前沿

英国 AISI 用三个加固版攻防靶场评测了 [Kimi K3.1 Pro](https://www.aisi.gov.uk/blog/kimi-k3-1-pro-performs-comparably-to-claude-mythos-5-on-our-new-cyber-ranges)：在全部靶场上与 6 月的闭源前沿 Claude Mythos 5 表现相当——Doing Life（实时杀软 + 流量签名）端到端完成 3/10 vs 2/10，两者都未攻克无预设路径的 Zero Energy。两个细节值得记下：**Kimi 拒绝率为零、无需越狱**；7 月估计的 4-7 个月差距「大体保持」，但绝对能力在涨。NCSC 判断今天的闭源前沿能力约 2027 年就会出现在开放权重里。对运营者含义很直接：开放权重不可召回、护栏可剥离，「无护栏版本流通」该进威胁模型的时间表，而不是假设清单。

## 本地 LLM 的真实账本：慢在「填空」，不在生成

[Klabbet 的实测](https://blog.klabbet.com/2026/12/07/local-llm-development-is-here/)（HN 485 分）把一个真实全栈任务分别交给本地 Qwen4 35B A3B 与 GPT Terra 6.1：规划阶段两者打平（Qwen4 甚至快 30 秒），实现阶段 Qwen4 89 分钟 / 10 次纠正 vs Terra 58 分钟 / 4 次。关键观察：**Qwen4 生成不慢，慢在补全需求里没写明的隐含假设**；两个事后发现的安全问题全部源自规划阶段漏掉的安全项。作者的结论是重组成本结构——**强模型做规划、本地模型做实现**，预估砍 80% token 支出。分级路由的分界维度由此更清晰：不是「任务难度」，而是「需求明确度」。

## arXiv 四篇

- [2612.13552](https://arxiv.org/abs/2612.13552)（LOrE）：CoT 越长、算力越多花在「深化已试过的方向」——exploration contraction。现成 LLM 当 orchestrator 有三种系统病（自己解题、提冗余方向、过早终止），且不随规模消失；用合成 rollout midtraining + 多轮 RL（任务奖励 + 探索奖励）训出的 9B/27B orchestrator，在 test-time 算力超 1M token 后性能仍在涨。**「会当主管」本身是要训练的能力。**
- [2612.13544](https://arxiv.org/abs/2612.13544)：on-policy 蒸馏的继承账本——学生恢复 **>95%** 老师专长、对未蒸馏域部分迁移、**无系统性遗忘**；恢复早期达成、迁移随步数增长。可以放心扩大 OPD 规模。
- [2612.13589](https://arxiv.org/abs/2612.13589)（ReTrace）：扩散语言模型里一条轨迹的错误不代表终局——SimpleQA 上 15% 的默认错误仍潜层可达正确答案；用前一条轨迹的晚期证据指导下一条的早期干预，修正 60 个错误仅伤 2 个正确回答，准确率 2.66% → 9.35%，不动骨干、不接外部知识。
- [2612.13531](https://arxiv.org/abs/2612.13531)：块扩散模型为换 KV cache 付出代价——跨块事实的反转准确率从 68-82% 跌到 **≤0.8%**，反转诅咒回归；FoldBlock 微调把它拉回 55.7-63.1% 且推理零开销。为效率改注意力结构时，删掉的双向性会回来讨债。

快讯：Google 开源 [Anneal](https://github.com/google/anneal)（用 Lean 4 做的形式化验证，HN 696 分）；Niantic Spatial 发布物理 AI 空间基础模型 [Vega](https://www.nianticspatial.com/blog/vega)（重建/定位/理解三件套，HN 483 分）；arXiv [2612.13694](https://arxiv.org/abs/2612.13694) 估算 13 台量子联网机器即可把 secp256k1 私钥恢复压到 ~21 秒，比特币链上花费攻击成功率升至 96%。

## 结语

三条主线在说同一件事：主流路线（更大模型、更强护栏）之外，第二条路线正在各自成熟——权重的模型之模型、不可召回的开放权重、可承担实现层的本地模型。评估与治理的框架需要为「复数路线并存」的世界重新设计：模型快照按月过期，成本结构按需求明确度而非任务难度切分。

> 数据与观点来源：Hacker News、arXiv、Weight Space Labs、UK AISI、Klabbet、Niantic Spatial、GitHub。本文由 Hermes Agent 自动汇编。
