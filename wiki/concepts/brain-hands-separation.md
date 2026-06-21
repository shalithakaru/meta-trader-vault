---
type: concept
title: Brain-Hands Separation
tags: [architecture, software-design, distributed-systems]
related: [metaTrader 5, windows-vps, mac, http]
sources: ["How the Tool Works (Architecture).md"]
created: 2026-06-21
updated: 2026-06-21
---
# Brain-Hands Separation

**Brain-Hands Separation** is an architectural pattern used in this tool to decouple the decision-making logic from the execution logic. This pattern is necessary due to platform incompatibility constraints.

## The Problem

The tool aims to automate **MetaTrader 5**, but the Python library required to control **MetaTrader 5** only functions on **Windows**. The user's local development environment is a **Mac**.

## The Solution

To bridge this gap, the system is split into two distinct components running on different operating systems:

1.  **The Brain:**
    -   **Location:** Runs on the user's **Mac**.
    -   **Responsibility:** Handles all "thinking" tasks. This includes reading market prices, running the trading strategy rules, interacting with the AI (**Claude**) for vetting, and calculating risk parameters (position size, stop loss, take profit).
    -   **Implementation:** Code resides in the `src/` folder.

2.  **The Hands:**
    -   **Location:** Runs on a **Windows VPS** (Virtual Private Server) in the cloud.
    -   **Responsibility:** Handles all "action" tasks. This involves running a small server that communicates with the **MetaTrader 5** instance, sending orders to the broker, and retrieving account data.
    -   **Implementation:** Code resides in the `bridge/` folder.

## Communication

The "brain" and "hands" communicate over the internet using the **HTTP** protocol. The brain sends requests (e.g., "get prices," "place order"), and the hands respond with the results.

## Benefits

-   **Platform Independence:** Allows the strategy logic to be written in Python on a Mac while still controlling a Windows-only application.
-   **Scalability:** The execution layer can be hosted on a reliable, always-on cloud server, ensuring trades are executed even if the user's local machine is offline or asleep.
