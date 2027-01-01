---
name: local-agent-qa-qtask
description: "2027-01-01 guarded replacement for Cline: `qa` / `qtask` (Qwen Code 0.36.0 + hooks + bubblewrap); branch local-agent unmerged; builder-history A/B running as unit bench-ctx"
metadata:
  type: project
---

The user asked for a client that runs "smooth and efficient with guardrails and validations" after [[qwen-cline-open-ended-failure]].
Built in branch `local-agent` (worktree ~/agent-ci-local-agent, contrib/local-agent/README.md); installed in ~/.local/bin and ~/.qwen.

- Live proof: same kind of dead source ended in 49 s with "BLOCKED" and no fake files; two forced summaries kept the exact request.
- Traps: Qwen Code's `tools.executionSandbox` silently disables ALL hooks (so `box` = bubblewrap wraps the process);
  a finish hook that refuses "blocked" makes the model fabricate; parallel sessions evict each other's prompt cache.
- Cline: window 131072, no auto-approval of all commands or of edits outside the project, rules in ~/Documents/Cline/Rules;
  backup ~/.cline/backup-2027-01-01.
- Gateway: `estimate_tokens` counts tool calls since 2027-01-01 (live, uncommitted, next to the user's own 3D-print changes).
- agent-ci `models.builder.context_tokens` (default 0 = off): A/B stage `ctx`, arm CT, vs the L27 rows of stage q4 in
  ~/replay/bench/results.jsonl (8 long tasks, L27 passed 5). Worktree ~/agent-ci-bench-condenser, unit `bench-ctx`.

- **The user does not want terminal commands** ("I wont work with commands"): the main way in is the browser, gateway menu
  "Assistant" -> http://localhost:4170 (`qwen-web.service`, user unit, loopback only). Projects are added there; default ~/qwen-projects.
  Each command is kernel-confined to the project; going outside needs a click ("Yes, allow once"). Proven live.

**Why:** the drift came from a wrong window and no stop rule, not only from the model.
**How to apply:** turn `context_tokens` on live only if CT beats L27. Run the bench with ~/agent-ci-replay-bench/.venv
(OpenHands 1.66.0, the baseline's); the live venv has 1.53.0. The bench builds its own builder: new settings must be passed in bench.py too.
