# How the Tool Works (Architecture)

Now the big picture: how all the pieces fit together and why the tool is split
across **two computers**. Back to [[MetaTrader Tool — Start Here]].

## The one constraint that shapes everything

MetaTrader 5 can be automated from the Python programming language — **but only
on Windows.** The official software library that lets code talk to MT5 simply
doesn't work on a Mac. Your computer is a Mac.

So we split the tool into two halves that talk over the internet:

```
 ┌──────────────── YOUR MAC ────────────────┐          ┌──── WINDOWS VPS/VM ────┐
 │  The "brain":                             │          │  The "hands":          │
 │  reads prices, runs the rules, asks       │  HTTP    │  a small server that   │
 │  Claude, decides size & risk              │ ───────► │  actually talks to     │
 │                                           │ requests │  MetaTrader 5          │
 └───────────────────────────────────────────┘          └────────────────────────┘
```

- **The brain** (the `src/` folder) runs on your Mac. It does all the thinking.
- **The bridge / "hands"** (the `bridge/` folder) runs on a **Windows VPS** — a
  rented Windows computer in the cloud that's always on — sitting right next to a
  copy of MetaTrader 5. It does the actual button-pressing.

> **VPS** = "Virtual Private Server", basically a computer you rent in a data
> centre that runs 24/7. You need this because trading happens around the clock
> and your Mac can't run the MT5 connection anyway.

The two halves talk using **HTTP** — the same kind of request your web browser
makes when it loads a page. The Mac sends messages like "give me the latest
prices" or "place this buy order", and the bridge does it and replies.

## What happens on every "tick" (one cycle of the loop)

The brain runs this loop over and over, pausing `POLL_SECONDS` (default 60)
between cycles:

```
1. ASK THE BRIDGE for account info + the latest price candles
        │
2. CHECK SAFETY: is this really a demo account? under the daily loss limit?
   not already at max open trades?   ──(if not, stop here)
        │
3. RUN THE RULES (the strategy) on the candles → "buy", "sell", or "hold"
        │   (if "hold", do nothing and wait for the next cycle)
        │
4. ASK CLAUDE to approve or reject the proposed trade  ← the "hybrid" step
        │   (if Claude rejects, do nothing)
        │
5. SIZE THE TRADE with the risk module (how many lots, where's the stop/target)
        │
6. TELL THE BRIDGE to place the order on the demo account
```

Each numbered step maps to one file in the project — see
[[The Components (Code Walkthrough)]].

## The "hybrid" decision (why there's an AI in step 4)

This is the part that makes it interesting. There are two common ways to build a
trading bot:

- **Pure rules** — fast, predictable, testable… but rigid and a bit dumb.
- **Pure AI** — flexible and context-aware… but unpredictable and hard to test.

We chose a **hybrid**: the **rules propose** a trade, and **Claude (the AI)
vets** it — like a junior analyst suggesting a trade and a senior reviewing it
before it goes out.

**Crucially, Claude can only say "yes, allow it" or "no, block it." It can never
invent a trade on its own.** This keeps the system bounded and safe: the worst
the AI can do is veto a trade. If Claude ever fails to answer (network problem,
error), the tool treats that as a **"no" and skips the trade** — failing safely.

> The AI used is **Claude** (made by Anthropic), specifically the `claude-opus-4-8`
> model by default. You can switch it to a cheaper, faster model
> (`claude-sonnet-4-6`) in the config if you run the loop very often.

## Two ways to run it

1. **Backtesting (offline, on your Mac, no broker needed):** replay *historical*
   prices through the rules to see how they would have done. This does **not**
   use Claude (so results are repeatable) and doesn't touch any account. It's how
   you sanity-check the strategy before going anywhere near live prices. See
   [[How to Use It (Workflow)]].

2. **Live demo loop:** the real cycle described above, running against a demo
   account through the bridge.

## Why this design is sensible

- **Separation of brain and hands** sidesteps the Mac/Windows problem cleanly.
- **Rules first, AI as a filter** gives you something you can actually test, plus
  a smart safety check.
- **Demo-only with hard safety checks** means you learn how it behaves before any
  real money is ever involved (see [[Why This Is Safe (and the Risks)]]).

Next, see exactly what each file does: [[The Components (Code Walkthrough)]].
