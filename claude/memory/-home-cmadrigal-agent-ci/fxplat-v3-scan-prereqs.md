---
name: fxplat-v3-scan-prereqs
description: Catalogue v3 real scan (approved 11-19) never ran and is NOT launchable as-is - index bars not derived, 2010-2011 index gap, calendar snapshot dir unknown
metadata:
  type: project
---

2026-11-28: Cristian resumed fxplat (gateway Pipeline mode, ComfyUI stopped, STOP removed, RAG timer on) and asked for
test runs to resume. The pipeline is idle: queue 0 runnable, everything decided is built; open ask
`decision:bench-v5-baseline` (state/decisions-pending.md 2026-11-22, recommendation b).

The catalogue v3 scan (m 8,088; last real scan is still HZS-20261104, v1, 2,532 cells) needs
`python -m fxplat.hallazgos.scan --econ-calendar DIR --participants ~/fxdata-part --commodities ~/fxdata-cmd --indices ~/fxdata-idx`
because v3 uses family_event, commodity_trend and risk_regime. Blockers found (read-only check, nothing launched):
- ~/fxdata-idx and ~/fxdata-cmd hold ticks only; `prim_index.load_index_bars` raises until `fxplat.data.bars.derive_bars`
  has written H1/D1 bars in each <SYMBOL>-<year> dir (approvals/INDICES_DEV.txt says to check this first).
- Index data starts 2012 (DAX 2012-2016 sits in the original `ticks` dir); the discovery half is 2010-2015 - how
  risk_regime cells treat 2010-2011 is an operator question.
- The MT5 economic-calendar snapshot dir was not located.
A scan registers a row and grows m_cumulative, so do not launch on guesses. I had told him the scan was "approved, hours":
approved yes, ready no.

Also built that day: [[stockdb-store]].
