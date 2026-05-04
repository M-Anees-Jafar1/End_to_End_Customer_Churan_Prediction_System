# End_to_End_Customer_Churan_Prediction_System
# 📊 Customer Churn Prediction Project

## 🚀 Overview

This project focuses on predicting customer churn using a real-world dataset. The goal is to identify whether a customer will **stay, churn, or join**, based on various features such as demographics, services, and billing information.

The dataset was sourced from Kaggle and includes both numerical and categorical data, making it a practical example of real-world machine learning workflows.

---

## 📁 Dataset

* Source: Kaggle
* Type: Real-world customer data
* Features: 30+ columns including customer demographics, service usage, and billing details

---

## ⚙️ Data Preprocessing

The following steps were performed to clean and prepare the data:

* ✅ Handled missing values (mean for numerical, mode for categorical)
* ✅ Removed unnecessary columns (e.g., Customer ID, leakage columns)
* ✅ Converted categorical data into numerical using **One-Hot Encoding (`pandas.get_dummies`)**
* ✅ Applied **feature scaling (StandardScaler)** to normalize numerical values
* ✅ Ensured consistent feature structure for training and prediction

---

## 🧠 Model Used

* Algorithm: **Random Forest Classifier**
* Reason:

  * Handles both numerical and categorical data effectively
  * Captures complex (non-linear) relationships
  * Reduces overfitting using multiple decision trees
  * Supports multi-class classification

---

## 🔮 Prediction System

* User input is provided through a **dictionary-based approach**
* Input is converted into a DataFrame
* Same preprocessing steps are applied:

  * Encoding
  * Column alignment
  * Scaling
* Final prediction is generated using the trained model

---

## 📈 Model Evaluation

The model was evaluated using standard classification metrics:

* ✔ Accuracy Score
* ✔ Precision
* ✔ Recall
* ✔ F1-Score
* ✔ Confusion Matrix

These metrics provide a complete understanding of model performance across all classes.

---

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn

---

## 📌 Key Learnings

* Handling real-world messy data
* Feature engineering and preprocessing
* Avoiding data leakage
* Working with multi-class classification
* Building a complete ML pipeline
* Deploy-ready prediction workflow

---

## 🎯 Conclusion

This project demonstrates a complete end-to-end machine learning pipeline:
from raw data → preprocessing → model training → evaluation → prediction.

It can be extended further by:

* Trying advanced models (e.g., XGBoost)
* Improving performance with hyperparameter tuning
* Deploying as a web application

---

## 📬 Author

Developed as a machine learning practice project using real-world data.
