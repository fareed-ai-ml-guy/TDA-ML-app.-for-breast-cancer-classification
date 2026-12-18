<div align="center">

<img src="assets/breast-cancer-tda-figure-3-19-auc.png" width="48%" />
<img src="assets/breast-cancer-tda-figure-3-20-f1.png" width="48%" />

</div>
# TDA-ML-app.-for-breast-cancer-classification

# An Integrated Topological and Machine Learning Approach for Breast Cancer Classification

<p align="center">
  <strong>Topological Data Analysis · Persistent Homology · Machine Learning · Healthcare AI</strong>
</p>

<p align="center">
  Investigating whether topological information can complement conventional morphological features in breast cancer classification.
</p>

---

## Overview

This research investigates the integration of **Topological Data Analysis (TDA)** with classical machine learning for breast cancer classification.

The central objective is to examine whether topological representations derived through persistent homology provide complementary information to conventional morphological features when distinguishing between malignant and benign breast tumours.

Using the **Wisconsin Diagnostic Breast Cancer (WDBC) dataset**, the study develops and evaluates three feature representations:

1. Classical morphological features.
2. Topological features derived through persistent homology.
3. An integrated representation combining classical and topological features.

Three machine learning classifiers are evaluated under a consistent five-fold stratified cross-validation protocol.

The research focuses not merely on predictive performance, but also on understanding the contribution, limitations, and potential value of topological representations in biomedical machine learning.

## Research Objectives

- Investigate the application of persistent homology to breast cancer classification.
- Construct patient-level topological representations using Vietoris–Rips complexes.
- Transform persistence diagrams into fixed-dimensional persistence-image features.
- Compare classical, topology-only, and combined feature representations.
- Evaluate Logistic Regression, Support Vector Machine, and Random Forest classifiers.
- Examine whether topological information provides complementary discriminatory value.

## Dataset

**Wisconsin Diagnostic Breast Cancer (WDBC)**

| Attribute | Description |
|---|---|
| Samples | 569 |
| Classical features | 30 |
| Classification task | Binary classification |
| Target classes | Malignant and Benign |
| Feature domain | Cell-nuclei morphological measurements |

The dataset contains measurements derived from digitised fine-needle aspirate images of breast masses.

The 30 original predictors describe characteristics including radius, texture, perimeter, area, smoothness, compactness, concavity, concave points, symmetry, and fractal dimension.

## Methodology

### 1. Classical Feature Representation

The original 30 morphological features form the classical baseline.

Standard scaling is incorporated into the classification pipelines, with preprocessing fitted within each training fold to avoid validation-data leakage.

### 2. Topological Feature Extraction

Persistent homology is used to describe the structural properties of local patient neighbourhoods.

The pipeline involves:

- Principal Component Analysis, retaining 95% of training variance.
- Local neighbourhood construction using 130 nearest training neighbours.
- Vietoris–Rips complex construction.
- Persistent homology computation in dimensions H0 and H1.
- Persistence-image vectorisation.
- Concatenation of the resulting topological representations.

The resulting topological representation contains 50 features per patient.

### 3. Integrated Feature Representation

The combined feature condition concatenates:

- 30 classical morphological features.
- 50 topological features.

This produces an 80-dimensional integrated representation.

The purpose is to investigate whether topological information contributes useful information beyond conventional morphological measurements.

### 4. Classification Models

The following classifiers are evaluated:

- Logistic Regression
- Support Vector Machine (RBF kernel)
- Random Forest

### 5. Evaluation Protocol

All three feature conditions are evaluated using five-fold stratified cross-validation.

The evaluation metrics include:

- Area Under the ROC Curve (ROC-AUC)
- F1-score

Results are reported as mean performance and standard deviation across the five folds.

Importantly, the PCA projection, nearest-neighbour index, persistence-image transformers, and scaling operations are fitted using training partitions only.

## Experimental Results

### Comparative Model Performance

The following results are taken from the final comparative experiment in the research report.

| Feature representation | Classifier | Mean AUC | Mean F1 |
|---|---|---:|---:|
| Classical (30 features) | Logistic Regression | 0.9953 | 0.9633 |
| Combined (80 features) | Logistic Regression | 0.9951 | 0.9641 |
| Classical (30 features) | SVM (RBF) | 0.9945 | 0.9688 |
| Combined (80 features) | SVM (RBF) | 0.9921 | 0.9311 |
| Classical (30 features) | Random Forest | 0.9885 | 0.9381 |
| Combined (80 features) | Random Forest | 0.9915 | 0.9264 |
| Topological (50 features) | Logistic Regression | 0.9482 | 0.8638 |
| Topological (50 features) | SVM (RBF) | 0.9280 | 0.8433 |
| Topological (50 features) | Random Forest | 0.9402 | 0.8443 |

### Key Findings

**1. Classical features established a strong baseline.**

The classical representation achieved mean ROC-AUC values between 0.9885 and 0.9953.

**2. Topological features retained meaningful discriminatory information.**

Using only 50 topological features, the classifiers achieved mean ROC-AUC values between 0.9280 and 0.9482.

Although below the classical baseline, this demonstrates that the topological representation retains useful information without directly using the original morphological measurements.

**3. Integration produced classifier-dependent outcomes.**

The combined representation improved Random Forest mean ROC-AUC from 0.9885 to 0.9915.

Logistic Regression achieved a marginal F1 improvement, from 0.9633 to 0.9641.

However, the SVM performed worse with the combined representation, demonstrating that adding topological features does not guarantee improvement across all classifiers.

**4. Topological information may be complementary rather than universally superior.**

The results suggest that the contribution of persistent-homology features depends on the classifier and the way topological information is represented.
## Research Visualizations

### Figure 3.19: Mean Cross-Validated AUC Comparison

This figure compares the classification performance of Logistic Regression, Support Vector Machine (SVM), and Random Forest across classical, topological, and combined feature representations.

![Figure 3.19 - AUC Comparison](./assets/breast-cancer-tda-figure-3-19-auc.png)

### Figure 3.20: Mean Cross-Validated F1-Score Comparison

This figure presents the F1-score comparison across the three feature representations, highlighting the effect of integrating topological features with classical machine learning.

![Figure 3.20 - F1-Score Comparison](./assets/breast-cancer-tda-figure-3-20-f1.png)
This visualization examines classification performance at the default decision threshold and highlights the differences between feature representations.

## Technology Stack

- **Programming:** Python
- **Data processing:** NumPy, Pandas
- **Machine Learning:** Scikit-learn
- **Topological Data Analysis:** GUDHI
- **Dimensionality Reduction:** PCA
- **Persistent Homology:** Vietoris–Rips complexes
- **Topological Vectorisation:** Persistence Images
- **Visualisation:** Matplotlib
- **Research Environment:** Jupyter Notebook / Kaggle

## Research Contributions

This project contributes an experimental framework for comparing classical and topological feature representations in breast cancer classification.

Its main contributions include:

- A patient-level persistent-homology feature extraction pipeline.
- A controlled comparison of three feature representations.
- An evaluation of topology-only classification performance.
- An investigation of classifier-dependent benefits from feature integration.
- An analysis of the practical limitations of adding topological features to conventional machine learning pipelines.

## Limitations and Future Work

The findings should be interpreted within the scope of the experimental design.

Current limitations include:

- Evaluation on a single benchmark dataset.
- Dependence on selected neighbourhood and filtration parameters.
- A relatively small dataset.
- Classifier-dependent performance from the integrated representation.
- The need for broader validation across independent datasets.

Future work could investigate:

- Alternative persistence representations and vectorisation strategies.
- Feature selection and dimensionality reduction for integrated representations.
- Hyperparameter optimisation and filtration sensitivity analysis.
- External validation using additional breast cancer datasets.
- More extensive statistical comparisons across repeated experiments.

## Research Disclaimer

This project is an academic and computational research experiment using a public benchmark dataset.

It is **not a clinically validated diagnostic system**, does not replace professional medical assessment, and should not be used to make clinical decisions.

## Notebook and Research Access

- **Kaggle Notebook:** [An Integrated Topological and Machine Learning Approach for Breast Cancer Classification](https://www.kaggle.com/code/fareedhassan/updated-tda-and-classical-ml-integration)

## Author

**Hassan Farid**

Data Science | Machine Learning | Artificial Intelligence | Research

- Portfolio: https://v0-farid-portfolio-updated.vercel.app/
- GitHub: https://github.com/Abdu-Fareed004
- Kaggle: https://www.kaggle.com/fareedhassan
- LinkedIn: https://www.linkedin.com/in/hassan-farid-99b9013b1
- X: https://x.com/therealfareed_4

---

<p align="center">
  <strong>Exploring the intersection of topology, data science, and intelligent healthcare systems.</strong>
</p>
