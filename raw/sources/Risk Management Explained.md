# Risk Management Explained

Deciding *whether* to trade is only half the job. The other half — often more
important — is deciding **how much** to trade and **when to bail out**. This is
"risk management", handled by `src/risk.py`. Back to
[[MetaTrader Tool — Start Here]].

> Pros often say: *amateurs think about profits, professionals think about
> losses.* Surviving losing trades is what keeps you in the game.

## The key terms

**Stop loss (SL)** = a safety-net price. You decide in advance: "if the trade
goes against me to *this* price, close it automatically and accept the small
loss." It stops one bad trade from becoming a disaster.

**Take profit (TP)** = the opposite: "if the trade reaches *this* profitable
price, close it and lock in the win."

So every trade the tool places comes with **both** an SL and a TP already set —
it never leaves a trade open-ended.

**Equity** = how much your account is currently worth (cash plus the value of
open trades).

**Drawdown** = how far your account has dropped from its recent peak, as a
percentage. A 10% drawdown means you're down 10% from your high point.

## Idea 1: Risk a fixed *small* fraction per trade

The tool never asks "how much can I make?" It asks **"how much am I willing to
lose on this one trade?"** and caps it at a small slice of the account —
`RISK_PER_TRADE`, default **1%**.

Example: with a $10,000 account and 1% risk, the most it intends to lose on a
single trade is **$100**. Even a string of losses chips away slowly instead of
blowing up the account.

## Idea 2: Use ATR to place the stop loss

How far away should the stop be? Too tight and normal market wiggles stop you out
constantly; too wide and a loss hurts more. The tool uses **ATR** (the
"jumpiness" gauge from [[Technical Indicators Explained]]):

- Stop distance = **2 × ATR** (default). So in a calm market the stop is close;
  in a jumpy market it's further away — automatically adapting.

## Idea 3: Work backwards to the position size

This is the clever part. Once the tool knows:

1. How much money it's willing to lose ($100), and
2. How far away the stop is (from ATR),

…it can calculate **exactly how many lots** to trade so that *if the stop is
hit, the loss is about $100*. Bigger stop distance → smaller position; smaller
stop → larger position. The risk stays constant.

```
Position size  =  (money you'll risk)  ÷  (stop distance × value per lot)
```

If the math says the safe size is below the broker's minimum (0.01 lots), the
tool **skips the trade** rather than risking too much.

## Idea 4: Reward-to-risk ratio

The take profit is set further away than the stop loss — default **2×**. This is
the **reward-to-risk ratio (2:1)**: aim to make twice what you'd lose. With 2:1,
you can be right less than half the time and still come out ahead over many
trades.

```
        TP (+$200)  ← reward = 2× risk
         |
  entry  |————————————
         |
        SL (−$100)   ← risk = 1% of equity
```

## Idea 5: The daily loss limit (circuit breaker)

Even good systems have bad days. The tool has a **daily loss guard**
(`MAX_DAILY_LOSS`, default **3%**). If the account drops 3% from where it started
the day, the tool **stops trading for the rest of the day**. This prevents a bad
streak (or a malfunction) from snowballing.

## Idea 6: Limit how many trades are open at once

`MAX_OPEN_POSITIONS` (default **1**) caps how many trades can be live
simultaneously, so the tool can't accidentally pile on risk.

## Putting it together

Every trade the tool places has gone through this checklist:

1. ✅ Rules say buy/sell (from [[Technical Indicators Explained]])
2. ✅ Claude approved it (the second opinion)
3. ✅ Today's losses are under the 3% limit
4. ✅ Not already at the max number of open trades
5. ✅ Position sized so a stop-out loses only ~1% of equity
6. ✅ Stop loss and take profit attached before the order goes out

Only if **all** boxes are ticked does a trade happen. Next:
[[How the Tool Works (Architecture)]].
