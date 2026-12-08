# 📊 Customer Churn Prediction & Business Intelligence System

**Predicting Customer Churn | Understanding Customer Behaviour | Supporting Retention Decisions**

An end-to-end Machine Learning project designed to predict whether a customer is likely to leave a service based on demographic information, service usage, contract details, and billing behaviour.

The project combines customer data analysis, machine learning, feature scaling, and an interactive Streamlit application to generate churn predictions and support data-driven business decisions.

## 🚀 Key Features

- **Customer Churn Prediction:** Predicts whether a customer is likely to churn or continue using the service.
- **Churn Probability:** Uses the trained classification model to generate customer churn predictions.
- **Customer Information Analysis:** Uses demographic, service, contract, and billing-related inputs.
- **Data Preprocessing:** Handles categorical encoding and feature scaling for machine learning.
- **Model Comparison:** Evaluates Logistic Regression, Random Forest, and K-Nearest Neighbors.
- **Interactive Web Application:** Provides a user-friendly Streamlit interface for customer churn prediction.
- **Business Intelligence:** Demonstrates how predictive analytics can support customer retention strategies.

## 🎯 Project Objectives

- Analyse customer demographics and subscription information.
- Understand patterns associated with customer churn.
- Perform data cleaning and preprocessing.
- Train and compare multiple classification algorithms.
- Predict customer churn using a trained machine learning model.
- Provide churn probability and prediction results through a web application.

## 📊 Dataset Description

**Dataset:** Telco Customer Churn (`raw_telco_churn.csv`)

The dataset contains **7,043 customer records and 21 columns**.

It includes information about:

- Customer demographics – Gender, Senior Citizen, Partner and Dependents.
- Subscription details – Tenure and Contract Type.
- Services – Phone Service, Internet Service, Online Security and other additional services.
- Billing Information – Monthly Charges, Total Charges and Payment Method.
- Target Variable – Churn (Yes/No).

## 🤖 Machine Learning Models

Three classification algorithms were evaluated using Accuracy Score.

| Model | Accuracy |
|---|---:|
| Logistic Regression | **78.54%** |
| Random Forest | 78.25% |
| K-Nearest Neighbors | 74.06% |

**Final Model:** Logistic Regression

Logistic Regression achieved the highest accuracy among the three evaluated models in the notebook.

The trained model and StandardScaler are saved using Pickle for reuse in the Streamlit application.

## ⚙️ Machine Learning Workflow

1. Data Loading and Understanding
2. Exploratory Data Analysis
3. Data Cleaning and Preprocessing
4. Categorical Feature Encoding
5. Feature Scaling using StandardScaler
6. Train-Test Split
7. Model Training and Comparison
8. Model Evaluation
9. Model Saving and Deployment

## 🌐 Streamlit Web Application

The project includes an interactive Streamlit application that allows users to enter customer details and generate churn predictions.

**Application Features:**

- Customer demographic inputs.
- Subscription and service-related information.
- Contract and payment method selection.
- Monthly and total charges.
- Automatic feature scaling.
- Churn / No Churn prediction.
- Prediction result displayed through an interactive interface.

## 🛠️ Tech Stack

- **Programming Language:** Python
- **Data Analysis:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn
- **Machine Learning:** Scikit-learn
- **Algorithms:** Logistic Regression, Random Forest, KNN
- **Feature Scaling:** StandardScaler
- **Model Persistence:** Pickle
- **Web Framework:** Streamlit
- **Development Tools:** Jupyter Notebook, Git, GitHub

## 📂 Project Structure

```text
customer-churn-prediction-system/
│
├── customer churn prediction/
│   ├── app.py
│   ├── model.pkl
│   └── scaler.pkl
│
├── Customer_Churn_Prediction_&_Business_Intelligence_System.ipynb
├── raw_telco_churn.csv
├── README.md
└── .gitignore
```

## ⚙️ Installation & Setup

**1. Clone the repository**

```bash
git clone https://github.com/coder-priyanka01/customer-churn-prediction-system.git
```

**2. Navigate to the project directory**

```bash
cd customer-churn-prediction-system
```

**3. Install required dependencies**

```bash
pip install streamlit numpy pandas scikit-learn joblib
```

**4. Navigate to the application folder**

```bash
cd "customer churn prediction"
```

**5. Run the Streamlit application**

```bash
streamlit run app.py
```

The application will open in your default web browser.

## 💡 Business Use Cases

- Identifying customers who may discontinue a service.
- Supporting customer retention planning.
- Understanding customer subscription behaviour.
- Analysing factors associated with customer churn.
- Supporting data-driven business decisions.

## 👩‍💻 Author

**Priyanka Kumari**

Aspiring Data Analyst | Python Developer | Machine Learning Enthusiast

- **GitHub:** [@coder-priyanka01](https://github.com/coder-priyanka01)
- **Project Repository:** [Customer Churn Prediction System](https://github.com/coder-priyanka01/customer-churn-prediction-system)

---

**Built with Python, Machine Learning & Data Analytics.**
