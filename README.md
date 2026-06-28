📉 HR Attrition Prediction & Workforce Retention Analytics

<h3 align="center">Machine Learning • XGBoost • SHAP Explainability • Risk Segmentation • Tableau Dashboard</h3>
<p align="center">
  <img src="https://img.shields.io/badge/Python-FFD43B?style=for-the-badge&logo=python&logoColor=black"/>
  <img src="https://img.shields.io/badge/XGBoost-FF6600?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/SHAP-4B0082?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Tableau-005571?style=for-the-badge&logo=tableau&logoColor=white"/>
  <img src="https://img.shields.io/badge/Machine_Learning-228B22?style=for-the-badge"/>
</p>

⸻

🧠 Project Overview

Employee attrition is a major challenge for organizations, leading to productivity loss, increased hiring costs, and reduced workforce stability.

This project leverages Machine Learning to predict employee attrition and identify high-risk employees before they leave. The solution combines predictive modeling, SHAP explainability, risk segmentation, and Tableau-based business intelligence dashboards to support data-driven retention strategies.

⸻

📂 Repository Structure

HR-Attrition-Prediction
│   ├── 01_eda.ipynb
│   ├── 02_feature_engineering.ipynb
│   └── 03_attrition_modeling_and_explainability.ipynb
|   ├── HR_Attrition_Dashboard.csv
│   ├── HR_Attrition_Dashboard.pdf
│   
│
├── requirements.txt
└── README.md

⸻

📊 Dataset Information

Metric	Value
Total Employees	1,470
Employees Left	237
Attrition Rate	16.12%
Features	35+
Domain	Human Resources Analytics

⸻

🔄 Project Workflow

Data Collection
        ↓
Data Cleaning
        ↓
Exploratory Data Analysis
        ↓
Feature Engineering
        ↓
XGBoost Modeling
        ↓
SHAP Explainability
        ↓
Risk Segmentation
        ↓
Tableau Dashboard
        ↓
Business Recommendations

⸻

🔍 Exploratory Data Analysis

Key insights discovered during analysis:

✔ Sales department recorded the highest attrition rate (20.63%)

✔ Employees working overtime experienced significantly higher attrition (30.53%)

✔ Employees aged 18–25 exhibited the highest attrition rate (35.77%)

✔ Lower-income employees were more likely to leave

✔ Job satisfaction and work environment significantly influenced retention

⸻

🧩 Feature Engineering

Custom business-focused features were created:

Feature	Description
TenureGroup	Employee lifecycle segmentation
IncomePerYearWorked	Compensation efficiency metric
WorkLifeRiskScore	Work-life balance risk indicator
Risk_Tier	Low / Medium / High employee risk classification

⸻

🤖 Machine Learning Models

Three machine learning models were evaluated:

Logistic Regression

Metric	Score
Accuracy	70.41%
Precision	30.39%
Recall	65.96%
F1 Score	41.61%

Random Forest

Metric	Score
Accuracy	84.01%
Precision	50.00%
Recall	31.91%
F1 Score	38.96%

XGBoost (Selected Model)

Metric	Score
Accuracy	87.07%
Precision	73.68%
Recall	29.79%
F1 Score	42.42%

⸻

📈 SHAP Explainability

SHAP analysis was used to interpret model predictions and identify the strongest attrition drivers.

Top Predictive Factors

1. OverTime
2. StockOptionLevel
3. MonthlyIncome
4. DistanceFromHome
5. NumCompaniesWorked
6. Age
7. EnvironmentSatisfaction
8. YearsWithCurrManager
9. JobSatisfaction
10. BusinessTravel

Key finding:

Overtime, compensation-related factors, and employee satisfaction emerged as the strongest contributors to employee attrition risk.

⸻

🚨 Risk Segmentation

Employees were segmented using predicted attrition probabilities.

Risk Tier	Employees	Attrition Rate
Low Risk	1245	2.49%
Medium Risk	49	67.35%
High Risk	176	98.30%

Business Insight

High-risk employees were nearly 40 times more likely to leave than employees in the low-risk segment.

⸻

📊 Tableau Dashboard

Dashboard Components

* KPI Cards
* Attrition by Department
* Attrition by Age Group
* Risk Tier Distribution
* Income vs Attrition Probability
* Overtime vs Attrition Rate
* Attrition by Job Role

Dashboard Preview

⸻

💡 Business Recommendations

1. Reduce Overtime Dependency

Employees working overtime showed nearly three times higher attrition rates.

2. Focus on Early-Career Employees

Employees aged 18–25 demonstrated the highest turnover risk.

3. Improve Compensation Strategy

Lower-income employees exhibited higher predicted attrition probabilities.

4. Prioritize High-Risk Segments

Retention initiatives should target employees classified as High Risk.

5. Strengthen Employee Experience

Improvements in job satisfaction and work-life balance can significantly improve retention.

⸻

🛠 Tech Stack

* Python
* Pandas
* NumPy
* Matplotlib
* Scikit-Learn
* XGBoost
* SHAP
* Tableau Public
* Jupyter Notebook

⸻

🚀 Skills Demonstrated

* Data Cleaning
* Exploratory Data Analysis
* Feature Engineering
* Machine Learning
* Predictive Analytics
* Explainable AI (SHAP)
* Risk Segmentation
* Tableau Dashboarding
* Business Intelligence
* HR Analytics

⸻

👨‍💻 Author

Sujal Singh

BCA (Data Science) | UPES Dehradun

GitHub: https://github.com/sujal128

LinkedIn: https://www.linkedin.com/in/sujal-singh-40657728b/
