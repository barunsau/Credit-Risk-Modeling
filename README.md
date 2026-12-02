# Credit Risk Modeling: Probability of Default

A credit risk modelling project using LendingClub loan data to estimate the Probability of Default (PD).

## Dataset
- Approximately 466K loan records.
- Target: Loan default status.
- The raw CSV dataset is excluded from this repository.

## Methodology
- Data cleaning and preprocessing
- Weight of Evidence (WoE) binning
- Feature selection using chi-square, ANOVA and VIF
- Logistic Regression
- Class imbalance handling and prior correction
- Time-based validation
- Gradient Boosting challenger model

## Model Performance

| Metric | Result |
|---|---:|
| Out-of-time AUROC | 0.70 |
| Gini | 0.40 |
| KS | 0.29 |
| Time-based CV AUROC | 0.70 +/- 0.01 |
| PSI | 0.05 |

## Business Application
Designed a break-even approval policy that reduced the bad rate from 12% to 9% at 75% acceptance.

## Technologies
Python, Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn, Jupyter Notebook.

## How to Run
1. Clone this repository.
2. Obtain the LendingClub dataset from its original source.
3. Place the CSV in the project directory.
4. Install the required dependencies.
5. Run the Jupyter Notebook.

## Disclaimer
For educational and portfolio purposes only.
