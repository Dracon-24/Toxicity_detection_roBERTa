# Toxicity Detection using RoBERTa

## Overview
This project fine-tunes a pretrained **RoBERTa** model for multi-label toxicity detection on online comments. It leverages transfer learning using Hugging Face Transformers and PyTorch to classify comments into multiple toxicity categories.

## Features
- Multi-label text classification
- RoBERTa fine-tuning
- Hugging Face Transformers
- PyTorch training pipeline
- Macro F1 and ROC-AUC evaluation
- Model & tokenizer saving

## Tech Stack
- Python
- PyTorch
- Hugging Face Transformers
- Scikit-learn
- Pandas
- Matplotlib

## Dataset
Jigsaw Toxic Comment Classification dataset.

## Repository Structure
```
.
├── README.md
├── requirements.txt
├── Toxicity_Detection_RoBERTa_Cleaned.ipynb
├── models/
└── predict.py (recommended)
```

## Installation
```bash
pip install -r requirements.txt
```

## Future Improvements
- Add `predict.py` for inference
- Deploy as a REST API
- Hyperparameter tuning
- Streamlit web interface

## Resume Summary
Implemented an end-to-end NLP pipeline using RoBERTa for multi-label toxicity detection, including preprocessing, transformer fine-tuning, evaluation, and model persistence.
