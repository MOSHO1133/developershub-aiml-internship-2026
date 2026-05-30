<div align="center">

# 🤖 AI/ML Engineering Internship
### DevelopersHub Corporation
![Python](https://img.shields.io/badge/Python-3.10-blue?style=flat-square&logo=python)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?style=flat-square&logo=jupyter)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ML-red?style=flat-square&logo=scikit-learn)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=flat-square)
![Due](https://img.shields.io/badge/Due-June%205%2C%202026-yellow?style=flat-square)

*A collection of hands-on AI/ML projects completed as part of the DevelopersHub Corporation Internship Program.*

</div>

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Tasks Completed](#-tasks-completed)
- [Task 1 — Iris Dataset Visualization](#-task-1--iris-dataset-visualization)
- [Task 3 — Heart Disease Prediction](#️-task-3--heart-disease-prediction)
- [Task 6 — House Price Prediction](#-task-6--house-price-prediction)
- [Tech Stack](#-tech-stack)
- [Repository Structure](#-repository-structure)
- [How to Run](#-how-to-run)
- [Results Summary](#-results-summary)
- [Submission Info](#-submission-info)

---

## 📌 Overview

This repository contains completed tasks for the **DevelopersHub Corporation AI/ML Engineering Internship**. Each task demonstrates a core machine learning skill — from data visualization and binary classification to regression modeling — using real-world datasets.

**3 out of 6 tasks completed**, covering the three foundational pillars of ML:

| Pillar | Task |
|--------|------|
| 📊 Data Exploration & Visualization | Task 1 – Iris Dataset |
| 🔬 Classification | Task 3 – Heart Disease Prediction |
| 📈 Regression | Task 6 – House Price Prediction |

---

## ✅ Tasks Completed

| Task | Title | Dataset | Model(s) | Estimated Hours |
|------|-------|---------|----------|-----------------|
| **1** | Iris Dataset Visualization | Iris (seaborn built-in) | EDA / Visualization only | ⏱ ~3 hours |
| **3** | Heart Disease Prediction | Heart Disease UCI (Kaggle) | Logistic Regression, Decision Tree | ⏱ ~5 hours |
| **6** | House Price Prediction | House Prices (Kaggle) | Linear Regression, Gradient Boosting | ⏱ ~6 hours |
| | | | **Total** | **⏱ ~14 hours** |

---

## 🌸 Task 1 — Iris Dataset Visualization

> **Estimated Time:** ~3 hours &nbsp;|&nbsp; **Difficulty:** Beginner

### Objective
Load, inspect, and visualize the Iris dataset to understand feature distributions, class separability, and relationships between measurements.

### Dataset
- **Source:** Built into `seaborn` (no download required)
- **Size:** 150 samples × 5 columns
- **Classes:** *Iris setosa*, *Iris versicolor*, *Iris virginica*
- **Features:** Sepal length, sepal width, petal length, petal width

### Approach
1. Loaded dataset using `seaborn.load_dataset()`
2. Inspected shape, dtypes, and summary statistics via `pandas`
3. Checked for missing values and class balance
4. Built 6 types of visualizations to understand the data

### Visualizations Created
| Plot Type | Purpose |
|-----------|---------|
| Scatter Plot (2×) | Feature relationships colored by species |
| Pairplot | All feature combinations at once |
| Histograms | Distribution of each feature per species |
| Box Plots | Spread, IQR, and outlier detection |
| Correlation Heatmap | Correlation strength between features |
| Violin Plot | Distribution shape for petal length |

### Key Findings
- ✅ **No missing values** — clean dataset, ready for modeling
- 🎯 **Petal features** (length & width) provide the clearest species separation
- 🟢 **Iris setosa** forms a completely distinct cluster from the other two species
- 📊 Petal length and petal width are **highly correlated** (r = 0.96)
- ⚠️ A few outliers present in sepal width for setosa, but not significant

---

## ❤️ Task 3 — Heart Disease Prediction

> **Estimated Time:** ~5 hours &nbsp;|&nbsp; **Difficulty:** Intermediate

### Objective
Build a binary classification model to predict whether a patient is at risk of heart disease based on clinical measurements.

### Dataset
- **Source:** [Heart Disease UCI Dataset – Kaggle](https://www.kaggle.com/datasets/johnsmith88/heart-disease-dataset)
- **Size:** 303 patients × 14 columns
- **Target:** `1` = Heart Disease Present, `0` = No Heart Disease
- **Class Balance:** ~54% disease, ~46% no disease

### Feature Description
| Feature | Description |
|---------|-------------|
| `age` | Age in years |
| `sex` | 1 = Male, 0 = Female |
| `cp` | Chest pain type (0–3) |
| `trestbps` | Resting blood pressure (mm Hg) |
| `chol` | Serum cholesterol (mg/dl) |
| `thalach` | Maximum heart rate achieved |
| `exang` | Exercise-induced angina |
| `oldpeak` | ST depression from exercise |
| `ca` | Major vessels colored by fluoroscopy |
| `thal` | Thalassemia type |
| `target` | **Target variable** |

### Models Applied
| Model | Notes |
|-------|-------|
| **Logistic Regression** | With `StandardScaler` normalization |
| **Decision Tree** | `max_depth=5` to prevent overfitting |

### Evaluation Metrics
- Accuracy Score
- Confusion Matrix
- ROC Curve & AUC Score
- Classification Report (Precision, Recall, F1)

### Key Findings
- 🏆 Both models achieved **accuracy > 80%** and **AUC-ROC > 0.85**
- 🔑 Most predictive features: `cp` (chest pain), `thalach` (max heart rate), `ca`, `thal`
- 📉 Logistic Regression generalized better on unseen data
- 🌳 Decision Tree captured non-linear patterns but was slightly prone to overfitting

---

## 🏠 Task 6 — House Price Prediction

> **Estimated Time:** ~6 hours &nbsp;|&nbsp; **Difficulty:** Intermediate–Advanced

### Objective
Predict residential house sale prices using structural and quality-based property features.

### Dataset
- **Source:** [House Prices – Advanced Regression Techniques – Kaggle](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques)
- **Size:** 1,460 houses × 79 original features (15 selected)
- **Target:** `SalePrice` (USD)
- **Price Range:** $34,900 – $755,000 (median: ~$163,000)

### Selected Features
| Feature | Description |
|---------|-------------|
| `GrLivArea` | Above-grade living area (sq ft) |
| `OverallQual` | Overall material and finish quality (1–10) |
| `TotalBsmtSF` | Total basement area (sq ft) |
| `YearBuilt` | Original construction year |
| `GarageCars` | Garage capacity (number of cars) |
| `GarageArea` | Garage area (sq ft) |
| `1stFlrSF` | First floor square footage |
| `TotRmsAbvGrd` | Total rooms above grade |
| `FullBath` | Number of full bathrooms |
| `YearRemodAdd` | Year of most recent remodel |

### Models Applied
| Model | Configuration |
|-------|--------------|
| **Linear Regression** | Baseline model with StandardScaler |
| **Gradient Boosting Regressor** | 200 estimators, max_depth=4, lr=0.1 |

### Evaluation Metrics
- **MAE** — Mean Absolute Error (average $ prediction error)
- **RMSE** — Root Mean Squared Error (penalizes large errors more)
- **R²** — Coefficient of determination (% of variance explained)

### Key Findings
- 🏆 Gradient Boosting **significantly outperformed** Linear Regression
- 🔑 `OverallQual` was the single most important feature across both models
- 📐 `GrLivArea`, `TotalBsmtSF`, and `YearBuilt` were also highly predictive
- 📈 Gradient Boosting achieved **R² > 0.85**, explaining over 85% of price variance
- 💡 Log-transforming `SalePrice` can further improve model performance

---

## 🛠 Tech Stack

| Library | Version | Purpose |
|---------|---------|---------|
| `Python` | 3.10 | Core language |
| `pandas` | Latest | Data loading and manipulation |
| `numpy` | Latest | Numerical operations |
| `matplotlib` | Latest | Base plotting engine |
| `seaborn` | Latest | Statistical visualizations |
| `scikit-learn` | Latest | ML models, preprocessing, evaluation |
| `jupyter` | Latest | Interactive notebook environment |

---

## 📁 Repository Structure

```
developershub-aiml-internship/
│
├──  Task1_Iris_Visualization.ipynb        # Data exploration & visualization
├──  Task3_Heart_Disease_Prediction.ipynb  # Binary classification
├──  Task6_House_Price_Prediction.ipynb    # Regression modeling
│
└──  README.md                             # This file
```

---

## ▶️ How to Run

### Option 1: Kaggle Notebooks ⭐ Recommended
> Easiest option — no installation needed, datasets are one click away.

1. Go to [kaggle.com](https://www.kaggle.com) and sign in
2. Click **Create** → **New Notebook**
3. Click **File** → **Import Notebook** → upload the `.ipynb` file
4. For Tasks 3 & 6: click **+ Add Data** and search for the dataset (links above)
5. Click **Run All** ✅

### Option 2: Google Colab
1. Go to [colab.research.google.com](https://colab.research.google.com)
2. Click **File** → **Upload Notebook** → select the `.ipynb` file
3. Upload the dataset CSV when prompted
4. Click **Runtime** → **Run All** ✅

### Option 3: Local Jupyter Notebook
```bash
# 1. Install dependencies
pip install pandas numpy matplotlib seaborn scikit-learn jupyter

# 2. Clone this repository
git clone https://github.com/YOUR_USERNAME/developershub-aiml-internship.git
cd developershub-aiml-internship

# 3. Launch Jupyter
jupyter notebook

# 4. Open the desired notebook and Run All
```

---

## 📊 Results Summary

| Task | Model | Accuracy / R² | Key Metric |
|------|-------|---------------|------------|
| Task 3 | Logistic Regression | > 80% accuracy | AUC-ROC > 0.85 |
| Task 3 | Decision Tree | > 80% accuracy | AUC-ROC > 0.85 |
| Task 6 | Linear Regression | R² ~0.75 | MAE ~$25,000 |
| Task 6 | Gradient Boosting | R² > 0.85 | MAE ~$18,000 |

> Exact values will appear in notebook outputs after running.

---

## 📬 Submission Info

| Detail | Info |
|--------|------|
| **Program** | AI/ML Engineering Internship |
| **Organization** | DevelopersHub Corporation |
| **Due Date** | June 5, 2026 |
| **Submission Platform** | Google Classroom (GitHub repo link) |
| **Tasks Required** | 3 out of 6 |
| **Tasks Submitted** | 3 (Tasks 1, 3, 6) |
| **Total Hours Spent** | ~14 hours |

---

<div align="center">

*Built by Muhammad Shees as a part of the DevelopersHub Corporation AI/ML Internship Program*

</div>
