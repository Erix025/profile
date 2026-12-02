---
title: "FlashQLA: Efficient Context Parallelism for Gated DeltaNet"
date: 2026-11-24
pubtype: "Preprint"
featured: true
description: "FlashQLA is a context-parallel execution framework for Gated DeltaNet that exposes sequence-level parallelism for long-context inference. Combining decay-aware state preparation, Dual CP, and workload-adaptive Auto CP, it achieves up to 4.8x forward speedup on eight GPUs with 1M-token contexts."
authors: ["Xi Lin*", "Chengruidong Zhang*", "Huiqiang Jiang", "Xiao Li", "Zekun Wang", "Junda Feng", "Yunfei Mao", "Siqi Zhang", "Siyu Wang", "Man Yuan", "Rui Men", "Bo Zheng", "Dayiheng Liu", "Bohan Zhuang", "Jianwei Zhang"]
tags: ["Linear Attention", "Context Parallelism", "Gated DeltaNet", "LLM Inference"]
image: "/img/publications/FlashQLA.jpg"
link: "https://arxiv.org/abs/2611.32039"
arxiv: "https://arxiv.org/abs/2611.32039"
github: "https://github.com/QwenLM/FlashQLA"
venue: "Preprint"
weight: 100
sitemap:
  priority: 0.8
---

Abstract:
Gated DeltaNet (GDN) achieves linear computational complexity through recurrent state updates, but sequential dependencies between chunks limit parallelism, particularly for long-context workloads with small batch sizes or limited head-level parallelism per GPU. We present FlashQLA, a context-parallel execution framework for GDN that exposes additional sequence-level parallelism while reducing boundary-state preprocessing overhead. FlashQLA reduces boundary-state preprocessing overhead through decay-aware preparation and extends sequence parallelism across GPUs with Dual CP, which shares summary computation across parallelism levels. Workload-adaptive Auto CP and CP-aware kernel co-design further improve execution efficiency. FlashQLA achieves 1.7x-3.1x forward speedup and up to 4.4x backward speedup over Flash Linear Attention (FLA) on a single GPU. On eight GPUs with context lengths up to 1M tokens, Dual CP achieves up to 4.8x forward speedup and 4.4x speedup for combined forward and backward execution over FLA KCP.
