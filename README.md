# 💳 Credit Card Fraud Detection using Machine Learning

## 📌 Project Overview

Credit card fraud has become one of the most significant challenges in the financial industry. Detecting fraudulent transactions is particularly difficult because fraudulent cases represent only a tiny fraction of all transactions, resulting in a highly imbalanced dataset.

This project develops and compares multiple machine learning models to accurately identify fraudulent credit card transactions. Rather than relying solely on accuracy, the models are evaluated using business-relevant metrics such as **Precision, Recall, F1-Score, and Precision-Recall Curve**.

---

## 🎯 Project Objective

The objective of this project is to build an effective fraud detection system capable of identifying fraudulent transactions while minimizing false alarms. Multiple machine learning algorithms are trained and compared to determine the most suitable model for this imbalanced classification problem.

---

## 📊 Dataset Information

* **Dataset:** Credit Card Fraud Detection Dataset
* **Total Transactions:** 284,807
* **Features:** 30
* **Target Variable:** `Class`

  * `0` → Genuine Transaction
  * `1` → Fraudulent Transaction
  * The dataset used in this project is the **Credit Card Fraud Detection** dataset.

* Due to GitHub's 100 MB file size limit, the dataset is not included in this repository.

* You can download it from Kaggle and place `creditcard.csv` in the project root before running the notebook.

### Class Distribution

* Genuine Transactions: **284,315 (99.828%)**
* Fraudulent Transactions: **492 (0.172%)**

This severe class imbalance makes traditional accuracy an unreliable evaluation metric.

---

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Plotly
* Scikit-learn
* XGBoost

---

## 🤖 Machine Learning Models

The following models were implemented and evaluated:

* Logistic Regression
* Decision Tree
* Random Forest
* XGBoost

---

## 📈 Model Evaluation Metrics

Since the dataset is highly imbalanced, the following metrics were used for evaluation:

* Accuracy
* Precision
* Recall
* F1-Score
* Precision-Recall Curve
* Confusion Matrix

---

## 🏆 Model Performance

| Model               |   Accuracy |  Precision |     Recall |  F1-Score |
| ------------------- | ---------: | ---------: | ---------: | --------: |
| Logistic Regression | **99.91%** | **82.66%** | **63.26%** | **71.8%** |
| Decision Tree       | **99.89%** |    **70%** |    **71%** |   **71%** |
| Random Forest       | **99.95%** |    **96%** |    **74%** |   **84%** |
| **XGBoost** ⭐       | **99.94%** |    **87%** |    **83%** |   **85%** |

---

## 📌 Key Insights

* Accuracy alone is not sufficient for evaluating highly imbalanced datasets.
* Applying `class_weight='balanced'` significantly improved Recall but drastically reduced Precision.
* Random Forest achieved the highest Precision, making very few false positive predictions.
* XGBoost achieved the best balance between Precision and Recall, resulting in the highest F1-Score.
* Precision-Recall Curve provided a more meaningful evaluation than ROC-AUC for this problem.

---

## 📸 Visualizations Included

* Class Distribution
* Feature Correlation Heatmap
* Accuracy Comparison
* Precision, Recall & F1-Score Comparison
* Precision-Recall Curve Comparison
* Confusion Matrix

---

## 🚀 Project Structure

```text
Fraud_Detection/
│
├── Fraud_Detection.ipynb
├── creditcard.csv
├── images/
├── README.md
└── requirements.txt
```

---

## 🎯 Conclusion

Among all evaluated models, **XGBoost** demonstrated the best overall performance by achieving an excellent balance between detecting fraudulent transactions and minimizing false positives.

While **Random Forest** achieved the highest precision (**96%**), **XGBoost** achieved a higher recall (**83%**) along with the best overall F1-Score (**85%**), making it the most suitable model for this fraud detection task.

---

## 👨‍💻 Author

**Subhansh Yadav**

If you found this project interesting, feel free to ⭐ the repository!
