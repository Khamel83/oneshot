# Project Status
Actively developed (1300+ events, 0 blockers) but accumulating technical debt: 6 oversized code locations, 145 orphaned docs (61% of total), and stale documentation in `archive/` and `.claude/skills/`. Configuration (`models.yaml`) and core dispatch (`run.py`) see the highest churn.

# Active Blockers
None.

# Recent Activity
Most recently edited file: `homelab.yaml` (1 edit by Khamel83). High‑frequency modifications continue in `core/dispatch/run.py` (36 sessions), `.oneshot/config/models.yaml` (36 sessions), and `oneshot_cli/tasks.py` (17 sessions).

# Attention Items
1. **Knowledge risk**: `.claude/skills/_shared/providers.md` has a single contributor (Test User, 12 edits) — bus factor=1.
2. **Oversized code**: `core/janitor/jobs.py` (1856 lines), `core/dispatch/run.py` (910 lines), `oneshot_cli/doctor_cmd.py` (791 lines) are prime refactoring candidates.
3. **Doc orphans**: 145/237 docs are unreferenced. Largest clusters: `eval` (83 docs), `.claude` (58 docs).
4. **Stale docs**: 5 files stale >100 days, e.g. `archive/v7-high-token/README.md` and `docs/public-access.md` (165 d), `.claude/skills/SKILLS_REFERENCE.md` (109 d).
5. **Size outlier**: `docs/LLM-OVERVIEW.md` (1204 KB) should be split.
6. **Dep hotspots**: `core/task_schema.py` and `oneshot_cli/tasks.py` each have 6 direct dependents.

# Recommended Next Steps
1. **Mitigate knowledge risk** – expand