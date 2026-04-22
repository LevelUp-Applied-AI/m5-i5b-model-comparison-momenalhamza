# Tree vs. Linear Disagreement Analysis

## Sample Details

- **Test-set index:** 777
- **True label:** 0
- **RF predicted P(churn=1):** 0.5998
- **LR predicted P(churn=1):** 0.1700
- **Probability difference:** 0.4299

## Feature Values

- **tenure:** 36.0
- **monthly_charges:** 20.0
- **total_charges:** 1077.33
- **num_support_calls:** 2.0
- **senior_citizen:** 0.0
- **has_partner:** 0.0
- **has_dependents:** 0.0
- **contract_months:** 1.0

## Structural Explanation

The Random Forest captures a non-linear interaction between `contract_months=1` (monthly contract) and `num_support_calls=2` that the logistic regression cannot express. The tree model recognizes that customers with monthly contracts who also made multiple support calls represent a high-risk pattern — indicating dissatisfaction and easy cancellation terms — hence predicting high churn probability (0.60). The linear model can only weight features independently, so it sees the 36-month tenure and low monthly charges ($20) as stability signals, completely missing the critical interaction between contract type and support activity that the forest identifies.
