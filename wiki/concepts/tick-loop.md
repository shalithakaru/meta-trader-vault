---
type: concept
title: Tick Loop
tags: [trading-automation, operational-cycle, polling]
related: [hybrid-trading-system, windows-vps, mac, POLL_SECONDS]
sources: ["How the Tool Works (Architecture).md"]
created: 2026-06-21
updated: 2026-06-21
---
# Tick Loop

The **Tick Loop** is the continuous operational cycle that drives the live demo mode of the trading tool. It runs repeatedly, fetching fresh market data and executing trades based on the current state.

## Cycle Steps

The loop executes the following steps in order, pausing for `POLL_SECONDS` (default 60 seconds) between each cycle:

1.  **Data Fetch:** The brain asks the bridge for the current account status and the latest price candles.
2.  **Safety Check:** The system validates that the account is a **Demo Account**, that the daily loss limit has not been exceeded, and that the maximum number of open trades has not been reached. If any of these conditions are violated, the loop terminates immediately.
3.  **Strategy Execution:** The trading rules are applied to the latest candle data to generate a preliminary decision: "buy," "sell," or "hold."
4.  **AI Vetting:** If the decision is not "hold," the proposal is sent to the AI (**Claude**) for approval or rejection.
5.  **Risk Sizing:** If the AI approves, the risk module calculates the appropriate trade size (lots, stop loss, take profit).
6.  **Order Execution:** The bridge is instructed to place the final order on the **MetaTrader 5** demo account.

## Configuration

The frequency of the loop is controlled by the `POLL_SECONDS` configuration variable. This determines how often the brain wakes up to check the market and make decisions.
