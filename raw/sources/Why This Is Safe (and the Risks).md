# Why This Is Safe (and the Risks)

An honest page. The tool has real guardrails — and trading has real risks that no
tool removes. Back to [[MetaTrader Tool — Start Here]].

## The guardrails built into the tool

1. **Demo-only, enforced twice.** The Windows bridge refuses to start on a
   real-money account (its `DEMO_ONLY` switch), *and* the Mac loop re-checks
   "is this a demo account?" before every single order. Two independent locks.
2. **The AI can only veto.** Claude reviews trades but cannot create them. The
   worst it can do is block a trade. (See [[How the Tool Works (Architecture)]].)
3. **Fail-safe by default.** If Claude errors out, or data is missing, or
   anything is uncertain — the tool does **nothing** rather than guessing.
4. **Small fixed risk per trade.** Position sizing caps the loss on any single
   trade to ~1% of the account (see [[Risk Management Explained]]).
5. **Stop loss on every trade.** No trade is ever left without an automatic exit.
6. **Daily circuit breaker.** Trading halts for the day after a 3% drawdown.
7. **Position cap.** Only one trade open at a time by default.
8. **Tested.** The math and logic are covered by automated checks that all pass.

## The risks the tool can NOT remove

Be clear-eyed about these:

- **Trading loses money — often.** Most automated retail strategies, including
  simple crossover systems like this one, do **not** reliably make money. Treat
  this as a learning project, not an income plan.
- **Backtests lie (in a way).** Good past performance does **not** predict the
  future. Markets change. A strategy that looked great on old data can lose on
  new data. This is called *overfitting*.
- **Slippage and spread.** Real fills happen at slightly worse prices than the
  chart suggests, and the bid/ask spread is a constant small cost. These eat into
  results in ways a naive backtest underestimates.
- **The demo ≠ real gap.** Demo accounts often fill orders more cleanly than real
  ones. Behaviour can differ when real money and real liquidity are involved.
- **Technical failures.** A VPS can crash, internet can drop, the broker's server
  can hiccup, an API key can expire. Automated systems need monitoring.
- **The AI is a helper, not an oracle.** Claude's vetting is a sensible extra
  check, but it does not "know" where prices are going. Nobody does.
- **Leverage amplifies mistakes.** Forex accounts use leverage; an error or a bad
  streak can hurt faster than in unleveraged investing.

## A sensible attitude

- Think of this as a **simulator and learning tool first.**
- Spend real time in **backtest** and **demo** before anything else.
- If you ever consider real money: start with an amount you are completely
  comfortable losing entirely, and keep watching it closely.
- Never flip the `DEMO_ONLY` switch off casually — it exists precisely to stop an
  accidental real-money run.

## The honest bottom line

This is a well-structured, safety-conscious **framework** for *learning how
automated trading works*. It is not a proven money-maker, and it would be a
mistake to treat it as one. The value here is understanding the moving parts —
which is exactly what these notes are for.

← Back to [[MetaTrader Tool — Start Here]].
