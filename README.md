<img width="1187" height="516" alt="image" src="https://github.com/user-attachments/assets/4e470410-a315-4fbc-994f-d780afe397c4" />

****Predicting Patient No-Shows in Healthcare Systems****

This project analyzes patient appointment attendance and predicts whether a patient will miss a medical appointment (No-Show) using machine learning models.

Missed appointments create inefficiencies in healthcare systems by wasting time and resources. The goal of this project is to identify patterns behind patient no-shows and improve healthcare resource planning.

📊 **Dataset**

Source: Kaggle – Medical Appointment No Shows Dataset

110,527 appointment records

14 variables

Target variable: No-show (whether a patient missed the appointment)

Key features include:

Patient demographics (age, gender)

Appointment dates

SMS reminders

Neighborhood information

Chronic health conditions

⚙️ **Workflow**

The analysis was conducted using KNIME Analytics Platform.

Main steps:

1️⃣ Data Exploration
2️⃣ Data Cleaning
3️⃣ Feature Engineering
4️⃣ Machine Learning Modeling
5️⃣ Model Evaluation

** Models Used**

Four classification models were implemented:

Decision Tree

Random Forest

Logistic Regression

XGBoost Linear Model

Models were evaluated using:

Accuracy

Cohen’s Kappa

Recall

Precision

F1 Score

📈 **Results**

The XGBoost Linear Model achieved the best performance.

Model	Accuracy	Cohen's Kappa
Decision Tree	0.895	0.677
Random Forest	0.910	0.715
Logistic Regression	0.800	0.025
XGBoost Linear	0.910	0.720

This shows that ensemble methods perform better for predicting patient no-shows.

💡 **Key Insight**

Patient attendance behavior is influenced by multiple factors, including waiting time, appointment history, and reminders. Machine learning models can help healthcare providers predict no-shows and improve scheduling efficiency.

Authors

Sude Aslan
Güldeniz Güzelay

University of Milano-Bicocca – Data Science
