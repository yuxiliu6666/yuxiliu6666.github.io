---
layout: page
title: SparkStreamer
description: Unified acceleration framework for 33B streaming audio-visual generation down to consumer GPUs.
importance: 1
category: research
github: https://github.com/AlibabaResearch/SparkDiffusion
---

SparkStreamer is a unified acceleration framework for **streaming audio-visual generation** that converts the frozen 33B **MiniMax-H3** offline generator into a chunk-causal streaming model producing 768×1344 @ 24 fps video and stereo sound chunk by chunk (0.7 s per 5-latent chunk, 4 denoising steps) from text, a first frame, and a camera trajectory, scaling up to 20 s rollouts.

By integrating **RoLA sparse attention** (before few-step distillation) and **MXFP8 quantization-aware training** (during self-rollouts) directly into a seven-stage streaming curriculum — paired with a vLLM-Omni inference engine with custom block-sparse and MXFP8 kernels — SparkStreamer achieves **22.0× speedup** on 4× H200 GPUs (33.0 s DiT for 20 s video, 14.6 fps), **23.3× end-to-end speedup** on 4× RTX 5090 GPUs (96.62 s), and runs the full 33B audio-visual model on a **single 32 GB RTX 5090** within 29.1 GiB.

Technical report.

- [arXiv](https://arxiv.org/abs/2612.04263)
- [Project page](https://sparkdiffusion-ar.github.io/)
- [Code](https://github.com/AlibabaResearch/SparkDiffusion) (**919 GitHub stars**)
- [Hugging Face](https://huggingface.co/alibabagroup/SparkStreamer-H3-33B-158F-4Step-FP8)
- [Research note](/blog/2026/sparkstreamer/)
