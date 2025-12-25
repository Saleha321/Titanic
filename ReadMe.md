# Titanic Survival Prediction

This repository contains a machine learning project that predicts the survival of passengers on the Titanic using **Logistic Regression**. The project includes end-to-end steps from data cleaning and preprocessing to model evaluation.

##  Project Overview
The goal of this project is to build a classification model to determine whether a passenger survived the Titanic disaster based on features such as age, sex, passenger class, and fare.

## 🛠️ Tech Stack
* **Language:** Python
* **Libraries:** pandas, scikit-learn
* **Environment:** Google Colab / Jupyter Notebook 

##  Data Preprocessing
The dataset underwent several cleaning steps to ensure model accuracy:
* **Missing Values:** * Filled missing `Age` values with the median.
    * Filled missing `Embarked` values with the mode.
    * Dropped the `Cabin` column due to excessive missing data.
* **Feature Engineering:**
    * Converted `Sex` into numerical values (0 for male, 1 for female).
    * Applied **One-Hot Encoding** to the `Embarked` column.
* **Data Splitting:** The data was split into **80% training** (712 samples) and **20% testing** (179 samples).

##  Model Information
* **Algorithm:** Logistic Regression.
* **Features Used:** `Pclass`, `Sex`, `Age`, `SibSp`, `Parch`, `Fare`, `Embarked_Q`, `Embarked_S`.
* **Target Variable:** `Survived`.

##  Performance Results
The model achieved the following metrics on the test set:

| Metric | Score |
| :--- | :--- |
| **Accuracy** | **81.01%**  |
| **Precision (Survived)** | 0.79  |
| **Recall (Survived)** |0.74  |
| **F1-Score (Survived)** |0.76 |

### Confusion Matrix
```text
[[90 15]  # True Negatives, False Positives

 [19 55]] # False Negatives, True Positives 
