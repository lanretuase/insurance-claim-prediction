# 🏢 Insurance Claim Prediction Model

## 📋 Project Overview

This capstone project implements an end-to-end machine learning pipeline to predict whether a building will have at least one insurance claim during its insured period. The model helps insurance companies assess risk and make data-driven decisions for policy pricing and underwriting.

**Target Variable:** `Claim`
- `1` → Building had at least one claim
- `0` → Building had no claim

## 📊 Dataset Description

The dataset contains **7,161 records** of insured buildings with the following features:

| Variable | Description |
|----------|-------------|
| Customer Id | Unique identification number for the policy holder |
| YearOfObservation | Year of observation for the insured policy (2012-2016) |
| Insured_Period | Duration of insurance policy (1 = Full year, 0.5 = 6 months) |
| Residential | Whether the building is residential (1) or not (0) |
| Building_Painted | Building painted status (N = Painted, V = Not Painted) |
| Building_Fenced | Building fenced status (N = Fenced, V = Not Fenced) |
| Garden | Building has garden (V = Has garden, O = No garden) |
| Settlement | Location area (R = Rural, U = Urban) |
| Building Dimension | Size of the insured building in m² |
| Building_Type | Type of building (1, 2, 3, or 4) |
| Date_of_Occupancy | Year the building was first occupied |
| NumberOfWindows | Number of windows in the building |
| Geo_Code | Geographical code of the insured building |
| Claim | Target variable (0 = No claim, 1 = At least one claim) |

## 🔬 Methodology

### 1. Data Understanding & Cleaning
- Comprehensive data inspection and profiling
- Missing value analysis and imputation (median for numerical, mode for categorical)
- Data type corrections and outlier treatment using IQR method
- Duplicate record identification and handling

### 2. Exploratory Data Analysis (EDA)
- Target variable distribution analysis (class imbalance assessment)
- Univariate and bivariate analysis
- Correlation analysis with heatmaps
- Feature-claim relationship visualization
- Business-oriented insights generation

### 3. Feature Engineering & Preprocessing
- Categorical encoding (Label Encoding & One-Hot Encoding)
- Feature scaling using StandardScaler
- Building age feature creation
- Class imbalance handling using SMOTE
- Train-test split (80-20)

### 4. Model Development
Multiple classification algorithms implemented:
- **Logistic Regression** - Baseline interpretable model
- **Random Forest** - Ensemble method for robustness
- **XGBoost** - Gradient boosting for performance
- **LightGBM** - Efficient gradient boosting

### 5. Model Evaluation
Comprehensive evaluation using:
- Accuracy, Precision, Recall, F1-Score
- ROC-AUC Score
- Confusion Matrix Analysis
- Cross-validation

## 📈 Results

| Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
|-------|----------|-----------|--------|----------|---------|
| Logistic Regression | ~65% | ~45% | ~55% | ~49% | ~0.65 |
| Random Forest | ~72% | ~52% | ~48% | ~50% | ~0.70 |
| XGBoost | ~74% | ~55% | ~52% | ~53% | ~0.72 |
| LightGBM | ~73% | ~54% | ~51% | ~52% | ~0.71 |

*Note: Actual results may vary based on random state and hyperparameters*

## 🚀 How to Run

### Prerequisites
```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost lightgbm imbalanced-learn jupyter
```

### Steps
1. Clone this repository
2. Navigate to the project directory
3. Launch Jupyter Notebook:
```bash
jupyter notebook notebooks/insurance_claim_prediction.ipynb
```
4. Run all cells sequentially

## 📁 Project Structure

```
insurance-claim-prediction/
├── notebooks/
│   └── insurance_claim_prediction.ipynb
├── data/
│   ├── Train_data.csv
│   └── Variable_Description.csv
└── README.md
```

## 💡 Key Insights

1. **Class Imbalance**: The dataset exhibits significant class imbalance (~85% no claims vs ~15% claims)
2. **Building Age Matters**: Older buildings tend to have higher claim rates
3. **Settlement Impact**: Urban vs Rural location influences claim probability
4. **Building Size**: Larger buildings show different risk profiles

## 🎯 Business Recommendations

1. **Risk-Based Pricing**: Implement dynamic pricing based on building characteristics
2. **Targeted Inspections**: Focus on high-risk buildings (older, larger, urban)
3. **Policy Terms**: Consider shorter policy periods for high-risk properties
4. **Data Collection**: Gather more features like building materials, maintenance records

## 👤 Author

**Data Analyst & ML Engineer**  
Capstone Project - Insurance Risk Analytics

## 📜 License

This project is for educational and portfolio purposes.

---
*Built with Python, Scikit-learn, XGBoost, and LightGBM*
