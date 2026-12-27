---
layout: page
title: "The Sandbox: Human–AI Deception Arena"
description: Humans spot AI players 73% of the time vs. 40% for AI raters · FastAPI + WebSocket
importance: 2
category: research
---

> **TL;DR** — A real-time multiplayer social-deduction game where humans and LLM agents play anonymously, built to measure who can tell AI apart.
>
> **Role:** CSE 590 Research Project, Stony Brook University · **When:** Jan 2026 – May 2026<br>
> **Key result:** humans identified AI players **73%** of the time vs. **40%** for AI raters (5-session pilot)<br>
> **Stack:** FastAPI · WebSocket · Async Python · Anthropic / Google / Together APIs<br>
> **Code:** [github.com/gdakate/The-Sandbox](https://github.com/gdakate/The-Sandbox)

### Problem

- LLM agents are joining group conversations. Can people tell which participants are AI, and can AI tell better?
- Answering that needs one game where humans and agents play under the same anonymization.

### What I did

- **Game design:** hints → discussion → voting, with humans and agents in one anonymized lobby.
- **Multi-provider agents:** Claude, GPT-4o, Gemini, and Llama behind a common agent interface.
- **Real-time backend:** FastAPI + WebSocket with async coordination, so agents and humans act in the same round without blocking.
- **Research logging:** JSONL logs of every hint, vote, message, and agent reasoning trace for replay and analysis.

### Results

| Rater         | AI-detection rate |
| ------------- | ----------------- |
| Human players | **73%**           |
| AI raters     | 40%               |

- Logs made it possible to trace **why** agents voted the way they did, not just the outcome.

### What I learned

- Running several LLM providers in one live game is as much a systems problem as a modeling one.
- The pilot is small (5 sessions); more sessions come before general claims.
