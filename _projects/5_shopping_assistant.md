---
layout: page
title: Real-time Grocery Shopping Assistant for the Visually Impaired
description: YOLOv8 + MediaPipe + GCP backend · Gold Award, Sookmyung IT Project Competition
importance: 5
category: project
---

> **TL;DR** — A mobile app that tells visually impaired shoppers which product they are holding.
>
> **Role:** Team Leader, Backend and ML Developer · **When:** Mar 2024 – May 2024<br>
> **Recognition:** Gold Award, Sookmyung IT Project Competition · Published at the 2024 Korean Entertainment Media Society Fall Conference<br>
> **Stack:** YOLOv8 · MediaPipe · Flask · GCP · Flutter

### What I did

- **Detection:** fine-tuned **YOLOv8** on grocery product images (transfer learning).
- **Hand-in-product logic:** **MediaPipe** hand tracking + box overlap to find the product in the user's hand.
- **Backend:** **Flask** inference server on **GCP**, connected to a Flutter app with audio feedback.
