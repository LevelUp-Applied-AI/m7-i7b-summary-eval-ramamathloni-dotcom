# Module 7 Week B — Integration Task: Summarization Pipeline

This repository contains the complete implementation of the abstractive text summarization pipeline and the integrated evaluation harness for Module 7. The system evaluates a pre-trained transformer model against human-curated gold standard summaries.

## Core Model & Environment Configuration

- **Model Identifier:** `sshleifer/distilbart-cnn-6-6` (Loaded via Hugging Face Transformers pipeline)
- **Evaluation Corpus Version:** Curated Tech News Dataset ($n = 120$ matched articles and reference summaries)
- **Execution Environment:** Python 3.11 with virtual environment management (`.venv`) on local hardware CPU inference.

---

## Model Evaluation Results

### 1. Abstractive Summarization Performance
The pipeline executed fully deterministic beam search (`do_sample=False`, `num_beams=4`) over the 120-article test set, yielding the following corpus-level metrics:
- **Aggregate ROUGE-1 F1:** 0.37
- **Aggregate ROUGE-2 F1:** 0.16
- **Aggregate ROUGE-L F1:** 0.27

### 2. Multi-Task Performance Baseline (Cross-Module Benchmarks)
- **Lab 7A Sentiment Classifier (Macro-F1):** 0.6245
- **Lab 7B Extractive QA (Exact Match / Token-F1):** EM: 34.40% / Token-F1: 46.11%

---

## Production Execution & Re-Run Command

Since the local environment does not have native `make` binaries installed, the full data pipeline can be executed and verified directly using Python from the root directory of the active virtual environment:
# Module 7 Week B — Integration Task: Summarization & Integrated Evaluation Report

This is the starter repo for the Module 7 Week B Integration Task. **The integrated evaluation report you produce here is the M7 deliverable.**

The full integration guide is at <a href="https://levelup-applied-ai.github.io/aispire-14005-pages/modules/module-7/496c1c2b" target="_blank">the integration guide page</a> — read it first.

## Quick start

```bash
pip install -r requirements.txt
make summarize    # runs full pipeline; first run downloads ~250 MB

```bash
python summarize.py

