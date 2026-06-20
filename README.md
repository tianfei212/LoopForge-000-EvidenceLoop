# EvidenceLoop

[中文说明](README.zh.md)

EvidenceLoop is an evidence-driven research loop for technical investigation, validation, and decision guidance.

It is packaged as a global Codex/agent skill. The loop is designed for research tasks that need a complete path from problem framing to evidence collection, reasoning, validation, and actionable guidance.

## What It Does

- Scopes a technical or research question before deep work starts.
- Searches and compares open, accessible sources.
- Builds an evidence table instead of relying on unsupported claims.
- Separates confirmed facts, inferred conclusions, and unknowns.
- Produces guidance that can be traced back to sources and reasoning.

## Skill Entry

The main skill file is:

```text
SKILL.md
```

Detailed workflow references are kept under:

```text
references/
```

## Modes

| Mode | Purpose |
|---|---|
| `scoping` | Define the question, boundaries, and required evidence. |
| `shallow` | Fast open-source scan and initial recommendation. |
| `deep` | Full evidence loop with cross-checking and structured outputs. |

## Source Policy

EvidenceLoop prefers open and accessible sources. It does not require paid API keys for Web of Science, Scopus, Elsevier, Springer, or IEEE Xplore.

## Repository Layout

| Path | Purpose |
|---|---|
| `SKILL.md` | Main trigger rules and orchestration policy. |
| `references/phases.md` | Detailed phase workflow. |
| `references/subskills.md` | Subskill routing matrix. |
| `references/operations.md` | Operational rules and command examples. |
| `agent-research-skills/` | Research-related skill collection. |
| `paper-search-pro/` | Paper search support skill. |
| `paper2code/` | Paper-to-code support skill. |
| `deep-research-skill/` | Deep research support skill. |
| `last30days-skill/` | Recent-trend research support skill. |
| `Aut_Sci_Write/` | Academic writing and extraction support skills. |

## License

Check individual bundled subprojects for their own license files. The top-level EvidenceLoop orchestration files are provided under the license declared in `SKILL.md`.
