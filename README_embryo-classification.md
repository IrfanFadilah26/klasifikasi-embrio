# 🔬 Embryo Quality Classification (CNN)

A Convolutional Neural Network that classifies embryo images into **Good** / **Not Good**
quality categories, built with a strict data-leakage-prevention methodology.

![Python](https://img.shields.io/badge/Python-3.x-blue)
![TensorFlow](https://img.shields.io/badge/TensorFlow-Keras-orange)
![Status](https://img.shields.io/badge/status-completed-success)

## 🎯 Overview

Manual grading of embryo image quality is time-consuming and subjective. This project
explores a CNN-based approach to automate the classification, with special attention to a
common pitfall in medical/biological imaging pipelines: **data leakage through augmentation**.

## 🧠 Key Technical Highlights

- **Grouped train/validation/test split** using `GroupShuffleSplit`, keyed on the original
  embryo ID — ensures all augmented variants of a given embryo stay within a single split,
  verified with disjoint-set assertions (`train ∩ val = ∅`, etc.).
- **Custom CNN architecture**: stacked `Conv2D → BatchNormalization → ReLU → MaxPooling`
  blocks, followed by `GlobalAveragePooling2D` → `Dense` → `Dropout` → sigmoid output.
- **Regularization**: Dropout + BatchNormalization to reduce overfitting on a limited
  medical imaging dataset.
- **Training callbacks**: `EarlyStopping`, `ReduceLROnPlateau`, and `ModelCheckpoint`
  (best `val_loss`) for stable, efficient training.
- **Evaluation**: Accuracy, AUC, Confusion Matrix, and full Classification Report.

## ⚙️ Tech Stack

Python · TensorFlow / Keras · NumPy · Pandas · PIL · scikit-learn · Matplotlib · Seaborn ·
Google Colab

## 📦 Dataset

Two-class embryo image dataset (`good` / `not_good`), including augmented variants grouped
by original embryo ID (pattern: `D<n>_<n>`) to prevent leakage across splits.

## 🚀 How to Run

1. Open `Final_Notebook_Klasifikasi_Embrio.ipynb` in Google Colab.
2. Mount Google Drive containing the dataset.
3. Run all cells sequentially — the notebook handles preprocessing, training, evaluation,
   and model export.

## 📁 Project Structure

```
embryo-classification/
├── Final_Notebook_Klasifikasi_Embrio.ipynb
├── README.md
└── (dataset hosted on Google Drive — not included in repo)
```

## 👤 Author

**Muhammad Irfan Fadilah**
Informatics Engineering, UIN Syarif Hidayatullah Jakarta
[LinkedIn](#) · [Email](mailto:irfanfadilah2005@gmail.com)
