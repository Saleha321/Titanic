# Titanic Survival Prediction

This repository contains a machine learning project that predicts the survival of passengers on the Titanic using **Logistic Regression**. The project includes end-to-end steps from data cleaning and preprocessing to model evaluation.

##  Project Overview
[cite_start]The goal of this project is to build a classification model to determine whether a passenger survived the Titanic disaster based on features such as age, sex, passenger class, and fare[cite: 141, 142].

## 🛠️ Tech Stack
* **Language:** Python
* **Libraries:** pandas, scikit-learn
* [cite_start]**Environment:** Google Colab / Jupyter Notebook [cite: 2, 3, 264, 290]

##  Data Preprocessing
[cite_start]The dataset underwent several cleaning steps to ensure model accuracy[cite: 127, 133, 135, 136, 137, 140]:
* [cite_start]**Missing Values:** * Filled missing `Age` values with the median[cite: 128].
    * [cite_start]Filled missing `Embarked` values with the mode[cite: 134].
    * [cite_start]Dropped the `Cabin` column due to excessive missing data[cite: 135].
* **Feature Engineering:**
    * [cite_start]Converted `Sex` into numerical values (0 for male, 1 for female)[cite: 137, 138].
    * [cite_start]Applied **One-Hot Encoding** to the `Embarked` column[cite: 140].
* [cite_start]**Data Splitting:** The data was split into **80% training** (712 samples) and **20% testing** (179 samples)[cite: 281, 283, 288, 289].

##  Model Information
* [cite_start]**Algorithm:** Logistic Regression[cite: 290, 293].
* [cite_start]**Features Used:** `Pclass`, `Sex`, `Age`, `SibSp`, `Parch`, `Fare`, `Embarked_Q`, `Embarked_S`[cite: 273].
* [cite_start]**Target Variable:** `Survived`[cite: 280].

##  Performance Results
[cite_start]The model achieved the following metrics on the test set[cite: 310, 311, 336]:

| Metric | Score |
| :--- | :--- |
| **Accuracy** | [cite_start]**81.01%** [cite: 310] |
| **Precision (Survived)** | [cite_start]0.79 [cite: 320] |
| **Recall (Survived)** | [cite_start]0.74 [cite: 321] |
| **F1-Score (Survived)** | [cite_start]0.76 [cite: 322] |

### Confusion Matrix
```text
[[90 15]  # True Negatives, False Positives
 [19 55]] # False Negatives, True Positives [cite: 337, 338]