# LLM-OVERVIEW — oneshot
> Current compressed briefing. Updated 2026-09-27. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
ONE_SHOT (v14.3) is an orchestration control plane and multi-model execution framework designed for Claude Code. It enforces a strict operational separation: Claude Code functions exclusively as high-level planner and reviewer, delegating bounded implementation, research, testing, and drafting tasks to external execution workers (OpenAI Codex, Google Gemini CLI, GLM-5/zai, OpenCode Go, and OpenRouter). Task routing is governed by class and category lane policies. The Janitor subsystem runs in the background using zero-cost models to maintain repository context, indexes, and session records. The framework also manages cross-machine SSH dispatch, encrypted SOPS secrets, and execution evaluation traces.

## Machine & Host Ownership
- **Production Host**: `mba` (`homelab.yaml` specifies `runtime.production.host: mba`, unit `oneshot`, sync mode `pull-on-demand`, lifecycle `development`, owner `homelab`).
- **Remote Worker Execution Hosts (SSH over Tailscale)**:
  - `oci-ts`: Hosts remote Codex execution runs (`ssh oci-ts "cd ~/github/PROJECT && unset OPENAI_API_KEY && codex exec --sandbox danger-full-access '...'"`).
  - `macmini-ts`: Hosts remote Gemini CLI execution runs (`ssh macmini-ts "cd ~/github/PROJECT && gemini '...'"`).
- **Service & Search Host**:
  - `100.112.130.100:8270`: Tailscale host running the Argus web search service (accessed via HTTP POST `/api/search` and Claude Code MCP tool `mcp__argus__search_web`).
- **Local Runtime**: Local workstation execution environment; live status probe script (`scripts/status.py`) is disabled by default unless `JANITOR_RUN_STATUS_PROBE=1` is set.

## What is actually built
The repository consists of Python core orchestration modules, CLI command implementations, YAML-driven policy configurations, Claude Code extensions, and evaluation harnesses:

### 1. Core Routing & Classification (`core/`)
- **`core/task_schema.py`**: Defines core domain enums and dataclasses:
  - `TaskSize`: `small`, `medium`, `large`.
  - `RiskLevel`: `low`, `medium`, `high`.
  - `TaskCategory`: `coding`, `research`, `writing`, `review`, `general`.
  - `TaskClass`: Enums including `plan`, `research`, `search_sweep`, `implement_small`, `implement_medium`, `test_write`, `review_diff`, `adversarial_review`, `doc_draft`, `summarize_findings`, `janitor_summarize`, `janitor_extract`.
- **`core/plan_schema.py`**: Machine-readable plan structures complementing `ROADMAP.md`:
  - `StepAction`: `explore`, `add_tests`, `implement`, `refactor`, `verify`, `document`, `configure`.
  - `VerifyType`: `test`, `lint`, `typecheck`, `acceptance`, `diff_review`.
  - Dataclasses: `PlanStep` (tracks action, description, target files, dependencies), `VerifyStep` (command and verification type), and `Plan` (objective, assumptions, steps).
- **`core/router/`**:
  - `resolve.py`: Dynamic resolver mapping `--class` and `--category` to lane assignments and ordered worker priority list.
  - `lane_policy.py`: Implements lane-selection logic across `premium`, `balanced`, `cheap`, `research`, and `janitor` tiers.
  - `model_registry.py`: Registry and capability index of underlying LLM models and endpoints.
- **Routing Configuration (`config/`)**:
  - `config/lanes.yaml`, `config/workers.yaml`, `config/models.yaml`, `config/providers.yaml`: Define intelligence tiers, hourly/monthly cost profiles, plan expirations (e.g., ZAI plan expiry fallback to OpenRouter via `shot`), and runner invocation commands.

### 2. Dispatch Engine & API Runners (`core/dispatch/`)
- **`core/dispatch/run.py`**: Execution engine supporting single and concurrent multi-worker dispatches (`--parallel N`), manifest queue processing (`--manifest`), and process pooling. Writes execution traces to `eval/traces/{date}/{task_class}-{HHMMSS}-{worker}/`:
  - `trace.json`: Structured trace containing execution metrics and status.
  - `prompt.md`: Rendered self-contained prompt dispatched to worker.
  - `output.raw`: Raw standard output and error captured from worker process.
  - `manifest.md`: Generated summary manifest derived from trace data.
- **`core/dispatch/direct_api.py`**: Direct OpenAI-compatible HTTP client for models that do not require terminal or shell access (used for summaries, extractions, classifications). Handles automatic redaction of API keys (`_mask_secrets`) and retrieves `OPENCODE_GO_API_KEY` from environment or via `secrets get`.

### 3. Janitor Background Subsystem (`core/janitor/`)
- **Engine & Handlers**: `worker.py`, `recorder.py`, `digest.py`, `inbox.py`, `jobs.py`.
- **Hooks (`core/janitor/hooks/` and `hooks/janitor/`)**: `context.sh`, `pre-compact.sh`, `record.sh`, `session-end.sh`. Captures session state, updates `CONTEXT.md` and `TODO.md`, and indexes worktrees without consuming premium model quotas.

### 4. Search Client (`core/search/`)
- **`core/search/argus_client.py`**: Integrates search requests with Argus HTTP endpoint (`http://100.112.130.100:8270/api/search`), configured through `config/search.yaml`.

### 5. CLI Application (`oneshot_cli/` & `bin/`)
- **`oneshot_cli/`**: Python CLI package providing command handlers:
  - `dispatch_cmd.py`, `dispatch_many_cmd.py`: Task dispatching and parallel batch runner.
  - `collect_cmd.py`: Output collection and verification against task criteria.
  - `doctor_cmd.py`: Environment, CLI, API key, and connectivity diagnostics.
  - `escalate_cmd.py`: Worker tier escalation for failing tasks.
  - `lanes_cmd.py`: Inspection of defined routing lanes and provider health.
  - `memory.py`: Workspace memory indexing and retrieval commands.
  - `config.py`: Local runtime configuration resolution.
- **Executables (`bin/`)**:
  - `bin/oneshot`: Primary CLI executable entry point.
  - `bin/dispatch`: Task dispatch wrapper.

### 6. Claude Code Integration Framework (`.claude/`)
- **Skills (`.claude/skills/`)**: 15 operator/workflow prompts:
  - Operators: `/short` (rapid iteration), `/full` (structured intake, milestone tracking, auto-handoff checkpoints at 50% and 70%), `/conduct` (multi-model orchestration loop with blocking clarifying intake).
  - Utilities: `debug`, `doc`, `freesearch`, `handoff`, `janitor`, `research`, `restore`, `secrets`, `tdd`, `update`, `vision`, and shared modules (`_shared/dispatch.md`, `_shared/providers.md`).
- **Hooks (`.claude/hooks/`)**: `auto-handoff.sh`, `delegation-log-hook.sh`, `docs-check.sh`, `lessons-inject.sh`, `session-cleanup.sh`, `statusline.sh`.
- **Rules (`.claude/rules/`)**: Behavioral governance rules including `delegation-enforcement.md`, `delegation.md`, `core.md`, `cli.md`, `codex.md`, `service.md`, `web.md`, `khamel-mode.md`.

### 7. Evaluation, Secrets & Operational State
- **`eval/`**: Holdout benchmarks (`eval/benchmarks/classification/`, `eval/benchmarks/search/`), test scripts (`eval/scripts/`), and trace logs (`eval/traces/`).
- **`secrets/`**: Encrypted secrets (`*.env.encrypted`) decrypted using SOPS and audited via `scripts/audit-secrets.sh`.
- **`1shot/`**: Operational artifacts containing project specifications, memory architecture specs, task queues (`tasks.json`), `BLOCKERS.md`, `ROADMAP.md`, and dispatch manifests (`1shot/dispatch/`).

## Canonical entry points
- **CLI Commands**:
  - `./bin/oneshot dispatch --lane <lane> --task "<task>"`: Dispatches a task to an assigned worker lane.
  - `./bin/oneshot status [TASK_ID]`: Displays task execution state.
  - `./bin/oneshot collect <TASK_ID>`: Collects worker output and validates completion.
  - `./bin/oneshot review <TASK_ID>`: Triggers review of generated worker diffs.
  - `./bin/oneshot lanes`: Lists configured routing lanes and available workers.
  - `./bin/oneshot doctor`: Runs diagnostic health checks on tools, CLIs, and API connectivity.
- **Python Module Invocations**:
  - `python3 -m core.router.resolve --class <class> --category <category>`: Resolves lane and priority worker order for a task.
  - `python -m core.dispatch.run --class <class> --prompt "<prompt>" [--parallel N] [--manifest <path>]`: Executes worker dispatch and writes trace bundles.
  - `python3 -m oneshot_cli`: Direct entry point into the CLI package.
- **Claude Code Interactive Operators**:
  - `/short`: Fast task intake and immediate background worker dispatch.
  - `/full`: Phased project intake, structured milestones, and automated handoffs.
  - `/conduct`: Multi-model orchestration loop resolving tasks against the routing table.
- **Setup & Verification Scripts**:
  - `bash install.sh`: Installs skills to `~/.claude/skills/`, hooks to `~/.claude/hooks/`, and binaries to `~/.local/bin/`.
  - `scripts/check-clis.sh`, `scripts/check-apis.sh`, `scripts/check-connections.sh`: Validates worker endpoints and credentials.
