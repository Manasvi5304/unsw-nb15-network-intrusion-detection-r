# Network Intrusion Detection on the UNSW-NB15 Dataset using R

An end-to-end data mining and machine learning analysis evaluating supervised classifiers, ensemble methods, multi-class imbalance behavior, and unsupervised clustering on the **UNSW-NB15** network traffic dataset using R.

---

## Overview & Problem Statement

Traditional signature-based Intrusion Detection Systems (IDS) struggle to detect novel or evolving cyberattacks without constant manual rule updates. Using labeled network flow records, this project investigates how machine learning models distinguish between **normal traffic (`0`)** and **malicious attacks (`1`)**, as well as how effectively they classify specific attack categories (`attack_cat`).

Because undetected breaches (**False Negatives**) carry a higher security risk than false alarms (**False Positives**), models are evaluated using **Accuracy**, **Cohen's Kappa**, **Attack Recall**, and **F1-Score (Attack as positive class)**.

### Research Objectives
1. **Single Classifiers (`RO1`):** Compare C5.0, CART (`rpart`), k-Nearest Neighbors (kNN), and Naive Bayes on binary intrusion detection.
2. **Ensemble Learning (`RO2`):** Evaluate whether Boosted C5.0, Bagged CART (`treebag`), and Random Forest outperform single decision trees.
3. **Multi-Class Imbalance (`RO3`):** Measure how severe class imbalance across the 9 attack categories impacts per-class recall.
4. **Unsupervised Alignment (`RO4`):** Assess whether PCA-reduced k-means clusters naturally separate normal traffic from attack flows.

---

## Dataset

* **Source:** [UNSW-NB15 Dataset (Kaggle)](https://www.kaggle.com/datasets/mrwellsdavid/unsw-nb15/data?select=UNSW_NB15_training-set.csv) — originally created by the Cyber Range Lab at UNSW Canberra (Moustafa & Slay, 2015).
* **Dimensions:** 100,000 network flow records across 36 features (34 predictors + 2 targets: binary `label` and multi-class `attack_cat`), with zero missing values.
* **Class Balance (Binary):** 52,239 Normal flows (52.2%) vs. 47,761 Attack flows (47.8%).
* **Preprocessing:**
  * Dropped the high-cardinality `proto` feature to maintain compatibility with Random Forest factor limits.
  * Stratified partition (`set.seed(123)`): 5% training split (5,001 flows) evaluated via **10-fold cross-validation**, and 95% holdout validation/test set (94,999 flows).
  * Range normalization (`[0, 1]`) applied for kNN; centering, scaling, and PCA applied prior to k-means clustering.

---

## Key Results

### 1. Binary Classification Performance (Holdout Test Set — 94,999 Flows)

| Model | Family | Test Accuracy | Kappa | Attack Recall | Missed Attacks (FN) | False Alarms (FP) | F1-Score (Attack) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Random Forest** | Ensemble (Bagging) | **0.912** | **0.824** | 92.3% | 3,507 | 4,870 | **0.909** |
| **Boosted C5.0** | Ensemble (Boosting) | **0.910** | **0.819** | 91.3% | 3,959 | 4,639 | **0.906** |
| **Bagged CART** | Ensemble (Bagging) | **0.908** | **0.816** | 90.9% | 4,145 | 4,600 | **0.904** |
| **C5.0 Tree** | Single Tree | 0.901 | 0.802 | 91.7% | 3,744 | 5,645 | 0.899 |
| **kNN (`k = 1`)** | Instance-Based | 0.855 | 0.710 | 83.6% | 7,465 | 6,287 | 0.846 |
| **Naive Bayes** | Probabilistic | 0.840 | 0.683 | 96.8% | 1,445 | 13,744 | 0.853 |
| **CART (`rpart`)** | Single Tree | 0.837 | 0.678 | 99.9% | 48 | 15,459 | 0.854 |

### 2. Hypothesis Summary

| Hypothesis | Summary of Findings | Decision |
| :--- | :--- | :---: |
| **H1 (Ensembles vs. Single Trees)** | Random Forest (`0.912`), Boosted C5.0 (`0.910`), and Bagged CART (`0.908`) all outperformed single C5.0 (`0.901`) and CART (`0.837`) on the holdout test set. | **H0 Rejected** |
| **H2 (Trees vs. kNN & Naive Bayes)** | C5.0 (`0.890` CV) significantly outperformed kNN (`0.859` CV) and Naive Bayes (`0.846` CV), while CART (`0.853` CV) performed comparably to kNN/NB. | **H0 Partly Rejected** |
| **H3 (Multi-Class Imbalance)** | Multi-class accuracy dropped to `0.748` (C5.0) and `0.634` (CART). Majority classes (`Normal`: 91.1%, `Exploits`: 81.6%) dominated, while minority categories (`Backdoor`: 5.4%, `DoS`: 9.2%) suffered severe misclassification. | **H0 Rejected** |
| **H4 (Unsupervised Clustering)** | Elbow and Silhouette analysis (`k = 4`, silhouette `0.305`) produced uneven clusters (`39`, `551`, `1,949`, `2,462`) that did not align with binary labels or improve downstream CART accuracy (`0.853`). | **H0 Rejected** |

### 3. Feature Importance
Across Random Forest, C5.0, and CART, **`dload` (destination bits per second)** consistently emerged as the single strongest predictor, alongside TCP round-trip timing features (`tcprtt`).

---

## Tech Stack & Dependencies

* **Language:** R
* **Packages:** `caret`, `C50`, `randomForest`, `naivebayes`, `rpart` / `rattle`, `cluster`, `scales`, `RColorBrewer`

---

## How to Run

1. Clone the repository:
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/unsw-nb15-network-intrusion-detection-r.git
   cd unsw-nb15-network-intrusion-detection-r
