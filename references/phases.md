# loop_000_research Phase 细节

> 读取时机：执行 `shallow` 或 `deep`，需要 Phase 1-7 的具体步骤、命令、输出结构时。

## Phase 1 — 搜索资料/论文

目标：从官方资料、论文库、开源仓库中搜索与主题相关的来源。

### 搜索范围

| depth | 使用范围 | 预计论文数 |
|---|---|---|
| `shallow` | 官方资料 + paper-search-pro quick + 少量 arXiv/S2/GitHub | 5-10 个高相关来源 |
| `deep` | 官方资料 + paper-search-pro standard + literature-search + 免费开放源 | 20-50 篇核心论文，更多候选可缓存 |

工程实现或系统架构主题必须先搜索官方资料。

| 类型 | 示例 | 输出 |
|---|---|---|
| 官方文档 | CUDA、NVIDIA SDK、ONNX Runtime、Rust/PyO3、OpenAPI | `phase1/official_sources.jsonl` |
| 论文 | arXiv、OpenAlex、Semantic Scholar、CrossRef | `phase1/merged.jsonl` |
| 开源实现 | GitHub、Papers With Code、官方 examples | `phase1/implementations.jsonl` |

### 子技能建议

1. `paper-search-pro`：主力搜索，读取 `paper-search-pro/SKILL.md`。
2. `literature-search`：Semantic Scholar/arXiv/OpenAlex/BibTeX，读取对应 SKILL。
3. `last30days`：只有用户明确需要社区近期讨论时使用。

不调用 WoS、Springer、Scopus、Elsevier、IEEE 等付费/API-key 源。

### 输出

```text
$OUTPUT_DIR/phase1/
├── official_sources.jsonl
├── openalex.jsonl
├── semantic_scholar.jsonl
├── arxiv.jsonl
├── implementations.jsonl
├── merged.jsonl
└── search_summary.md
```

## Phase 2 — 确认来源

目标：验证每个来源真实性、质量、可访问性和相关性。

| 验证项 | 通过标准 |
|---|---|
| 论文真实存在 | HTTP 200 / API 可查，标题匹配 |
| 作者或组织可查 | 至少一位作者、组织或官方仓库可信 |
| 引用数合理 | 引用数 > 0；新论文例外 |
| 全文可获取 | arXiv、开放获取、作者主页、官方文档 |
| 非掠夺性期刊 | 知名会议/期刊或可信预印本 |
| 官方资料可信 | 官方域名、版本、发布时间明确 |
| 开源实现可信 | license、维护状态、recent commit、issue 风险 |

质量等级：A/B/C/C-new/D。D 级过滤，C-new 保留但标注限制。官方资料写入 `verified_sources.jsonl`，不按论文引用数降级。

## Phase 3 — 追溯引用

目标：构建引用图谱，找到上游奠基论文和下游应用。

追溯方向：

| 方向 | 工具 |
|---|---|
| References | Semantic Scholar `/references` |
| Cited By | Semantic Scholar `/citations` |
| Related | Semantic Scholar related / paper-search-pro |
| BibTeX | citation-management |

输出：

```text
$OUTPUT_DIR/phase3/
├── citation_graph.json
├── references.bib
└── traceability_report.md
```

## Phase 4 — 下载/抓取内容

目标：合法获取全文、摘要或官方页面。

禁止绕过付费墙。无法下载 PDF 时降级。

| 优先级 | 方式 |
|---:|---|
| 1 | 开放获取 PDF / arXiv / PMC |
| 2 | Unpaywall / Semantic Scholar openAccessPdf / 作者主页公开版本 |
| 3 | arXiv HTML / 官方全文页面 |
| 4 | 摘要页 + intro/conclusion 摘要 |
| 5 | GitHub README / 官方 examples |
| 6 | 官方文档页面 |

不调用 Elsevier、Springer、IEEE 的付费下载 API。

输出：

```text
$OUTPUT_DIR/phase4/
├── papers/
├── extractions.json
└── download_report.md
```

## Phase 5 — 提炼关键信息

目标：提炼核心贡献、方法、性能、适用场景、依赖和局限。

原创研究使用 Heilmeier 7 问：

1. 目标是什么？
2. 当前问题是什么？
3. 新方法是什么？
4. 谁关心？
5. 风险是什么？
6. 成本是什么？
7. 实验结果是什么？

综述论文使用 11 维：范围、必要性、分类法、选择方法、领域景观、共识、争议、证据质量、空白、图表、核心要点。

输出：

```text
$OUTPUT_DIR/phase5/
├── key_findings.md
├── technique_routes.md
└── open_source_list.md
```

## Phase 6 — 关联分析

目标：将资料发现与当前项目关联。

先确认项目事实来源，尤其是远端源码、运行配置、日志、接口状态。每条项目结论标注证据类型：`code`、`config`、`runtime`、`docs`、`memory`、`inference`。

关联维度：

| 维度 | 说明 |
|---|---|
| 直接可用 | 方法或代码可直接应用 |
| 参考借鉴 | 思路可参考但需适配 |
| 验证支持 | 支撑当前技术选型 |
| 官方支撑 | 官方文档确认 API/SDK 能力 |
| 风险警示 | 指出当前方案风险 |
| 未来方向 | 可进入 roadmap |
| 不相关 | 无直接关联 |

输出：

```text
$OUTPUT_DIR/phase6/
├── relevance_analysis.md
├── github_blueprint/
└── code_verification/
```

## Phase 7 — 编写分析文档

目标：生成最终结构化研究报告。

最终文档：

```text
$OUTPUT_DIR/research_report_<topic>_<date>.md
```

报告结构：

1. 执行摘要。
2. 技术路线概览。
3. 重点论文/官方资料详解。
4. 性能对比。
5. 开源实现清单。
6. 与当前项目的关联分析。
7. 建议与下一步。
8. 附录：完整来源、BibTeX、引用图谱、搜索策略、PRISMA-S 日志。

完整输出：

```text
$OUTPUT_DIR/
├── research_report_<topic>_<date>.md
├── references.bib
├── phase1/
├── phase3/
├── phase4/
├── phase5/
├── phase6/
└── prisma_s_log.md
```
