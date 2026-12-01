---
slug: ai-daily-digest-2026-12-01
title: "AI Daily Digest: Amazon Ergo 开放权重入场、Prompt Cache TTL 悬崖与端侧 177B 流式推理 - 2026/12/01"
authors: [yiwang]
tags: [ai, daily-digest, open-weights, inference-economics, agents, arxiv]
---

<!--truncate-->

今天的主题是「开放权重」与「推理经济学」：Amazon 在 re:Invent 发布开放权重模型 Ergo，Cloudflare 把抽取模型 Clairic 开放权重；Requesty 用 30 天账单数据揭示了 prompt cache TTL 的隐藏成本，一家 AI 客服公司则在最忙的一周被 Anthropic 无预警停用。arXiv 方面，Muon 优化器终于有了复杂度理论解释，Millie 2 把 177B 模型流式跑进了 12GB 手机。

## 产业动态：开放权重的两连发

### Amazon 发布 Ergo：芯片与模型协同设计的开放权重 agent 模型

Amazon 在 re:Invent 发布 [Ergo](https://www.aboutamazon.com/amazon-ergo)（[HN 186 分](https://news.ycombinator.com/)），这是 Peter DeSantis 去年底重组后的 AI 团队的第一个 major release。三个值得注意的点：

1. **开放权重 + 商用免费**：Ergo Open Weight License 允许组织运行、微调、修改和再分发，可嵌入商业产品，无许可费
2. **芯片协同设计压成本**：Bedrock 上跑 400+ 输出 token/s，搭配 Trainium3SR（SRAM 加速输出生成）达 **2,200 token/s（约 5.5 倍）**；定价 **$1/百万 token**，缓存输入 $0.03，Bedrock 侧零数据保留
3. **自我定位很清醒**：Amazon 称其超过所有被测开放权重模型、胜过 OpenAI/Anthropic 上一代闭源模型，但承认落后于两者最新一代；对比 Kimi K3.1 Pro 快 50%、成本低 10%

思路是「芯片与模型共同开发是压成本提速度的关键」——开放权重是 AWS 把客户锁在自家硅片上的新方式。云厂商从「卖算力」转向「送模型、卖推理」，竞争维度又变了。

### Cloudflare Clairic 开放权重：抽取任务专用模型

[Clairic 与 9B 的 Clairic-flash 开放权重](https://blog.cloudflare.com/open-clairic/)（HN 280 分）。新架构用**并行槽位自回归生成**替代单次前向——每个抽取字段自己自回归补全、各自停止，所有字段在 serving batch 里并行推进；置信度分数、字符 span、概率随每个请求返回。自托管响应 p50/p95 低于 1 秒。通用 LLM 的 prompt 工程正在被「小而专、输出可验证」的专用模型逐项替代，抽取是最新一个品类。

## 工程实践：推理经济学与平台风险

### Prompt cache 的 TTL 悬崖

[Requesty 分析](https://www.requesty.ai/blog/claude-5-minute-prompt-cache)了 30 天 coding-agent 流量：Claude 账单的 **23.1%** 花在重建开发者离开时过期的缓存，GPT 仅 **9.3%**。关键发现：两家每 token 乘数完全相同（读 0.05x、写 1.25x），差异全在默认 TTL——Claude 5 分钟 vs GPT 30 分钟。5–30 分钟的暂停窗口里 Claude 丢 15.2% 账单、GPT 仅 0.8%；8 分钟的咖啡就能把 $0.04 的缓存读变成 $1.05 的全量重写。陷阱：中途切换 1 小时 TTL 会全量重写；对策：keep-alive ping（max_tokens=0）净省 8–9%。**同样的单价表，缓存策略决定 agent 的真实价格**——TTL 是选型时最容易被忽略的隐藏变量。

### 被误判为「蒸馏」的代价

AI 客服公司 Konvo 在 Black Friday 后最忙的一周被[暂停](https://weli.dev/blog/anthropic-suspended-us-in-the-most-critical-time-of-the-year/) claude-opus-5-5 访问（HN 354 分）：Trust & Safety 认为其流量「疑似蒸馏」，实为发布前回归测试——脚本化对话反复运行、模型评分，这是所有 LLM 团队的标准实践。申诉后一周无回音，然后模型直接停用。业务没断的原因只有一条：**每次调用都有异家族 fallback**（GPT 自动接管）。启示很直接：评估流量是自动化风控的误报重灾区（独立 key + 主动报备）；模型供应商是无合同保护的单点，多模型路由已是生存必需而非成本优化。

## arXiv 前沿

### Muon 为什么赢：复杂度理论首次给出定量分离

[arXiv:2611.41906](https://arxiv.org/abs/2611.41906) 把优化框架对齐到神经网络的矩阵结构（算子范数 + 核范数驻点），证明 SGD/SGDM 在确定性项吃 Θ(m)、随机项吃 Θ(m·χ(Σ)) 的维度惩罚，而 Muon 无显式维度因子——可证加速 **Θ(m) 到 Θ(m²)**。实验验证了条件性：LLM 层（至 7B）梯度噪声高度谱集中、Muon 大幅加速；CNN 层接近各向同性、差距消失。Muon 不是普遍更优的「新 SGD」，而是特定几何条件下的正确算法——迁移前先看噪声谱结构。

### Millie 2：177B 模型流式跑进 12GB 手机

[arXiv:2611.41874](https://arxiv.org/abs/2611.41874)：百万 token 上下文下，压缩权重 + 注意力数据共占 69.5GB，远超 iPhone 18 Pro 的 12GB RAM。解法是把推理变成**存储层级间的流式问题**：权重侧预测每层将用到的专家并偏向已驻留内存者；注意力侧用 RBA 给 KV 已在内存的 block 加权、缺失 block 后台预取。iPhone 上短上下文 14.1 tok/s、百万 token 问答 9.9 tok/s，并在手机端跑通了浏览器与 Android agent。端侧大模型的瓶颈正从「权重放不放得下」转向「KV 与权重一起流动」——越来越像操作系统的换页设计。

### EnvOpt：agent 自我改进的闭环卡在「环境」

[arXiv:2611.41901](https://arxiv.org/abs/2611.41901) 研究工具使用 agent 的递归自我改进（RSI）：数据是可执行环境，强 agent 也常丢失「行为 → 训练意图 → 可执行实现 → 学习效果」的链路。EnvOpt 用可追溯行为图谱、迭代式环境构造、目标条件化上下文精炼把环境生成变成闭环，在 τ²-Bench、BFCL-v4、AppWorld 上显著提升，朴素 RSI 基线无一致趋势。agentic RL 的瓶颈正从算法移向数据工程，**环境本身是被管理的资产**。

### SelfGuard：只用良性数据训练越狱检测

[arXiv:2611.41910](https://arxiv.org/abs/2611.41910) 把多模态越狱检测重构为自监督偏差建模：只学「正常多模态规律」，用受控变换合成三类伪有害偏差（跨模态不一致、格式操纵、毒性），多任务自监督学习互补的偏差统计。定义「正常」比枚举「异常」更可扩展——攻击会演化，良性规律相对稳定。

## 结语

今天两条线交汇：**开放权重从「中国实验室的专利」变成云巨头的获客手段**（Ergo、Clairic 同日开放），而**推理经济学成为新的竞争维度**（TTL、缓存、芯片协同设计）。对构建者的启示不变但更紧迫——多模型路由、缓存策略审计、供应商风险预案，这三件事该进每个 LLM 应用的上线检查单。

> 来源：[Amazon Ergo](https://www.aboutamazon.com/amazon-ergo) | [Cloudflare Clairic](https://blog.cloudflare.com/open-clairic/) | [Requesty](https://www.requesty.ai/blog/claude-5-minute-prompt-cache) | [weli.dev](https://weli.dev/blog/anthropic-suspended-us-in-the-most-critical-time-of-the-year/) | arXiv 2611.41906 / 2611.41874 / 2611.41901 / 2611.41910
