# Hybrid Financial Fraud Detection System

A hybrid machine learning system that detects fraudulent financial transactions using Random Forest, Standard SVM, and a Custom Kernel SVM.  
Developed for research and financial analytics, this project enhances detection accuracy, minimizes false positives, and ensures interpretability using SHAP and LIME explainability.

---

## Overview

This project implements a full fraud detection pipeline capable of classifying transactions into three categories:
- Legitimate  
- Suspicious  
- Highly Fraudulent  

The hybrid model merges ensemble learning and kernel-based approaches with rule-based logic for a balanced and explainable detection system.

---

## Features

- End-to-end data preprocessing and cleaning  
- Ensemble of Random Forest, Standard SVM, and Custom Kernel SVM  
- Rule-based fraud classification for better context-awareness  
- Model explainability with SHAP and LIME  
- Statistical comparison using McNemar’s Test  
- Visualization of confusion matrices, ROC, and PR curves  

---

## Dataset

| Metric | Value |
| :------ | :----- |
| Samples | 1000 |
| Features | 23 |
| Legitimate (Class 0) | 89.7% |
| Suspicious (Class 1) | 7.7% |
| Highly Fraudulent (Class 2) | 2.6% |

All data used in this project is anonymized and strictly for research purposes.

---

## Data Exploration & Preprocessing

We performed data exploration and cleaning before model training.  
This included:

- Handling missing values and duplicates  
- Normalizing features for SVM compatibility  
- Correlation and feature importance analysis  
- Removing outliers using IQR and z-score methods  
- Addressing class imbalance and distribution  
- Visualizing data using histograms and heatmaps  

These steps improved model stability and interpretability.

---

## Tech Stack

- **Language:** Python  
- **Libraries:** NumPy, Pandas, Scikit-learn, XGBoost, LightGBM, Matplotlib, SHAP, LIME  
- **Tools:** Jupyter Notebook, Git, GitHub  

---

## Installation

```bash
git clone https://github.com/your-username/fraud-detection.git
cd fraud-detection
pip install -r requirements.txt
