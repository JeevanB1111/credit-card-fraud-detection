# Credit Card Fraud Detection using Machine Learning

## 📌 Project Overview
This project aims to detect fraudulent credit card transactions using Machine Learning. The dataset contains transactions made by credit cards in September 2013 by European cardholders. This dataset presents transactions that occurred in two days, where we have **492 frauds** out of **284,807 transactions**. The dataset is highly unbalanced, the positive class (frauds) accounting for **0.172%** of all transactions.

Given the class imbalance ratio, we recommend measuring the accuracy using the **Area Under the Precision-Recall Curve (AUPRC)**. Confusion matrix accuracy is not meaningful for unbalanced classification.

## 📂 Project Structure
```
credit-card-fraud-detection/
│
├── data/
│   └── creditcard.csv       # Dataset (Not included in repo, download from Kaggle)
│
├── notebook/
│   └── fraud_detection.ipynb # Main analysis and modeling notebook
│
├── requirements.txt         # Python dependencies
├── README.md                # Project documentation
└── .gitignore               # Files to ignore
```

## 📊 Dataset
The dataset contains only numerical input variables which are the result of a PCA transformation. Unfortunately, due to confidentiality issues, we cannot provide the original features and more background information about the data.
- **V1, V2, ... V28**: Principal components obtained with PCA.
- **Time**: Seconds elapsed between each transaction and the first transaction.
- **Amount**: Transaction Amount.
- **Class**: Response variable (1 = Fraud, 0 = Legitimate).

## 🛠️ Tech Stack
- **Python**
- **Pandas** & **NumPy** (Data Manipulation)
- **Matplotlib** & **Seaborn** (Visualization)
- **Scikit-Learn** (Machine Learning)
- **Imbalanced-Learn** (SMOTE for handling imbalance)

## 🚀 Key Steps
1.  **Exploratory Data Analysis (EDA)**: Understanding the imbalance and data distribution.
2.  **Preprocessing**: Scaling `Amount` and `Time`, splitting data (Stratified).
3.  **Baseline Modeling**: Logistic Regression and Random Forest on imbalanced data.
4.  **Handling Imbalance**: Applied **SMOTE (Synthetic Minority Over-sampling Technique)** to generate synthetic fraud cases.
5.  **Evaluation**: Compared models using Precision, Recall, F1-Score, and ROC-AUC.

## 📈 Results Summary
| Model | Sampling | Precision (Fraud) | Recall (Fraud) | F1-Score (Fraud) | ROC-AUC |
|-------|----------|-------------------|----------------|------------------|---------|
| Logistic Regression | Baseline | High | Low | Moderate | Moderate |
| Random Forest | Baseline | High | Low | Moderate | High |
| **Logistic Regression** | **SMOTE** | Low | **High** | Moderate | **High** |
| **Random Forest** | **SMOTE** | **High** | **High** | **High** | **High** |

*Note: Random Forest with SMOTE typically yields the best balance of Precision and Recall.*

## ⚙️ How to Run
1.  **Clone the repository**:
    ```bash
    git clone <repo-url>
    cd credit-card-fraud-detection
    ```

2.  **Create a virtual environment** (optional but recommended):
    ```bash
    python -m venv venv
    source venv/bin/activate  # On Windows: venv\Scripts\activate
    ```

3.  **Install dependencies**:
    ```bash
    pip install -r requirements.txt
    ```

4.  **Download Data**:
    - Download `creditcard.csv` from [Kaggle](https://www.kaggle.com/mlg-ulb/creditcardfraud).
    - Place it in the `data/` folder.

5.  **Run the Notebook**:
    ```bash
    jupyter notebook notebook/fraud_detection.ipynb
    ```

## 📜 License
This project is for educational purposes.
