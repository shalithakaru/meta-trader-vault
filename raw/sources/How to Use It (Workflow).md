# How to Use It (Workflow)

The practical steps, in the order you'd actually do them. Back to
[[MetaTrader Tool — Start Here]]. For what each command touches, see
[[The Components (Code Walkthrough)]].

> A few terms first:
> - **Terminal** = the Mac app where you type commands (Applications → Utilities
>   → Terminal).
> - **Python** = the programming language the tool is written in.
> - **Virtual environment (`venv`)** = a private, isolated copy of Python's
>   add-ons just for this project, so it doesn't interfere with anything else on
>   your Mac.

## Stage 1 — Backtest on your Mac (no broker, no money, no AI)

This is where you should spend time first. It answers: "would these rules have
made money on past prices?"

```bash
cd /Users/shalitha/repo/metatrader

# one-time setup: create the isolated environment and install dependencies
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

# run the automated correctness checks (should say "10 passed")
python -m pytest -q

# make some practice data, then backtest on it
python scripts/make_sample_data.py data/sample.csv
python -m src.backtest data/sample.csv
```

You'll see output like:

```
Trades:          35
Win rate:        34.3%
Total return:    0.67%
Max drawdown:    8.65%
Ending equity:   10066.57
```

**How to read that:**
- **Trades** — how many trades it made over the data.
- **Win rate** — what fraction were profitable. (A low win rate can still be
  fine if winners are bigger than losers — remember the 2:1 reward-to-risk from
  [[Risk Management Explained]].)
- **Total return** — overall profit/loss as a %.
- **Max drawdown** — the worst peak-to-trough drop along the way. Lower is
  calmer.

> ⚠️ Those numbers came from **made-up practice data**, so they mean nothing about
> real performance — they only prove the machinery works. To get meaningful
> results, replace `data/sample.csv` with **real historical prices** (you can
> export them from MetaTrader, or pull them via the bridge's price endpoint and
> save to a CSV with columns `time,open,high,low,close,volume`).

## Stage 2 — Set up the Windows bridge (the "hands")

You need a **Windows computer** for this part — almost always a rented **VPS**
(see [[How the Tool Works (Architecture)]]). On that Windows machine:

1. Install **MetaTrader 5** and log in to a **demo account** from your broker.
2. Install Python on Windows.
3. Copy the `bridge/` folder over and install its dependencies:
   ```bat
   pip install -r bridge\requirements.txt
   ```
4. Create a settings file `bridge\.env` (copy from `.env.example`) and fill in:
   - `BRIDGE_TOKEN` — a long random password shared between Mac and bridge.
   - `MT5_LOGIN`, `MT5_PASSWORD`, `MT5_SERVER` — your **demo** account details.
   - keep `DEMO_ONLY=true`.
5. Start the bridge:
   ```bat
   uvicorn mt5_bridge:app --host 0.0.0.0 --port 8000
   ```

The bridge will **refuse to start** if it detects a real-money account while
`DEMO_ONLY=true`. That's the safety lock working.

## Stage 3 — Run the live demo loop from your Mac

Back on your Mac:

1. Copy the settings template and fill it in:
   ```bash
   cp .env.example .env
   ```
   Set `ANTHROPIC_API_KEY` (your Claude key), `BRIDGE_URL` (the address of your
   Windows VPS, e.g. `http://1.2.3.4:8000`), the same `BRIDGE_TOKEN` you used on
   the bridge, and your `SYMBOL`/`TIMEFRAME`/risk settings.
2. Start the loop:
   ```bash
   source .venv/bin/activate
   python -m src.runner
   ```

It prints a line every cycle, e.g.:
```
14:05:00 hold — no fresh crossover
14:06:00 buy rejected by agent (conf=0.4): RSI suggests the move is overextended
14:07:00 PLACED buy 0.05 lots EURUSD sl=1.0950 tp=1.1090 ticket=12345 | agent: trend turn looks clean
```

You can watch those trades appear in MetaTrader 5 on the Windows machine.

## The settings you'll tweak most (in `.env`)

| Setting | Meaning | Default |
|---------|---------|---------|
| `SYMBOL` | What to trade | `EURUSD` |
| `TIMEFRAME` | Candle size | `M15` |
| `RISK_PER_TRADE` | Fraction of equity risked per trade | `0.01` (1%) |
| `MAX_DAILY_LOSS` | Stop trading after this daily drop | `0.03` (3%) |
| `MAX_OPEN_POSITIONS` | How many trades open at once | `1` |
| `POLL_SECONDS` | Seconds between cycles | `60` |
| `VET_MODEL` | Which Claude model vets trades | `claude-opus-4-8` |

## Recommended path

1. Backtest with **real** historical data until you trust the rules.
2. Run the **demo** loop for a good while (weeks), watching its behaviour.
3. Only then even *think* about real money — and read
   [[Why This Is Safe (and the Risks)]] first.
