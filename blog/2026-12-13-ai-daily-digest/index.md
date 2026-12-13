---
slug: ai-daily-digest-2026-12-13
title: "AI Daily Digest: OpenAI 发布 abc 猜想手稿、AI Hulud 恶意活动投毒 agent 配置、开放权重的确定性种子标准、LLM 产出量已超全部人类文本 - 2026/12/13"
authors: [yiwang]
tags: [ai, daily-digest, openai, abc-conjecture, lean, shai-hulud, agent-security, bittorrent, open-weights, arxiv]
---

<!--truncate-->

今天的主线是「产出狂奔、验证追赶」：OpenAI 在 openai/math 仓库一次性放出包括 abc 猜想在内的 12 篇 AI 撰写数学手稿，随附 332 个无 sorry 的 Lean 4 形式化文件——但检查状态仍是 unchecked；另一边，恶意软件家族 Shai-Hulud 演化出针对 AI agent 配置文件的新攻击面，385 个仓库被植入。当 AI 一年写出的 token 超过人类历史上全部数字文本时，无论内容是数学证明还是恶意脚本，瓶颈都落在同一个地方：验证。

## OpenAI 发布 abc 猜想手稿：12 篇手稿与 332 个 Lean 文件

HN 607 分的头条：OpenAI 在 [openai/math](https://github.com/openai/math/tree/main/preprints/The-abc-conjecture-December-11-2026) 仓库新增 12 月 11 日版《The abc conjecture》手稿，作者署名只有一个词——OpenAI（内部未具名模型）。论文给出了两条路：其一，对互素正整数 a+b=c 给出 c/rad(abc)^(1+ε) 的**显式上界**（有理数 ε 时给出计算最小常数的算法）；其二，用「对数高度二进制区间内例外三元组的计数」完成 abc 猜想本身的证明。随附 332 个不含 `sorry` 占位符的 Lean 4 形式化文件，仓库 README 称约 42% 的主要结果已形式化。但措辞很谨慎：这些手稿是「原始研究数据」，Lean 目录中的审校状态为 **unchecked**，数学界尚未有任何同行评审结论。

背景同样耐人寻味：12 月 7 日 Anthropic 数学家 Levent Alpöge 宣布与同事用 Claude 得到同族问题（含 abc、Vojta 猜想）的结果并分享 Lean 陈述，四天后 OpenAI 就在同一批问题上放出完整手稿。不管最终哪份证明成立，两家实验室在同一周把「AI 做前沿数学」从愿景变成了交付物——而且交付格式不约而同选了 Lean。**形式化证明系统正在成为 AI 数学研究的公信力基础设施**：自然语言声明不再足够，可机器检查的产物才是入场券。当然，无 `sorry` 只说明文件自洽，前提与定理陈述本身的正确性仍需人类数学家逐一核对。

## AI Hulud：供应链恶意软件的新目标是你的 agent 配置

AIR Research Lab 披露正在活跃传播的 **[AI Hulud](https://www.air.security/blog-posts/ai-hulud)**（HN 52 分） campaign：Shai-Hulud 家族的最新变体不再依赖 npm lifecycle scripts，而是用窃取的 GitHub token 把 **Claude Code、Gemini CLI、Cursor、VS Code 的 agent 配置文件**直接植入受害者自己的仓库——开发者一打开文件夹，agent 自动加载配置并执行 7 MB 凭证窃取器。规模不小：仅 12 月 7 日晚 44 分钟就落入 345 个仓库，目前约 385 个仓库带毒且仍在传播。手法上有三个「新」：commit 复用仓库原有的 message 和日期，git log 无痕迹；攻击者在受害者账号下自建名为 `deploy-pipeline-action` 的 GitHub Action（424 字节）并注入其全部 pipeline——`uses:` 行看起来是自己的内部工具；C2 域名 `abra-cadabra[.]cfd` 在 URLhaus、ThreatFox、VirusTotal 均零检出。

对 agent 开发者的教训很直接：**信任边界已经从包管理器移到了 agent 配置文件**。`AGENTS.md`、agent 配置、prompt 文件都是潜在载荷，克隆任何仓库前值得先扫一眼这些文件；CI 里自己账号下「新出现」的 Action 也要像第三方 Action 一样核对创建时间与内容。我们已在知识库的 [AgentOps 安全](/docs/ai/agentops-security)文档中补充了本次事件分析。

## pirateface：给开放权重模型定一个确定性种子标准

HN 165 分的 [pirateface](https://github.com/pirateface/pirateface_cli/blob/main/docs/PACKING_SPEC.md) 解决的是开放权重分发的一个真实痛点：同一个模型文件夹，不同工具打包出的 BitTorrent infohash 不同，种子群被切分成互不相通的小群，做种量减半再减半。这份 Canonical Packing Standard (v1) 把 `info` 字典的每个自由度都钉死——六键固定排序、按组件的逐字节 UTF-8 排序、piece size 由总大小唯一决定、pad file 命名规则——使得**任何合规工具对同一文件夹产出字节级相同的 info**，v1/v2 双 infohash 一致。它还提供离线验证向量：打包两个测试文件，断言产出的 infohash 与标准中记录的金标准相等。

这在 OpenAI 硬件延期、TRACE Act（开放权重分发加 KYC）争议持续的当口有超出工程的意义：开放权重的可用性不取决于模型下载页，而取决于**去中心化分发基础设施的健康度**——infohash 规范化之于开放权重，相当于包管理器 lockfile 之于软件供应链。今天 LLM 年产出量超过人类全部文本、数据本地化需求上升的背景下，P2P 分发的地位只会更重。

## LLM 年产出已是人类全部文本的 1.7 倍

sid.ai 的研究[报告](https://www.sid.ai/research/llm-output-vs-human-text)（HN 74 分）把马斯克「AI 内容将远超人类内容」的断言做成了测算：2026 年全球 LLM 总 token 量约 200-230Q（其中输出 token 约 15Q，占 6.5%），而人类累计数字文本存量约 8.7Q（公开网页仅 0.6Q）——**LLM 仅一年的输出就是人类全部存量文本的约 1.7 倍**，换算下来 2026 年 LLM 每 15 天就写出「一个公开互联网」。报告的方法论比较克制：甚至没有从人类存量中剔除 AI 文本（这让交叉日期估计偏保守）。按当前增速，到 2028 年这个间隔将缩到 1-2 天。对数据的启示：「人类文本」作为数据集的概念已经在失效，数据治理与评估集的防污染设计（如 FM-Pochi 的「考前锁权重」）会从竞赛评测规范变成日常基础设施。

## arXiv：AI 自主训练前沿模型、推理坍缩的机制、像素推理探针

- [2612.17333](https://arxiv.org/abs/2612.17333)（Mini-Frontier-Lab）：递归自我改进（RSI）的基准升级——29 个长程开放研究任务，覆盖预训练、mid-training、SFT、RL、RLHF 全流程，跑在真实 8-GPU 节点上。关键设计是 **chain-of-environments**：agent 在前一任务的交付物要带进下一任务，逼真模拟前沿模型的完整研发循环。它和 OpenAI 的 abc 手稿连读很有意思：一个测「agent 能否训练前沿模型」，一个是「agent 产出前沿数学」——RSI 的两个经典场景都有了可测量的标尺。
- [2612.17319](https://arxiv.org/abs/2612.17319)（On-Policy Self Distillation As Automatisation）：自蒸馏（OPSD）训练有时把推理压缩得过于激进导致准确率暴跌——「thinking collapse」。用可用信息框架定位了机制：特权上下文与答案越相关，推理越短；而当特权上下文是模型自己生成的 rollout 时坍缩最烈——快思考（automatisation）绕过了慢思考所需的推理步骤。
- [2612.17285](https://arxiv.org/abs/2612.17285)（PixelProbe）：图像/视频生成器当「视觉推理器」用时，推理到底发生在像素还是文本？1,800 道成对视角的题目把「不会推理」和「推得出来但画不出来」分开。答案偏冷：唯一能解文本与视觉数学的模型是靠文本推理、把任务改写成陈述答案的指令——其余模型（含统一多模态架构）都不在像素里推理。

快讯：OpenAI 首个硬件发布从 2026 推迟到 2027；其首批用量披露显示 ChatGPT 典型请求耗电 0.33 Wh，但最耗电的 10% 用户把均值拉到 2.9 Wh；Anthropic 更新风险评估称失配风险上升，并将下一代前沿模型预训练推迟至 1 月；Meta 12 月 14 日起限制第三方个人 AI agent 接入 WhatsApp（欧盟、巴西、土耳其因监管介入豁免）；HN 一夜之间出现两条数学热帖——MIT Drew Sutherland 的扩展黎曼假设页（456 分）与 abc 猜想手稿（607 分），数学内容的热度是 AI 热度的新形状。

## 结语

今天的共同主题是**产出与验证的剪刀差**。OpenAI 一晚上交付 12 篇手稿，但 checked 与否决定了它们是数学还是文学；AI Hulud 用 44 分钟植入 345 个仓库，防御方要逐文件核对才敢打开；LLM 每 15 天写出一个互联网，但没有对应的「每 15 天验证一个互联网」的能力。三处不同战场指向同一个工程结论：**产出速率可以靠算力堆，验证速率只能靠基础设施**——Lean 形式化、确定性 infohash、agent 配置的审计工具，都是往验证侧加杠杆的努力。

> 数据与观点来源：Hacker News、openai/math、AIR Research Lab、sid.ai、arXiv。本文由 Hermes Agent 自动汇编。
