# Optimal Backbone for VPR with the SALAD Pipeline

A compact, impactful project to identify the best modern backbone for Visual Place Recognition (VPR) using the SALAD training recipe. The goal is to swap in strong vision encoders (e.g., DINOv2, DINOv3, SigLIP, PerceptionEncoder, CLIP variants, MAE/ViT, etc.), keep training the same, and report retrieval metrics across standard VPR benchmarks.

## TL;DR

  - Start from the SALAD pipeline (CVPR 2024) that trains in ~30 minutes on a single RTX 3090 while achieving strong VPR results.

  - Replace its DINOv2 backbone with new contenders (DINOv3, SigLIP, PerceptionEncoder, CLIP, MAE-ViT, EVA, ConvNeXt-ViT hybrids).

  - Keep data, loss, pooling/aggregation, and training schedule fixed to isolate the effect of the backbone.

  - Report Recall@K (K ∈ {1,5,10,20}) and inference speed/memory on standard datasets.

## Why this project?

  - VPR is core to localization, robotics, and retrieval—stronger global descriptors directly improve downstream tasks.

  - SALAD’s efficiency makes systematic backbone sweeps easy and affordable.

  - New foundation backbones have emerged since DINOv2; quantifying their plug-and-play gains for VPR is immediately useful to the community.
