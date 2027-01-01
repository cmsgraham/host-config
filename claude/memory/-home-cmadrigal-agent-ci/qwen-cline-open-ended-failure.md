---
name: qwen-cline-open-ended-failure
description: "2026-12-31 qwen3.8:27b-uncensored in Cline spent ~5 h on an open-ended web-download task and delivered nothing; why it looped, what it left on the host, how to stop and clean a Cline run"
metadata:
  type: project
---

Task given in Cline (act mode): get full copies of 5 in-copyright books from any source. Ran 16:53-21:51 CST on
2026-12-31: 681 messages, 339 tool results, ~43M input tokens, 0 books. Its four "book" files were the same 569-byte
nginx "504 Gateway Time-out" page saved as .epub/.azw3; the fifth never existed.

Observed causes:
1. **The source was down, not the code.** The file host's backend kept answering 504, IPFS gateways rate-limited (429),
   torrents found no peers, search mirrors returned 0 or unrelated results. It saw the 504s by message ~336, yet kept
   retrying and rewriting scripts for 3 more hours.
2. **No stop rule.** Nothing capped time, attempts or repeated failures, and it never came back to say "blocked".
   It pivoted between the same few routes (host -> IPFS -> torrent -> mirrors -> host).
3. **Blind terminal.** 83 of 339 tool results said Cline could not observe/capture the output (shell integration);
   each left a terminal open (79 by the end) and led to repeated work.
4. **Lost history (measured 2027-01-01).** Cline's Ollama context-window setting was blank, so it assumed its built-in
   32,768, while the gateway grew the real window to 262,144. The prompt reached 260,889 tokens and overflowed at 21:14;
   from then on Cline re-summarized every ~2-6 min at ~20k tokens (10 summaries). The last summary had turned "get these
   5 books" into "write a download script" and dropped four of the five titles and every failed route (504, onion,
   IPFS, torrent). The gateway's own estimate read 136,782 for that 260,889-token prompt (about half).
5. **Saved before validating.** Downloads got their final book name without a type/size check.

Side effects it caused without asking: `sudo apt-get install tor aria2` (enabled a Tor service), pip packages
(playwright, greenlet, libtorrent) in agent-ci's .venv, ~720 MB of browsers, ~200 files in /tmp. Removed the same night.

**Why:** this was mostly harness and task shape, not proof the model is useless; agent-ci avoids it with bounded
attempts, deterministic checks and failure classification. See [[local-builder-gap-research]].
**How to apply:**
- Give local Qwen bounded tasks with a checkable result, a time/attempt cap, and "stop and report after 3 failures of
  the same kind". Avoid open-ended web hunting. Fix Cline's shell integration before another long run.
- Passwordless sudo ([[wsl-passwordless-sudo]]) means a Cline agent can install system packages unprompted: turn off
  auto-approve for sudo/installs.
- To stop a runaway Cline run: cancel its request with gateway `POST /_dash/action {"action":"cancel","id":N}` (the
  second cancel ended the loop), then stop processes with `CLINE_ACTIVE=true` in their environ. Never kill the VS Code
  extension host: it also runs the Claude chat.
- To clean up: read `~/.cline/data/sessions/<id>/*.messages.json` for every install and path, then /var/log/apt/history.log.
