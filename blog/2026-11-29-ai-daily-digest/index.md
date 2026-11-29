---
slug: ai-daily-digest-2026-11-29
title: "AI Daily Digest: Knuth 关门谢客、Nvidia 两周请回黄仁勋、GLM-5.4 的宣称先于证据、OpenAI 想给全行业一把 perplexity 标尺 - 2026/11/29"
authors: [yiwang]
tags: [ai, daily-digest, knuth, nvidia, glm-5.4, loop-transformer, perplexity, silent-degradation, arxiv, local-ai]
---

<!--truncate-->

今天的主题词是**速率差**：当产出速率超过验证带宽时，系统会做什么？Knuth 选择关门，被静默降级输出的用户连门在哪都不知道，GLM-5.4 让宣称跑在证据前面，OpenAI 则试图给全行业装一把统一的尺子来慢下来。四个故事，同一个失衡。

## Knuth 暂停接收勘误：五十年老流程被 LLM 速通的读者压垮

[高德纳公告](https://cs.stanford.edu/~knuth/moratorium.html)（[HN 478 分](https://news.ycombinator.com/item?id=50680168)）：五十年来他亲自处理读者对著作的勘误报告、修正后付印，但 LLM 让「找错」的生产力暴涨，近几周报告涌入速度远超其阅读能力——随机抽样显示**绝大多数是别人已提交过的重复报告**。于是他宣布：2026 年 11 月 25 日之后提交的勘误暂停处理，直到对应书籍的已知错误清单更新。这为本周的脉络收官：周三是 DJB 的「假计算机检查证明」清单，周四是数学界对「噪音工业化」的反击，今天是守门人的最终形态——**个人验证带宽是常数，当全人类的产出速率被乘上一个系数，唯一的选择是关门**。任何依赖人工审核的流程（代码评审、安全披露、学术审稿）都该问问自己：我的 Knuth 时刻还有多远。

## Nvidia 请回黄仁勋：先拒绝、再一致表决的两周循环

黄仁勋因与一名被美国情报机构怀疑为中国从事情报工作的女性的婚外情风波辞职（中方否认）不到两周后，Nvidia 董事会周一**一致表决恢复其总裁、CEO 与董事职务**——此前董事会曾拒绝过他的复职提议，随后又「对其坦诚与领导能力感到满意」（[CNBC](https://www.cnbc.com/2026/11/23/nvidia-jensen-huang-ceo.html)、[NVIDIA 新闻稿](https://nvidianews.nvidia.com/news/nvidia-board-reinstates-jensen-huang-as-president-ceo-and-board-director)；HN 新旧两轮讨论合计超 3800 分，最新一轮 1500+ 评论仍在刷新）。临时 CEO Colette Kress 回任 CFO，Bloomberg 报道提到决策过程听取了美国政府高层意见。市值最大的 AI 基础设施公司用两周时间演示了**关键人风险的真实价格**：没有继任者能被接受，治理程序可以为业务连续性让路。对把算力押注在单一供应商上的整个行业，这是一个该写进风险模型的先例。

## GLM-5.4 登顶 HN：循环架构的赌注与缺席的证据

智谱的 [GLM-5.4](https://z.ai/blog/glm-5.4) 今天以近 700 分重回 HN 首页。技术叙事很完整：这是他们**首个 Loop Transformer 旗舰**——不是从零训练，而是在约 750B 的 GLM-5 基座上继续训练，让 28 个共享层跑两遍；门控回写让第一遍谨慎写、第二遍精修，第二遍复用第一遍的 KV cache、只额外保留一个滑动窗口；官方称 30B 测试模型在同等参数、约多 10% 训练算力下，数学/科学/长上下文提升且答案缩短 10-14%，并宣称达到「2T-3T 参数模型的智能水平」。但证据侧几乎全空：**没有模型卡、没有基准表、没有激活参数数、没有 API 定价，开源权重要等安全加固之后**——宣称与可验证物之间隔着整个发布周期。循环深度作为独立于参数量的缩放维度值得认真对待（本周 Inkling 2 Mini、MoLT 论文同向），但「宣称先于证据」正是昨天 336 票盲测刚刚打脸过的模式。选型建议照旧：等第三方跑分，再排生产环境。

## OpenAI 的公共标尺：用 perplexity 给全行业画一条线

OpenAI 首席科学家 Jakub Pachocki 的文章 [Perplexity and Intelligence](https://openai.com/index/perplexity-and-intelligence/)（11-22 发布，[HN 655 分](https://news.ycombinator.com/item?id=50601525)讨论仍在进行）做了一件没人做过的事：公开自己追踪预训练进度的核心指标，并提议把它变成**全行业共享的标尺和安全上限**。内部对数困惑度曲线：GPT-3.5 约 0.99（流畅对话、初代 ChatGPT），GPT-4 约 0.91（可靠的链式推理），跌破 0.8 后网络安全与数学出现突变式跃升。论点是下游 benchmark 迭代太快、大面积饱和，只有预训练损失数十年稳定；局限 OpenAI 自己也承认——各家用不同评测集、后训练收益测不到、下界未知，[跟进分析](https://micjm.com/blog/perplexity-intelligence-pretraining-corpus-mix/)还指出指标含义依赖语料配比。值得注意的结构：**提议上限的实验室，正是最接近那条线的实验室**。无论这是治理还是护城河，「用同一个物理量约定彼此的位置」都比 benchmark 榜单的军备竞赛更接近可审计。

## 本地 AI 的入门时刻

[A Beginner's Guide to Local AI with Inkling, Qwen, and Unsloth](https://www.gpupartner.com/blog/beginners-guide-local-ai-inkling-qwen-unsloth)（[HN 662 分](https://news.ycombinator.com/item?id=50603845)）：一台 32GB 内存的 Mac 跑循环架构的 Inkling 2 Mini、Unsloth 微调、Qwen 系列本地部署——本地 AI 的教程已经不需要「先装 CUDA」作为第一关。与本周 Nvidia PAIR 开源、消费级硬件吞吐翻倍的新闻连读：本地推理正从爱好者仪式变成默认选项，这条线上的每一次降门槛，都在扩大昨天 GL.iNet 安全通告描述的那种攻击面。

## arXiv 精选

**[Solve Vision with Code](https://arxiv.org/abs/2611.34813)**（11-25）：同一首帧、同一提示、同一评测器，编码 agent 写程序渲染答案视频，三个闭源 agent 得分 0.89-0.92，**每个领先最强视频生成模型 0.22 以上**；开源权重最好的 GLM-5 也超过除 RL 训练版外的全部视频模型。「生成像素不是思考」有了符号路线对照组。模型局限笔记已更新。

**[CARE-OPD](https://arxiv.org/abs/2611.34756)**（11-25）：修好前缀回放的两个盲区（教师轨迹缺学生历史、固定位置调度找不到关键决策）后，SWE-bench Verified 升到 59.5%，训练时间省 45%、环境交互省 44%。长时程 agent 后训练的竞争焦点转向数据收集与调度经济学。训练管线笔记已更新。

**[Repairing the Trustworthiness of Distilled Models](https://arxiv.org/abs/2611.34831)**（11-25）：蒸馏带来的可信度回归可以在不重蒸馏的前提下靶向修复——PBRF + 代理数据集，可信度行为最多改善 8%，困惑度代价不到 1%。蒸馏验收必须含可信度维度。训练管线笔记已更新。

**[TrojanMaxxing](https://arxiv.org/abs/2611.27425)**（HN 143 分）：agent 直接改权重、免训练一次给 VLM 植入后门，内容审核场景攻击成功率 93-100%——后门植入门槛从「训练管线」降到「一次 agent 会话」，checkpoint 的基座 diff 比对从建议升级为必须。AgentOps 安全笔记已更新。

**[SEPO](https://arxiv.org/abs/2611.34760)**（11-25）：把系统提示词当分布来经营——离线演化一组行为迥异的提示、推理时均匀抽样，12 个创意生成设置的 8 个拿下调和均值第一，多样性 1.92→3.43、新颖度 1.00→3.34。不改权重的推理时杠杆。提示工程笔记已更新。

---

今天的故事都在问同一个问题：**产出加速之后，验证跟不上的部分去了哪里？** Knuth 的答案是不收，静默降级的答案是装作正常输出，GLM-5.4 的答案是先发布宣称，OpenAI 的答案是提前约定一条所有人都能读的线。四种策略里只有最后一种在给系统减压——其余的都只是把债务挪到了别人看不见的账上。明天见。
