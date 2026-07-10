# 💳 Credit Card Fraud Detection using Machine Learning

## 📌 Project Overview

Credit card fraud is one of the most critical challenges faced by financial institutions. Since fraudulent transactions account for only a tiny fraction of all transactions, detecting them is a highly imbalanced classification problem.

In this project, multiple machine learning models were developed and compared to identify fraudulent credit card transactions. Special emphasis was placed on evaluating models using **Precision, Recall, F1-Score, and Precision-Recall Curve** rather than relying solely on accuracy.

---

## 🎯 Project Objective

The objective of this project is to build an effective fraud detection system capable of identifying fraudulent transactions while minimizing false alarms. Various machine learning algorithms and class imbalance handling techniques were explored to determine the most suitable model for this task.

---

## 📊 Dataset Information

* **Dataset:** Credit Card Fraud Detection Dataset
* **Total Transactions:** **284,807**
* **Features:** **30**
* **Target Variable:** **Class**

  * **0 → Genuine Transaction**
  * **1 → Fraudulent Transaction**

### Class Distribution

| Class   |   Count | Percentage |
| ------- | ------: | ---------: |
| Genuine | 284,315 |    99.828% |
| Fraud   |     492 |     0.172% |

The dataset is highly imbalanced, making accuracy alone an unreliable performance metric.

---

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Plotly
* Scikit-learn
* XGBoost
* Jupyter Notebook

---

## 📚 Machine Learning Models

The following models were implemented and evaluated:

* Logistic Regression
* Logistic Regression (`class_weight='balanced'`)
* Decision Tree
* Random Forest
* XGBoost

---

## ⚙️ Data Preprocessing

* Checked for missing values
* Performed exploratory data analysis (EDA)
* Analyzed class imbalance
* Applied feature scaling using **StandardScaler** for Logistic Regression
* Tree-based models (Decision Tree, Random Forest, and XGBoost) were trained without feature scaling
* Evaluated the effect of `class_weight='balanced'` for Logistic Regression

---

## 📈 Model Evaluation Metrics

Since this is a highly imbalanced classification problem, the following evaluation metrics were used:

* Accuracy
* Precision
* Recall
* F1-Score
* Precision-Recall Curve
* Confusion Matrix

---

## 🏆 Model Performance

| Model                                           |   Accuracy |  Precision |     Recall |  F1-Score |
| ----------------------------------------------- | ---------: | ---------: | ---------: | --------: |
| Logistic Regression                             | **99.91%** | **82.66%** | **63.26%** | **71.8%** |
| Logistic Regression (`class_weight='balanced'`) | **97.55%** |  **6.10%** | **91.80%** | **11.0%** |
| Decision Tree                                   | **99.89%** |    **70%** |    **71%** |   **71%** |
| Random Forest                                   | **99.95%** |    **96%** |    **74%** |   **84%** |
| **XGBoost ⭐**                                   | **99.94%** |    **87%** |    **83%** |   **85%** |

---

## 📊 Visualizations Included

* Class Distribution
* Transaction Amount Distribution
* Transaction Time Distribution
* Accuracy Comparison
* Precision, Recall & F1-Score Comparison
* Precision-Recall Curve Comparison
* Confusion Matrix

---

## 🔍 Key Insights

* Fraudulent transactions account for only **0.172%** of the dataset, making this a highly imbalanced classification problem.
* Accuracy alone is not sufficient for evaluating fraud detection models because even a naive classifier can achieve very high accuracy.
* Applying `class_weight='balanced'` significantly increased the model's ability to detect fraudulent transactions by improving **Recall** from **63.26%** to **91.80%**.
* However, this improvement came at the expense of **Precision**, which dropped from **82.66%** to **6.10%**, resulting in a large number of false positive predictions.
* Random Forest achieved the highest Precision (**96%**), minimizing false alarms.
* XGBoost achieved the best balance between Precision and Recall, resulting in the highest overall F1-Score (**85%**).
* Precision-Recall Curve was preferred over ROC-AUC because it provides a more informative evaluation for highly imbalanced datasets.

---

## 🏅 Best Performing Model

**XGBoost** was selected as the final model because it achieved the best balance between identifying fraudulent transactions and minimizing false positive predictions.

* **Accuracy:** 99.94%
* **Precision:** 87%
* **Recall:** 83%
* **F1-Score:** 85%

---

## 📂 Project Structure

```text
Credit-Card-Fraud-Detection/
│
├── Fraud_Detection.ipynb
├── README.md
├── requirements.txt
├── .gitignore
└── images/
    ├── Accuracy_Comparison.png
    ├── Amount_Distribution.png
    ├── ClassDistribution.png
    ├── F1_Precision_Recall.png
    ├── Precision_Recall_Curve.png
    └── Time_Distribution.png
```

---

## 📥 Dataset

The dataset used in this project is the **Credit Card Fraud Detection Dataset**.

Due to GitHub's file size limitation (100 MB), the dataset is **not included** in this repository.

Please download the dataset from Kaggle and place **`creditcard.csv`** in the project root before running the notebook.

---

## 🚀 How to Run

1. Clone the repository.

```bash
git clone https://github.com/Subhu0110/Credit-Card-Fraud-Detection.git
```

2. Install the required libraries.

```bash
pip install -r requirements.txt
```

3. Download the dataset and place `creditcard.csv` inside the project folder.

4. Open `Fraud_Detection.ipynb` in Jupyter Notebook or VS Code.

5. Run all cells.

---

## 🎯 Conclusion

This project demonstrates the importance of selecting appropriate evaluation metrics for highly imbalanced datasets. While applying `class_weight='balanced'` substantially improved Recall, it also produced a significant increase in false positive predictions. Among all evaluated models, **XGBoost** achieved the best overall balance between Precision and Recall, making it the most suitable model for this fraud detection task. Random Forest achieved the highest Precision, while Logistic Regression provided a strong baseline for comparison.

---

## 👨‍💻 Author

**Subhansh Yadav**

If you found this project useful or interesting, feel free to ⭐ the repository.
