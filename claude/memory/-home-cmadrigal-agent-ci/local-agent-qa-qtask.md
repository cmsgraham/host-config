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

- **Silent tool calls (fixed 2027-01-01 15:25):** Ollama sends nothing while a model writes a long tool call, so the gateway
  watchdog cut every file over ~3.6k tokens as "no output". It now reads the runner's `n_gen` lines as progress (gateway.py, uncommitted).
  Symptom: same step "Processing" for 10+ min; check `journalctl -u ollama-gateway -g aborted`.
- A/B so far: CT 3/3 (2.21, 3.13, 3.65; 2.21 fails held-out), L27 had 2/3. Other 5 tasks: timer `bench-ctx-night` 01-01 23:30.
  The bench quits by itself when the Assistant is in use (now run with --wait).

- **Approving each command annoyed the user** (2027-01-01); chosen fix: trusted folders (`~/.qwen/guard/trusted.txt`: qwen-projects,
  Downloads, Documents, Desktop, and the OneDrive ones, which are the real Desktop/Documents). Deletes there go to
  `C:\\Users\\crist\\Assistant trash` or `~/Assistant trash`; only outside work, installs, services, publishing and secrets ask.

- **Task card + checks + reviewer (live 2027-01-01 evening):** Qwen proposes a card, the user says "ok", check.py runs the card's
  checks in a real Chromium (two-tab step included), gemma4:31b reviews; the "Claude review" switch beside the message box sends
  that review to Claude instead (a full task with it ON is still unproven). Stop hook limit patched 60 s -> 15 min (stop-limit.mjs).
- **Thinking limit: tested, left OFF** (gateway `ASSISTANT_THINK_LIMIT`, thinkcap.py, uncommitted). 7 of 276 steps held 28% of output,
  but a cut model guesses: hard counting question right uncut, wrong when cut at 2000 and 5000. Qwen's "low" effort does not prevent
  long thoughts; Ollama ignores budget options.
- **Bigger time loss is model swapping:** each Gemma review evicts Qwen (1.5-3.5 min per review), and Qwen Code's
  `ui.enableFollowupSuggestions` (default on) reloads it once more after every answer. Proposed to the user, not changed yet.

**Why:** the drift came from a wrong window and no stop rule, not only from the model.
**How to apply:** turn `context_tokens` on live only if CT beats L27. Run the bench with ~/agent-ci-replay-bench/.venv
(OpenHands 1.66.0, the baseline's); the live venv has 1.53.0. The bench builds its own builder: new settings must be passed in bench.py too.
