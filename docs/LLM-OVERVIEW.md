<!-- janitor:begin:overview -->
<!-- janitor:fingerprint:overview sha256=d72fad9f6e214aca7af8221209ba0ed3f2ae09ef263604f813eccbfa61e5a229 managed=7c9ff9dbc36697a1a66c59cbbc0242bd212cf18245576016e62c502ae645e92d -->
# LLM-OVERVIEW — oneshot
> Current compressed briefing. Updated 2026-09-25. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
`oneshot` is a multi-model orchestration control plane and skill framework for Claude Code (operating under contract v14). It enforces a strict separation between planning and execution: Claude Code functions solely as planner, reviewer, and architect, while bounded implementation, test writing, documentation drafting, and search sweeps are delegated to external worker CLIs (such as OpenAI Codex, Google Gemini CLI, Manus, OpenCode Go, GLM, and OpenRouter). Task routing is driven by lane-based policies (`premium`, `balanced`, `cheap`, `research`, `janitor`) resolving task classes and categories. The repository also provides automated background repository intelligence (Janitor), centralized web and documentation retrieval (Argus), encrypted credential management (SOPS/Age secrets vault), and git worktree isolation.

## Machine & Host Ownership
- **Homelab (`homelab` / `homelab-ts`, `100.112.130.100:8270`)**:
  - Hosts the central Argus documentation and search service via HTTP API.
  - Stores canonical documentation and research corpora under `/mnt/main-drive/appdata/argus/docs/cache`, `/mnt/main-drive/appdata/argus/docs/research`, and `/mnt/main-drive/appdata/argus/imports/docs-cache`.
  - Runs Janitor cron jobs (e.g., 3am UTC) and hosts Docker Compose services managed via `hl remote-recreate-SERVICE`.
- **Oracle Cloud Infrastructure (`oci-dev` / `oci-ts`)**:
  - Target environment for running Python systemd service units and remote SSH worker dispatch.
- **Mac Mini (`macmini-ts`)**:
  - Remote host available for SSH-dispatched worker execution (e.g., Gemini CLI).
- **Local Client / Workstation (`~/github/oneshot`)**:
  - Holds the encrypted SOPS/Age secrets vault in `secrets/` using `~/.age/key.txt`.
  - Installs CLI binaries (`oneshot-update`, `secrets`) to `~/.local/bin/`, Claude skills to `~/.claude/skills/`, and hook integrations to `~/.claude/hooks/`.
  - Resolves local documentation cache mirrors at `${DOCS_CACHE:-$HOME/.local/share/argus/argus/docs/cache}` (legacy `~/github/docs-cache`).
  - Stores encrypted session histories in `docs/sessions/*.md.age`.

## What is actually built
- **`core/`**: Python backend subsystems:
  - `core/router/`: Routing resolution engine (`core.router.resolve`) mapping task classes and categories to execution lanes and prioritized worker sequences using `config/lanes.yaml`, `config/workers.yaml`, and `config/models.yaml`.
  - `core/dispatch/run.py`: Subprocess dispatch harness that executes worker CLI commands, applies sandboxing flags, tracks task IDs, and records execution traces in `eval/traces/`.
  - `core/janitor/`: Background repository intelligence (`worker.py`, `recorder.py`, `jobs.py`). Uses hooks to stream file actions to `.janitor/events.jsonl` and generates signal reports in `.janitor/` (`test-gaps.json`, `code-smells.json`, `config-drift.json`, `dep-graph.json`, `doc-staleness.json`, `knowledge-risk.json`, `onboarding.md`, `patterns.json`, `project-type.json`, `recent-focus.json`).
  - `core/search/argus_client.py`: Python client for Argus supporting `discovery`, `grounding`, `recovery`, and `research` search modes, site capture summaries, dead-article recovery, and research pack synthesis.
  - `core/plan_schema.py`: Schema definitions for generating machine-readable plans (`1shot/plan.json`).
- **`oneshot_cli/` & `bin/oneshot`**: Click-based CLI entry point exposing task dispatching, multi-task dispatch, task collection, review, status checks, worktree isolation, lane inspection, escalation, memory management, and diagnostic checks.
- **`config/`**: YAML routing definitions, model aliases, worker harnesses, credentials, and search configuration (`lanes.yaml`, `workers.yaml`, `models.yaml`, `providers.yaml`, `search.yaml`), plus gitignored runtime configs in `.oneshot/config/`.
- **`secrets/`**: Encrypted secrets vault using SOPS and Age, manipulated via the `secrets` CLI.
- **`.claude/`**: Claude Code customization tree:
  - `.claude/skills/` and `.claude/commands/`: 15 operator and utility workflows, including `/conduct`, `/full`, `/short`, `/debug`, `/tdd`, `/adversarial-review`, `/dispatch`, `/escalate-worker`, `/doc`, `/freesearch`, `/research`, `/handoff`, `/restore`, `/janitor`, `/update`, `/secrets`, and `/vision`.
  - `.claude/rules/`: Progressive disclosure rules (`core.md`, `khamel-mode.md`, `web.md`, `cli.md`, `service.md`) auto-detected from repository markers.
  - `.claude/agents/`: Agent specification templates (`INDEX.md`, `TEMPLATE.md`), verified via `scripts/validate-agents.py`.
  - `.claude/memory/`: Shared cross-session memory file (`memory.md`).
  - `.claude/hooks/`: Tool execution hooks feeding Janitor event logging.
- **`.opencode/`**: OpenCode compatibility projection (`AGENTS.md`, `opencode.json`).
- **`1shot/`**: Standard project operational workspace storing session context (`PROJECT.md`), state transitions (`STATE.md`), roadmaps (`ROADMAP.md`), decisions (`DECISIONS.md`), blockers (`BLOCKERS.md`), exploration traces (`explore.json`), plan specs (`plan.json`), dispatch manifests (`dispatch/`), and handoffs (`handoffs/`).
- **`docs/`**: Authoritative operator instructions (`docs/instructions/`), external tool caches (`docs/external/` for Codex, Gemini CLI, OpenCode), and encrypted session history (`docs/sessions/`).
- **Operational Status & Verified Constraints**:
  - `glm_claude` worker plan expired 2026-05-02 and self-disables.
  - OpenCode Go integrations require `OPENCODE_GO_API_KEY`.
  - Cross-repo memory is SQLite-backed and reports degraded mode when SQLite storage is unavailable.
  - Janitor LLM jobs require `OPENROUTER_API_KEY` (pure-compute jobs run without it).

## Canonical entry points
- **CLI Commands (`bin/oneshot` via `python3 -m oneshot_cli`)**:
  - `./bin/oneshot dispatch --lane <lane> --task-file <path> [--allow-dirty]`: Dispatches a bounded task specification to external workers.
  - `./bin/oneshot dispatch-many --lane <lane> --task-file <file1> --task-file <file2>`: Executes parallel tasks across workers.
  - `./bin/oneshot review <task-id>` / `./bin/oneshot collect <task-id>`: Inspects and collects worker output.
  - `./bin/oneshot status [task-id]`: Checks worker task execution status.
  - `./bin/oneshot escalate <task-id> --lane <new-lane>`: Promotes a failed task to a stronger lane.
  - `./bin/oneshot lanes`: Inspects available execution lanes, models, and worker readiness.
  - `./bin/oneshot worktree <create|list|remove>`: Manages git worktrees for worker tasks.
  - `./bin/oneshot memory <scaffold|promote|retrieve|index|search|abstract>`: Operates cross-repo memory.
  - `./bin/oneshot doctor`: Runs readiness checks on local tools, providers, and environment paths.
- **Python Modules**:
  - `python3 -m core.router.resolve --class <class> --category <category>`: Resolves lane and worker order for a task.
  - `core.dispatch.run`: Executes worker CLI invocations programmatically.
  - `core.search.argus_client`: Interacts programmatically with Argus search and site capture.
- **System and Shell Scripts**:
  - `secrets <get|set|list|init>`: CLI for managing the SOPS/Age vault.
  - `oneshot-update`: Updates the local harness from GitHub.
  - `shot "<task>"`: Auto-routing shell command (GLM free to OpenRouter fallback).
  - `zai`: Direct shell invocation of Claude Code using GLM-5-turbo.
  - `or` / `or --code`: Direct shell invocation targeting OpenRouter models (or Qwen3-Coder).
- **Claude Code Operators & Slash Commands**:
  - `/conduct`: Multi-model PMO orchestrator with mandatory external worker dispatch.
  - `/full`: Full operator for major projects, structured planning, milestones, and challenge reviews.
  - `/short`: Quick iterative task burn-down loop.
  - `/dispatch`: Bounded task prompt builder and dispatcher.
  - `/escalate-worker`: Task escalation workflow across lanes (`cheap` → `routine_coder` → `strong_reasoning` → `premium_reasoning`).
  - `/debug`: 4-phase systematic debugging protocol (investigate, analyze, hypothesize, fix).
  - `/adversarial-review`: Independent design critique via Gemini CLI or Codex.
  - `/doc` & `/freesearch`: Argus search, documentation caching, and site capture.
  - `/handoff` & `/restore`: Context preservation before `/clear` and session restoration.
  - `/janitor`: Debriefs on background health signals, test gaps, and repository staleness.
<!-- janitor:end:overview -->
