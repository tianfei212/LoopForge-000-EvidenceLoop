# loop_000_research 操作规则

> 读取时机：需要错误处理、Phase Gate、缓存、版权、Codex 降级、项目事实校验细节时。

## 错误处理

| 错误 | 处理方式 |
|---|---|
| 搜索源不可达 | 跳过该源，继续其他源，最终报告中注明 |
| 论文 PDF 无法下载 | 降级为摘要页、arXiv、作者主页、开放仓库或官方文档 |
| Semantic Scholar API 限流 | 等待后重试，最多 3 次；仍失败则改用 arXiv/OpenAlex/官方页 |
| 某阶段全部失败 | 保存已有成果，在最终报告中标注失败阶段 |
| 遇到 WoS/Springer/Scopus/Elsevier/IEEE 付费源 | 不调用；改用 OpenAlex、Semantic Scholar、CrossRef、arXiv、PMC、Unpaywall、作者主页 |
| 子技能目录不存在 | 记录到 `skipped_sources.md`，使用 Codex 通用搜索降级 |
| Google Scholar 不可访问 | 跳过，不作为 Gate 条件 |
| 项目远端不可访问 | 标注项目关联分析证据不足，不得声称运行态已验证 |

## Phase Gate

每个 Phase 完成后验证必需输出文件存在，才能进入下一个 Phase。

| Phase | Gate 条件 |
|---|---|
| 0 -> 1 | `research_run.json` 存在，`$OUTPUT_DIR` 已创建 |
| 1 -> 2 | `phase1/merged.jsonl` 或 `verified_sources.jsonl` 存在 |
| 2 -> 3 | A/B/C/C-new 来源数量满足当前 mode 要求 |
| 3 -> 4 | `phase3/references.bib` 或 `traceability_report.md` 存在 |
| 4 -> 5 | `phase4/extractions.json` 或 `download_report.md` 存在 |
| 5 -> 6 | `phase5/key_findings.md` 存在且包含技术路线分类 |
| 6 -> 7 | `phase6/relevance_analysis.md` 存在 |

例外：`--mode scoping` 只需要 `research_scope_<topic>_<date>.md` 存在即可完成，不执行 Phase 1-7 Gate。

## mode 对 Gate 的影响

| mode | 来源数量要求 |
|---|---|
| scoping | 不要求论文数量；要求研究主题矩阵完整 |
| shallow | 至少 5 个 verified sources，且至少 1 个官方资料或高质量论文 |
| deep | 至少 20 个候选来源，保留 5 个以上 A/B/C/C-new 核心来源 |

## 缓存文件

| 文件 | 内容 |
|---|---|
| `research_run.json` | topic、mode、depth、lang、cwd、started_at、output_dir |
| `sources.jsonl` | 所有候选来源 |
| `verified_sources.jsonl` | 已验证来源 |
| `skipped_sources.md` | 跳过/失败来源及原因 |
| `prisma_s_log.md` | deep 模式下的检索审计 |

重复研究同一主题时，优先读取缓存，再补充新资料。

## Codex 降级路径

当本地子技能或脚本不可用时：

1. 使用 `web.search_query` 搜索官方资料和论文页面。
2. 使用 `web.open` 打开官方文档、arXiv、Semantic Scholar、GitHub。
3. 使用 shell `curl` 查询公开 API。
4. 优先使用免费开放源：OpenAlex、CrossRef、arXiv、PubMed/PMC、Unpaywall、Semantic Scholar、GitHub。
5. 将不可用工具和未执行原因写入 `skipped_sources.md`。
6. 最终报告明确标注“使用降级路径”。

## 项目事实校验

对项目关联分析，按以下证据强度排序：

| 级别 | 证据 |
|---:|---|
| 1 | 远端运行状态、日志、接口返回、进程命令 |
| 2 | 远端源码、配置、测试结果 |
| 3 | 本地源码、当前文档 |
| 4 | 记忆或历史记录 |
| 5 | 推断 |

报告中不得把低级证据包装成高级证据。

## 版权与引用

1. 不复制整篇论文、付费文章或大段原文。
2. 只摘必要摘要、方法、结论和关键指标，并用自己的话总结。
3. 直接引用必须短，并附 URL。
4. 不绕过付费墙。
5. 区分“论文结论”“官方文档结论”“项目实测结论”“推断建议”。

## 进度报告

每个 Phase 开始：

```text
[Phase N/7] <phase name>...
```

每个 Phase 结束：

```text
Phase N complete. <一句话总结>
```

完成后：

```text
研究完成。共搜索 X 个来源，保留 Y 个，生成报告：<路径>
```
