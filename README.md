# Credit Risk Modelling - Lauki Finance

## 📌 Overview
This project builds a credit risk model that a risk unit can use to measure the probability of loan default. The final model is served through a Streamlit app that returns a **default probability**, a **credit score (300–900)** and a **rating**.

### 🎯 Success Criteria
- AUC and Gini > 85
- KS statistic > 40
- Maximum KS statistic within the first 3 deciles
- Interpretable model

## 📂 Project Structure

```
├── dataset/
│   ├── customers.csv                     # Customer demographic details
│   ├── loans.csv                         # Loan details and default flag
│   └── bureau_data.csv                   # Credit bureau history
├── artifacts/
│   └── model_data.joblib                 # Saved model and scaler (created by the notebook)
├── images/                               # Visualizations used in this README
├── credit_risk_model_codebasics.ipynb    # Analysis and model development
├── main.py                               # Streamlit app
├── prediction_helper.py                  # Input preparation and credit scoring
├── requirements.txt                      # Pinned dependencies
└── README.md                             # Project documentation
```

## 📊 Dataset
The data is loan data from Lauki Finance. Each of the three files has 50,000 records, linked by `cust_id`. About 8.6% of loans are defaults (4,297 of 50,000).

1. **customers.csv**: `cust_id`, `age`, `gender`, `marital_status`, `employment_status`, `income`, `number_of_dependants`, `residence_type`, `years_at_current_address`, `city`, `state`, `zipcode`
2. **loans.csv**: `loan_id`, `cust_id`, `loan_purpose`, `loan_type`, `sanction_amount`, `loan_amount`, `processing_fee`, `gst`, `net_disbursement`, `loan_tenure_months`, `principal_outstanding`, `bank_balance_at_application`, `disbursal_date`, `installment_start_dt`, `default`
3. **bureau_data.csv**: `cust_id`, `number_of_open_accounts`, `number_of_closed_accounts`, `total_loan_months`, `delinquent_months`, `total_dpd`, `enquiry_count`, `credit_utilization_ratio`

## 🚀 Installation

### 1️⃣ Clone the repository
```bash
git clone https://github.com/<your-username>/<your-repository>.git
cd <your-repository>
```

### 2️⃣ Create a virtual environment (Python 3.11)
```bash
py -3.11 -m venv venv          # Windows
venv\Scripts\activate
```
On macOS or Linux:
```bash
python3.11 -m venv venv
source venv/bin/activate
```

### 3️⃣ Install dependencies
```bash
pip install -r requirements.txt
python -m ipykernel install --user --name credit-risk --display-name "Credit Risk (venv)"
```

## ▶️ Usage
1. Open the notebook, select the **Credit Risk (venv)** kernel and choose **Restart Kernel and Run All**. This creates `artifacts/model_data.joblib`.
2. Start the app:
```bash
streamlit run main.py
```

## 🔍 Methodology

### 1. Data Preprocessing
- **Merging**: Combined the three datasets on `cust_id`.
- **Train/Test Split**: 75% training and 25% test, stratified on `default`.
- **Cleaning**: Filled missing `residence_type` with the mode, corrected the invalid loan purpose `Personaal`, and removed records with a processing fee of 3% or more of the loan amount.

### 2. Feature Engineering and Selection
- Created `loan_to_income`, `delinquency_ratio` and `avg_dpd_per_delinquency`.
- Applied Min-Max scaling to numeric features.
- Selected features using VIF, Information Value (IV > 0.02) and domain knowledge.

| Variable | IV |
|---|---|
| credit_utilization_ratio | 2.35 |
| delinquency_ratio | 0.72 |
| loan_to_income | 0.48 |
| avg_dpd_per_delinquency | 0.40 |
| loan_purpose | 0.37 |
| residence_type | 0.25 |
| loan_tenure_months | 0.22 |
| loan_type | 0.16 |
| age | 0.09 |
| number_of_open_accounts | 0.08 |

### 3. Modelling
- **Algorithms**: Logistic Regression, Random Forest and XGBoost.
- **Class Imbalance**: Random under-sampling and SMOTETomek.
- **Hyperparameter Tuning**: RandomizedSearchCV and Optuna.
- **Final Model**: Logistic Regression tuned with Optuna on SMOTETomek data, chosen for its performance and interpretability.

### 4. Evaluation
- AUC, Gini coefficient, KS statistic, decile analysis and classification report.

## 📈 Results

| Metric | Result | Target |
|---|---|---|
| AUC | 98.4% | > 85 |
| Gini | 96.7% | > 85 |
| Maximum KS | about 86 (2nd highest decile) | > 40, within first 3 deciles |
| Top 3 decile capture rate | 99.53% | |
| Recall (default class) | 0.94 | |
| Precision (default class) | 0.55 | |

*Results are from a saved notebook run. Re-running may give slightly different values.*

## 📊 Visualizations

### Exploratory Data Analysis

**Boxplots of continuous variables (outlier check)**
![Boxplots](images/01_boxplots_continuous.png)

**Distributions of continuous variables**
![Histograms](images/02_histograms_continuous.png)

**Age by default status**
![Age KDE](images/03_age_kde.png)

**All continuous variables by default status**
![KDE all variables](images/04_kde_all_continuous.png)

### Engineered Features

**Loan to income ratio by default status**
![Loan to income](images/05_loan_to_income_kde.png)

**Delinquency ratio by default status**
![Delinquency ratio](images/06_delinquency_ratio_kde.png)

**Average DPD per delinquency by default status**
![Avg DPD](images/07_avg_dpd_kde.png)

### Feature Selection

**Correlation heatmap of numeric features**
![Correlation heatmap](images/08_correlation_heatmap.png)

**Logistic Regression coefficients (baseline model)**
![Baseline coefficients](images/09_logistic_coefficients_baseline.png)

### Model Evaluation

**ROC curve (final model)**
![ROC curve](images/10_roc_curve.png)

**Feature importance (final model)**
![Feature importance](images/11_feature_importance_final.png)

## 🖥️ Streamlit App
**Inputs:** age, income, loan amount, loan tenure, average DPD, delinquency ratio, credit utilization ratio, open loan accounts, residence type, loan purpose and loan type.

| Credit Score | Rating |
|---|---|
| 300–499 | Poor |
| 500–649 | Average |
| 650–749 | Good |
| 750–900 | Excellent |

## 🛠️ Technologies Used
- **Python 3.11**
- **Pandas & NumPy**
- **Matplotlib & Seaborn**
- **Scikit-learn, XGBoost, Statsmodels**
- **Imbalanced-learn & Optuna**
- **Streamlit & Joblib**
- **Jupyter Notebook**

## 📌 Future Improvements
- **Out-of-Time Validation**: Test the model on a later period using `disbursal_date`.
- **Model Monitoring**: Track drift and performance after deployment.
- **Threshold Tuning**: Improve precision on the default class based on business cost.
- **Cloud Deployment**: Host the app for the risk team.
