---
name: loop_000_research
description: >
  全局论文与技术研究技能：根据用户指定的技术主题，尽力完成官方资料/论文/开源实现的检索、
  来源确认、引用追溯、内容提炼、与当前项目的关联分析，并输出结构化分析文档。
  支持 scoping、shallow、deep 三种模式，并在子技能、脚本、API key 或网络源不可用时降级执行。
argument-hint: "<research-topic> [--mode scoping|shallow|deep] [--depth shallow|deep] [--lang zh|en] [--output <dir>]"
license: MIT
---

# /loop_000_research

全局论文与技术研究编排器。用于调研技术主题、确认工程方案是否有官方/论文/开源支撑，并把发现与当前项目关联起来。

执行原则：**官方资料优先、论文证据其次、开源实现补充、社区内容只作线索**。不得假装完成不可访问的数据源；失败必须降级并记录。

## 适用场景

- 需要调研某项技术的最新论文和工业实践。
- 需要确认某个技术方案是否有学术支撑。
- 需要确认某个工程方案是否有官方 API / SDK 支撑。
- 需要将论文或开源实现与当前项目做对比分析。
- 需要生成结构化技术调研文档。

## 参数

| 参数 | 默认值 | 说明 |
|---|---|---|
| `<research-topic>` | 必填 | 研究主题，如 `"GPU memory pool zero-copy pipeline"` |
| `--mode` | `deep` | `scoping` 只判断研究支撑方向；`shallow` 快速资料/论文调研；`deep` 完整论文追溯与报告 |
| `--depth` | `deep` | 兼容旧参数；若未给 `--mode`，按 `--depth` 推导 mode |
| `--lang` | `zh` | 输出语言：`zh` / `en` |
| `--output` | `./docs/research/` | 输出目录；执行前解析为绝对路径并创建 |

## 模式选择

| mode | 适用场景 | 执行范围 | 输出 |
|---|---|---|---|
| `scoping` | 用户问“需要哪些论文/技术支撑” | 读项目文档，拆研究主题，列官方资料/论文/开源方向；不做大规模下载 | `research_scope_<topic>_<date>.md` |
| `shallow` | 快速判断可行性或补少量引用 | 官方资料 + 5-10 篇高相关论文/实现 | 简版研究报告 + sources 表 |
| `deep` | 正式技术选型/客户交付/路线决策 | 完整 7 Phase，20-50 篇论文，引用追溯，项目关联分析 | 完整 phase 产物 + 最终报告 |

## 来源优先级

| 优先级 | 来源 | 用途 | 约束 |
|---:|---|---|---|
| 1 | 官方文档 / SDK / API reference | 证明工程能力、API 语义、部署约束 | 必须优先于博客和论文猜测 |
| 2 | 顶会/顶刊/同行评审论文 | 支撑算法、系统架构、性能结论 | 记录 venue、年份、引用情况 |
| 3 | arXiv / 技术报告 | 最新研究趋势 | 标注预印本，不能等同已同行评审 |
| 4 | 活跃 GitHub 仓库 | 验证实现存在和工程复杂度 | 检查 license、维护状态、issue 风险 |
| 5 | 博客/论坛/社区讨论 | 工程线索、问题现象 | 不作为主证据，必须标注来源级别 |

## 何时读取 References

| 文件 | 何时读取 |
|---|---|
| [references/subskills.md](references/subskills.md) | 需要调用或检查本 skill 包内 7 个子技能、脚本和能力矩阵时 |
| [references/phases.md](references/phases.md) | 执行 `shallow` 或 `deep`，需要 Phase 1-7 的具体步骤、命令、输出结构时 |
| [references/operations.md](references/operations.md) | 需要错误处理、Phase Gate、缓存、版权、Codex 降级、项目事实校验时 |

主文件只保留编排规则。需要执行细节时按上表增量读取，避免一次加载全部上下文。

## Codex 工具映射

| 技能写法 | Codex 可用方式 | 子技能缺失时的降级 |
|---|---|---|
| WebFetch | `web.search_query` + `web.open`，或 shell `curl` | 只记录可访问摘要和 URL |
| Explore agent | 如有 multi-agent 工具则并行；否则主 agent 顺序搜索 | 降级为最多 3-5 个关键词的顺序搜索 |
| Semantic Scholar API | `web.open` API URL 或 `curl` | API 限流时用 arXiv/OpenAlex/官方页面 |
| Google Scholar | 仅作人工/可选来源 | 不作为必需 Gate |
| 本地子技能脚本 | 先检查文件存在再运行 | 文件不存在时用通用搜索流程替代 |
| PDF 下载 | 开放获取优先 | 失败时只提取摘要页，不绕过付费墙 |

## 工作流总览

```text
Phase 0  定义范围        -> mode/scoping + 项目上下文确认 + 输出目录解析
Phase 1  搜索资料/论文   -> 官方资料 + paper-search-pro + literature-search + 免费开放源
Phase 2  确认来源        -> RCS 分类 + quality grading + 官方资料验证
Phase 3  追溯引用        -> citation-management + backward-traceability
Phase 4  下载/抓取内容   -> arXiv/PMC/Unpaywall/GitHub/官方文档 + sci-extract
Phase 5  提炼关键信息   -> Heilmeier / Review mode / 技术路线分类
Phase 6  关联分析        -> 项目事实校验 + github-research + paper2code
Phase 7  编写分析文档   -> survey-generation + citation validation
```

## Phase 0 必做

1. 解析 `--mode` / `--depth` / `--lang` / `--output`。
2. 若用户只给 `--depth shallow|deep`，按旧参数推导 `--mode shallow|deep`。
3. 将 `$OUTPUT_DIR` 解析为绝对路径并创建目录。
4. 写入 `$OUTPUT_DIR/research_run.json`，记录 topic、mode、depth、lang、cwd、started_at。
5. 检查需要的子技能和脚本是否存在；不存在时记录到 `skipped_sources.md`。
6. 如果主题来自某个项目，先确认项目上下文来源，再决定关键词。

## scoping 模式

`--mode scoping` 不执行完整 7 Phase，只输出：

```text
$OUTPUT_DIR/research_scope_<topic>_<date>.md
```

内容必须包括：

| 章节 | 内容 |
|---|---|
| 研究问题拆解 | 将主题拆为 5-10 个可研究子问题 |
| 官方资料需求 | 需要哪些 SDK/API/标准文档 |
| 论文需求 | 每个子问题需要哪些论文方向 |
| 开源实现需求 | 需要验证哪些实现或库 |
| 项目关联点 | 哪些项目文件/模块需要被证据支撑 |
| 下一步 deep/shallow 建议 | 推荐优先深挖的 1-3 个主题 |

完成 scoping 后即可结束，不要求 `phase1/merged.jsonl`。

## 项目事实校验

做 Phase 6 或任何“当前项目关联”结论前必须确认：

1. 如果用户指定远端主机/路径，以远端源码、运行状态和文档为准。
2. 如果当前目录只是客户端或文档仓库，不得把它当成后端实现仓库。
3. 对“当前实现”“运行中”“性能瓶颈”类结论，必须引用代码文件、配置、日志、接口状态或测试结果。
4. 如果无法访问真实项目上下文，最终报告必须标注“项目关联分析基于本地文档，可能过期”。

## 质量分级

| 等级 | 标准 | 处理 |
|---|---|---|
| A | 顶会/顶刊/高引用/官方核心文档 | 保留，重点分析 |
| B | 知名会议/期刊/可信工程资料 | 保留 |
| C | arXiv 预印本或一般可信资料 | 保留但标注限制 |
| C-new | 新近预印本/官方技术报告，引用少但来源可信 | 保留，不因引用少过滤 |
| D | 无法验证、来源不可信或明显无关 | 过滤并记录原因 |

## 缓存与输出

每次研究至少维护：

| 文件 | 用途 |
|---|---|
| `sources.jsonl` | 所有搜索到的来源，含 URL、标题、来源类型、抓取时间 |
| `verified_sources.jsonl` | 已验证来源，含质量等级、可访问性、使用理由 |
| `skipped_sources.md` | 被跳过或失败的来源，含失败原因 |

`deep` 模式完整输出结构见 [references/phases.md](references/phases.md)。

## 版权与引用边界

1. 不复制整篇论文、付费文章或大段原文。
2. 单篇论文只摘取必要摘要、方法、结论和关键指标，并用自己的话总结。
3. 需要直接引用时，使用短引文，并记录来源 URL。
4. 论文 PDF 无法合法获取时，不绕过访问限制，降级为摘要页、arXiv、作者主页、开放仓库或官方文档。
5. 最终报告必须区分“论文结论”“官方文档结论”“项目实测结论”“推断建议”。

## 完成标准

| mode | 完成标准 |
|---|---|
| scoping | `research_scope_<topic>_<date>.md` 存在，且包含研究主题矩阵和下一步建议 |
| shallow | 简版报告存在，且 `verified_sources.jsonl` 至少包含官方资料或高相关论文 |
| deep | 完整 report、BibTeX、phase 产物、引用/来源验证记录存在 |

## 进度报告规范

每个 Phase 开始时输出：

> `[Phase N/7] <phase name>...`

每个 Phase 结束时输出：

> `Phase N complete. <一句话总结>`

全部完成后输出：

> `研究完成。共搜索 X 个来源，保留 Y 个，生成报告：<路径>`

## 使用示例

```bash
# 判断 GPU 共享显存队列需要哪些论文/官方资料支撑
/loop_000_research "GPU shared memory queue for realtime video pipeline" --mode scoping --lang zh

# 快速搜索 CUDA P2P 传输方案
/loop_000_research "CUDA peer-to-peer memory transfer" --mode shallow --lang en

# 深度研究 GPU 共享显存队列技术
/loop_000_research "GPU memory pool zero-copy pipeline" --mode deep --lang zh
```
