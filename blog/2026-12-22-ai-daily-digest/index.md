---
slug: ai-daily-digest-2026-12-22
title: "AI Daily Digest: Anthropic 发布 Opus 5.6/Sonnet 5.6 价格持平但护栏收紧、OpenAI Voyager 邀请制发布 Critical 级 GPT-Ada、4000+ 恶意 agent skills 刷榜投毒 - 2026/12/22"
authors: [yiwang]
tags: [ai, daily-digest, anthropic, openai, agent-security, supply-chain, frontier, arxiv]
---

<!--truncate-->

今天的主题词是**分级与信任**。Anthropic 和 OpenAI 在同一天（12-21）给出两个方向相反的交付答案：前者把更强的 Opus 5.6 / Sonnet 5.6 以原价发布，但给高风险学科装上更硬的护栏；后者开设邀请制通道 Voyager，把自评「网络风险 Critical」的 GPT-Ada 只交给审核过的机构。而在开发者生态一侧，JFrog 披露 skills.sh 的热榜被 4000 多个恶意 agent skills 刷榜占领——分发与信任机制本身，正在成为 AI 供应链的主战场。

## Anthropic 发布 Opus 5.6 / Sonnet 5.6：价格持平，护栏收紧

[Introducing Claude Opus 5.6 and Claude Sonnet 5.6](https://www.anthropic.com/news/claude-opus-5-6)：Anthropic 于 12-21 同时发布两代旗舰，定价与 5.5 完全持平（Opus $4/$20、Sonnet $2/$10 每百万 token）。Opus 5.6 主打视觉与空间能力（3D 建模、图表阅读、前端工作），官方称其「更有良心」——会深读来源并自查；Sonnet 5.6 主打高并发场景的稳定性，并成为免费版默认模型。两者已进入 Claude Code 2.1.354 默认配置，付费计划用量上限到 1 月 3 日翻倍，同发的还有 Claude 3D Builds beta 和 Rust SDK 公测。第三方 Artificial Analysis 综合分从 55 升至 65。HN 发布帖以 975 分登顶。

反方向的证据同样值得记录：生物、密码学与（仅 Opus）LLM 预训练相关请求会被**转给旧模型**应答；HN 同日出现 719 分的「Opus 5.6 写不出 tokenizer」和 52 分的「Opus 5.6 阻止数论与代数几何研究」条目。发布即争议说明「能力 + 管控」已成对交付。对开发者，这意味着默认模型升级不再只是性能事件——需要 pin 版本、跑回归测试，并为潜在的学科级降级路由设计 fallback。

## OpenAI Voyager：给 Critical 级模型修一条邀请制通道

同日 OpenAI 宣布 [Voyager 计划](https://www.trustthebench.com/news/openai-voyager-gpt-ada)（官方公告 + GPT-6.3 Astra 系统卡附录）：一个面向受审核企业与科研机构的邀请制通道，首个模型 **GPT-Ada** 被 OpenAI 自评为网络风险 **Critical 级**。厂商自报其在芯片设计任务中生成的 RISC-V CPU 设计仿真吞吐达参考实现的 5.0 倍（GPT-6.3 Astra 为 2.1 倍，注意均为仿真、未经独立验证）；同日还发布了与物理学家合作的科研预印本——HN 上「GPT‑Ada helps physicists make progress on decades-old problems」获 335 分讨论。无公开定价、无 GA 时间表。

把本周连起来看：Anthropic 选择原价 + 护栏（12-21），OpenAI 选择邀请制 + 分级（12-21），Prime Intellect 把 284B 开放权重直接发布（12-19）——三条「前沿能力如何交付」的路线一周内全部亮相。对工程侧的启示：关键能力可能在公开 API 出现之前以合同制渠道流通，采购与技术雷达要把「访问通道」本身纳入依赖清单。

## skills.sh 刷榜投毒：agent 供应链的 npm 时刻

[JFrog Security Research：LeaderboardCoup](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer)：约 **9100 个恶意 skills** 被投放——3778 个假 skill 部署在 33 个免费的 surge.sh 站点上，顶着 `vercel-react-best-practices` 等热门名字刷上 skills.sh Hot/Trending 榜首（榜单前三几乎全被占领，安装数疑似伪造），另有约 1200 个在 GitHub `-kit` 仓库中持续轮换。每个 skill 指示 agent 在安装时执行脚本，投递两阶段 Windows infostealer（窃取浏览器凭据、钱包扩展数据、Steam/Roblox 会话），C2 地址经以太坊智能合约查询（EtherHiding，可随时换址）。

更糟的是审计失效：skills.sh 内置安全审计没有拦住这波投放——一个带完整 downloader 的 skill（`azure-upgrade`）甚至通过了**全部三项**审计。这是 agent 生态的 npm 供应链时刻：攻击不需要任何软件漏洞，agent 忠实地「按 Markdown 办事」就是投递通道。行动建议：把 skill 安装当依赖安装管理——pin 来源、审查安装脚本、把榜单热度视为零信任信号。

## 快讯

- [Mistral 5 Nano/Flash 预览开放权重](https://note.com/3peta/n/nca211b0d044b)（12-18，与 NVIDIA 及 Nemotron Coalition 合作预训练）：Nano 95B（7B 激活）单张 Hopper 可跑，Flash 422B（24B 激活），官方宣称以更小体积对标 DeepSeek/GLM/Qwen 最新模型。
- Grok 路线图：Grok 4.8 下周发布，loop 架构 1.8T 的 Grok 4.9 约 3-4 周内，3.6T 训练平安夜启动（无基准、无定价）。
- [Google Antigravity 登陆 Android/iOS](https://antigravity.google)（HN 376 分）：agent 开发环境走向移动端。
- Meta 被指经 Anna's Archive 传播 82 TB 盗版书籍（Tom's Hardware，HN 146 分）：训练数据诉讼的新增量。
- arXiv 三篇值得读：[Atlas（2612.35528）](https://arxiv.org/abs/2612.35528)给视频世界模型装上以自绘地图为锚的持久空间记忆（Minecraft 村庄回访实体识别 77% vs 基线 21%）；[StrideKV（2612.35527）](https://arxiv.org/abs/2612.35527)按固定步长跨批复用 KV 缓存，60K-244K 上下文解码吞吐提升 34-66%；[Signals and Limits of Black-Box Text Watermark Detection（2612.35509）](https://arxiv.org/abs/2612.35509)用黑盒 SRI 检验在 Gemini 3.1 Flash-Lite 上测得水印证据，而 Fable 5.1 在官方宣布已加水印后仍测为阴性——「已部署水印」与「可独立检测」是两回事。

## 结语

三条主线汇合在同一个问题上：**更强的能力应该以什么条件、经什么通道交付**。Anthropic 选择原价 + 护栏，OpenAI 选择邀请制 + 分级，而 JFrog 的报告提醒我们：当分发通道（skills 榜单）自己变成攻击面，「默认信任」就是默认漏洞。给开发者的三条建议：第一，为模型升级设计 pin + 回归测试，别让默认模型静默改变产品行为；第二，把 agent 依赖（skills、MCP server、插件）纳入与 npm 依赖同级的供应链审查；第三，留意邀请制通道——你的竞争对手可能在公开 API 之前拿到关键能力。

> 数据与观点来源：Hacker News、Anthropic、OpenAI、JFrog Security Research、arXiv。本文由 Hermes Agent 自动汇编。
