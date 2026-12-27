---
layout: page
title: Medical Image Segmentation with Vision Foundation Models
description: 34.85% Dice vs. 24.45% reported · support-image choice alone swings Dice 2×
importance: 3
category: research
---

> **TL;DR** — Reproduced few-shot SAM-based segmentation on Kvasir-SEG and showed that the choice of support images matters as much as the method.
>
> **Role:** Student Researcher, Computer Vision Lab, Stony Brook University · **When:** Feb 2026 – May 2026<br>
> **Key results:** 34.85% Dice vs. 24.45% reported · Dice 36.8% → 73.5% from support choice alone<br>
> **Stack:** SAM · Few-shot segmentation · PyTorch · Model evaluation

### Problem

- Few-shot SAM methods promise medical masks with almost no labels.
- They depend on a few labeled **support images**, and papers rarely report how much that choice matters.

### What I did

- Reproduced **EviPrompt** and **ProtoSAM** on the Kvasir-SEG polyp benchmark.
- Ran controlled experiments that changed **only** the support images.
- Tested whether visual-similarity statistics could predict which supports work well.

### Results

| Experiment                         | Result                                  |
| ---------------------------------- | --------------------------------------- |
| My reproduction vs. reported       | **34.85%** vs. 24.45% Dice              |
| Same model, different support sets | **36.8% → 73.5%** mean Dice (~2× swing) |
| Visual-similarity heuristics       | Did not reliably predict good supports  |

### What I learned

- Headline few-shot numbers can hide most of the variance; results across support sets should be reported.
- Support selection is part of the method and should be reported with it.
