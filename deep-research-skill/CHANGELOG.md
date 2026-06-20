# Changelog

All notable changes to the Deep Research Skill.

Format inspired by [Keep a Changelog](https://keepachangelog.com/).
Each release lists what users see — not internal refactors.

## [v4.3] — 2026-06

**Theme:** Structured evidence layer, live biomedical databases, patient-data ingestion.

### Added
- **Domain-specific study cards** — SCOUTs produce a 3rd structured artifact per stream (`stream_X_study_cards.md`). Per-domain YAML schemas: health (GRADE + ROB + COI), macro (forecaster_track_record + baseline_assumptions), company (verbatim raw_quote + opportunity_classification), science (reproducibility), creative (primary_source_check). Minimum 8-10 cards per stream.
- **SCOUT-D (Database) variant** for health domain — queries live biomedical databases via `tools/research_adapters/db_lookup.py`. No API keys required for: ClinVar, SNPedia, ClinPGx (formerly PharmGKB), ClinicalTrials.gov v2, OpenFDA FAERS, Reactome.
- **Genome adapter** — new Step 0c before Cycle 1. Parses markdown reports / VCF / 23andMe TSV, filters to topic-relevant variants, enriches via ClinVar + SNPedia. Output `_patient_data_context.md`.
- **CLI flags** — `--with-data <path>` for explicit genome source override.
- **INSTALL.md** — setup guide with no-key behavior matrix, cross-platform notes.

### Changed
- METHODOLOGIST reads study cards as PRIMARY input (not narratives). Writes `methodologist_notes` back into each card.
- SYNTHESIZER cites `[card_X_NN]` for every numerical claim — audit trail enforced.
- PharmGKB API (required registration) replaced with ClinPGx (public, no auth).

### Security
- `.gitignore` patterns block `.research_db_keys.json`, `*api*key*.json`, `*secret*.json`, `*credentials*.json`, `*.token`, `.env*`.
- `db_lookup.load_keys()` warns on loose file permissions (expects 600).
- `sync_research_skill.sh` has a secret-scan gate that aborts public push if API key patterns / Bearer tokens / `sk-` prefixes detected.

### Dependencies
- Python 3.9+ for `tools/research_adapters/` (stdlib only; no `pip install` needed).

### Backwards compatibility
- All additions are **opt-in or graceful**: pipeline runs identically to v4.2 without API keys, without genetics data, or without v4.3 schemas.
- Pre-v4.3 research folders work unchanged.

---

## [v4.1] — 2026-05

**Theme:** Personalization safety + readability.

### Added
- **CROSS_PROTOCOL_REVIEWER agent** — verifies recommendations against active protocols + current biomarkers.
- **Universal Landscape → Persona** two-pass synthesis structure (universal first, personal second).
- **Bridge Rule** for Key Findings — explicit `general claim → personal application → why` mapping.
- **Universal vs Personal Map** table at end of Section 4.
- **Glossary** section in every synthesis.
- **Read-back Test** self-check.
- **Decisions Ledger** pattern with rationale + re-evaluation trigger.
- **Memory feedback file integration** — readability and cross-protocol rules persist across runs.

---

## [v4.2] — 2026-03

**Theme:** Domain specialization + hypothesis-driven cycles.

### Added
- **4 domain adapters** (health, macro, company, science) with specialized evidence hierarchies, reviewers, anti-pattern guards.
- **Hypothesis-driven cycles** — not just search but test and falsify.
- **Iterative deepening** — auto-resolves CONTESTED claims with follow-up Deep Dives (max 2 rounds, 15% budget cap).
- **Domain stress-test questions** — mandatory adversarial questions per domain (e.g., health: "under what conditions does this become harmful for MY profile?"; macro: "what single event makes this consensus irrelevant within 18 months?").
- **Temporal Diff (UPDATE mode)** — re-research a topic and get claim-by-claim comparison with previous consensus. CONFIRMED / REVISED / CONTRADICTED / OBSOLETE / NEW.
- **Bilingual synthesis** — EN + any second language with preserved structure.

---

## License

MIT.
