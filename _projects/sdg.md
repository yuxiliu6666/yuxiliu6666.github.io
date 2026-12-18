---
layout: page
title: SDG
description: State-dependent element-wise gating at chunk boundaries for linear attention.
importance: 3
category: research
github: https://github.com/lovekdl/SDG
---

SDG (State-Dependent Gating) introduces element-wise forgetting gates computed from chunk-level recurrent state changes and applied at chunk boundaries, providing state feedback while preserving parallel within-chunk computation. With fused kernels for Gated DeltaNet, Kimi Delta Attention, Gated DeltaNet-2, and Mamba-3, SDG delivers theoretical reconstruction guarantees and consistent empirical improvements across language modeling, retrieval, and long-context understanding at the 1.3B / 100B-token scale.

Accepted to **ICLR 2027**.

- [arXiv](https://arxiv.org/abs/2611.26637)
- [Code](https://github.com/lovekdl/SDG)
- [Research note](/blog/2026/sdg/)
