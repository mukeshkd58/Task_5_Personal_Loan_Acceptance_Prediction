# Task 5: Personal Loan Acceptance Prediction Using Classification Models

## Objective

The objective of this project is to predict which bank customers are likely to accept or subscribe to a personal loan / marketing offer using the Bank Marketing Dataset.

This is a binary classification problem:

- 1 = Customer accepted/subscribed to the offer
- 0 = Customer did not accept/subscribe to the offer

## Dataset Used

Dataset: Bank Marketing Dataset from the UCI Machine Learning Repository

The uploaded dataset contains customer demographic information, financial information, contact details, previous campaign information, and a target variable indicating offer acceptance.

Target column used in this notebook: `Target`

## Tools and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Project Workflow

1. Imported required libraries
2. Loaded and inspected the dataset
3. Checked dataset shape, columns, data types, missing values, and duplicates
4. Converted the target variable from yes/no into binary labels
5. Performed exploratory data analysis with graphs
6. Encoded categorical variables using OneHotEncoder
7. Scaled numerical variables for Logistic Regression using StandardScaler
8. Split the data using stratified train-test split
9. Trained Logistic Regression and Decision Tree Classifier models
10. Evaluated models using classification metrics
11. Interpreted feature importance and coefficients
12. Generated customer targeting recommendations

## Models Used

### Logistic Regression

Logistic Regression was used as a baseline classification model. It is useful because coefficients can help explain which features increase or decrease the probability of acceptance.

### Decision Tree Classifier

Decision Tree was used because it is easy to interpret and can capture non-linear relationships in the data.

## Evaluation Results

| Model | Accuracy | Precision | Recall | F1-score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | 0.8457 | 0.4182 | 0.8147 | 0.5527 | 0.9079 |
| Decision Tree | 0.7950 | 0.3465 | 0.8488 | 0.4921 | 0.8889 |


## Best Model

Based on F1-score, the best model is **Logistic Regression**.

Based on ROC-AUC, the best model is **Logistic Regression**.

The final model choice depends on the business goal:

- Use higher recall if the bank wants to find more potential acceptors.
- Use higher precision if the bank wants to reduce wasted marketing calls.
- Use F1-score when both precision and recall are important.

## Key Insights

- The target variable is imbalanced, so accuracy alone is not enough.
- Customers without housing loans and without personal loans generally show higher acceptance rates.
- Students, retired customers, single customers, and tertiary-educated customers often show stronger response rates.
- Previous successful campaign outcome is one of the strongest indicators of future acceptance.
- Campaign timing, contact type, and number of contacts can influence acceptance.
- The `duration` feature is powerful but should be removed for a realistic pre-call targeting model.

## Business Recommendations

- Target customers with high predicted acceptance probability first.
- Give priority to customer segments with high historical acceptance rates.
- Create different marketing strategies for different customer groups.
- Avoid excessive repeated contacts.
- Use model predictions to reduce marketing cost and improve campaign conversion.

## How to Run the Notebook

1. Clone or download this repository.
2. Place the dataset file in the same folder as the notebook.
3. Recommended dataset filename: `bank-full.csv`
4. Install required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

5. Open the notebook:

```bash
jupyter notebook
```

6. Run all cells from top to bottom.

## Repository Structure

```text
Task-5-Personal-Loan-Acceptance-Prediction/
│
├── Task_5_Personal_Loan_Acceptance_Prediction.ipynb
├── README.md
└── bank-full.csv
```

Note: If submission instructions say not to include the dataset, do not upload `bank-full.csv` to GitHub.
