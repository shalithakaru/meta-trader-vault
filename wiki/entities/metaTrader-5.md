---
type: entity
title: MetaTrader 5
tags: [trading-platform, software, windows-only]
related: [brain-hands-separation, windows-vps, metaTrader Tool — Start Here]
sources: ["How the Tool Works (Architecture).md"]
created: 2026-06-21
updated: 2026-06-21
---
# MetaTrader 5

**MetaTrader 5 (MT5)** is the trading platform being automated by this tool. It is a software environment used for executing trades, primarily in the forex and CFD markets.

## Platform Constraints

A critical constraint in the tool's architecture is that the official Python library for automating **MetaTrader 5** only works on **Windows**. It does not function on macOS or Linux.

This limitation necessitates the **Brain-Hands Separation** architecture, where the logic (brain) runs on a Mac, but the execution (hands) must run on a Windows environment to interact with **MetaTrader 5**.

## Role in the System

In this specific tool, **MetaTrader 5** is installed on a **Windows VPS** (Virtual Private Server). A small server (the "bridge") runs alongside the **MetaTrader 5** instance, acting as the interface that allows the Python-based brain to send orders and retrieve data.
