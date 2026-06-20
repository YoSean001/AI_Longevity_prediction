# 从 Stanford STORM 到「长寿研究 AI 科学家」

> 目标：调研 Stanford 的 STORM 系统，并设计如何把 Claude 改造成一个能自主开展
> **衰老 / 长寿预测（AI Longevity Prediction）** 研究的「AI 科学家」。
>
> 本文档分三部分：
> 1. STORM / Co-STORM 是什么、怎么工作（原理调研）
> 2. 「AI 科学家」自主科研范式（Sakana AI Scientist 等）
> 3. **本项目落地方案**：用 Claude + 本仓库可用工具搭一个长寿研究 AI 科学家

---

## 1. Stanford STORM 调研

**STORM** = **S**ynthesis of **T**opic **O**utlines through **R**etrieval and **M**ulti-perspective question asking。
由 Stanford OVAL 实验室开发，是一个 **LLM 驱动的知识整理（knowledge curation）系统**：给定一个主题，它会自动联网检索、整理，并产出一篇**带引用的、维基百科式的长文报告**。

它的核心洞见是：写好长文，难点不在「写」，而在**写之前的预研（pre-writing）**——研究主题、从多视角提问、搭好提纲。

### 1.1 四个核心模块（STORM 流水线）

| 模块 | 作用 |
|------|------|
| **Knowledge Curation（知识整理）** | 联网检索，多视角收集主题信息 |
| **Outline Generation（提纲生成）** | 把收集到的信息组织成分层提纲 |
| **Article Generation（正文生成）** | 按提纲填充内容，逐句挂引用 |
| **Article Polishing（润色）** | 去重、补全导语、统一行文 |

整体分两个阶段：**预写阶段**（检索 + 提纲）→ **写作阶段**（成文 + 引用 + 润色）。

### 1.2 关键技巧：多视角提问（Multi-Perspective Question Asking）

STORM 不直接 prompt「写一篇关于 X 的文章」，而是用两个策略提高问题的深度与广度：

1. **Perspective-Guided Questioning（视角引导提问）**
   先去看同类主题的已有文章，**归纳出不同的视角/角色**（如「历史学家」「经济学家」「批评者」），再让每个视角各自提问。
2. **Simulated Conversation（模拟对话）**
   模拟一个 **「维基作者」与「领域专家」之间的多轮对话**：专家的回答严格 grounded 在检索到的网页来源上，作者根据回答更新理解、追问下一个问题。

> 多视角 + 多轮对话 = 覆盖面更广、追问更深的 grounded 知识库，这是 STORM 报告质量的来源。

### 1.3 检索与多模型配置

- **检索后端（可插拔）**：Bing / You.com / Serper / Brave / SearXNG / DuckDuckGo / Tavily / Google / Azure AI Search，以及面向用户自有文档的 **VectorRM**。
- **多 LM 范式**：便宜/快的模型跑对话模拟与查询拆分，强模型跑提纲与正文生成——成本与质量分层。

### 1.4 Co-STORM：把人拉进协作回路

Co-STORM 在 STORM 之上引入**人机协作的圆桌讨论**，三类角色：

- **LLM Experts（多个专家）**：基于检索给出有出处的回答 + 追问。
- **Moderator（主持人）**：从已检索信息里抛出能激发新方向的问题。
- **Human User（人类）**：旁观，或主动介入引导讨论焦点。

同时维护一张动态 **Mind Map（思维导图）**，分层组织概念，构建「人与系统共享的概念空间」，避免长讨论中信息迷失。

**给本项目的启发**：STORM 的「多视角专家 + grounded 对话 + 动态思维导图 + 引用约束」正是科研调研所需，但 STORM 本身只**产出综述报告**，不做假设、不跑实验。要变成「AI 科学家」，还需补上自主科研回路。

---

## 2. 「AI 科学家」自主科研范式

以 Sakana AI 的 **The AI Scientist（v1/v2）** 为代表，把自主回路从「写报告」扩展到**完整科研生命周期**：

> 生成想法 → 文献综述 → 设计并执行实验 → 分析结果 → 撰写论文 → 自动同行评审

- **v2** 去掉了人工模板，跨 ML 领域泛化，用一个 **experiment manager agent** 引导的**渐进式 agentic 树搜索**来探索实验空间。
- 据称约 **\$15** 算力即可产出一篇完整论文；其产出曾通过 workshop 同行评审。
- 现实评估（arXiv:2502.14297）则提醒：**结果好坏参半**，自动化新颖性与严谨性仍是瓶颈——所以**人类把关 + 可验证实验**不可少。

**结论**：
> STORM 解决「科研的前半段——把知识 grounded 地整理清楚」；
> AI Scientist 解决「后半段——提假设、跑实验、写论文」。
> 把两者拼起来，就是一个面向长寿预测的 **AI 科学家**。

---

## 3. 落地方案：长寿研究 AI 科学家（基于 Claude）

### 3.1 为什么这个方案适配本仓库

本项目（AI_Longevity_prediction）聚焦**衰老 / 寿命预测**，属于生物医学领域。当前运行环境已挂载了关键工具：

- **PubMed MCP**（`mcp__PubMed__*`）：`search_articles` / `get_article_metadata` /
  `get_full_text_article` / `find_related_articles` / `lookup_article_by_citation` 等——
  **天然就是 STORM 里「检索后端 RM」的生物医学版**，比通用网页搜索更权威。
- **WebSearch / WebFetch**：补充非 PubMed 的灰色文献、数据库、预印本。
- **Claude（Opus 4.8）+ Agent/SubAgent**：可以同时扮演多个「视角专家」并行调研。

### 3.2 系统架构（STORM × AI Scientist）

```
                    ┌───────────────────────────────────────┐
                    │          研究编排器 (Orchestrator)       │
                    │   = AI Scientist 的 experiment manager  │
                    └───────────────────────────────────────┘
   ┌───────────────┬──────────────┬───────────────┬──────────────────┐
   ▼               ▼              ▼               ▼                  ▼
[1 知识整理]   [2 假设生成]    [3 实验执行]     [4 分析]          [5 成文/评审]
STORM 风格      多视角专家       数据/模型         结果解读           带引用论文
多视角对话      提出可证伪假设    跑预测实验         + 证伪检查         + 自审
   │
   ▼  检索后端 (RM)
PubMed MCP  +  WebSearch/WebFetch  +  本地数据集 (VectorRM 等价物)
```

### 3.3 五个阶段映射

| 阶段 | 借鉴来源 | 在本项目里的具体做法 |
|------|----------|----------------------|
| **① 知识整理** | STORM | 用 **PubMed MCP** 当检索后端，模拟「衰老生物学家 / 流行病学家 / ML 工程师 / 临床医生」多视角，对「衰老生物标志物、寿命预测模型、表观遗传时钟」等子主题做 grounded 多轮问答，产出**带 PMID 引用**的知识库与思维导图 |
| **② 假设生成** | AI Scientist | 基于知识库提出**可证伪的研究假设**（如「某组甲基化位点 + 临床指标能提升 X 队列的全因死亡预测 AUC」），并打分排序（新颖性 / 可行性 / 数据可得性） |
| **③ 实验执行** | AI Scientist 树搜索 | 在本仓库写 Python：取公开数据（如 UK Biobank 衍生指标 / GEO 甲基化数据集）→ 训练/评估预测模型 → agentic 地迭代特征与超参 |
| **④ 分析与证伪** | 科研严谨性 | 交叉验证、置信区间、消融实验；**主动找反例**，区分相关 vs 因果，标注数据泄漏风险 |
| **⑤ 成文与自审** | STORM 写作 + AI Scientist 评审 | 生成**带 PMID/DOI 引用**的研究报告，再让一个「审稿人」子 agent 按新颖性/严谨性/可复现性打分并提修改意见 |

### 3.4 多视角专家（拓展版 perspectives：AI / Web3 × 生物·医疗·大健康）

账号定位升级为 **「AI × Web3 × 大健康」交叉地带**，研究层相应扩展为 6 类专家。
用 Claude 的 **SubAgent 并行**扮演，每个 agent 带各自的检索后端（生物医疗走 PubMed MCP，
AI/Web3/产业走 WebSearch/WebFetch）去提问，最后由主编汇总。

| # | 专家 | 主线 | 关注点 | 检索后端 |
|---|------|------|--------|----------|
| 1 | **AI 技术专家** | AI | 前沿模型/agent、AI 制药、AI 诊断、AlphaFold 类工具 | WebSearch / arXiv |
| 2 | **Web3 / DeSci 专家** | Web3 | 区块链、去中心化科学(DeSci)、长寿 DAO(如 VitaDAO)、代币经济、DePIN | WebSearch / 链上数据 |
| 3 | **生物 / 衰老科学家** | 生物 | 机制、生物标志物（端粒、表观遗传时钟、炎症）、干预 | **PubMed MCP** |
| 4 | **临床 / 医疗专家** | 医疗 | 临床证据、流行病学、终点、监管(FDA/NMPA/EMA) | **PubMed MCP** |
| 5 | **大健康产业 / 投融资分析师** | 大健康 | 市场、商业模式、消费医疗、投融资、政策 | WebSearch / 研报 |
| 6 | **批评者 / 审稿人（跨域）** | 全部 | 挑泡沫、辨真伪、反共识、辟谣、可复现性 | 全部 |

> **金矿在交叉点**：AI×生物（AI 药物发现）、Web3×生物（DeSci/长寿 DAO）、AI×Web3（链上 AI agent）。
> 每个选题鼓励至少由 2 条主线的专家共同 grounding，产出"别人写不出来的交叉视角"。

### 3.5 关键护栏（必须保留人类把关）

- **一切论断挂引用**：沿用 STORM 的「逐句 grounding」，生物医疗论断回溯到 PMID/DOI，AI/Web3/产业论断回溯到论文/官方文档/链上数据/可信报道。
- **不臆造数据/引用**：宁可标注「证据不足」也不编造文献或结果。
- **实验可复现**：代码、随机种子、数据来源全部入库。
- **人在回路**：假设的最终采纳、实验方向的取舍，由你（研究者）确认——对应 Co-STORM 的 Human User 角色。

### 3.6 建议的下一步（可直接开工的最小闭环 MVP）

1. 在 `src/` 下实现一个 `pubmed_rm.py`：封装 PubMed MCP 检索为 STORM 式「检索 + 引用」接口。
2. 实现 `perspectives.py`：定义上面 6 类视角专家（AI / Web3·DeSci / 生物 / 医疗 / 大健康产业 / 批评者）的 prompt 与多轮提问循环。
3. 实现 `curate.py`：跑一轮「衰老生物标志物用于寿命预测」的多视角调研，产出带 PMID 的 Markdown 综述 + 思维导图（JSON）。
4. 在综述结论里**自动抽取 3 个可证伪假设**，作为后续 ③ 实验阶段的输入。
5. 人工 review 综述与假设 → 选定 1 个进入实验闭环。

> 这样第 1~2 阶段（STORM 部分）先跑通、能产出可引用的综述与假设；
> 第 3~5 阶段（AI Scientist 部分）再按选定假设迭代，避免一上来就追求全自动。

---

## 参考来源

- [Stanford STORM 研究主页（OVAL）](https://storm-project.stanford.edu/research/storm/)
- [stanford-oval/storm（官方代码库）](https://github.com/stanford-oval/storm)
- [The Decoder：Stanford STORM 介绍](https://the-decoder.com/stanford-ai-experiment-storm-generates-wikipedia-style-articles/)
- [Sakana AI Scientist v2（GitHub）](https://github.com/sakanaai/ai-scientist-v2)
- [VentureBeat：Sakana AI Scientist 报道](https://venturebeat.com/ai/sakana-ai-scientist-conducts-research-autonomously-challenging-scientific-norms)
- [对 AI Scientist 的实证评估（arXiv:2502.14297）](https://arxiv.org/abs/2502.14297)
