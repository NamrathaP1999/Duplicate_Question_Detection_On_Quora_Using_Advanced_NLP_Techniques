<h1 align="center">Duplicate Question Detection on Quora</h1>

<p align="center">
  <em>Advanced NLP pipeline for detecting duplicate question pairs using transformer embeddings, LSTM Siamese networks, and gradient-boosted ensembles.</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/python-3.10+-3776AB?logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/PyTorch-2.2+-EE4C2C?logo=pytorch&logoColor=white" alt="PyTorch"/>
  <img src="https://img.shields.io/badge/HuggingFace-transformers-FFD21E?logo=huggingface&logoColor=black" alt="HuggingFace"/>
  <img src="https://img.shields.io/badge/scikit--learn-ML-F7931E?logo=scikit-learn&logoColor=white" alt="scikit-learn"/>
  <img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License: MIT"/>
  <img src="https://img.shields.io/badge/best%20accuracy-88.2%25-brightgreen" alt="Accuracy"/>
</p>

---

## Overview

Quora hosts **hundreds of millions of questions**, many of which are semantic duplicates. Automatically detecting duplicate pairs improves user experience, reduces redundancy, and powers answer-reuse across the platform.

This project benchmarks several approaches on the [Quora Question Pairs dataset](https://www.kaggle.com/c/quora-question-pairs) — from classical ML baselines to modern transformer embeddings to an LSTM-based Siamese neural network.

**Best model:** LSTM Siamese network reaches **88.2% accuracy** on the validation set.

---

## SMART Questions

1. How effectively can transformer-based embeddings capture semantic similarity between questions?
2. Do LSTM-based architectures improve over bag-of-features classifiers?
3. What role do surface features (word overlap, n-gram similarity) play alongside semantic features?
4. Can an ensemble combining multiple classifiers outperform any single model?
5. How scalable is the best model for real-world deployment against millions of queries?

---

## Dataset

| | |
|---|---|
| **Source** | [Quora Question Pairs](https://www.kaggle.com/c/quora-question-pairs/overview) (Kaggle) |
| **Rows** | ~400,000 labeled question pairs |
| **Label** | `is_duplicate` ∈ {0, 1} |
| **Splits** | Train / Validation / Test |

Dataset is **not committed** (see `.gitignore`). Download from Kaggle and place at `data/train.csv`.

---

## Methodology

### 1. Feature engineering

| Family | Examples |
|---|---|
| **Textual** | Token overlap ratio, length difference, character-level ratios |
| **N-gram** | Unigram and bigram Jaccard overlap |
| **Semantic** | MiniLM sentence embeddings, cosine similarity |

### 2. Models

| Model | Type | Validation Accuracy |
|---|---|---|
| Random Forest | Classical ensemble (baseline) | 79.0% |
| XGBoost | Gradient boosting | 81.3% |
| LightGBM | Gradient boosting (faster) | 81.3% |
| **LSTM Siamese** | **Deep learning** | **88.2%** |

### 3. Key finding

Semantic features (MiniLM embeddings + cosine similarity) provide the biggest accuracy jump; n-gram overlap is a cheap but powerful complement.

---

## Repository Structure

```
Duplicate_Question_Detection_On_Quora_Using_Advanced_NLP_Techniques/
├── docs/
│   └── nlp_project_report.pdf        # Full written report
├── notebooks/
│   └── 01_duplicate_detection.ipynb  # End-to-end notebook
├── src/
│   ├── __init__.py
│   └── duplicate_detection.py        # Headless training script
├── requirements.txt
├── LICENSE
└── README.md
```

---

## Quick Start

```bash
# Clone
git clone https://github.com/NamrathaP1999/Duplicate_Question_Detection_On_Quora_Using_Advanced_NLP_Techniques.git
cd Duplicate_Question_Detection_On_Quora_Using_Advanced_NLP_Techniques

# Environment
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

# Get the dataset (Kaggle CLI)
kaggle competitions download -c quora-question-pairs -p data/
unzip -n data/quora-question-pairs.zip -d data/

# Run the notebook
jupyter lab notebooks/01_duplicate_detection.ipynb

# Or run the training script headless
python -m src.duplicate_detection --train-csv data/train.csv --output-dir checkpoints/
```

---

## Results Highlights

- **Baseline Random Forest** — a fast, interpretable starting point at 79% accuracy.
- **Gradient boosting (XGBoost + LightGBM)** — +2 points over the RF baseline with richer feature interactions.
- **LSTM Siamese** — learns a joint question representation end-to-end, +7 points over boosting.
- **MiniLM embeddings + cosine similarity** carry most of the lift; adding them as features alone closes 60%+ of the gap between RF and the deep model.

---

## Limitations

- Struggles with **near-duplicates** — questions that share surface form but differ in intent.
- Transformer embeddings are computationally heavy; real-time deployment would need distillation or ANN retrieval.
- The labeled dataset skews toward Quora-specific phrasing; generalization to other QA platforms is untested.

---

## Future Work

- **Unsupervised duplicate discovery** for unseen question pairs (e.g., via retrieval with BI-encoder embeddings)
- **Cross-encoder** re-ranker on top of a bi-encoder retrieval step for latency/accuracy trade-offs
- **Streaming inference** — serve sub-100ms duplicate checks with ONNX / TensorRT
- **Multi-platform datasets** (Stack Overflow, Reddit AskScience) to test cross-domain robustness

---

## References

- [Quora Question Pairs — Kaggle](https://www.kaggle.com/c/quora-question-pairs)
- Sanh et al., *MiniLM: Deep Self-Attention Distillation for Task-Agnostic Compression of Pre-Trained Transformers*
- Mueller & Thyagarajan, *Siamese Recurrent Architectures for Learning Sentence Similarity*

Full write-up: [`docs/nlp_project_report.pdf`](./docs/nlp_project_report.pdf)

---

## License

Released under the [MIT License](./LICENSE).
