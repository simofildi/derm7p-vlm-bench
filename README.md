# Benchmarking Small-Scale VLMs for Zero-Shot Dermoscopic Feature Extraction - Prompt Repository

This repository contains the complete set of prompt templates used in the study: **"Benchmarking Small-Scale VLMs for Zero-Shot Dermoscopic Feature Extraction"**. 

## Overview

The goal of the study is to evaluate the capability of open-source, small-scale Vision-Language Models (VLMs, ~4B parameters) to extract clinically meaningful dermoscopic features in a zero-shot setting, following the **Seven Point Checklist (7PCL)**. Unlike end-to-end diagnostic classifiers that provide a "black-box" decision, this research focuses on recreating the intermediate feature-assessment step characteristic of clinical dermatological practice.

To systematically explore the impact of prompt engineering on model performance, we designed **eight distinct prompting strategies (V0 - V7)** evaluating three disjoint dimensions of prompt design:
1. **Information density**: from minimal task description to comprehensive clinical definitions.
2. **Reasoning structure**: direct classification, two-step *describe-then-classify* (Chain-of-Thought), epidemiological calibration, and in-context few-shot learning.
3. **Analysis scope**: holistic single-prompt inference (all 7 features at once) versus isolated feature-by-feature inference.

## Prompt Strategies

Each prompt strategy is stored in its respective markdown file within this repository:

| Strategy | File                           | Description                                                                                                                                                                                             |
| -------- | ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **V0**   | [`prompt_v0.md`](prompt_v0.md) | **Baseline**: Minimal prompt providing only the task description, feature names, and expected JSON output format. No clinical definitions are supplied.                                                 |
| **V1**   | [`prompt_v1.md`](prompt_v1.md) | **Chain-of-Thought with Clinical Definitions**: Two-step prompt requiring the model to first describe visual observations and then classify, guided by comprehensive dermoscopic definitions.           |
| **V2**   | [`prompt_v2.md`](prompt_v2.md) | **Conservative Bias**: Explicitly instructs the model to prefer "absent" classifications and to classify as positive only upon unambiguous evidence, correcting over-prediction in imbalanced datasets. |
| **V3**   | [`prompt_v3.md`](prompt_v3.md) | **Balanced Observation**: A structured *describe then classify* format without directional bias, designed to ground classification in explicit visual evidence and reduce hallucination.                |
| **V4**   | [`prompt_v4.md`](prompt_v4.md) | **Calibrated with Statistical Guidance**: Provides epidemiological context about feature prevalence and introduces stricter multi-criteria thresholds for atypical/irregular classifications.           |
| **V5**   | [`prompt_v5.md`](prompt_v5.md) | **Few-Shot Learning**: Implements in-context learning through three strategically selected example cases (melanoma, Clark nevus, dermal nevus).                                                         |
| **V6**   | [`prompt_v6.md`](prompt_v6.md) | **Feature-by-Feature (Simple)**: Seven independent prompts per image (one per criterion) with concise definitions, focusing the model's attention on a single feature at a time.                        |
| **V7**   | [`prompt_v7.md`](prompt_v7.md) | **Feature-by-Feature (Detailed)**: Combines the feature-isolation of V6 with the detailed clinical definitions (as seen in V1).                                                                         |

### System Message

Strategies V1 through V7 additionally utilize the following system message to set the model's persona prior to the main prompt:

> `You are an expert dermatologist specializing in dermoscopy and the Seven Point Checklist.`

## Output Format

All prompting strategies were designed to request the model's output in a structured `JSON` format to facilitate automated parsing and evaluation across the dataset. The specific JSON schema required for each strategy is detailed at the end of its respective prompt file.

## Usage

These prompts were evaluated on the **Derm7pt dataset** using the following 4B-parameter models:
- **Gemma** (`google/gemma-3-4b-it`)
- **MedGemma** (`google/medgemma-4b-it`)
- **Qwen** (`Qwen/Qwen3-VL-4B-Instruct`)

Researchers and practitioners are encouraged to use or adapt these prompts to further evaluate VLMs on dermoscopic image analysis tasks.

**Timeline:**
- Submitted for review to *IEEE JOURNAL OF BIOMEDICAL AND HEALTH INFORMATICS Special Issue on “Emerging AI Technologies and Innovations in Bioinformatics and Health Informatics”*
