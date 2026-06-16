---
name: llm-wiki
description: "LLM Wiki 学术研究知识库 - 用 LLM 构建和维护学术文献 Wiki。仅在用户明确提及 Wiki 知识库、导入论文到 Wiki、或使用 ingest/lint 操作时触发。关键词：Wiki 知识库、导入论文到 Wiki、ingest 论文、Wiki lint、知识库健康检查。"
version: 1.3.0
---

# LLM Wiki - 学术研究知识库

## 触发条件

当用户消息匹配以下任一模式时执行对应操作：

| 触发词 | 操作 |
|--------|------|
| 初始化 Wiki 知识库、创建学术知识库、init wiki | Initialize |
| 导入论文到 Wiki、ingest 论文、添加到知识库 | Ingest |
| 在知识库中查询、Wiki 里有没有、知识库综述 | Query |
| 检查 Wiki 健康、知识库 lint、Wiki 维护 | Lint |

## 核心理念

不同于 RAG 每次从零检索，LLM Wiki 让 LLM **持续构建并维护一个结构化的 Markdown Wiki**。每次导入新论文，LLM 阅读、提取关键信息、整合到现有 Wiki 中——更新研究者页、修订概念页、标注矛盾、强化已有综合分析。知识编译一次，持续更新。

## 三层架构

### 1. Raw Sources（原始资料）
- `raw/` 目录，不可变，LLM 只读不改
- 包含：论文 PDF/Markdown、会议报告、实验数据、图表

### 2. Wiki（知识库）
- `wiki/` 目录，LLM 生成并维护的 Markdown 文件集
- 包含：研究者页、概念/理论页、方法页、文献综述页、对比分析页
- LLM 全权管理：创建页面、更新、维护交叉引用、保持一致性

### 3. Schema（配置）
- 使用 `CLAUDE.md` 文件定义 Wiki 的结构、约定、工作流
- 用户和 LLM 共同迭代演进

## 关键文件

- **`wiki/index.md`** — 内容目录。按类别组织（研究者、概念/理论、方法、综述等），每条含链接 + 一句话摘要。LLM 每次导入时更新。查询时先读索引再深入具体页面。
- **`wiki/log.md`** — 操作日志。按时间顺序追加，格式 `## [YYYY-MM-DD] 操作类型 | 论文标题`。

---

## 操作指南

### Initialize（初始化）

触发后执行：
1. 创建目录结构：`raw/`、`raw/assets/`、`wiki/`、`wiki/_archive/`
2. 创建 `wiki/index.md`（空目录模板，分类：研究者、概念/理论、方法、文献综述）
3. 创建 `wiki/log.md`（首条记录：Wiki 创建）
4. 如有需要，询问用户是否创建 `CLAUDE.md` schema 文件

### Ingest（导入）

触发后执行：
1. 检查文件类型。若为 `.md` 或 `.txt`，直接读取。若为 `.pdf`、`.docx` 或其他二进制格式，提示用户用 MinerU 或类似工具转换为 Markdown 后重新放入 `raw/`，终止本次导入
2. 检查 `wiki/log.md`，确认该论文是否已被导入（比对标题和来源）。若已导入，报告用户并询问是重新处理还是跳过
3. 读取 `raw/` 中的新论文
4. 与用户讨论关键要点，确认理解一致
5. **若用户不同意你的理解，立即终止本次导入**，不创建或修改任何页面
6. 创建/更新研究者页（每位重要研究者一个页面，含研究方向、代表性工作、合作关系）
7. 创建/更新概念/理论页（每个理论框架、核心概念一个页面）
8. 创建/更新方法页（每个研究方法、实验范式一个页面）
9. 所有页面之间用 `[[wikilink]]` 互相关联
10. 每个页面底部添加"来源"段，指回 `raw/` 中的原始论文
11. 更新 `wiki/index.md`，按类别添加新条目
12. 在 `wiki/log.md` 追加导入记录（含创建/更新的页面列表、关键要点、与已有文献的关联）
13. 新论文与已有文献矛盾时，在页面中明确标注，不偷偷覆盖
14. 多篇论文提到相似结论或相互引用时，在各相关页面中明确标注跨文献关联

### Query（查询）

触发后执行：
1. 读取 `wiki/index.md` 定位相关页面
2. 深入阅读相关页面
3. 综合回答，附带页面引用
4. 有价值的回答回写为 Wiki 新页面（如文献综述、对比分析），让探索也能积累

### Lint（维护）

触发后执行：
1. 检查页面间的矛盾，列出矛盾点
2. 发现被新论文取代的过时观点
3. 找出无入站链接的孤立页面
4. 识别被提及但缺少专属页面的重要概念
5. 发现缺失的交叉引用
6. 建议可通过学术搜索填补的文献空白
7. 建议值得深入的研究问题和新的文献方向
8. **过时内容处理**：确认已过时的页面移到 `wiki/_archive/` 目录，在 log.md 中记录归档操作

---

## 页面命名规范

| 页面类型 | 命名格式 | 示例 |
|----------|---------|------|
| 研究者页 | `{姓名}.md` | `zhang-san.md`、`bengio-yoshua.md` |
| 概念/理论页 | `{概念名}.md` | `transformers.md`、`reinforcement-learning.md` |
| 方法页 | `{方法名}.md` | `randomized-controlled-trial.md` |
| 文献综述 | `review-{主题}.md` | `review-llm-alignment.md` |

## 页面 Frontmatter

```yaml
# 研究者页
---
tags: [entity, researcher]
type: entity
---

# 工具/产品页
---
tags: [entity, tool]
type: entity
---

# 概念/理论页
---
tags: [concept, theory]
type: concept
---

# 方法页
---
tags: [concept, method]
type: concept
---

# 文献综述页
---
tags: [review]
type: review
---
```

- tags 和 type 必须一致：entity 对应研究者/机构/期刊，concept 对应理论/方法/框架
- 不要在 tags 中同时标 `entity` 和 `concept`

---

## 规则与约束

### 冲突处理
- 导入过程中，若用户明确不同意你的分析或摘要，**立即终止操作**，不创建或修改任何页面
- 在 log.md 中记录终止原因

### 归档策略
- Lint 发现过时内容后，将页面移到 `wiki/_archive/` 目录
- 更新 index.md 移除归档页面的索引条目
- 更新所有引用该页面的 wikilink，标注为已归档或移除

### 扩展策略
- 当 `wiki/index.md` 条目超过约 150 条时，按子目录拆分（如 `wiki/researchers/`、`wiki/concepts/`、`wiki/methods/`）
- 或创建多个分类索引页（`wiki/index-researchers.md`、`wiki/index-concepts.md`），主 index.md 只保留分类链接

### 一致性检查
- 每次修改页面后验证 frontmatter 的 tags 和 type 一致
- 新创建的 wikilink 必须指向实际存在的页面，不使用不存在的页面引用
- 同一个概念在 wiki 中只使用一种 wikilink 名称

### 惜字如金
- Wiki 页面不写注释，不写多段 docstring
- 一个短句能说清的不用一段
- 删除冗余内容和已过时信息，不保留"可能有用"的备用内容
