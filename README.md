https://www.kaggle.com/datasets/orvile/dmid-breast-cancer-mammography-dataset?resource=download
# Mammogram Breast Cancer Detection

A deep-learning project for binary classification of mammogram images as **benign (B)** or **malignant (M)**. This repository contains multiple Jupyter notebooks that compare custom and transfer-learning convolutional neural network approaches using the MIAS mammography dataset.

> **Medical disclaimer:** This repository is for educational and research purposes only. It does not provide medical advice, diagnosis, or treatment recommendations. Any clinical use would require extensive validation, regulatory review, and oversight by qualified healthcare professionals.

## Table of Contents

- [Overview](#overview)
- [Repository Contents](#repository-contents)
- [Dataset](#dataset)
- [Methodology](#methodology)
- [Model Performance](#model-performance)
- [Getting Started](#getting-started)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Dependencies](#dependencies)
- [Limitations](#limitations)
- [Contributing](#contributing)
- [Author](#author)
- [License](#license)

## Overview

The notebooks demonstrate an end-to-end mammogram classification workflow:

1. Load and inspect MIAS mammography images.
2. Read labels for benign and malignant cases.
3. Resize and augment images through rotation.
4. Split data into training, validation, and test sets.
5. Train custom CNN or pretrained transfer-learning models.
6. Evaluate predictions using accuracy, precision, recall, F1 score, ROC-AUC, and Cohen's kappa.

## Repository Contents

| Notebook | Model / Approach | Purpose |
|---|---|---|
| `paper_project_1(ResNet101).ipynb` | ResNet101 | Transfer-learning with frozen ImageNet feature weights |
| `paper_project_5_mias(DenseNet121).ipynb` | DenseNet121 | Transfer-learning with DenseNet feature extraction |
| `paper_project_6(Xception_Net).ipynb` | Xception | Transfer-learning and comparative image classification |
| `paper_project_8(CNN).ipynb` | Custom CNN | Baseline convolutional neural network and evaluation |

## Dataset

The notebooks use the **MIAS (Mammographic Image Analysis Society)** mammography dataset. The original dataset link in this repository is:

- [DMID Breast Cancer Mammography Dataset](https://www.kaggle.com/datasets/orvile/dmid-breast-cancer-mammography-dataset?resource=download)

In the notebooks, the data is expected under Google Drive at:

```text
/content/drive/MyDrive/mias-mammography/
