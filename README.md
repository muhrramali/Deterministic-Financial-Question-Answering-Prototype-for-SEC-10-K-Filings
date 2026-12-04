# Deterministic Financial Question-Answering Prototype for SEC 10-K Filings (`sec-10k-qa-baseline`)

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![Domain](https://img.shields.io/badge/Domain-Financial%20NLP%20%26%20QA-green.svg)]()
[![Architecture](https://img.shields.io/badge/Architecture-Deterministic%20Rule--Based-orange.svg)]()

## Abstract

Automated financial analysis of corporate regulatory disclosures requires high factual precision to prevent numerical hallucinations common in generative language models. This project presents a deterministic, rule-based financial question-answering (QA) prototype implemented in Python to retrieve and compare key fiscal metrics—including total revenue, net income, and operating cash flow—from U.S. Securities and Exchange Commission (SEC) Form 10-K filings (FY 2023–2025) for Microsoft, Apple, and Tesla. By coupling structured intent matching with curated tabular financial datasets, the system establishes a transparent, zero-hallucination baseline for reproducible corporate performance analysis and future natural language processing (NLP) extensions.

**Index Terms:** Financial question answering, SEC Form 10-K, rule-based natural language processing, deterministic information retrieval, corporate financial analysis.

---

## 1. Overview & Motivation

In quantitative financial analysis, evaluating neural or Retrieval-Augmented Generation (RAG) systems requires an interpretable, deterministic benchmark. `sec-10k-qa-baseline` implements a structured rule-based QA engine designed to eliminate stochastic variance and numerical fabrication when querying audited corporate filings.

### Key Characteristics
* **Zero-Hallucination Retrieval:** Responses are strictly bound to verified figures extracted from SEC Form 10-K disclosures.
* **Multi-Company & Multi-Year Coverage:** Covers fiscal years **2023–2025** across three major technology and automotive enterprises (**Microsoft**, **Apple**, and **Tesla**).
* **Modular Baseline Architecture:** Decouples tabular data storage (`financial_data.csv`) from query-matching logic (`simple_financial_chatbot.py` and `app.py`), enabling seamless benchmarking against future embedding-based or LLM-driven pipelines.

---

## 2. Repository Structure

* `app.py` — Primary application entry point / interface wrapper
* `simple_financial_chatbot.py` — Core rule-based intent matching & CLI QA engine
* `financial_data.csv` — Curated SEC Form 10-K fiscal dataset (FY 2023–2025)
* `DOCUMENTATION.md` — Detailed architectural specifications & query design
* `README.md` — Project overview and usage instructions

---

## 3. Dataset Specification (`financial_data.csv`)

The underlying knowledge base consists of structured financial indicators compiled from official SEC Form 10-K filings:

* **Entities:** Microsoft Corporation (MSFT), Apple Inc. (AAPL), Tesla, Inc. (TSLA)
* **Temporal Scope:** Fiscal Years 2023, 2024, and 2025
* **Core Metrics:**
  * Total Revenue
  * Net Income
  * Operating Cash Flow
  * Year-over-Year (YoY) growth and cross-company comparative indicators

---

## 4. Supported Query Classes

The deterministic engine normalizes user input and maps requests to predefined analytical templates, including:

1. **Single-Metric Fiscal Lookup:** Retrieving total revenue, net income, or operating cash flow for a target company and fiscal year.
2. **Multi-Year Trend Analysis:** Evaluating year-over-year performance trajectories across FY 2023–2025.
3. **Cross-Company Benchmarking:** Comparing financial indicators across Microsoft, Apple, and Tesla.
4. **Graceful Fallback Handling:** Detecting out-of-scope queries and guiding users toward supported schema parameters without fabricating estimates.

---

## 5. Installation & Execution

### Prerequisites
* Python 3.8 or higher
* `pandas` (if loading tabular metrics via DataFrame operations)

### Running the Prototype

1. **Clone the repository:**
   `git clone https://github.com/muhrramali/sec-10k-qa-baseline.git && cd sec-10k-qa-baseline`

2. **Launch the CLI Financial QA Engine:**
   `python simple_financial_chatbot.py` *(or `python app.py`)*

---

## 6. Future Extensions

This baseline is structured to support incremental research iterations:
* **Semantic Retrieval Layer:** Integrating dense vector embeddings (e.g., FinBERT / Sentence-Transformers) for flexible natural language phrasing.
* **Automated Filing Ingestion:** Connecting directly to the SEC EDGAR API to parse XBRL/HTML 10-K filings dynamically.
* **Quantitative Evaluation Suite:** Benchmarking accuracy, latency, and faithfulness against LLM-based financial QA agents.

---

## Author

**Muhrram Ali**  
Department of Computer Systems Engineering, University of Engineering and Technology (UET), Peshawar  
GitHub: [@muhrramali](https://github.com/muhrramali)
