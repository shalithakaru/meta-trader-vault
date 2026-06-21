---
type: concept
title: Fail-Safe AI Vetting
tags: [safety, ai-reliability, risk-management]
related: [hybrid-trading-system, claude, tick-loop]
sources: ["How the Tool Works (Architecture).md"]
created: 2026-06-21
updated: 2026-06-21
---
# Fail-Safe AI Vetting

**Fail-Safe AI Vetting** is a safety mechanism within the hybrid trading system designed to prevent financial loss due to AI errors or latency.

## Mechanism

In the trading loop, after the deterministic rules propose a trade, the system sends this proposal to an AI model (e.g., **Claude**) for approval.

-   **Approval:** If the AI explicitly says "yes," the trade proceeds to the sizing and execution phase.
-   **Rejection:** If the AI says "no," the trade is blocked and no action is taken.
-   **Timeout/Error:** If the AI fails to respond within a reasonable timeframe, or if an error occurs during the API call, the system treats this as a rejection ("no").

## Why It Matters

This design ensures that the AI can never cause the system to lose money by executing a trade it shouldn't have. The worst-case scenario for the AI is that it vetoes a potentially profitable trade. It cannot accidentally generate a losing trade.

## Implementation Details

-   The system defaults to the `claude-opus-4-8` model for vetting.
-   For high-frequency loops where latency might be a concern, the system can be configured to use a faster, cheaper model like `claude-sonnet-4-6`.
-   This safety net allows the system to operate reliably even when the AI service is temporarily unavailable.
