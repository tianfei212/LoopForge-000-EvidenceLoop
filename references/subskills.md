# loop_000_research 子技能与资源索引

> 读取时机：需要调用或检查本 skill 包内子技能、脚本和能力矩阵时。

## 安装位置

```text
~/.agents/skills/loop_000_research/
├── SKILL.md                    # 主编排器
├── references/                 # 本 skill 的增量说明
├── paper-search-pro/           # 多源论文搜索
├── Aut_Sci_Write/              # 学术写作套件
├── agent-research-skills/      # 学术研究技能集
├── deep-research-skill/        # 多智能体深度研究
├── Deep-Research-Agent/        # 学术论文搜索 Agent
├── paper2code/                 # 论文转 Python 实现
├── hermes-arxiv-agent/         # arXiv 每日抓取与中文摘要
└── last30days-skill/           # 近 30 天社区讨论研究
```

## 子技能能力矩阵

| 子技能 | 核心能力 | 在 loop 中的角色 |
|---|---|---|
| `paper-search-pro` | OpenAlex/Semantic Scholar/CrossRef/PubMed/arXiv，多级深度，RCS 分类，PRISMA-S 审计 | Phase 1 主力搜索，Phase 2 分类 |
| `literature-search` | Semantic Scholar + arXiv + OpenAlex + CrossRef，BibTeX 生成，venue 分级 | Phase 1 补充搜索和 BibTeX |
| `sci-extract` | Heilmeier 7 问、综述 11 维、图表检测、PDF 提取 | Phase 4-5 开放 PDF/摘要提取 |
| `citation-management` | BibTeX harvest/validate/add/format，Semantic Scholar 引用追溯 | Phase 3 引用追溯 |
| `deep-research` | 多阶段系统综述、Phase Gate 协议 | Phase 3-7 深度综述框架 |
| `github-research` | GitHub 发现、过滤、深度分析、集成蓝图 | Phase 6 开源生态分析 |
| `paper2code` | arXiv 论文到最小实现，歧义审计，幻觉防护 | Phase 6 论文可复现性验证 |
| `last30days` | Reddit/X/YouTube/HN/GitHub 社区讨论 | Phase 1 可选社区线索 |
| `survey-generation` | AutoSurvey 大纲、RAG 子节写作、引用验证 | Phase 7 综述报告生成 |

## 不使用的付费源

以下源通常需要付费订阅或商业 API key，本技能主流程不调用：

| 源 | 处理 |
|---|---|
| Web of Science / WoS | 不调用；用 OpenAlex、Semantic Scholar、CrossRef 替代 |
| Springer Nature API | 不调用；只使用开放页面、arXiv 或作者公开版本 |
| Scopus | 不调用；用 OpenAlex、Semantic Scholar 替代引用和 venue 信息 |
| Elsevier API / ScienceDirect | 不调用；只用 DOI 元数据、Unpaywall 或作者公开版本 |
| IEEE Xplore API | 不调用；只用开放摘要页、arXiv 或作者公开版本 |

## 调用规则

1. 读取子技能前先检查对应 `SKILL.md` 或脚本是否存在。
2. 子技能存在时，按其 own `SKILL.md` 执行，不要凭本索引猜测细节。
3. 子技能不存在、脚本不可执行或需要付费 API key 时，记录到 `skipped_sources.md`，使用免费开放源降级。
4. 不要一次性加载所有子技能说明；只加载当前 Phase 需要的子技能文件。

## 常见路径

| 能力 | 路径 |
|---|---|
| paper-search-pro 主说明 | `paper-search-pro/SKILL.md` |
| sci-extract | `Aut_Sci_Write/skills/sci-extract/SKILL.md` |
| literature-search | `agent-research-skills/skills/literature-search/SKILL.md` |
| citation-management | `agent-research-skills/skills/citation-management/SKILL.md` |
| github-research | `agent-research-skills/skills/github-research/SKILL.md` |
| survey-generation | `agent-research-skills/skills/survey-generation/SKILL.md` |

如果路径不存在，说明安装包不完整，走降级路径。
