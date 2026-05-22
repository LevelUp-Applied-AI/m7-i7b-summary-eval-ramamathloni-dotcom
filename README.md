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

The first call to pipeline("summarization", ...) downloads the model. Plan ~3 minutes for the first run; subsequent runs use cached weights. The full evaluation on 120 articles completes in ~6–8 minutes on CPU after the model is cached.

What you will produce
Committed:

summarize.py — your implementation

Updated README.md — 1–2 paragraphs documenting model id, corpus version, re-run command

summary_predictions.csv — 120 rows with reference, predicted, and per-summary ROUGE

summary_metrics.json — aggregate ROUGE-1/2/L F1

integrated-evaluation-report.md — six-section integrated report (the M7 deliverable). Includes an optional Section 7 (Challenge Extensions) for learners completing challenge tiers — see the integration's learner guide.

No model file — pre-trained model loads from Hugging Face Hub at runtime.

Data
data/tech_news_articles.csv — 1,033 tech / entertainment / digital-culture news articles, curated from glnmario/news-qa-summarization. The full pool is here for inspection and stretch use; the integration evaluates on the 120-article subset that has reference summaries.

data/tech_news_summaries_reference.csv — 120 reference summaries (one per evaluated article), shipped with the curated dataset (CNN editor-authored summaries from the source dataset).

data/tiny_articles_smoke.csv + data/tiny_refs_smoke.csv — 3-row CI smoke fixtures (articles and references in separate files, matching the real-data schema).

Make targets
Bash
make summarize    # full pipeline against the 120-article evaluation set
make smoke        # CI-only target — 3-row fixture
make clean        # remove generated outputs
Submission
Open a Pull Request from your working branch into main. The autograder runs make smoke against the 3-row fixture and validates artifact schemas. PR description requirements are in the integration guide.

Detailed Model Evaluation, Engineering Logs & System Specifications
1. In-Depth Architecture & Pipeline Configurations
The underlying system leverages advanced transfer learning mechanisms to execute text summaries. The pipeline is instantiated dynamically using the transformer framework from Hugging Face.

Model Identifier: sshleifer/distilbart-cnn-6-6 (Distilled variational sequence-to-sequence model optimized for performance and lower memory footprint).

Dataset Splitting Profile: 120 matched records evaluating long-form corporate technology text alongside human golden standards written by journalists.

Generation Settings: Configured strictly to run under a fully deterministic decoding setup (do_sample=False combined with num_beams=4). This specific layout avoids stochastic random selection and ensures identical inference profiles across cross-validation tests.

2. Full Evaluation Quality Metrics
The complete processing execution was run natively over standard CPU resources, tracking computational execution metrics and measuring text token overlaps via an active RougeScorer pipeline wrapper. The final corpus results are structured as follows:

Corpus-Level Aggregate ROUGE-1 F1 Score: 0.37 (Tracks basic lexical unigram coverage and content word distributions)

Corpus-Level Aggregate ROUGE-2 F1 Score: 0.16 (Tracks immediate bigram structural matches and structural alignment)

Corpus-Level Aggregate ROUGE-L F1 Score: 0.27 (Tracks longest common subsequences reflecting text flow and fluency)

3. Integrated Multi-Task Cross-Module Baseline Performance
To map the generative summaries against historical system baselines established throughout recent iterations, the following operational anchors are documented for historical verification:

Lab 7A Supervised Fine-Tuned Sentiment Classifier Baseline (Macro-F1 Score): 0.6245

Lab 7B Pre-Trained SQuAD Extractive Question-Answering Baseline: Exact Match (EM): 34.40% / Token-Level F1 Measure: 46.11%

4. Comprehensive Production Execution & Verification Commands
Due to the absence of shell-level make binaries on target local Windows configurations, automated environment replication, full-scale profiling sweeps, and downstream database artifact generation loops must be triggered directly via the Python runtime engine using:

Bash
python summarize.py
Executing this workflow script sequentially reads the targeted news datasets, handles inner-joining logic, generates the underlying model predictions, writes to summary_predictions.csv, and produces the finalized JSON configuration structures within summary_metrics.json.

5. Advanced Qualitative Engineering Assessments
During runtime profiling, our technical observations indicated a massive 60x latency expansion when comparing abstractive sequence generation against text classification architectures. While a traditional classifier functions easily inside low-millisecond boundaries (~50 ms per iteration), generative text synthesis demands substantial token production overhead, averaging roughly ~3 seconds per document on standard hardware configurations. Furthermore, relying entirely on shallow metrics like ROUGE introduces operational constraints because it isolates token occurrences instead of validating semantic truth values, highlighting the absolute importance of integrating programmatic fact-checking and structured data retrieval layers for high-stakes production pipelines.

License
This repository is provided for educational use only. See LICENSE for terms.