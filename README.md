# Multilingual Named Entity Recognition (NER)

Fine-tuning and comparing two multilingual Transformer models, **mBERT** and **XLM-RoBERTa**, for Named Entity Recognition (NER) across multiple languages.

> NLP course project, Group 32 (Nhóm 32), Faculty of Information Technology, Industrial University of Ho Chi Minh City (IUH).

---

## Overview

Named Entity Recognition locates and classifies entities in unstructured text into predefined categories such as persons, organizations and locations. This project treats NER as a **token classification** task and evaluates how well multilingual pretrained models transfer across languages.

**Main goals**

- Run exploratory data analysis (EDA) on the multilingual NER dataset
- Fine-tune `bert-base-multilingual-cased` (mBERT) and `xlm-roberta-base` (XLM-R) for token classification
- Compare both models using precision, recall and F1 (overall and per entity type)
- Provide a reproducible notebook, evaluation reports and figures

## System pipeline

![NER system diagram](ner_system_diagram.png)

## Repository structure

```
.
├── Nhom32_NLP_code.ipynb            # Main notebook: EDA, preprocessing, training, evaluation
├── Nhom32_NLP_BaoCao.docx           # Full project report (Vietnamese)
├── Nhom32_NLP_BaiBao.docx           # Paper-style write-up
├── classification_report_mbert.txt  # Per-entity metrics, mBERT
├── classification_report_xlmr.txt   # Per-entity metrics, XLM-RoBERTa
├── test_results.json                # Final test-set metrics
├── eda_analysis.png                 # Dataset EDA
├── training_history.png             # Training/validation curves
├── final_metrics_comparison.png     # mBERT vs XLM-R comparison
├── per_entity_f1.png                # F1 per entity type
├── mBERT Model Summary.png          # mBERT architecture summary
├── XLM-RoBERTa Model Summary.png    # XLM-R architecture summary
└── ner_system_diagram.png           # System overview
```

## Models

| Model | Checkpoint | Notes |
|-------|-----------|-------|
| mBERT | `bert-base-multilingual-cased` | Pretrained on Wikipedia in 104 languages |
| XLM-RoBERTa | `xlm-roberta-base` | Pretrained on CommonCrawl in 100 languages |

<!-- TODO: confirm the exact checkpoints used in the notebook. -->

## Dataset

<!-- TODO: name the dataset (e.g. WikiANN / PAN-X, CoNLL), the languages used, split sizes and tag scheme (BIO/IOB2). -->

EDA results are in [`eda_analysis.png`](eda_analysis.png).

![EDA](eda_analysis.png)

## Results

<!-- TODO: fill in from test_results.json and the two classification reports. -->

| Model | Precision | Recall | F1 |
|-------|-----------|--------|----|
| mBERT | – | – | – |
| XLM-RoBERTa | – | – | – |

![Metrics comparison](final_metrics_comparison.png)

![Per-entity F1](per_entity_f1.png)

![Training history](training_history.png)

Detailed reports: [mBERT](classification_report_mbert.txt) · [XLM-R](classification_report_xlmr.txt)

## Getting started

### 1. Clone the repository

```bash
git clone https://github.com/khailuu16112002/Multilingual-Named-Entity-Recognition-NER.git
cd Multilingual-Named-Entity-Recognition-NER
```

### 2. Install dependencies

```bash
pip install transformers datasets seqeval torch scikit-learn pandas matplotlib seaborn jupyter
```

<!-- TODO: replace with a requirements.txt matching the notebook's imports. -->

### 3. Run the notebook

```bash
jupyter notebook Nhom32_NLP_code.ipynb
```

A GPU is recommended for fine-tuning (Google Colab or Kaggle work well).

## Tech stack

Python · PyTorch · Hugging Face Transformers · seqeval · scikit-learn · Matplotlib

## Authors

NLP course, Group 32, IUH.

- **Lưu Gia Khải** ([@khailuu16112002](https://github.com/khailuu16112002))
<!-- TODO: add other group members and the course instructor. -->

## License

<!-- TODO: add a license (e.g. MIT), or remove this section. -->
