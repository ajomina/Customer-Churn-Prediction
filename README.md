# 📊 Customer Churn Prediction System

## 📌 Project Overview

Customer churn prediction is the process of identifying customers who are likely to discontinue a company's services. This project builds a machine learning system to predict telecom customer churn using customer demographics, service details, contract information, and billing history.

The project includes data preprocessing, exploratory data analysis (EDA), feature engineering, model training, model evaluation, and comparison of multiple machine learning algorithms.

---

## 🎯 Objective

- Predict whether a customer is likely to churn.
- Analyze factors influencing customer churn.
- Compare multiple machine learning models.
- Provide business insights and recommendations to improve customer retention.

---

## 📂 Dataset

**Dataset:** Telco Customer Churn Dataset

**Target Variable:**
- `Churn`
  - `Yes` → Customer left the service.
  - `No` → Customer stayed with the service.

The dataset contains customer information such as:
- Gender
- Senior Citizen status
- Partner
- Dependents
- Tenure
- Phone Service
- Internet Service
- Contract Type
- Payment Method
- Monthly Charges
- Total Charges
- Churn Status

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- Joblib
- Jupyter Notebook

---

## 📋 Project Workflow

### 1. Data Loading
- Load the telecom customer churn dataset.
- Inspect dataset structure and basic statistics.

### 2. Data Cleaning
- Handle missing values.
- Convert `TotalCharges` to numeric format.
- Remove duplicate records.

### 3. Exploratory Data Analysis (EDA)
- Churn distribution
- Customer demographics analysis
- Contract type analysis
- Internet service analysis
- Payment method analysis
- Tenure analysis
- Monthly charges analysis
- Correlation analysis

### 4. Feature Engineering
Created additional features:
- `AvgMonthlySpend`
- `CustomerLifetimeValue`

### 5. Data Preprocessing
- Encode categorical variables.
- Remove unnecessary columns (`customerID`).
- Split features and target variable.
- Train-test split.
- Feature scaling (for Logistic Regression).

### 6. Machine Learning Models
The following models were trained and evaluated:
- Logistic Regression
- Decision Tree
- Random Forest
- XGBoost

### 7. Model Evaluation
Models were compared using:
- Accuracy
- Precision
- Recall
- F1 Score
- ROC-AUC Score

### 8. Best Model Selection
The best-performing model was selected based on evaluation metrics and saved using Joblib.

---

## 📊 Key Business Insights

- Customers with Month-to-Month contracts show higher churn.
- Customers with shorter tenure are more likely to leave.
- Higher monthly charges are associated with increased churn.
- Fiber Optic users exhibit relatively higher churn behavior.
- Electronic Check payment users tend to churn more frequently.

---

## 💼 Business Recommendations

- Encourage customers to move from Month-to-Month to long-term contracts.
- Provide retention offers for new customers with low tenure.
- Review pricing strategies for customers with high monthly charges.
- Improve customer experience for Fiber Optic users.
- Offer incentives for customers using Electronic Check payment methods.

---

## 🚀 How to Run the Project

1. Clone the repository:

```bash
git clone <repository-url>
```

2. Navigate to the project directory:

```bash
cd Customer_Churn_Prediction
```

3. Install dependencies:

```bash
pip install -r requirements.txt
```

4. Launch Jupyter Notebook:

```bash
jupyter notebook
```

5. Open:

```
churn_prediction.ipynb
```

6. Run all cells sequentially.

---

## 📁 Project Structure

```
Customer_Churn_Prediction/
│
├── data/
│   └── WA_Fn-UseC_-Telco-Customer-Churn.csv
│
├── notebooks/
│   └── churn_prediction.ipynb
│
├── models/
│   └── best_churn_model.pkl
│
├── reports/
│
├── requirements.txt
│
└── README.md
```

---

## 📈 Evaluation Metrics

The following metrics were used to compare model performance:

- Accuracy
- Precision
- Recall
- F1 Score
- ROC-AUC Score

---

## 📌 Conclusion

This project demonstrates an end-to-end machine learning pipeline for predicting telecom customer churn. By comparing multiple classification algorithms and analyzing customer behavior, the system helps identify high-risk customers and supports data-driven retention strategies for telecom businesses.