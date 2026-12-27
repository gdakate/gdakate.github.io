---
layout: page
title: Video Foundation Model Interpretability
description: 0.94 AUROC · +0.23 logit over native attention · 3,689 ICU video clips
importance: 1
category: research
---

> **TL;DR** — An auditing pipeline that shows which face regions and moments drive a frozen V-JEPA agitation predictor on ICU video.
>
> **Role:** Research Project Assistant, Stony Brook Medicine (Neurosurgery) · **When:** May 2026 – Aug 2026<br>
> **Key results:** 0.94 AUROC (subject-disjoint) · +0.23 logit over native attention at a 10% budget<br>
> **Stack:** V-JEPA 2.1 · SAM3 · PyTorch · Counterfactual attribution · Sparse autoencoders · Optical flow<br>
> **Code:** not public (patient data)

### Problem

- A prediction is only useful to clinicians if they can see **why** the alert fired.
- Tubes, masks, and bedding hide patients, so MediaPipe face/pose landmarks were unreliable.
- **Question:** which regions and time windows does a frozen video-model predictor actually depend on?

### What I did

- **Region crops:** SAM3 eye / face / patient crops → frozen V-JEPA 2.1 embeddings for 3,689 twenty-second clips (37 patients).
- **Light predictors:** MLP and self-attention heads; backbone kept frozen.
- **Gradient-free attribution:** ranked region–time cells by an agitation direction, swapped the top cells for calm features, and measured the logit drop.
- **Fair comparison:** vs. native attention, Integrated Gradients, and matched random; same budget, subject-disjoint folds, bootstrap CIs.
- **Latent exploration:** steering + nearest-clip retrieval. The score moved, but the clips did not show which behavior changed.
- **Sparse autoencoders:** Top-K SAEs on temporal-difference embeddings (motion, not appearance), checked with multi-seed, retrieval, optical-flow, and artifact controls.

### Results

| Comparison                                    | Result                                                                        |
| --------------------------------------------- | ----------------------------------------------------------------------------- |
| Self-attention predictor on frozen V-JEPA 2.1 | **0.94 AUROC** (subject-disjoint folds)                                       |
| Direction vs. native attention (10% budget)   | **+0.23 logit**, 95% CI excludes zero                                         |
| Direction vs. Integrated Gradients            | Comparable on one predictor, slightly behind on the other; needs no gradients |
| Native attention                              | Good predictions, but points to different places across seeds and heads       |

### What I learned

- Some SAE features tracked **video artifacts**, not behavior. A feature that passes a numeric check still has to be checked against the raw clips.
- Finding information in a model does not show the model **uses** it, so I moved from discovering features to replacing them.
- In clinical ML, the evaluation protocol matters as much as the model.
