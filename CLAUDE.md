# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Static GitHub Pages dashboard for Indian (NSE) F&O stocks. Python scripts fetch market data and write JSON into `data/`; plain HTML/JS pages fetch that JSON client-side. There is no backend, bundler, test suite, or linter.

## Commands

```bash
# Setup
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt

# Serve the site (pages use fetch(), so file:// won't work)
python3 -m http.server 8000

# F&O snapshot (creates .venv if deps are missing; args pass through to screener.py)
bash scripts/update_data.sh --debug

# Other generators: must be run from scripts/, since paths are relative (../data, ../symbols.txt)
cd scripts
../.venv/bin/python golden_cross.py
../.venv/bin/python darvas_screener.py
../.venv/bin/python sentiment.py
../.venv/bin/python intra_day.py        # console output only

# Build the deployable site into _site/
bash scripts/prepare_pages_artifact.sh
```

`--debug` bypasses the market-hours check (Mon-Fri 09:15-15:30 IST, `scripts/market_check.py`). Without it, `screener.py` exits 0 and writes nothing outside those hours. The generators hit live NSE/Yahoo endpoints and overwrite tracked files in `data/`.

## Data flow

| Script | Symbol list | Output | Page (JS) |
|---|---|---|---|
| `screener.py` | `symbols.txt` (bare: `TCS`) | `data/<IST timestamp>.json`, `data/index.json`, `data/signal_alerts.json` | `index.html` (inline), `stock-details.html` (`renderCard`, `renderTitle`, `signalAlert`) |
| `darvas_screener.py` | `darvas-box.txt` (Yahoo: `TCS.NS`) | `data/darvas_breakouts.json` | `darvas-box.html` (`renderTable`) |
| `golden_cross.py` | `darvas-box.txt` | `data/golden_cross.json` | `golden-cross-over.html` (`goldenCross`) |
| `sentiment.py` | `sentiment.txt` (bare) | `data/sentiment_<date>.json` | `sentiment_dashboard.html` (inline) |

- `data/index.json` lists bare snapshot filenames, newest first. `index.html` charts OI history per symbol from the last snapshot of each day, for the latest 30 days (`MAX_CHART_DAYS`); `stock-details.html` shows one snapshot at a time, defaulting to the first.
- Nothing prunes old snapshots (the monthly cleanup workflow was removed). Remove a snapshot from both `data/` and the index.
- The JSON keys are the contract between the Python and the JS, including display strings: `signal` may end in ` ⚠️`, and Darvas `Signal` values carry emoji. The JS matches by substring, so check both sides when renaming anything.
- `screener.py` runs everything at import time (argument parsing, market check, thread pool), so its functions can't be imported in isolation.
- Prices come from `nse_eq`, then Yahoo. Don't use `nse_fno` for prices: its current response has no previous close.
- OI changes are measured against the last non-zero snapshot from an earlier day in `data/`, not `logs/stocks/`, which is gitignored and doesn't persist between CI runs. If the option chain fails, the newest snapshot's OI is reused. Failed symbols are skipped; the run fails only if none succeed.
- Snapshots marked `"source": "nse_eod_archive"` were backfilled from NSE's end-of-day F&O files, not produced by `screener.py`.
- `sentiment.py` is not run by any workflow, and its page only looks for today's file.

## Frontend

- Pages load the committed `*.min.js` / `main.min.css`, **not** the sources. After editing `js/*.js` or `css/main.css`, regenerate the matching `.min` file; no minify command is recorded in the repo. `main.min.css` currently lags `main.css` (missing the `stock-card-highlight` rules).
- `index.html` is self-contained: its own inline CSS/JS and dark mode (`localStorage.darkMode`, `body.dark-mode`). Charts are drawn lazily by an `IntersectionObserver`, so `canvas._oiChart` is undefined until a card nears the viewport. The pages using `themeToggle` use `localStorage.theme` and `data-bs-theme` instead.

## Deployment

- `static.yml` deploys on pushes to `main` that touch site files. `update-data.yml` (weekdays, market hours) and `update-screeners.yml` (daily) commit regenerated data to `main` and deploy Pages themselves, because pushes made with `GITHUB_TOKEN` don't trigger `static.yml`. The bot commits often, so pull before pushing.
- `prepare_pages_artifact.sh` copies an explicit list of files. A new top-level file type or asset directory must be added there, and to the `paths` filter in `static.yml`.
- `update-data.yml` always passes `--debug`, because scheduled runs often start after market close.
- `update_data.sh` uses the first `python3` on `PATH`, so CI gets the `setup-python` version. Keep system directories last in its `PATH`; the runner's own Python changes when `ubuntu-latest` moves.
- `CRON.md` and `deploy/update-data.cron` cover the self-hosted cron alternative.
