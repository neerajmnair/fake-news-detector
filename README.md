# AI-Powered Fake News Detection

A machine learning project that classifies news articles as **Fake** or **Real** using Natural Language Processing (NLP) techniques and multiple classification models.

## Overview

The project processes raw news articles, extracts meaningful textual features, and evaluates multiple machine learning algorithms for fake news detection.

## Features

- Text preprocessing
  - Text cleaning
  - Manual tokenization
  - Stopword removal
- Exploratory Data Analysis (EDA)
- Feature Engineering
  - Bag of Words (BoW)
  - TF-IDF
  - Word2Vec Embeddings
- Machine Learning Models
  - Logistic Regression
  - K-Nearest Neighbors (KNN)
  - Random Forest
  - Feedforward Neural Network
- Performance Evaluation
  - Accuracy
  - Precision
  - Recall
  - F1 Score
  - Confusion Matrix

---

## Dataset

The project uses the Fake and True News Dataset consisting of two files:

- `Fake.csv`
- `True.csv`

Each article is labeled as:

- **0** → Real News
- **1** → Fake News

---

## Workflow

```
Dataset
    ↓
Data Cleaning
    ↓
Manual Tokenization
    ↓
Stopword Removal
    ↓
EDA
    ↓
Bag of Words
    ↓
TF-IDF
    ↓
Word2Vec Embeddings
    ↓
Machine Learning Models
    ↓
Performance Evaluation
```

---

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Gensim
- NLTK
- Matplotlib
- Seaborn
- PyTorch

---

## Evaluation Metrics

The models are evaluated using:

- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix

---
