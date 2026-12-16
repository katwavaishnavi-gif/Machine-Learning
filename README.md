# Machine Learning Practice & Projects

A structured collection of machine learning notebooks, preprocessing exercises, model implementations, and end-to-end case studies built with `scikit-learn`, `pandas`, `matplotlib`, and `xgboost`.

## Repository Structure

```text
.
├── 01-preprocessing/
│   ├── scaling.ipynb
│   ├── encoding_techniques.ipynb
│   ├── onehot_encoder_notes.ipynb
│   ├── loan_data.csv
│   └── Student_Performance (1).csv
├── 02-regression/
│   ├── linear-regression/
│   │   ├── student_performance_lr.ipynb
│   │   ├── ice_cream_sales_lr.ipynb
│   │   ├── Student_Performance (1).csv
│   │   └── Ice_cream selling data.csv
│   └── polynomial-regression/
│       ├── polynomial_regression.ipynb
│       └── Ice_cream selling data.csv
├── 03-classification/
│   ├── logistic-regression/
│   │   ├── cancer_logistic_regression.ipynb
│   │   ├── loan_logistic_regression.ipynb
│   │   ├── Cancer_Data.csv
│   │   └── loan_data.csv
│   ├── decision-tree/
│   │   ├── decision_tree_loan.ipynb
│   │   ├── notes.txt
│   │   └── loan_data.csv
│   └── svm/
│       ├── svc_loan.ipynb
│       └── loan_data.csv
├── 04-ensemble-methods/
│   ├── bagging/
│   │   ├── bagging_loan.ipynb
│   │   ├── loan_data.csv
│   │   ├── random-forest-classifier/
│   │   │   ├── customer_churn.ipynb
│   │   │   ├── customer_churn_classifier.csv
│   │   │   ├── heart_disease.ipynb
│   │   │   └── heart_classifier.csv
│   │   └── random-forest-regressor/
│   │       ├── housing_regressor.ipynb
│   │       ├── housing_regressor.csv
│   │       ├── insurance_regressor.ipynb
│   │       └── insurance_regressor.csv
│   └── boosting/
│       ├── boosting_loan.ipynb
│       ├── xgboost_heart_classifier.ipynb
│       ├── xgboost_cancer_classifier.ipynb
│       ├── xgboost_bike_regressor.ipynb
│       ├── xgboost_diamonds_regressor.ipynb
│       ├── xgboost_adult_classifier.ipynb
│       └── *.csv
├── 05-projects/
│   ├── post-surgery-complication/
│   │   ├── post_surgery_model.ipynb
│   │   └── post_surgery_complication.csv
│   ├── preterm-birth-prediction/
│   │   ├── preterm_birth_model.ipynb
│   │   └── preterm_birth.csv
│   └── staff-attrition-prediction/
│       ├── staff_attrition_model.ipynb
│       └── staff_attrition.csv
├── datasets/
│   └── house_price_data_100k.csv
├── .gitignore
├── requirements.txt
└── README.md
```

## Topics Covered

1. **Preprocessing (`01-preprocessing/`)**
   - Feature scaling (`StandardScaler`, `RobustScaler`, `MinMaxScaler`)
   - Categorical encoding (`LabelEncoder`, `OrdinalEncoder`, `OneHotEncoder`)
2. **Regression (`02-regression/`)**
   - Simple and multiple linear regression (`LinearRegression`)
   - Polynomial regression (`PolynomialFeatures`)
3. **Classification (`03-classification/`)**
   - Logistic regression with `ColumnTransformer` and `Pipeline`
   - Decision trees (`DecisionTreeClassifier`) and summary notes
   - Support Vector Machines (`SVC`)
4. **Ensemble Methods (`04-ensemble-methods/`)**
   - Bagging & Random Forests (`RandomForestClassifier`, `RandomForestRegressor`)
   - Boosting with XGBoost (`XGBClassifier`, `XGBRegressor`, `GridSearchCV`)
   - *Note:* `xgboost_adult_classifier.ipynb` references `adult.csv` (UCI Adult Income dataset), which is not bundled locally.
5. **Case Studies / Projects (`05-projects/`)**
   - Post-surgery complication prediction
   - Preterm birth prediction
   - Staff attrition prediction

## Getting Started

```bash
# 1. Create and activate a virtual environment
python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS/Linux:
# source .venv/bin/activate

# 2. Install dependencies
pip install -r requirements.txt

# 3. Open notebooks in Jupyter or VS Code
```
