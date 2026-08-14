📉 Customer Churn Prediction — Telecom
A telecom company loses revenue every time a customer cancels their subscription. The goal is to predict which customers are at risk of churning before they leave, so the retention team can take proactive action.

🎯 What Was Done
EDA — Analyzed churn patterns across contract type, payment method, internet service, tenure
Feature Engineering — Encoded categorical variables, scaled numerical features
Modelling — Trained Logistic Regression & Random Forest, compared with ROC-AUC
Feature Importance — Identified top churn drivers using Random Forest
Business Recommendations — Actionable retention strategies for each risk segment
📊 Key Results
Model	ROC-AUC	CV AUC (5-fold)
Logistic Regression	~0.82	~0.81
Random Forest	~0.84	~0.83
💡 Key Churn Drivers Found
Month-to-month contracts — highest churn rate (~42%)
High monthly charges (>₹70) — significantly increases churn risk
Fiber optic + no tech support — vulnerable segment
Electronic check payment — associated with higher churn
Low tenure (<12 months) — new customers need early engagement
💼 Business Impact
Model correctly identifies churners 84% of the time (AUC)
Targeting the top 20% high-risk customers with retention offers can reduce churn by an estimated 15–20%
🗂️ Project Structure
customer_churn_analysis/
├── churn_analysis.py    # Full EDA + ML pipeline + recommendations
├── churn_analysis.png   # Visualizations (ROC, confusion matrix, feature importance)
└── README.md
🚀 How to Run
pip install pandas numpy scikit-learn matplotlib seaborn
python churn_analysis.py
🛠️ Skills Demonstrated
Exploratory Data Analysis (EDA)
Feature Engineering & Preprocessing
Binary Classification (Logistic Regression, Random Forest)
Model Evaluation (ROC-AUC, Cross-Validation, Confusion Matrix)
Business Insight Generation & Recommendations
Dataset: 7,043 telecom customer records
Best Model AUC: 0.84+
