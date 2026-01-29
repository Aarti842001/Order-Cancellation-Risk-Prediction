# Order Cancellation Risk Prediction

## Overview
This project predicts whether a grocery order is likely to be cancelled using historical order and customer data. The main idea is to identify **high-risk orders in advance**, since cancellations are rare but operationally expensive.

---

## Problem Statement
Build a machine learning model that can classify orders as **cancelled or not cancelled**.

The dataset is highly imbalanced (only about 3–4% cancellations), so the focus is on correctly identifying cancelled orders rather than maximizing accuracy.

---

## Dataset
Two datasets are used:
- **Training data**: Past orders with cancellation labels
- **Prediction data**: New orders without labels

Each row represents one order and includes features such as:
- Order and delivery timing
- Customer order history
- Basket value and item count

---

## Methodology
1. Data cleaning and preprocessing
2. Handling class imbalance using class weights
3. Stratified train-test split
4. Training multiple models
5. Model evaluation using appropriate metrics

---

## Models Used
- Logistic Regression
- Random Forest
- XGBoost

XGBoost gave the best performance and was selected as the final model.

---

## Evaluation Metrics
Due to class imbalance, the following metrics are used:
- ROC-AUC
- Precision-Recall AUC
- Recall for cancelled orders

Accuracy is not used as the primary metric.

---

## Results
The model is able to flag a small subset of orders with a higher likelihood of cancellation. This allows targeted actions instead of treating all orders the same.

---

## Tools & Technologies
- Python
- Pandas, NumPy
- Scikit-learn
- XGBoost
- Matplotlib / Seaborn
- Jupyter Notebook

---

## How to Run
1. Clone the repository
2. Install dependencies
   ```bash
   pip install -r requirements.txt
   ```
3. Open the notebook
   ```bash
   jupyter notebook Order-Cancellation-Risk-Prediction.ipynb
   ```

---

## Resume Summary
Machine learning project to predict grocery order cancellations using customer and order behavior data, with a focus on handling class imbalance and recall-based evaluation.

---

## Author
Aarti Shakya

