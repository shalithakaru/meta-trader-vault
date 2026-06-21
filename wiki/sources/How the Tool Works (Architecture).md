

---
type: source
title: How the Tool Works (Architecture & Workflow)
tags: [trading, architecture, ai, hybrid-system, metaTrader 5, workflow, backtesting]
related: [hybrid-trading-system, brain-hands-separation, fail-safe-ai-vetting, tick-loop, claude, metaTrader 5, backtesting, live-demo-loop]
sources: ["How the Tool Works (Architecture).md"]
created: 2026-06-21
updated: 2026-06-21
---
# How the Tool Works (Architecture & Workflow)

This document explains the high-level architecture of the trading tool and outlines the workflow for using it. It focuses on how the system is split across two computers to overcome platform limitations, the hybrid decision-making approach, and the progression from offline testing to live operation.

## Architecture Overview

### The Core Constraint: Platform Separation

The primary design constraint is that **MetaTrader 5 (MT5)** can only be automated via Python on **Windows**. Since the user's local machine is a **Mac**, the tool cannot run the MT5 connection directly on it.

To solve this, the architecture splits the tool into two distinct halves that communicate over the internet using **HTTP**:

```
 ┌──────────────── YOUR MAC ────────────────┐          ┌──── WINDOWS VPS/VM ────┐
 │  The "brain":                             │          │  The "hands":          │
 │  reads prices, runs the rules, asks       │  HTTP    │  a small server that   │
 │  Claude, decides size & risk              │ ───────► │  actually talks to     │
 │                                           │ requests │  MetaTrader 5          │
 └───────────────────────────────────────────┘          └────────────────────────┘
```

- **The "brain"** (located in the `src/` folder) runs on the user's **Mac**. It handles all the thinking: reading prices, running trading rules, and interacting with the AI.
- **The "hands"** (located in the `bridge/` folder) runs on a **Windows VPS** (Virtual Private Server). This is a rented Windows computer in the cloud that runs 24/7 and hosts a copy of **MetaTrader 5**. It is responsible for the actual execution of trades.

The two halves communicate via **HTTP** requests. The Mac sends commands like "give me the latest prices" or "place this buy order," and the bridge responds with the results.

### The Hybrid Decision Strategy

The architecture employs a **Hybrid Trading System** to balance the strengths and weaknesses of deterministic rules and AI.

- **Pure Rules:** Fast, predictable, and testable, but rigid and potentially "dumb."
- **Pure AI:** Flexible and context-aware, but unpredictable and difficult to test.

The tool uses a **hybrid** approach:
1.  **Rules propose** a trade based on technical analysis.
2.  **Claude vets** the proposal, acting like a senior analyst reviewing a junior's suggestion.

**Crucially, Claude can only say "yes, allow it" or "no, block it." It cannot invent a trade on its own.** This ensures the system remains bounded and safe. The worst-case scenario for the AI is vetoing a valid trade.

**Fail-Safe AI Vetting:** If **Claude** fails to respond due to network issues or errors, the system defaults to treating the response as a "no" and skips the trade. This prevents the system from losing money due to AI latency or failure. The tool can optionally switch to a cheaper, faster model like `claude-sonnet-4-6` for high-frequency loops.

## The Operational Loop: The "Tick"

The system operates in a continuous cycle known as the **tick loop**. The brain runs this loop repeatedly, pausing for `POLL_SECONDS` (default 60 seconds) between cycles:

1.  **Ask the Bridge:** The brain requests account information and the latest price candles from the bridge.
2.  **Check Safety:** The system verifies if the account is a **Demo Account**, if the daily loss limit has been exceeded, and if the maximum number of open trades has been reached. If any safety check fails, the loop stops immediately.
3.  **Run the Rules:** The strategy logic processes the candle data to generate a preliminary decision: "buy," "sell," or "hold." If the decision is "hold," the system waits for the next cycle.
4.  **Ask Claude (AI Vetting):** The proposed trade is sent to **Claude** (specifically the `claude-opus-4-8` model by default) for approval or rejection. This is the critical "hybrid" step.
5.  **Size the Trade:** If the AI approves, the risk module calculates the trade size (lots, stop loss, take profit).
6.  **Tell the Bridge to Execute:** The final instruction is sent to the bridge to place the order on the demo account.

## Running Modes

There are two ways to operate the tool, distinguished by their environment, data source, and AI usage.

| Feature | Backtesting (Offline) | Live Demo Loop |
| :--- | :--- | :--- |
| **Environment** | Runs entirely offline on the user's **Mac**. | The brain runs on the **Mac**, while the execution ("hands") runs on a **Windows VPS**. |
| **Data** | Uses historical price data (candles). | Uses real-time market prices. |
| **AI Usage** | **No AI is used.** The system relies solely on the deterministic rules. | **Yes.** The system uses **Claude** to vet trade decisions generated by the rules. |
| **Account** | Does not interact with any real or demo trading account. | Connects to a **Demo Account** via the bridge to **MetaTrader 5**. |
| **Purpose** | To sanity-check the strategy logic and ensure it produces repeatable, testable results. | To test the full hybrid system (rules + AI) in a realistic environment without risking capital. |

### User Progression

Users are advised to start with **Backtesting** to validate the rules. Once satisfied, they can proceed to the **Live Demo Loop** to observe how the AI integration affects performance in real-time conditions.

## Why This Design is Sensible

- **Separation of Brain and Hands:** This pattern cleanly sidesteps the Mac/Windows compatibility issue.
- **Rules First, AI as a Filter:** This provides a testable baseline strategy augmented by a smart safety check.
- **Demo-Only with Hard Safety Checks:** The system is designed to operate only in **Demo Account** mode initially, with strict safety limits, ensuring no real money is involved until the behavior is fully understood.

For a detailed look at the implementation, see [[The Components (Code Walkthrough)]].