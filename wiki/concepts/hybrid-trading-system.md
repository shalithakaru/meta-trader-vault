---
type: concept
title: Hybrid Trading System
tags: [trading-strategy, ai, rules, decision-making]
related: [fail-safe-ai-vetting, claude, tick-loop]
sources: ["How the Tool Works (Architecture).md"]
created: 2026-06-21
updated: 2026-06-21
---
# Hybrid Trading System

A **Hybrid Trading System** is an architectural approach that combines deterministic trading rules with AI-based vetting to balance predictability with flexibility.

## How It Works

1.  **Generation (Rules):** A set of deterministic rules (e.g., technical indicators, price patterns) analyzes market data (candles) and proposes a trade action: "buy," "sell," or "hold." This part is fast, testable, and predictable.
2.  **Vetting (AI):** The proposed trade is sent to an AI model (specifically **Claude** in this implementation) for review. The AI acts as a "senior analyst" reviewing a "junior analyst's" suggestion.
3.  **Decision:** The AI can only approve ("yes") or reject ("no") the proposed trade. It cannot generate new trades on its own.

## Safety Mechanism

The system is designed with **Fail-Safe AI Vetting**. If the AI fails to respond (due to network errors, timeouts, or API issues), the system defaults to rejecting the trade. This ensures that AI errors or latency cannot cause financial loss.

## Benefits

- **Testability:** The rule-based component allows for rigorous backtesting and validation of the strategy logic.
- **Safety:** The AI acts as a filter, preventing the system from executing trades that violate safety protocols or seem illogical based on broader context.
- **Flexibility:** The AI can catch edge cases or nuanced market conditions that rigid rules might miss.
