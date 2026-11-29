---
name: fxplat-v3-scan-prereqs
description: Catalogue v3 real scan ran 11-29 on 92 of 96 conditions - 0 survivors, gross a coin flip; best lead C-TURBULENT-USD pooled; index and Brent data holes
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

**2026-11-29 RAN** (operator: "run a first scan on what we have"): HZS-20261129-144247-d720fab, 92 of 96 v3 conditions
(input state/scan-inputs/catalogue-v3-available-inputs.yaml; left out C-RISK-ON/OFF = index data from 2012, and
C-BRENT-UP/DOWN-CAD = Dukascopy has no Brent ticks in 2012 and no WTI before 2013; gold complete). Calendar dir is
~/fxdata/calendar/mt5-2009-2015. Result: 7,848 cells, m 7,858, 0 survivors, 0 interesting, min q_by 1.0. Gross is a coin
flip (49.6 % of reportable cells > 0, mean -0.001 R); median cost 0.093 R; only 15 cells t>2 (chance alone ~140 if centred
at 0), max t 2.46 = C-TURBULENT-USD RE7 D1 long (+0.068 R net, n 774), echoed on USDCAD/AUDUSD and 3 exits. Proposed next:
one pre-registered test of that cluster on the 2016-2018 confirmation half (needs his OK). Same day: mobile menu fix
(claude/mobile-menu 4258c29), espejo_ib_25k (claude/espejo-ib-25k a0407d0), bench v5 baseline = (b); all unmerged/undeployed.

## 2026-11-29 confirmation of the one lead: NOT confirmed
Pre-registered single cell `C-TURBULENT-USD|RE7|D1|long|rev_1R` on 2016-2018 (HZC-20261129-171833-d720fab,
Cristian's "go"): -0.045 R net, n 187, CI95 -0.109..+0.019, p 0.914. Lead is dead; do not retry other
turbulent-USD cells/exits on the confirmation half (that was the pre-registered rule). descartadas.yaml entry
not yet written.
