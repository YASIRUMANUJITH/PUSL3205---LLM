# Lab 03: Character-Level Tiny Transformer (`TinyStories`)

## Overview
This directory contains the implementation, training results, and model checkpoint for Lab 03 – Tiny Transformer in PUSL3205 – Large Language Models and Generative AI.

Built from scratch using PyTorch, this 80,715-parameter character-level Transformer is trained on 1,000 TinyStories samples for next-character prediction and short-story generation.

---

## Repository Structure
```text
Lab 03 Tiny Transformer/
├── README.md
├── notebooks/
│   └── tiny_transformer_tinystories.ipynb   # End to end PyTorch implementation & evaluation
└── results/
    ├── training_loss_curve.png              # Cross entropy training vs. validation loss plot
    ├── generation_and_perplexity.png        # Perplexity evaluation & autoregressive text output
    └── tiny_transformer.pt                  # Serialized model state dictionary & vocabulary