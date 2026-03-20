# Snake Species Classification

---

## Overview

This repository contains code for automated classification of **35 snake species** from images. The pipeline combines a **DenseNet-121** backbone for feature extraction with **PCA** dimensionality reduction and an **SVM classifier** (grid search for optimal hyperparameters).

---

## Repository Structure
```text
main.ipynb   # Full pipeline: data loading, train/test split, DenseNet-121 → PCA → SVM, inference demo
```

---

## Dataset

- **Snake dataset (35 species)**: [Kaggle](https://www.kaggle.com/datasets/sealeopard/a3-dataset)

Built upon SnakeCLEF 2022/2023, iNaturalist, Flickr, and other sources. For educational use only — please refer to the original sources for licensing terms.

---

## Running the Notebook

The notebook is designed to run on **Kaggle** (free GPU).

1. Upload the dataset to Kaggle.
2. Open `main.ipynb` on Kaggle.
3. Update dataset paths if necessary.
4. Run all cells.
