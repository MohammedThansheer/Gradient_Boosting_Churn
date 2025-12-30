# Gradient_Boosting_Churn
# 📊 Customer Churn Prediction – Telecom Industry

## 🔍 Project Overview
Customer churn is a major challenge in the telecom industry, as retaining existing customers is more cost-effective than acquiring new ones. This project uses machine learning techniques to predict customer churn and help telecom companies take proactive retention actions.

---

## 🎯 Business Problem
The telecom company is facing a high customer churn rate.  
The objective is to:
- Predict whether a customer is likely to churn
- Identify key factors contributing to churn
- Support targeted retention strategies

---

## 📁 Dataset Description
Each row represents a customer, and each column represents customer-related attributes.

### Target Variable
- **Churn** → 1 (Customer churned), 0 (Customer retained)

### Feature Categories
- **Demographic Information**
  - gender, SeniorCitizen, Partner, Dependents

- **Service Information**
  - PhoneService, MultipleLines
  - InternetService, OnlineSecurity, OnlineBackup
  - DeviceProtection, TechSupport
  - StreamingTV, StreamingMovies

- **Account Information**
  - tenure
  - Contract
  - PaperlessBilling
  - PaymentMethod
  - MonthlyCharges
  - TotalCharges

---

## 🧹 Data Preprocessing
The following preprocessing steps were applied:
- Removed irrelevant columns (`customerID`)
- Converted `TotalCharges` to numeric and handled missing values
- Removed duplicate records
- Fixed inconsistent categorical values
- Encoded categorical variables
- Applied feature scaling
- Dropped low-correlation features to reduce noise

---

## 📊 Exploratory Data Analysis (EDA)
- Analyzed numerical feature distributions
- Reviewed categorical value counts
- Built correlation matrix
- Identified churn-driving features

### Key Insights
- Customers with **low tenure** are more likely to churn
- **Month-to-month contracts** have higher churn rates
- Lack of **TechSupport** and **OnlineSecurity** increases churn probability

---

## 🤖 Model Building
This is a **binary classification problem**.

Models evaluated using cross-validation:

| Model | CV Mean Accuracy |
|------|------------------|
| Gradient Boosting | **0.802** |
| AdaBoost | 0.800 |
| Logistic Regression | 0.798 |
| SVM | 0.794 |
| Random Forest | 0.792 |
| KNN | 0.764 |
| Naive Bayes | 0.752 |
| Decision Tree | 0.728 |

---

## ✅ Model Selection
**Gradient Boosting Classifier** was selected because:
- Highest cross-validated accuracy
- Strong performance on complex feature interactions
- Robust and reliable for churn prediction

---

## 📌 Final Output
- Trained Gradient Boosting model on full training data
- Predicted churn for test data
- Added `Predicted_Churn` column
- Exported final predictions to CSV

---

## 🛠️ Technologies Used
- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn

---

## 🚀 Conclusion
This project demonstrates how machine learning can effectively predict customer churn and provide actionable insights for business decision-making in the telecom industry.

---

## 📎 Future Enhancements
- Hyperparameter tuning
- Handling class imbalance
- Feature importance analysis
- Model deployment using Flask or FastAPI

---

⭐ If you find this project useful, consider starring the repository!
