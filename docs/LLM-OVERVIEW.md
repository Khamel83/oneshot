# LLM-OVERVIEW — oneshot
> Current compressed briefing. Updated 2026-10-04. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is

ONE_SHOT v14.3 is a multi-model orchestration control plane for Claude Code. Claude Code is the planning/review layer; bounded work is routed to external workers such as Codex, Gemini CLI, OpenCode Go, and OpenRouter. The repository also contains a background janitor system for session intelligence, search integration through Argus, worker/provider configuration, dispatch traces, evaluation fixtures, machine-readiness documentation, and installation/CLI tooling.

The repository is a development-time orchestration toolkit rather than a standalone production service. `homelab.yaml` identifies the project as `oneshot`, kind `service`, lifecycle `development`, and monitoring state `standby`.

Primary capabilities evidenced in source and documentation:

- Lane-based task routing by task class and category.
- Parallel worker dispatch through `core/dispatch/run.py`.
- Direct OpenAI-compatible API calls through `core/dispatch/direct_api.py`.
- Argus search client integration through `core/search/argus_client.py`.
- Janitor hooks and digest/inbox/recording jobs.
- Machine-readable task and plan dataclasses.
- CLI commands for dispatch, status, collection, review, lanes, escalation, doctor, and memory operations.
- Skills, hooks, rules, configuration, tests, traces, and migration baselines for Claude Code integration.

Recent commit history is dominated by automated backup snapshots and janitor documentation sweeps. No recent production implementation or release commit is visible in the supplied commit log.

## Machine & Host Ownership

The repository’s actual runtime configuration declares production on host `mba`, managed by `unknown`, unit `oneshot`, and `sync_mode: pull-on-demand`; monitoring is `standby` and no health checks are configured.

The documented orchestration topology also includes:

- A homelab Argus service at `http://100.112.130.100:8270/api/search`, reached through the `argus` search client and Claude MCP integration.
- SSH dispatch examples for `oci-ts` and `macmini-ts`; these are documented worker execution targets, not evidence that they currently run production services.
- `homelab.yaml` records an event sink at `homelab-api:/observations` and a secrets broker consumer named `oneshot`, but provides no additional runtime hosts or API endpoints.

There is no status-probe output beyond the explicit “disabled” notice, so current liveness, queue state, and deployed versions cannot be independently confirmed.

## What is actually built

### Orchestration and routing

`core/` is the active Python implementation boundary:

```text
core/
  __init__.py
  task_schema.py
  plan_schema.py
  router/
    __init__.py
    lane_policy.py
    model_registry.py
    resolve.py
  dispatch/
    __init__.py
    run.py
    direct_api.py
  janitor/
    __init__.py
    digest.py
    inbox.py
    jobs.py
    recorder.py
    worker.py
    hooks/
      context.sh
      pre-compact.sh
      record.sh
      session-end.sh
  search/
    __init__.py
    argus_client.py
```

`core/task_schema.py` defines the routing vocabulary as typed enums and dataclasses:

- `TaskSize`: `small`, `medium`, `large`.
- `RiskLevel`: `low`, `medium`, `high`.
- `TaskCategory`: `coding`, `research`, `writing`, `review`, `general`.
- `TaskClass` includes `plan`, `research`, `search_sweep`, `implement_small`, `implement_medium`, `test_write`, `review_diff`, `adversarial_review`, `doc_draft`, `summarize_findings`, and janitor classes such as `janitor_summarize` and `janitor_extract`.

The supplied routing contract maps classes and categories to worker preference order. Planning and diff review use premium lanes; implementation and test writing use coding lanes; research and broad search use research lanes; documentation and finding summaries use writing lanes; janitor work is restricted to free/openrouter-style workers. The documented routing examples include:

- `plan` / `general` → Claude Code.
- `research` / `research` → Gemini CLI, then Codex.
- `implement_small` / `coding` → Codex, Gemini CLI, then `glm_claude`.
- `implement_medium` / `coding` → Codex, then Gemini CLI.
- `review_diff` / `review` → Claude Code, then Codex.
- `search_sweep` / `research` → Gemini CLI, then Codex, with Argus available for search.
- `janitor_*` / `general` → OpenRouter free workers only.

For this repository, `AGENTS.md` specifies the resolver command:

```bash
python3 -m core.router.resolve --class implement_small --category coding
```

The router package contains the resolver, lane policy, and model registry. The configuration files that feed this subsystem are:

```text
config/
  lanes.yaml
  models.yaml
  providers.yaml
  search.yaml
  workers.yaml
```

The repository does not expose a separate database schema or relational persistence layer in the supplied source inventory. Routing and execution are filesystem/configuration driven.

### Plans and task models

`core/plan_schema.py` defines machine-readable execution plans using:

- `StepAction`: `explore`, `add_tests`, `implement`, `refactor`, `verify`, `document`, `configure`.
- `VerifyType`: `test`, `lint`, `typecheck`, `acceptance`, `diff_review`.
- `PlanStep`: ID, action, description, target files, and dependency IDs.
- `VerifyStep`: verification type, command, and description.
- `Plan`: objective, assumptions, steps, and verification steps; the supplied excerpt is truncated before the complete dataclass definition.

These schemas sit alongside human-readable orchestration records under `1shot/`, including `PROJECT.md`, `ROADMAP.md`, `STATE.md`, task files, blockers, memory architecture specifications, and dispatch artifacts.

### Dispatch execution

`core/dispatch/run.py` is the parallel dispatch runner. Its documented interface supports:

```bash
python -m core.dispatch.run \
  --class implement_small \
  --prompt "Fix the auth bug in login.py" \
  --output /tmp/dispatch
```

Additional supported forms include:

```bash
python -m core.dispatch.run \
  --class implement_small \
  --prompt "..." \
  --parallel 3
```

and manifest execution through:

```bash
python -m core.dispatch.run --manifest 1shot/dispatch
```

Observed behavior from the module documentation and imports:

- Uses `subprocess` and `ProcessPoolExecutor` for worker execution and parallel fan-out.
- Parses or renders task manifests and accepts structured dispatch inputs.
- Writes a trace bundle per dispatch under `eval/traces/{date}/{task_class}-{HHMMSS}-{worker}/`.
- Persists:
  - `trace.json` as the primary structured trace.
  - `prompt.md` as the rendered worker prompt.
  - `output.raw` as raw worker output.
  - `manifest.md` as a human-readable derived summary.
- Uses HTTP-related imports for worker/API communication and URL construction.
- Supports direct worker runners and manifest-based dispatch, but the supplied excerpt does not establish a web service route or long-running dispatch daemon.

`core/dispatch/direct_api.py` provides a small helper for OpenAI-compatible HTTP calls. It is intended for summary, extraction, and classification work where shell access is unnecessary. It:

- Reads `OPENCODE_GO_API_KEY` from the environment.
- Falls back to `secrets get OPENCODE_GO_API_KEY`.
- Sends requests using `urllib.request`.
- Defaults to a 120-second timeout.
- Masks likely `sk-...` and `key-...` secrets in text before output.

The available source does not show database tables, ORM models, HTTP server routes, or persistence beyond files, manifests, and traces.

### Search and Argus

`core/search/argus_client.py` is the repository’s search adapter. The documented service contract is:

- HTTP endpoint: `http://100.112.130.100:8270/api/search`.
- Request method: HTTP `POST`.
- Claude integration: MCP tool `mcp__argus__search_web`.
- All web search is intended to route through Argus.
- `config/search.yaml` contains search configuration.
- `core/search` is the Python integration boundary.

The supplied inventory does not expose the full request/response schema, authentication mechanism, or any local search database.

### Janitor and background intelligence

The janitor subsystem is implemented in `core/janitor/`:

```text
core/janitor/
  digest.py
  inbox.py
  jobs.py
  recorder.py
  worker.py
  hooks/
    context.sh
    pre-compact.sh
    record.sh
    session-end.sh
```

The documented role is background session intelligence and maintenance. Janitor work is a separate task class and, according to the routing contract, must use only zero-cost/openrouter workers rather than premium user-task workers.

The related repository surfaces include:

- `hooks/janitor/` shell integrations.
- `.claude/skills/janitor/`.
- Janitor-generated context, TODO, and handoff documentation.
- `1shot/` state and roadmap records.
- `CONTEXT.md`, `TODO.md`, and session documentation.

Recent commits explicitly include janitor documentation sweeps for `CONTEXT.md` and `TODO.md`, confirming that this maintenance path has been active in repository history. The status probe was disabled, so current janitor process state is unknown.

### CLI and operator entry points

The active command surface is represented by:

```text
bin/
  oneshot
  dispatch
oneshot_cli/
  __init__.py
  __main__.py
  collect_cmd.py
  config.py
  dispatch_cmd.py
  dispatch_many_cmd.py
  doctor_cmd.py
  escalate_cmd.py
  lanes_cmd.py
  memory_cmd.py
```

README key commands include:

```bash
./bin/oneshot dispatch --lane cheap --task "Fix auth bug"
./bin/oneshot status [TASK_ID]
./bin/oneshot collect TASK_ID
./bin/oneshot review TASK_ID
./bin/oneshot lanes
./bin/oneshot wo
```

The CLI package breaks out configuration, dispatch, batch dispatch, collection, diagnostics, escalation, lane inspection, and memory operations. The exact implementation of each command is not fully included in the supplied source samples, but tests confirm these areas are intended to be maintained:

```text
tests/
  test_argus_client.py
  test_direct_api.py
  test_dispatch_cmd.py
  test_dispatch_dry_run.py
  test_doctor.py
  test_lane_policy.py
  test_memory_cmd.py
  test_migration_baseline.py
  test_oneshot.bats
  test_opencode_adapter.py
```

### Installation and runtime integration

The repository provides multiple installation paths:

```bash
bash install.sh
curl -sSL https://raw.githubusercontent.com/Khamel83/oneshot/master/oneshot.sh | bash
```

The documented installation installs:

- Skills into `~/.claude/skills/`.
- `oneshot-update` and `secrets` into `~/.local/bin/`.
- Hooks into `~/.claude/hooks/`.

The repository also contains:

- `oneshot.sh`
- `install.sh`
- `bin/oneshot`
- `bin/dispatch`
- `githooks/post-commit`
- `hooks/janitor/`
- `ssh/` installation and aliases.
- `secrets/` encrypted environment files.
- `CENTRAL_SECRETS.md` and `SOPS_STANDALONE.md`.

Secrets are treated as a separate operational concern. The direct API helper reads credentials through environment variables or the `secrets` command, while the repository stores encrypted secret artifacts under `secrets/`.

### Evaluation and operational evidence

Evaluation data is organized under:

```text
eval/
  benchmarks/
  results/
  scripts/
  traces/
```

The benchmark tree includes classification holdout files and search fixtures. Dispatch traces are explicitly written under `eval/traces/`, making execution history inspectable without requiring a database.

Operational and policy documentation includes:

```text
docs/
  DELEGATION_MODEL.md
  LLM-OVERVIEW.md
  MACHINE_READINESS.md
  SEARCH_POLICY.md
  SKILLS.md
  WORKER_LANES.md
  WORKTREE_FLOW.md
  ZAI_TO_OPENCODE_GO_MIGRATION.md
  architecture/
  external/
  instructions/
  meta-harness/
  migration/
  research/
  sessions/
```

The repository contains migration and historical material under `archive/`, `docs/migration/`, and migration-named research documents. These should be treated as historical or transitional evidence unless directly connected to the active modules described above. The supplied history does not establish that the archived generations, the ZAI migration, or any planned multi-tenant work are currently active production capabilities.

### Configuration and dependency boundaries

The configuration layer separates concerns across:

- `workers.yaml`: worker availability, commands, plan expiry, and worker metadata.
- `lanes.yaml`: lane definitions and policy.
- `models.yaml`: model registry/configuration.
- `providers.yaml`: provider-level configuration.
- `search.yaml`: search/Argus configuration.
- `homelab.yaml`: project identity, host ownership, monitoring, observability, secrets broker metadata, and operational documentation pointers.

The README names Codex, Gemini CLI, Manus, OpenCode Go, OpenRouter, Claude Code, and related free/paid workers as possible external execution providers. Availability and preferred routing are policy/configuration concerns; the repository source does not itself guarantee that every named worker is installed or reachable.

## Canonical entry points

1. **Operating contract**
   - `AGENTS.md`
   - Defines operators, task classes, categories, lane preferences, dispatch protocol, worker invocation, Argus routing, and janitor constraints.

2. **Project orientation**
   - `README.md`
   - User-facing purpose, architecture summary, installation, and key commands.
   - `QUICKSTART.md`
   - Fast setup and command discovery.
   - `CLAUDE.md`, `CLAUDE.local.md`, and `.claude/rules/`
   - Claude Code operating instructions and local overrides.
   - `LLM-OVERVIEW.md`
   - This derived architectural briefing.

3. **CLI**
   - `bin/oneshot`
   - Main command-line entry point.
   - `oneshot_cli/__main__.py`
   - Python CLI launcher.
   - `oneshot_cli/dispatch_cmd.py`
   - Single-task dispatch command.
   - `oneshot_cli/dispatch_many_cmd.py`
   - Batch/manifest dispatch.
   - `oneshot_cli/collect_cmd.py`
   - Task/result collection.
   - `oneshot_cli/doctor_cmd.py`
   - Readiness and environment checks.
   - `oneshot_cli/escalate_cmd.py`
   - Worker escalation.
   - `oneshot_cli/lanes_cmd.py`
   - Lane inspection.
   - `oneshot_cli/memory_cmd.py`
   - Memory/context operations.

4. **Routing and planning**
   - `core/task_schema.py`
   - Task, category, class, size, and risk enums.
   - `core/plan_schema.py`
   - Machine-readable plans, steps, dependencies, and verification commands.
   - `core/router/resolve.py`
   - Resolver entry point.
   - `core/router/lane_policy.py`
   - Lane policy implementation.
   - `core/router/model_registry.py`
   - Model/provider registry integration.
   - `config/lanes.yaml`, `config/models.yaml`, `config/providers.yaml`, `config/workers.yaml`
   - Routing and worker configuration.

5. **Execution**
   - `core/dispatch/run.py`
   - Parallel worker dispatch, manifest handling, subprocess execution, trace persistence.
   - `core/dispatch/direct_api.py`
   - OpenAI-compatible API execution and secret masking.
   - `eval/traces/`
   - Dispatch evidence and output bundles.
   - `1shot/dispatch/`
   - Optional dispatch manifests and generated records.

6. **Search**
   - `core/search/argus_client.py`
   - Python Argus client.
   - `config/search.yaml`
   - Search configuration.
   - `docs/SEARCH_POLICY.md`
   - Search routing and usage policy.
   - Argus service endpoint documented in `AGENTS.md`: `http://100.112.130.100:8270/api/search`.

7. **Janitor and session intelligence**
   - `core/janitor/worker.py`
   - Background worker.
   - `core/janitor/jobs.py`
   - Job definitions/execution.
   - `core/janitor/digest.py`
   - Digest generation.
   - `core/janitor/inbox.py`
   - Inbox handling.
   - `core/janitor/recorder.py`
   - Session recording.
   - `core/janitor/hooks/`
   - Context, pre-compact, record, and session-end hooks.
   - `.claude/skills/janitor/`
   - Janitor operator skill.
   - `CONTEXT.md`, `TODO.md`, and `1shot/STATE.md`
   - Current operational memory surfaces.

8. **Installation and infrastructure**
   - `install.sh`
   - Local installation.
   - `oneshot.sh`
   - Fresh installation/update path.
   - `homelab.yaml`
   - Host/runtime ownership and observability metadata.
   - `docs/MACHINE_READINESS.md`
   - Machine readiness requirements.
   - `docs/WORKER_LANES.md`
   - Worker-lane behavior.
   - `docs/WORKTREE_FLOW.md`
   - Worktree workflow.
   - `ssh/install.sh` and `ssh/aliases.conf`
   - Remote-host setup.

9. **Verification**
   - `tests/`
   - Python, shell, dry-run, routing, search, API, CLI, memory, migration, and OpenCode adapter tests.
   - `scripts/check-clis.sh`, `scripts/check-connections.sh`, `scripts/check-mcps.sh`, `scripts/check-apis.sh`
   - Environment and connectivity checks.
   - `scripts/status.py` or the documented status command when enabled.
   - Status probe: currently disabled unless `JANITOR_RUN_STATUS_PROBE=1` is set.

<!-- janitor:brief-provenance
{"body_sha256": "bad0fcf1f9cf9f6872ef664fd50bb3ae81949a51fa98c738df98e7159327da91", "default_branch": "master", "generated_at": "2026-10-04T12:56:10+00:00", "input_dirty": false, "input_hashes": {"AGENTS.md": "bf4e2865ce9cb051e5ee29c42fe75d9d25a91e8d7b631b371d15bc5d71797155", "README.md": "27c949c2f486ccbed356aff88ace34eeb7cbd0b5dc114eeab13fa65b44fad48f", "core/__init__.py": "804cbf747cbeac8788ad05ccf7d9be44fb592fce9434c528cb6f2ccd9a216d4d", "core/dispatch/__init__.py": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855", "core/dispatch/direct_api.py": "ab86aef302dbb4b20a93ee165f760b27d217f489cabaacc761fed5e6a29fbeb2", "core/dispatch/run.py": "ea567c7e2b6afa0e2b722e14f15c54e5adc41933a1c179c94097f2628f6ec10e", "core/plan_schema.py": "86fcc199cfa5fa3de6b0b1dcc0220f33f936002b958dd5ec878f5940031c39b0", "core/task_schema.py": "629e7e34c76cde7348f6139938073e57094e5a16d0edac50b46311f2f7dea67e", "docs/LLM-OVERVIEW.md": "f2fc61e7755511bd5e3fd03dfe18d6ef789aef3490a01b44a4137e800c6cda97", "homelab.yaml": "2dc8bbba80a7859c9eee7461b07d631947453c2944d4527e54f954bc5639e839"}, "lifecycle": "archived", "observed_default_branch_sha": "d53dd13207fb5977094a3440558f272c818fba6d", "origin_repository": "Khamel83/oneshot", "prompt_sha256": "888308c0955a2c056f9d2c288777c7393432b60815497459a16e74f0256c47ba", "repository": "Khamel83/oneshot", "repository_id": "R_kgDOQan2TQ", "schema": "janitor.brief/v1", "source_observed_at": "2026-10-04T12:53:40+00:00", "source_sha": "2d59b0223b504d7296ddaa695b73ae9095b215fd", "source_status": "local_commit", "visibility": "public"}
-->
