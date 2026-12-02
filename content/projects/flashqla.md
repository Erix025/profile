---
title: "FlashQLA: Flash Qwen Linear Attention"
date: 2026-04-29
link: "https://github.com/QwenLM/FlashQLA"
arxiv: "https://arxiv.org/abs/2611.32039"
blog: "https://qwen.ai/blog?id=flashqla"
image: "/img/publications/FlashQLA.jpg"
image_caption: "FlashQLA's fused chunked-prefill pipeline and CP-oriented kernel design."
description: "A TileLang-based linear attention kernel library for Qwen's Gated DeltaNet, combining fused kernels with Auto and Dual context parallelism for long-context inference."
tags:
  - LLM Inference
  - Linear Attention
  - GPU Kernels
  - TileLang
  - Qwen
featured: true
weight: 10
sitemap:
  priority: 0.8
---

FlashQLA is a high-performance linear attention kernel library for Qwen's Gated DeltaNet (GDN), built on TileLang during my research internship at Alibaba Cloud. It targets chunked prefill in long-context inference, where the sequential state recurrence across chunks becomes a major bottleneck.

The library pairs fused forward and backward kernels with gate-driven context parallelism. Auto CP decides when and how to partition a sequence, while Dual CP combines inter- and intra-card parallelism so long sequences with small batches or few heads can still saturate the GPU. Decay-aware boundary-state preparation and hardware-friendly algebraic reformulation keep the added parallelism from turning into overhead.

Against FLA's Triton kernels, FlashQLA achieves 1.7-3.1x forward and up to 4.4x backward speedup on a single GPU, and up to 4.8x forward speedup with Dual CP on eight GPUs at 1M-token contexts.
