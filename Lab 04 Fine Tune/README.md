# Lab 04: Parameter-Efficient Fine-Tuning (LoRA) — `Qwen2.5-0.5B-Instruct`

## Overview
This directory contains the supervised fine-tuning (SFT) implementation, saved LoRA adapter weights, and evaluation results for **Lab 04 (Fine-Tuning an LLM using LoRA/QLoRA)** in **PUSL 3205 — Large Language Models and Generative AI**. Using Hugging Face's `peft` and `trl` (`SFTTrainer`) libraries, `Qwen/Qwen2.5-0.5B-Instruct` was fine-tuned on a custom 30-pair domain Q&A dataset (**Campus Essentials**, a university campus store) while updating only `0.8826%` of total model parameters.

                