<h1 align="center">Hands-On AI Projects</h1>

<p align="center">
  <em>Building AI from first principles — from a NumPy neural network with hand-verified backprop,<br/>
  all the way up to grounded RAG systems, tool-using agents, and a monitored production pipeline.</em>
</p>

<p align="center">
  <img alt="Projects" src="https://img.shields.io/badge/projects-20-2563eb">
  <img alt="Language" src="https://img.shields.io/badge/primary-Python-3776ab?logo=python&logoColor=white">
  <img alt="Tested" src="https://img.shields.io/badge/every%20project-tested%20in%20CI-16a34a">
  <img alt="Interactive" src="https://img.shields.io/badge/live%20web%20UIs-7-9333ea">
  <img alt="License" src="https://img.shields.io/badge/license-MIT-a3a3a3">
</p>

---

This is a curated index of 20 standalone projects that trace one path: **understand the machinery well enough to build it from scratch, then learn to engineer it well enough to ship.** Each project lives in its own repository — this page is the front door that ties them together and tells you where to start.

They are not tutorials-followed. Most start from a blank file: backpropagation is derived and checked against finite differences; a GPT's causal attention is written by hand and proven correct with a dedicated test; a fraud model's decision threshold is chosen by minimizing real dollars, not accuracy. The recurring theme across all 20 is **engineering discipline** — honest evaluation, no fabricated numbers, a real test suite, and green CI on every single one.

## The arc

```mermaid
flowchart LR
    A["Foundations<br/><small>build the primitives</small>"] --> B["Classical ML<br/><small>real data, honest metrics</small>"]
    B --> C["Deep Learning<br/><small>CNNs & transformers from scratch</small>"]
    C --> D["LLM Engineering<br/><small>extraction · eval · cost</small>"]
    D --> E["RAG Systems<br/><small>grounded, measurable retrieval</small>"]
    E --> F["Agents<br/><small>tool use & failure recovery</small>"]
    F --> G["Serving & MLOps<br/><small>ship it, then watch it</small>"]
```

## Start here (5-minute tour)

If you only look at three, look at these — they span the whole range from "I built it from scratch" to "I shipped it":

| | Project | Why |
|---|---|---|
| 🧠 | **[neural-net-from-scratch](https://github.com/smafnan/neural-net-from-scratch)** | A multilayer perceptron with backpropagation written in pure NumPy — and *proven* correct by checking the analytical gradients against finite differences to 1e-6. 97.7% on MNIST, no framework. |
| 🔎 | **[rag-system](https://github.com/smafnan/rag-system)** | RAG you can actually measure: a labelled eval harness reporting recall@k, MRR, and hit@1, plus an honest before/after comparison of keyword vs. semantic retrieval. |
| 🚀 | **[model-service](https://github.com/smafnan/model-service)** | An ML model shipped like a real service — FastAPI with CORS allowlisting, optional API-key auth, rate limiting, a hardened Docker image, and a React playground. |

---

## All projects

Grouped by the stage of the journey. 🖥️ marks projects that ship an interactive web UI. The badge on each shows its live CI status.

### 🔢 Foundations — build the primitives

| Project | What it does |
|---|---|
| **[from-scratch-numpy](https://github.com/smafnan/from-scratch-numpy)** <br/> [![CI](https://img.shields.io/github/actions/workflow/status/smafnan/from-scratch-numpy/tests.yml?branch=main&label=CI)](https://github.com/smafnan/from-scratch-numpy/actions) | Linear regression (gradient descent) and a CART decision tree in pure NumPy, validated against scikit-learn, with hand-traced math notes and a ground-truth test suite. |
| **[neural-net-from-scratch](https://github.com/smafnan/neural-net-from-scratch)** <br/> [![CI](https://img.shields.io/github/actions/workflow/status/smafnan/neural-net-from-scratch/tests.yml?branch=main&label=CI)](https://github.com/smafnan/neural-net-from-scratch/actions) | Hand-written NumPy MLP with full backpropagation for MNIST — gradient-checked against finite differences, fully seeded, reaching 97.7% test accuracy with no deep-learning framework. |
| **[data-cleaning-cli](https://github.com/smafnan/data-cleaning-cli)** <br/> [![CI](https://img.shields.io/github/actions/workflow/status/smafnan/data-cleaning-cli/tests.yml?branch=main&label=CI)](https://github.com/smafnan/data-cleaning-cli/actions) | Command-line CSV cleaning tool built on pandas: type coercion, missing-value strategies, deduplication, and a per-step cleaning report — a pure, fully tested core behind a thin CLI shell. |
| **[eda-penguins](https://github.com/smafnan/eda-penguins)** <br/> [![CI](https://img.shields.io/github/actions/workflow/status/smafnan/eda-penguins/tests.yml?branch=main&label=CI)](https://github.com/smafnan/eda-penguins/actions) | Exploratory analysis of the Palmer Penguins dataset that surfaces a Simpson's-paradox reversal in bill dimensions — a storytelling notebook written for non-technical readers, rebuilt deterministically from code. |

### 📊 Classical ML — real datasets, honest metrics

| Project | What it does |
|---|---|
| **[housing-regression](https://github.com/smafnan/housing-regression)** <br/> [![CI](https://img.shields.io/github/actions/workflow/status/smafnan/housing-regression/tests.yml?branch=main&label=CI)](https://github.com/smafnan/housing-regression/actions) | California Housing price regression with leakage-safe sklearn pipelines, a dummy baseline, stratified splits, and a deep error analysis of censored targets and per-decile failure modes. |
| **[fraud-classification](https://github.com/smafnan/fraud-classification)** <br/> [![CI](https://img.shields.io/github/actions/workflow/status/smafnan/fraud-classification/tests.yml?branch=main&label=CI)](https://github.com/smafnan/fraud-classification/actions) | Imbalanced fraud detection that picks its decision threshold by minimizing expected dollar cost — PR-AUC over accuracy, SMOTE inside the pipeline to prevent leakage, and an explicit business cost model. |
| **[text-classifier](https://github.com/smafnan/text-classifier)** <br/> [![CI](https://img.shields.io/github/actions/workflow/status/smafnan/text-classifier/tests.yml?branch=main&label=CI)](https://github.com/smafnan/text-classifier/actions) | 20 Newsgroups topic classification built two ways — TF-IDF + logistic regression vs. fine-tuned DistilBERT — to measure the real cost/accuracy tradeoff, with the dataset's notorious leakage trap removed. |

### 🧠 Deep Learning — from scratch, in PyTorch

| Project | What it does |
|---|---|
| **[cifar-pytorch](https://github.com/smafnan/cifar-pytorch)** <br/> [![CI](https://img.shields.io/github/actions/workflow/status/smafnan/cifar-pytorch/tests.yml?branch=main&label=CI)](https://github.com/smafnan/cifar-pytorch/actions) | CIFAR-10 image classification comparing a from-scratch CNN against ResNet-18 transfer learning, driven by one shared, model-agnostic PyTorch training engine for a fair head-to-head. |
| **[tiny-gpt](https://github.com/smafnan/tiny-gpt)** 🖥️ <br/> [![CI](https://img.shields.io/github/actions/workflow/status/smafnan/tiny-gpt/tests.yml?branch=main&label=CI)](https://github.com/smafnan/tiny-gpt/actions) | Character-level GPT written from scratch in PyTorch — hand-rolled causal self-attention, pre-norm residual blocks, weight tying — trained on Shakespeare, with a FastAPI + React playground for live generation. |

### 💬 LLM Engineering — extraction, evaluation, cost

| Project | What it does |
|---|---|
| **[llm-extractor](https://github.com/smafnan/llm-extractor)** 🖥️ <br/> [![CI](https://img.shields.io/github/actions/workflow/status/smafnan/llm-extractor/tests.yml?branch=main&label=CI)](https://github.com/smafnan/llm-extractor/actions) | Provider-agnostic structured-data extraction with LLMs (Anthropic, OpenAI, Gemini): strict prompting, tolerant JSON parsing, Pydantic validation, and retry-with-feedback — plus a web playground. |
| **[llm-optimization](https://github.com/smafnan/llm-optimization)** <br/> [![CI](https://img.shields.io/github/actions/workflow/status/smafnan/llm-optimization/tests.yml?branch=main&label=CI)](https://github.com/smafnan/llm-optimization/actions) | Deterministic benchmark showing how caching, model routing, batching, and streaming cut LLM cost and latency by ~75% with zero quality loss — reproducible without an API key. |
| **[eval-harness](https://github.com/smafnan/eval-harness)** <br/> [![CI](https://img.shields.io/github/actions/workflow/status/smafnan/eval-harness/tests.yml?branch=main&label=CI)](https://github.com/smafnan/eval-harness/actions) | Provider-agnostic evaluation and regression-testing harness for non-deterministic AI systems: labelled cases, heuristic and LLM-judge scorers, and case-by-case regression diffing between runs. |
| **[teaching-eval-harnesses](https://github.com/smafnan/teaching-eval-harnesses)** <br/> [![CI](https://img.shields.io/github/actions/workflow/status/smafnan/teaching-eval-harnesses/tests.yml?branch=main&label=CI)](https://github.com/smafnan/teaching-eval-harnesses/actions) | A short practical guide plus a 60-line dependency-free demo of evaluating LLM systems: labelled test set, scorers, aggregation, and a regression gate that catches a seeded bug. |

### 🔎 RAG Systems — grounded and measurable

| Project | What it does |
|---|---|
| **[rag-system](https://github.com/smafnan/rag-system)** 🖥️ <br/> [![CI](https://img.shields.io/github/actions/workflow/status/smafnan/rag-system/tests.yml?branch=main&label=CI)](https://github.com/smafnan/rag-system/actions) | A RAG pipeline you can actually measure: chunking, swappable TF-IDF/semantic embedders, a relevance gate, and a labelled eval harness reporting recall@k, MRR, and hit@1 — with a React retrieval explorer. |
| **[paper-rag](https://github.com/smafnan/paper-rag)** 🖥️ <br/> [![CI](https://img.shields.io/github/actions/workflow/status/smafnan/paper-rag/tests.yml?branch=main&label=CI)](https://github.com/smafnan/paper-rag/actions) | Search across research papers with paper-and-page citations: a tested TF-IDF retrieval core shared by an offline CLI and a FastAPI + React web app. |
| **[nahjulbalagha-rag](https://github.com/smafnan/nahjulbalagha-rag)** 🖥️ <br/> [![CI](https://img.shields.io/github/actions/workflow/status/smafnan/nahjulbalagha-rag/tests.yml?branch=main&label=CI)](https://github.com/smafnan/nahjulbalagha-rag/actions) | Citation-grounded Q&A that answers only from the source text — relevance gating with an honest decline mode, verbatim citations, and tests that assert the grounding guarantee itself. |

### 🤖 Agents — tool use and recovery

| Project | What it does |
|---|---|
| **[agent](https://github.com/smafnan/agent)** <br/> [![CI](https://img.shields.io/github/actions/workflow/status/smafnan/agent/tests.yml?branch=main&label=CI)](https://github.com/smafnan/agent/actions) | ReAct-style tool-using agent with a stdlib-only core, built around failure recovery: every tool or LLM error becomes a recoverable observation, every loop is bounded, and offline tests cover the failure paths. |

### 🚀 Serving & MLOps — ship it, then watch it

| Project | What it does |
|---|---|
| **[model-service](https://github.com/smafnan/model-service)** 🖥️ <br/> [![CI](https://img.shields.io/github/actions/workflow/status/smafnan/model-service/tests.yml?branch=main&label=CI)](https://github.com/smafnan/model-service/actions) | Sentiment classification as a deployable service: FastAPI with CORS allowlisting, optional API-key auth, per-client rate limiting, Pydantic validation, health checks, a hardened Docker image, and a React playground. |
| **[training-dashboard](https://github.com/smafnan/training-dashboard)** 🖥️ <br/> [![CI](https://img.shields.io/github/actions/workflow/status/smafnan/training-dashboard/tests.yml?branch=main&label=CI)](https://github.com/smafnan/training-dashboard/actions) | PyTorch experiment tracking done properly: TensorBoard logging of gradients, weights, and hyperparameters, a learning-rate ablation, and an optional FastAPI + React UI for launching and watching training live. |
| **[mlops-pipeline](https://github.com/smafnan/mlops-pipeline)** <br/> [![CI](https://img.shields.io/github/actions/workflow/status/smafnan/mlops-pipeline/ci.yml?branch=main&label=CI)](https://github.com/smafnan/mlops-pipeline/actions) | Automated ML pipeline on GitHub Actions: data validation, training, a quality gate that blocks bad models, registry and deployment stages, plus PSI drift detection — with the registry persisted across runs. |

---

## What ties these together

Different domains, one set of standards. Across all 20 projects:

- **Every project has an automated test suite that runs in CI** — and every badge above is green.
- **Honest evaluation.** Metrics are chosen to fit the problem (PR-AUC under class imbalance, recall@k / MRR for retrieval, dollar-cost for fraud) and reported numbers are reproduced from real runs — never fabricated.
- **Correctness is proven, not assumed.** Hand-written backprop is gradient-checked; causal attention has a dedicated masking test; RAG grounding is asserted as a test invariant.
- **Clean architecture.** Pure, testable cores behind thin CLI/HTTP shells; provider-agnostic interfaces with deterministic mocks so LLM-facing code is testable offline.
- **MIT-licensed** and documented — each repo has its own README with a quickstart, architecture diagram, and honest limitations.

## How to explore

Every project is self-contained. Open any repo and its README has a quickstart you can run in a minute or two. The 🖥️ projects ship a built web UI served by their own backend — start the server and open the page (see each repo's README for the exact command).

---

<p align="center"><sub>Maintained by <a href="https://github.com/smafnan">@smafnan</a> · each project is an independent repository; this is the index.</sub></p>
