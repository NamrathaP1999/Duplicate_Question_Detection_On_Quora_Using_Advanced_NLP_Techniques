<h1 align="center">Duplicate Question Detection on Quora</h1>

<p align="center">
  <em>An advanced NLP pipeline that detects semantically duplicate question pairs using transformer embeddings, LSTM Siamese networks, and gradient-boosted ensembles, with a headline accuracy of 88.2% on the Quora Question Pairs dataset.</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/PyTorch-2.2+-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch"/>
  <img src="https://img.shields.io/badge/HuggingFace-Transformers-FFD21E?style=flat-square&logo=huggingface&logoColor=black" alt="HuggingFace"/>
  <img src="https://img.shields.io/badge/scikit--learn-ML-F7931E?style=flat-square&logo=scikit-learn&logoColor=white" alt="scikit-learn"/>
  <img src="https://img.shields.io/badge/XGBoost-gradient%20boosting-0295C7?style=flat-square" alt="XGBoost"/>
  <img src="https://img.shields.io/badge/License-MIT-1F2937?style=flat-square" alt="License: MIT"/>
  <img src="https://img.shields.io/badge/Best%20Accuracy-88.2%25-10B981?style=flat-square" alt="Accuracy"/>
</p>

---

## Summary

Quora hosts hundreds of millions of user-generated questions, many of which are semantic duplicates. Automatically detecting duplicate pairs improves user experience, reduces redundancy, and powers answer-reuse at scale.

This project benchmarks several approaches on the [Quora Question Pairs](https://www.kaggle.com/c/quora-question-pairs) dataset, ranging from classical tree-based classifiers to transformer-based semantic embeddings and an LSTM Siamese network that learns a joint question representation end-to-end.

**Best model:** LSTM Siamese network, **88.2%** validation accuracy.

---

## Architecture

```mermaid
flowchart LR
    A[Quora Question Pairs<br/>400k labeled rows] --> B[Preprocessing<br/>clean, tokenize]
    B --> C[Feature Engineering]
    C --> C1[Textual features<br/>word overlap, length]
    C --> C2[N-gram similarity<br/>unigram, bigram Jaccard]
    C --> C3[Semantic features<br/>MiniLM embeddings + cosine]
    C1 --> D{Model zoo}
    C2 --> D
    C3 --> D
    D --> E[Random Forest<br/>79.0%]
    D --> F[XGBoost / LightGBM<br/>81.3%]
    D --> G[LSTM Siamese<br/>88.2%]
    E --> H[Evaluation<br/>accuracy, F1, confusion matrix]
    F --> H
    G --> H
```

---

## My Contributions

My specific work on this project:

- Designed the **feature engineering pipeline**, including textual surface features (word overlap, length differences, character ratios), n-gram Jaccard similarity at unigram and bigram levels, and semantic cosine similarity on **MiniLM sentence embeddings** from HuggingFace.
- Implemented the **classical ML benchmark suite** — Random Forest, XGBoost, and LightGBM — with consistent train / validation / test splits so all numbers are apples-to-apples.
- Built the **LSTM-based Siamese neural network** in PyTorch, including the shared-weight encoder, contrastive loss formulation, and training loop. This model delivered the headline 88.2% accuracy.
- Productized the research notebook into a **headless Python package** (`src/duplicate_detection.py`) so the same pipeline can be run from CI, cron, or batch inference without Jupyter.
- Authored the full **reproducibility stack** — project layout (`notebooks/`, `src/`, `docs/`), Ruff linting in GitHub Actions, Dependabot for weekly dependency updates, and MIT licensing.

---

## SMART Questions

1. How effectively can transformer-based embeddings capture semantic similarity between questions?
2. Do LSTM-based architectures outperform bag-of-features classifiers on this task?
3. What role do surface features (word overlap, n-gram similarity) play alongside semantic features?
4. Can an ensemble combining multiple classifiers outperform any single model?
5. How scalable is the best model for real-world deployment across millions of queries?

---

## Dataset

| | |
|---|---|
| **Source** | [Quora Question Pairs](https://www.kaggle.com/c/quora-question-pairs/overview) (Kaggle) |
| **Rows** | ~400,000 labeled question pairs |
| **Label** | `is_duplicate` in {0, 1} |
| **Splits** | Train / Validation / Test |

Dataset is **not committed** (see `.gitignore`). Download from Kaggle and place it at `data/train.csv` before running the pipeline.

---

## Methodology

### Feature engineering

| Family | Examples |
|---|---|
| **Textual** | Token overlap ratio, length difference, character-level ratios |
| **N-gram** | Unigram and bigram Jaccard overlap |
| **Semantic** | MiniLM sentence embeddings, cosine similarity |

### Models

| Model | Type | Validation Accuracy |
|---|---|---|
| Random Forest | Classical ensemble (baseline) | 79.0% |
| XGBoost | Gradient boosting | 81.3% |
| LightGBM | Gradient boosting (faster) | 81.3% |
| **LSTM Siamese** | **Deep learning** | **88.2%** |

### Key finding

Semantic features (MiniLM + cosine similarity) provide the largest single accuracy jump. N-gram overlap is cheap, interpretable, and a strong complement. The LSTM Siamese architecture closes the remaining gap by learning a joint question representation end-to-end.

---

## Repository Structure

```
Duplicate_Question_Detection_On_Quora_Using_Advanced_NLP_Techniques/
|-- .github/
|   |-- workflows/lint.yml
|   `-- dependabot.yml
|-- docs/
|   `-- nlp_project_report.pdf
|-- notebooks/
|   `-- 01_duplicate_detection.ipynb
|-- src/
|   |-- __init__.py
|   `-- duplicate_detection.py
|-- pyproject.toml
|-- requirements.txt
|-- LICENSE
`-- README.md
```

---

## Quick Start

```bash
git clone https://github.com/NamrathaP1999/Duplicate_Question_Detection_On_Quora_Using_Advanced_NLP_Techniques.git
cd Duplicate_Question_Detection_On_Quora_Using_Advanced_NLP_Techniques

python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

# Get the dataset (Kaggle CLI)
kaggle competitions download -c quora-question-pairs -p data/
unzip -n data/quora-question-pairs.zip -d data/

# Run the notebook
jupyter lab notebooks/01_duplicate_detection.ipynb

# Or run the pipeline headless
python -m src.duplicate_detection --train-csv data/train.csv --output-dir checkpoints/
```

---

## Data Engineering Notes

Aspects of this project that reflect data engineering discipline:

- **Data / code separation** — the raw dataset is never committed; `.gitignore` enforces this, and the repo documents where the data lives and how to fetch it.
- **Headless pipeline** — the notebook and the `src/` script execute the same pipeline. The script is import-safe and parameterized, so it can be scheduled by Airflow, Dagster, or a simple cron without modification.
- **Feature store pattern** — textual, n-gram, and semantic features are computed in distinct modules so they can be cached independently. This is a precursor to a Feast / Tecton-style online feature store.
- **Dependency hygiene** — `requirements.txt` uses minimum-version floors so the environment evolves with the ecosystem; Dependabot surfaces weekly updates.
- **CI** — Ruff lint + format checks run on every push and pull request.

A production deployment would add:
- An ONNX or TensorRT compiled version of the Siamese encoder for low-latency inference.
- A bi-encoder + cross-encoder retrieval pattern: the bi-encoder pre-computes all-pair candidates from a vector database (pgvector, Pinecone, or Weaviate), and the cross-encoder re-ranks the top-k.
- Airflow / Dagster DAG for nightly retraining on fresh Quora snapshots.

---

## Limitations

- Struggles with **near-duplicates** — questions that share surface form but differ in intent.
- Transformer embeddings are computationally heavy for real-time serving; distillation or ANN retrieval is required at production scale.
- The dataset skews toward Quora-specific phrasing; generalization to other QA platforms is untested.

---

## Future Work

- **Unsupervised duplicate discovery** using BI-encoder embeddings for unseen pairs.
- **Cross-encoder re-ranker** on top of a bi-encoder for latency / accuracy trade-offs.
- **Streaming inference** with sub-100ms duplicate checks via ONNX or TensorRT.
- **Multi-platform robustness** — evaluate on Stack Overflow, Reddit AskScience, and customer-support datasets.

---

## References

- [Quora Question Pairs](https://www.kaggle.com/c/quora-question-pairs) — Kaggle
- Wang et al., *MiniLM: Deep Self-Attention Distillation for Task-Agnostic Compression of Pre-Trained Transformers*
- Mueller and Thyagarajan, *Siamese Recurrent Architectures for Learning Sentence Similarity*

Full write-up: [`docs/nlp_project_report.pdf`](./docs/nlp_project_report.pdf)

---

## Attribution

This project was completed as a graduate NLP coursework project at The George Washington University. Collaborator credits, where applicable, are listed in the project report PDF under `docs/`. My individual contributions are described in the section above.

Released under the [MIT License](./LICENSE).
