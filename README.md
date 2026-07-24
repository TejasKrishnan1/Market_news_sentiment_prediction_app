# MarketPulse AI

An automated pipeline that ingests financial news, scores sentiment with FinBERT,
tracks market reactions, predicts next-day moves, and continuously backtests
sentiment-driven trading strategies — with a live Streamlit dashboard.

## Setup

```bash
pip install -r requirements.txt
export FINNHUB_API_KEY="your_key_here"
```

## Running the system

MarketPulse AI is **two processes sharing one database**:

**1. The engine** (run once, keep it running in the background):
```bash
python app.py
```
This automatically ingests news, scores sentiment, updates prices/metrics,
computes market reactions, retrains the model when enough new data exists,
generates live predictions, and re-runs backtests when new completed trades
appear — every 15 minutes during market hours, plus once every morning to
catch overnight news.

Run `python app.py --once` to run a single cycle immediately and exit
(useful for testing, or if you'd rather trigger this from an external cron
job than run a persistent process).

**2. The dashboard** (run in a separate terminal, any time):
```bash
streamlit run dashboard.py
```
The dashboard only reads from the database — it never triggers ingestion
or retraining itself, so it stays fast regardless of what the engine is doing.

## Project structure

```
MarketPulseAI/
    app.py          # Scheduler: runs the pipeline every 15 min (market hours) + once daily
    database.py     # All table schemas + connection helper
    news.py         # News ingestion (Finnhub) + duplicate/ticker handling
    sentiment.py    # FinBERT scoring
    market.py       # Price snapshots + investment metrics (MA, RSI, returns)
    events.py       # Market reaction alignment (pre/post/during-market-hours logic)
    model.py        # Train, persist, retrain-trigger, live predictions
    backtest.py     # Single-strategy + 5-strategy comparison, CSV export
    dashboard.py    # Streamlit UI, 10 pages
    utils.py        # Trading calendar, watchlist config, shared helpers
    data/marketpulse.db
    models/*.pkl
    reports/backtest_results.csv
```

## How "continuous improvement" works

- **Model retraining** only happens once enough *new labeled* articles have
  accumulated since the last training run (see `RETRAIN_MIN_NEW_SAMPLES` in
  `model.py`) — every retraining is logged to `model_metadata`, so the
  **Model Performance** dashboard page can show accuracy/ROC-AUC improving
  (or not) over time as more data comes in.
- **Backtesting** re-runs only when enough new completed trades exist (see
  `RERUN_MIN_NEW_RESOLVED` in `backtest.py`) — every run is logged to
  `backtest_runs`, so the **Portfolio Performance** page shows the same kind
  of trend over time.
- Every pipeline stage is idempotent (safe to re-run) and checks what's
  already been processed via the `pipeline_state` table, so nothing gets
  duplicated or wastefully redone.

## Customizing the watchlist

Edit `WATCHLIST_TICKERS` in `utils.py` to track different companies.
