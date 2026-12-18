---
layout: post
title: "SparkStreamer: A Unified Acceleration Framework for Streaming Audio-Visual Generation"
date: 2026-12-02
description: Turning a 33B offline audio-visual diffusion model into chunk-by-chunk streaming inference down to a single consumer RTX 5090 GPU.
tags: diffusion-transformers video-generation audio-visual streaming sparse-attention quantization
categories: research
featured: true
---

SparkStreamer is a unified acceleration framework for **streaming audio-visual generation** that converts the frozen 33B **MiniMax-H3** offline generator into a chunk-causal streaming model producing 768×1344 @ 24 fps video with stereo sound chunk by chunk (**0.7 s per 5-latent chunk, 4 denoising steps**), conditioned on text, a first frame, and a camera trajectory, scaling all the way down to a single consumer RTX 5090 GPU.

## From 33B offline generation to streaming on consumer GPUs

Frontier audio-visual diffusion transformers like MiniMax-H3 (33B) deliver cinematic visuals and stereo audio, but they render entire clips offline in 50 steps, follow camera trajectories loosely, and occupy **66 GB in BF16** — twice the memory of a 32 GB RTX 5090. Existing community efforts typically solve only one axis at a time (either shrinking/quantizing offline, or streaming only on datacenter clusters or much smaller video-only models).

## Training-stage co-design: placing each speedup where streaming makes it learnable

SparkStreamer keeps the 33B base frozen and trains lightweight adapters through a **seven-stage audio-visual curriculum** (camera control → block-causal chunk streaming → RoLA sparse attention → 4-step distillation → self-rollout training with MXFP8 QAT & length extrapolation up to 20 s). Crucially, each acceleration technique enters the pipeline at the exact stage where streaming makes it learnable:

1. **RoLA sparse attention before few-step distillation** — lets each video query attend to ~10% of the causal history window (90% sparsity). Training the learned router on the many-step causal model avoids the heavy-noise routing collapse that occurs when adding sparsity after few-step distillation.
2. **4-step chunk-causal distillation & Self Gradient Forcing (SGF / SGF+)** — compresses per-chunk sampling to 4 steps with joint audio-video distribution matching and mixed-length rollout training up to 20 s (3× the training clip length), eliminating drift, freezing, and looping.
3. **MXFP8 quantization-aware training (QAT) on self-rollouts** — trains attention and FFN in MXFP8 while the model practices on its own rollouts, shrinking backbone weights from 66 GB to 47.6 GB (and 21.6 GB on GPU with host-side adaLN) with no post-training quantization gap.

## Results & System

Built on **vLLM-Omni** with custom block-sparse RoLA Triton kernels (SM90 TMA on Hopper) and native MXFP8 GEMMs:

- **4× H200 GPUs**: Generates a 20 s (481-frame) rollout in **33.0 s DiT time (14.6 fps)** — **22.0× faster** than 50-step native H3.
- **4× RTX 5090 GPUs (no NVLink)**: Completes a full 20 s audio-visual rollout in **96.62 s end-to-end** (**23.3× faster** than native H3 at 2,250 s) with constant per-chunk latency.
- **1× RTX 5090 (32 GB)**: Runs the full 33B audio-visual model within **29.1 GiB**, finishing a 6.6 s (158-frame) request in **126.7 s**.

## Links

Technical report.

- [arXiv](https://arxiv.org/abs/2612.04263)
- [Project page](https://sparkdiffusion-ar.github.io/)
- [Code](https://github.com/AlibabaResearch/SparkDiffusion) (**919 GitHub stars**)
- [Hugging Face Checkpoint](https://huggingface.co/alibabagroup/SparkStreamer-H3-33B-158F-4Step-FP8)
- [Project](/projects/sparkstreamer/)
