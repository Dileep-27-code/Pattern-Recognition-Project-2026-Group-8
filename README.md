# Pattern Recognition Project – Monsoon 2026

## Project Overview

This repository contains the implementation of a Pattern Recognition project for the Monsoon 2026 semester. The objective is to perform **multi-class ECG heartbeat classification (5 classes)** using machine learning techniques to address the real-world problem of automated cardiac arrhythmia detection.

The project utilizes the **MIT-BIH Arrhythmia Dataset** and implements a feature extraction pipeline incorporating:

- **Statistical Features** – Extracting statistical characteristics of ECG signals.
- **Morphological Features** – Capturing waveform shape and structural characteristics.
- **Discrete Wavelet Transform (DWT) Features** – Analyzing ECG signals across multiple frequency scales.

The extracted features are evaluated using classical machine learning classifiers, including:

- Support Vector Machine (SVM)
- K-Nearest Neighbors (KNN)
- Random Forest (RF)

Additionally, different SVM configurations, including Linear, Polynomial and RBF kernels, are compared to study their classification performance.

## Project Structure

```text
Project/
│
├── main.py
├── pr_colab_.ipynb
├── requirements.txt
├── README.md
│
└── pr_pre_processed/
    ├── X_dwt.npy
    ├── X_morph.npy
    ├── X_stat.npy
    ├── y.npy
    ├── pr_pre_processed_py.py
    ├── pre_processed_colab.ipynb
    └── pre_process_read_me.txt
```

## Dataset

**MIT-BIH Arrhythmia Dataset**

The project uses the MIT-BIH Arrhythmia Dataset for ECG heartbeat classification.

- Dataset: [MIT-BIH Arrhythmia Dataset – Kaggle](https://www.kaggle.com/datasets/shayanfazeli/heartbeat)
- Task: Multi-class classification
- Number of classes: 5
- Learning type: Supervised learning

## Feature Extraction

Three feature extraction techniques are implemented:

| Feature Type  | Description                                       | Number of Features |
| ------------- | ------------------------------------------------- | -----------------: |
| Statistical   | Statistical characteristics of ECG signals        |                  7 |
| Morphological | ECG waveform shape and structural characteristics |                 12 |
| DWT           | Multi-resolution time-frequency representation    |                 20 |
| **Combined**  | Integration of all three feature groups           |             **39** |

The DWT implementation uses the Daubechies-4 (`db4`) mother wavelet with a four-level decomposition.

The extracted feature matrices are stored as NumPy arrays inside `pr_pre_processed/` to avoid repeatedly performing computationally expensive preprocessing.

## Machine Learning Models

The following classifiers are implemented and evaluated:

| Model         | Configuration                               |
| ------------- | ------------------------------------------- |
| SVM           | Linear SVM                                  |
| SVM           | Polynomial kernel (degree 3)                |
| SVM           | RBF kernel (C = 1 and C = 10)               |
| KNN           | 5 Nearest Neighbors with distance weighting |
| Random Forest | 100 estimators with balanced class weights  |

## Evaluation Methodology

### 1. Five-Fold Stratified Cross-Validation

The individual statistical, morphological and DWT feature sets are evaluated using **5-Fold Stratified Cross-Validation**.

This ensures that the class distribution is maintained across the different training and validation folds.

### 2. Feature Combination and Model Comparison

The three feature groups are combined to create a 39-dimensional feature representation.

Different classifiers are evaluated using the combined features to compare their classification performance.

### 3. Independent Hold-Out Testing

Following the evaluation feedback, the dataset is additionally divided into two subsets:

- **80% Development Data:** Used for 5-fold stratified cross-validation.
- **20% Hold-Out Test Data:** Kept separate for independent model evaluation.

Cross-validation performance on the development data is reported alongside the independent hold-out test performance.

This additional evaluation is performed for the combined-feature model comparison, while the earlier individual feature-based experiments retain their original cross-validation results.

### 4. Statistical Significance Testing

McNemar's test is performed to compare the classification performance of Random Forest using:

- DWT features (20 features).
- Combined features (39 features).

The test examines whether the difference in classification performance is statistically significant using paired out-of-fold predictions.

## Performance Metrics

The following evaluation metrics are used:

- Accuracy
- Precision
- Recall
- Macro F1-Score
- Confusion Matrix
- Cross-Validation Mean and Standard Deviation
- Independent Hold-Out Test Accuracy and Macro F1-Score
- McNemar's Statistical Significance Test

## Technologies Used

- Python
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- Seaborn
- SciPy
- PyWavelets
- Statsmodels
- Jupyter Notebook

## Project Objective

To investigate and compare different feature extraction techniques and classical machine learning classifiers for automated ECG heartbeat classification.

The project also examines the contribution of combined feature representations, compares different SVM configurations, and evaluates model generalization using cross-validation and independent hold-out testing.

## Contributors

- P. Dileep Kumar [S20240020323]
- M. Jaswanth [S20240020302]

**Pattern Recognition Project – Monsoon 2026**
