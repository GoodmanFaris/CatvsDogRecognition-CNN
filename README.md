# Cat vs Dog Image Classification (CNN)

This project implements an image classification system that distinguishes between cats and dogs using a Convolutional Neural Network (CNN).  
It is a **machine learning / deep learning project** focused on learning CNNs from scratch using TensorFlow and Keras.

---

## Project Overview

- **Task:** Binary image classification (Cat vs Dog)
- **Approach:** Convolutional Neural Networks (CNN)
- **Framework:** TensorFlow + Keras
- **Training:** From scratch (no transfer learning)
- **Goal:** Understand CNN internals, overfitting, regularization, and real-world generalization issues

The project explores **multiple model versions**, comparing architectures with different depths, batch normalization, dropout, and pooling strategies.

---

## Dataset

The dataset is **not included** in this repository.

You must download it manually from Kaggle:

**Dataset link:**  
https://www.kaggle.com/datasets/tongpython/cat-and-dog

### Dataset Notes

- The dataset contains images of cats and dogs in various environments.
- Some images may be corrupted — the preprocessing script automatically skips invalid images.
- The dataset is split into:
  - `train`
  - `validation`
  - `test`
- Typical split ratio:
  - 80% training
  - 10% validation
  - 10% testing

Folder structure after preprocessing:
