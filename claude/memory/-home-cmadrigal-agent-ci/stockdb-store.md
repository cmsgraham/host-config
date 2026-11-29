---
name: stockdb-store
description: ~/fxdata-eq/stockdb - 12,982 US-listed securities daily 1962-2026 in DuckDB; no delisted names (464/1209 ever-S&P tickers missing); EDGAR and paid source await his decision
metadata:
  type: project
---

Built 2026-11-27 at Cristian's request ("build a database of stocks, full and big"). Exploration store outside the
governed fxplat data; own venv, `stockdb.py universe|sp500|prices|load|status`, README there. 35.8M daily rows,
423k dividends, 8.9k splits, S&P 500 membership spans 1996..2026-08 (fja05680/sp500). Sources: nasdaqtrader symbol
directories + Yahoo chart API (3 workers, never throttled, ~1 h).
Open decisions: (1) SEC EDGAR needs a contact address in the User-Agent - I did not send his email unasked;
(2) delisted prices need a paid source (Tiingo ~US$30/month first). Stooq is behind a JS challenge - not bypassed.
Purpose: an honest retest of the event-shock result ([[fxplat-eventos-panel]]), whose 120-name universe is survivorship-biased.
