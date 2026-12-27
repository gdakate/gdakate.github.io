---
layout: page
title: "FAWN — Face Anonymization with Neural Networks"
description: 53% faster diffusion inference · 2nd Prize, Google ML Bootcamp 2025
importance: 4
category: project
---

> **TL;DR** — Diffusion-based face anonymization, made faster and evaluated on the privacy–utility tradeoff.
>
> **When:** Mar 2025 · **Award:** 2nd Prize, 2025 KSTA/NIPA Google ML Bootcamp<br>
> **Key result:** inference 18.6 s → 8.7 s per image (**−53%**)<br>
> **Stack:** Diffusion Models · PyTorch · Re-ID · FID

### What I did

- **Speed:** identity-exclusion logic + inference hyperparameter tuning.
- **Evaluation:** Re-ID, FID, and attribute-preservation metrics to measure privacy vs. utility.
