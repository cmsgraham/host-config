---
name: gpu-pv-reset-race
description: 2026-12-05 the watchdog's GPU-PV reset raced a distro auto-restart; WSL came up before pnputil restarted the GPUs -> dead adapter (-19), second reset fired
metadata:
  type: project
---
2026-12-05 19:44 CST: watchdog rule gpu_pv_degraded (6.5 dxg/min over 15 min) started the Windows task
"agent-ci GPU-PV reset". Trigger burst: ~100 `dxgkio_escape -22` lines at 19:38 when I restarted Ollama on the
new 0.40.21+wslquiet2 build (GPU discovery), on top of a long-uptime count (1634 since boot).
The race: after `wsl --shutdown` (19:44:54) the distro was started again by something else within 60 s
(log: "WARN a distro still shows Running after 60s; continuing"), so WSL booted at 19:45 BEFORE pnputil
restarted both GPUs (19:46:18-22). That boot's dxg handles pointed at the old devices: steady ~336 lines/min of
`dxgkio_escape: -19` + `dxgkio_query_adapter_info: -19` (ENODEV), gateway GPU list empty. The watchdog fired a
second reset at 19:50:35.
**FIXED 2026-12-05 (ollama-gateway a1c3229, installed to C:\Users\crist\gpu-pv-reset.ps1, old copy
.bak-2026-12-05):** shutdown retried up to 4x (exit 5 = never restarts GPUs under a running VM), re-shutdown if
a distro started during pnputil, post-boot check counts -19 dxg lines and restarts WSL once more (exit 8 = reboot
needed). Unit-tested with a fake wsl.exe. Log() now Write-Host (Write-Output polluted function returns).
**How to apply:** if WSL comes up with -19 dxg lines, the GPUs are gone for this boot - only another wsl
--shutdown fixes it (my own `wsl.exe --shutdown` is blocked by the classifier: ask the user). Likely restarter: VS Code Remote-WSL
reconnect or a Windows logon task. Ollama 0.40.21 upgrade itself worked (both 3090s found at 19:38:55).
Related [[host-crash-2026-10-05]], [[ollama-wslquiet-patch]].

**Same evening, two more resets (20:30, 20:37) and the real loop:** (1) watchdog cooldown never held -
run_once wrote its pass-start memory over act()'s host_gpu_reset_at, and the key was saved only after the
reset command (which kills WSL); once the key did land, reconcile()/render_memory() crashed on the scalar
(every pass dead from 20:42). Fixed agent-ci 93492e4. (2) A boot that starts before pnputil keeps STALE handles
only in processes started then: the gateway's two long-lived nvidia-smi streams flooded -19 (~336/min) while
Ollama runners started later worked fine. Cure without a WSL restart: kill those nvidia-smi PIDs, the gateway
respawns them (did so 20:44, -19 stopped at once). Open question for the user: the rate rule also counts
benign `escape -22` (nvml) lines that every Ollama model load emits (~30-100 per discovery).
**Resolved the open question 2026-12-05 21:42 (user: "do 1"):** gateway f84a296 - probe noise (escape/
query_adapter_info -22/-2, is_feature_enabled -22/-2, reserve_gpu_va -75) is kind `probe`, counted (probe_15m,
kinds_24h) but NOT rated; -19 is kind `nodev` and rated. Gateway restarted; state ok at once.

**2026-12-17:** GPU1 dropped from WSL 09:55 (dryrun flag left on since 12-08 blocked the auto reset). Three reset
runs all fought a distro that restarted within ~60-90 s of every `wsl --shutdown` (VS Code Remote-WSL and Docker
Desktop's WSL integration were both open). The 17:27 run got the VM down on try 3, restarted both GPUs, then
logged ERROR because WSL kept coming back - yet the boot after pnputil (17:35) was clean: 2 CUDA devices, 0 x -19.
**How to apply:** judge success by boot time > pnputil time + CUDA device count + no -19 lines, not the final log
line. Before a manual reset: quit Docker Desktop and close VS Code / Ubuntu terminal tabs.
