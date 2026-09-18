<!-- janitor:begin:branches -->
## Branch and Worktree Review
Base: refs/remotes/origin/master @ caf6ee6be76728043f917a84303f2b34fbc2e015
Freshness: current

| Branch | Class | Sources | Merged | Ahead/behind | Worktree | Evidence |
| --- | --- | --- | --- | --- | --- | --- |
| auto-wip/20260912-210848 | abandoned_auto_wip | local | no | +22/-10 | unattached | subject: chore: daily backup snapshot 2026-09-07; paths: homelab.yaml, secrets/backup-snapshot.env.encrypted |
| janitor/test-doctor-coverage | stale | origin/janitor/test-doctor-coverage | no | +18/-69 | unattached | subject: Add comprehensive tests for doctor_cmd.py; paths: .claude/memory/learnings.md, .claude/rules/delegation-enforcement.md, .claude/skills/_shared/dispatch.md, .claude/skills/conduct/SKILL.md, .claude/skills/debug/SKILL.md |
| codex/argus-mcp-startup | stale | origin/codex/argus-mcp-startup | no | +17/-69 | unattached | subject: Disable janitor background memory export; paths: .claude/memory/learnings.md, .claude/rules/delegation-enforcement.md, .claude/skills/_shared/dispatch.md, .claude/skills/conduct/SKILL.md, .claude/skills/debug/SKILL.md |
| worker/routine_coder-20260427-195010-tuhq | stale | origin/worker/routine_coder-20260427-195010-tuhq | no | +1/-95 | unattached | subject: feat: add hello CLI command; paths: oneshot_cli/__main__.py, oneshot_cli/hello_cmd.py |
| worker/cheap_fast-20260427-194828-4fg8 | stale | origin/worker/cheap_fast-20260427-194828-4fg8 | no | +1/-95 | unattached | subject: feat: create test_output.txt with validation message; paths: test_output.txt |
| worker/routine_coder-20260427-194114-ecyh | stale | origin/worker/routine_coder-20260427-194114-ecyh | no | +1/-95 | unattached | subject: add lanes table renderer comment; paths: oneshot_cli/lanes_cmd.py |
| worker/routine_coder-20260427-193941-2ija | stale | origin/worker/routine_coder-20260427-193941-2ija | no | +1/-95 | unattached | subject: feat: add lanes table renderer comment; paths: oneshot_cli/lanes_cmd.py |
| claude/oneshot-janitor-design-JhsJy | stale | origin/claude/oneshot-janitor-design-JhsJy | no | +5/-143 | unattached | subject: feat: complete dispatch + janitor finalization (7 improvements + SSH stub); paths: .github/workflows/dispatch-trigger.yml, .janitor/blockers.json, .janitor/code-smells.json, .janitor/critical-files.json, .janitor/cron-runs.log |
| claude/setup-claude-md-yIJe3 | stale | origin/claude/setup-claude-md-yIJe3 | no | +5/-230 | unattached | subject: Remove delegation v12.2 span/trajectory/reward system; paths: .claude/hooks/sync-global.sh, .claude/rules/core.md, .claude/rules/delegation.md, .claude/settings.json, .claude/skills/INDEX.md |
| claude/save-stack-config-TR6QO | stale | origin/claude/save-stack-config-TR6QO | no | +3/-302 | unattached | subject: Replace old stack (Convex/Next.js/Clerk/Vercel) with new stack; paths: .claude/hooks/context-v8.py, .claude/infrastructure/STACK.md, .claude/rules/README.md, .claude/rules/cli.md, .claude/rules/khamel-mode.md |
| claude/rethink-memory-system-WuY9z | stale | origin/claude/rethink-memory-system-WuY9z | no | +1/-335 | unattached | subject: feat: add audit-secrets.sh script for security validation; paths: .env.skillsmp, .gitignore, scripts/audit-secrets.sh, secrets/.sops.yaml.bak |
| claude/oneshot-thinking-modes-01TogjqcoH9MPqhHMGUFTC2i | stale | origin/claude/oneshot-thinking-modes-01TogjqcoH9MPqhHMGUFTC2i | no | +1/-430 | unattached | subject: feat: add architectural patterns section to AGENTS.md; paths: AGENTS.md |
| master | active | local, origin/master | no | +29/-10 | clean | subject: chore: daily backup snapshot 2026-09-17; paths: CONTEXT.md, TODO.md, homelab.yaml, secrets/backup-snapshot.env.encrypted |
| janitor/docs-2a32c8c2d3b401c5ca35c0213cc5df87eec39f87 | active | origin/janitor/docs-2a32c8c2d3b401c5ca35c0213cc5df87eec39f87 | yes | +0/-2 | unattached | subject: docs: reconcile repository context and TODOs |
| janitor/docs-0923b6230c00520df037003aa803135935e04f82 | active | origin/janitor/docs-0923b6230c00520df037003aa803135935e04f82 | yes | +0/-4 | unattached | subject: docs: reconcile repository context and TODOs |
| codex/add-manus-integration-to-onshot | stale | origin/codex/add-manus-integration-to-onshot | yes | +0/-81 | unattached | subject: Fix Manus v2 API lifecycle integration in dispatch runner |
| claude/integrate-agent-lightning-QXAKk | stale | origin/claude/integrate-agent-lightning-QXAKk | yes | +0/-262 | unattached | subject: feat: Integrate Agent Lightning concepts into ONE_SHOT delegation (v12.2) |
| claude/ai-delegation-research-3HdfP | stale | origin/claude/ai-delegation-research-3HdfP | yes | +0/-266 | unattached | subject: docs: add hook script and settings patch as in-repo references |
| claude/setup-beads-integration-cufHF | stale | origin/claude/setup-beads-integration-cufHF | yes | +0/-321 | unattached | subject: feat: add work discipline principles from claude-code-best-practice |
| backup-my-oneshot-v1.7 | stale | origin/backup-my-oneshot-v1.7 | yes | +0/-456 | unattached | subject: feat: release ONE_SHOT v1.7 - Security-Enhanced with Battle-Tested Patterns |
<!-- janitor:end:branches -->
<!-- janitor:begin:recent -->
Active focus is minimal: the only recent change is an automated daily backup snapshot of the encrypted secrets bundle, with no source, test, or documentation commits in the window.

- `41cd922` chore: daily backup snapshot 2026-09-17 refreshed `secrets/backup-snapshot.env.encrypted` (70 insertions / 70 deletions, 1 file changed).
- Working tree is clean at HEAD `41cd922` on `master`; no dirty or untracked files to review.
- Watch item: the sole tracked artifact in this diff is encrypted, so changes are not reviewable in plaintext — validate via restore/decrypt rather than diff inspection.
<!-- janitor:end:recent -->
