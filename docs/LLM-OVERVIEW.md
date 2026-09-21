# LLM-OVERVIEW — oneshot
> Current compressed briefing. Updated 2026-09-19. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
ONE_SHOT (v14.3) is an orchestration control plane and multi-model execution framework built for Claude Code. It enforces a strict operational separation: Claude Code functions as the lead planner, intake coordinator, and diff reviewer, while discrete implementation, search sweeps, test generation, and documentation drafting tasks are routed to cost-tiered execution workers (`codex`, `gemini_cli`, `glm_claude`/`zai`, `openrouter/free`, and manual opt-in `claw_code`). The repository implements a policy-driven router, a parallel dispatch engine generating structured trace evaluations, an OpenAI-compatible direct API client, a zero-marginal-cost background maintenance daemon (`janitor`), and CLI/agent extension bundles (slash commands, skills, hooks, and SSH remote dispatch topologies).

## Machine & Host Ownership
- **Primary / Production Host (`mba`)**: Specified in `homelab.yaml` (`runtime.production.host: mba`, unit `oneshot`, sync mode `pull-on-demand`, lifecycle `development`). Acts as the development control plane, secret consumer, and local CLI runtime.
- **Remote Execution Nodes (`oci-ts`, `macmini-ts`)**: Configured in `AGENTS.md` for SSH-based remote worker execution:
  - `oci-ts`: Headless Codex execution host via `ssh oci-ts "cd ~/github/PROJECT && unset OPENAI_API_KEY && codex exec --sandbox danger-full-access 'prompt'"`.
  - `macmini-ts`: Headless Gemini execution host via `ssh macmini-ts "cd ~/github/PROJECT && gemini 'prompt'"`.
- **Argus Search Host (`homelab`)**: Dedicated homelab host reachable at `http://100.112.130.100:8270/api/search`, exposing centralized web search via HTTP API and Claude Code MCP tool integration (`mcp__argus__search_web`).
- **Live Status Probe State**: Live probe execution is disabled in the environment unless explicitly activated via `JANITOR_RUN_STATUS_PROBE=1` targeting `scripts/status.py`.

## What is actually built
- **Routing Engine (`core/router/`, `config/lanes.yaml`, `config/workers.yaml`, `config/models.yaml`, `config/providers.yaml`)**:
  - `lane_policy.py`: Maps task class and category pairs to operational lanes (`premium`, `balanced`, `cheap`, `research`, `janitor`).
  - `model_registry.py`: Maintains capabilities, token costs, invocation syntax, and plan expiration metadata (`plan_expires` for ZAI/GLM plans with fallback to OpenRouter).
  - `resolve.py`: CLI resolver determining ordered worker fallbacks based on `TaskClass` and `TaskCategory`.
- **Data & Plan Schemas (`core/task_schema.py`, `core/plan_schema.py`)**:
  - `task_schema.py`: Type definitions including `TaskSize` (`small`, `medium`, `large`), `RiskLevel` (`low`, `medium`, `high`), `TaskCategory` (`coding`, `research`, `writing`, `review`, `general`), and `TaskClass` (`plan`, `research`, `search_sweep`, `implement_small`, `implement_medium`, `test_write`, `review_diff`, `adversarial_review`, `doc_draft`, `summarize_findings`, `janitor_summarize`, `janitor_extract`).
  - `plan_schema.py`: Structured planning schemas containing `StepAction` (`explore`, `add_tests`, `implement`, `refactor`, `verify`, `document`, `configure`), `VerifyType` (`test`, `lint`, `typecheck`, `acceptance`, `diff_review`), `PlanStep` (`id`, `action`, `description`, `files`, `depends_on`), `VerifyStep` (`verify_type`, `command`, `description`), and root `Plan` (`objective`, `assumptions`, `steps`).
- **Dispatch Subsystem (`core/dispatch/`)**:
  - `run.py`: Parallel worker dispatch runner using Python's `ProcessPoolExecutor`. Renders self-contained worker prompts, executes local subprocesses or remote SSH commands, enforces non-shared worker state, and writes structured trace bundles to `eval/traces/{date}/{task_class}-{HHMMSS}-{worker}/` (`trace.json`, `prompt.md`, `output.raw`, `manifest.md`). Can also emit manifests to `1shot/dispatch/{id}.md`.
  - `direct_api.py`: Lightweight OpenAI-compatible direct HTTP client (via `urllib.request`) for non-shell tasks (summaries, classification). Features automated token retrieval via `secrets get OPENCODE_GO_API_KEY`, regex credential masking (`_mask_secrets`), and a 120s timeout.
- **Janitor Daemon & Maintenance Subsystem (`core/janitor/`, `hooks/janitor`, `githooks/post-commit`)**:
  - Background daemon operating strictly on zero-cost OpenRouter free tiers (`openrouter/free`).
  - Automatically sweeps `CONTEXT.md` and `TODO.md`, logs branch and worktree inventories, and records session intelligence without consuming user token quota.
- **CLI Interface (`oneshot_cli/`, `bin/oneshot`, `bin/dispatch`)**:
  - Comprehensive Python CLI package providing command modules: `dispatch_cmd.py`, `dispatch_many_cmd.py`, `collect_cmd.py`, `doctor_cmd.py` (system readiness audits), `escalate_cmd.py`, `lanes_cmd.py` (lane configuration visualization), `memory.py`, and `config.py`.
  - Shell entry points in `bin/` providing operational dispatch and administration commands.
- **Search Integration (`core/search/`, `config/search.yaml`)**:
  - Client library and configuration for external web search through the Argus API and Claude Code MCP server.
- **Secrets Management & Diagnostic Tooling (`secrets/`, `scripts/`, `ssh/`)**:
  - Encrypted environment files (`secrets/*.env.encrypted`) managed under SOPS (`api`, `argus`, `convex`, `cloudflare`, `backup-snapshot`).
  - System diagnostics and maintenance scripts: `audit-secrets.sh`, `check-apis.sh`, `check-backup.sh`, `check-clis.sh`, `check-connections.sh`, `check-glm.sh`, `check-mcps.sh`, `beads-sync.sh`, and `build_instructions.py`.
- **Evaluation & Benchmarking (`eval/`)**:
  - Verification harness storing benchmark datasets (`eval/benchmarks/`), evaluation runs (`eval/results/`), and execution logs (`eval/traces/`).

## Canonical entry points
- **CLI Utilities**:
  - `./bin/oneshot dispatch --lane <lane> --task "<task>"`: Dispatches a task to a designated lane or worker.
  - `./bin/oneshot status [TASK_ID]`: Inspects current or past execution status.
  - `./bin/oneshot collect TASK_ID`: Collects output and artifacts for a dispatched task.
  - `./bin/oneshot review TASK_ID`: Initiates diff review for completed worker tasks.
  - `./bin/oneshot lanes`: Lists configured lanes and worker priority hierarchies.
  - `./bin/oneshot doctor`: Runs dependency, CLI binary, and secret readiness checks.
  - `./bin/dispatch`: Direct script wrapper for dispatch operations.
- **Python Module Execution**:
  - `python3 -m core.router.resolve --class <class> --category <category>`: Resolves the prioritized worker chain.
  - `python3 -m core.dispatch.run --class <class> --prompt "<prompt>" [--parallel <n>] [--output <dir>] [--manifest <dir>]`: Dispatches single or batched parallel tasks.
  - `python3 -m oneshot_cli`: Directly executes the CLI application package.
  - `python3 scripts/status.py` (with `JANITOR_RUN_STATUS_PROBE=1`): Runs the live status probe across components.
- **Claude Code Operational Protocols (`AGENTS.md`)**:
  - `/short`: Fast iteration protocol loading recent git commits, `TaskList`, `DECISIONS.md`, and `BLOCKERS.md` before dispatching bounded worker tasks.
  - `/full`: Structured multi-phase execution managing `IMPLEMENTATION_CONTEXT.md`, intake constraints, milestone phases, and context checkpoints (handoff at 70%).
  - `/conduct`: Multi-model orchestration loop with mandatory intake clarifying questions, table-based routing, and parallel worker dispatch.
- **Installation & Provisioning**:
  - `bash install.sh`: Local installation deploying skills to `~/.claude/skills/`, hooks to `~/.claude/hooks/`, and binaries (`oneshot-update`, `secrets`) to `~/.local/bin/`.
  - `curl -sSL https://raw.githubusercontent.com/Khamel83/oneshot/master/oneshot.sh | bash`: Bootstrap installer for fresh remote or container environments.
