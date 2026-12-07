Liquidity Stress Early Warning: Predicting Financial Stress from Mobile Money Behaviour

1. Introduction

Mobile money has become a core part of the financial system in many developing economies. The GSMA (2026) reports that more than $2 trillion flowed through mobile money wallets globally in 2025, and that there were 2.3 billion registered accounts worldwide. Sub-Saharan Africa remains the centre of this activity, with about 1.2 billion registered accounts, and the report notes that 20% of adults in the region use mobile money as their only financial account (GSMA, 2026). For these customers, a transaction history is often the only financial record that exists.

That record can carry early warning signs of financial pressure. Björkegren and Grissen (2020) showed that behavioural signatures in mobile phone data predict loan default, including for people with no formal financial history: customers in the highest risk quintile were 2.8 times more likely to default than those in the lowest. Their work covers phone call records and loan repayment rather than mobile money liquidity, but it supports the same idea: how a person uses a digital service reveals how financially stable they are. Detecting stress signals early would let financial institutions offer timely support before hardship deepens.

2. Problem Statement

This project is based on the AI4EAC Liquidity Stress Early Warning Challenge hosted on Zindi (Zindi, 2026). The goal is to predict whether a mobile money customer will experience **liquidity stress in the next 30 days**, using six months of transaction history and profile information.

This is a **binary classification** problem:
- `1`: the customer experiences liquidity stress
- `0`: the customer does not

The model must output a **probability** of stress for each customer, not a hard 0/1 label.

 3. Data

The project uses three files:
- **Train data**: customer records with the target `liquidity_stress_next_30d`
- **Test data**: customer records without the target, used to generate predictions
- **Data dictionary**: describes every column

Each row is a customer snapshot, identified by `ID`. The features fall into these groups:

| Feature group | Description |
|---|---|
| Customer profile | `arpu`, `age`, `gender`, `region`, `smartphone`, `segment`, `earning_pattern` |
| Activity | `x_90_d_activity_rate`, the share of days with activity in the last 90 days |
| Behaviour | Monthly paybill, merchant payment, bank transfer, peer-to-peer send, peer-to-peer receive, cash deposit and cash withdrawal activity (volume, total value, highest amount, unique counterparties) |
| Balance | `m1_daily_avg_bal` to `m6_daily_avg_bal`, the average daily balance per month |

In the monthly columns, **M1 is the most recent month and M6 is the oldest**. Björkegren and Grissen (2020) argue that indicators with an intuitive link to the outcome, such as how carefully a person manages their balance over time, are more likely to be stable predictors. This motivates the trend-based features built later in this notebook.

## 4. Evaluation Metrics

Following the challenge rules (Zindi, 2026), performance is judged with two probability-based metrics, weighted 60% and 40%:
- **Log Loss (60%)**: measures how well the predicted probabilities match actual outcomes and penalises confident wrong predictions
- **ROC-AUC (40%)**: measures how well the model ranks stressed customers above non-stressed ones. It is derived from the ROC graph, a standard tool for visualising and comparing classifiers (Fawcett, 2006)

Plain accuracy is not used, and probabilities are not rounded to 0/1. Niculescu-Mizil and Caruana (2005) note that in many applications, good accuracy or ROC area alone is not sufficient and well-calibrated probabilities are needed.

## 5. Approach

1. Load the data and inspect its structure, quality and target balance
2. Explore the data (EDA): customer profile, numeric columns, and how balances and transactions relate to stress
3. Engineer features, especially trends in balances and transactions across the six months
4. Prepare the data and train a baseline gradient boosting classifier (LightGBM; Ke et al., 2017) with stratified cross-validation
5. Evaluate with Log Loss and ROC-AUC, and check that the predicted probabilities average out to the true stress rate, since Log Loss rewards accurate probabilities (Niculescu-Mizil & Caruana, 2005)
6. Identify the most important features
7. Predict the test data and save the results
8. Summarise findings, limitations and recommendations

 References

Björkegren, D., & Grissen, D. (2020). Behavior revealed in mobile phone usage predicts credit repayment. *The World Bank Economic Review, 34*(3), 618–634. https://doi.org/10.1093/wber/lhz006

Fawcett, T. (2006). An introduction to ROC analysis. *Pattern Recognition Letters, 27*(8), 861–874. https://doi.org/10.1016/j.patrec.2005.10.010

GSMA. (2026). *The state of the industry report on mobile money 2026*. GSMA. https://www.gsma.com/sotir/

Ke, G., Meng, Q., Finley, T., Wang, T., Chen, W., Ma, W., Ye, Q., & Liu, T.-Y. (2017). LightGBM: A highly efficient gradient boosting decision tree. *Advances in Neural Information Processing Systems, 30*, 3146–3154. https://papers.nips.cc/paper/6907-lightgbm-a-highly-efficient-gradient-boosting-decision-tree

Niculescu-Mizil, A., & Caruana, R. (2005). Predicting good probabilities with supervised learning. In *Proceedings of the 22nd International Conference on Machine Learning (ICML)*.

Zindi. (2026). *AI4EAC Liquidity Stress Early Warning Challenge [Beginner]*. https://zindi.world/competitions/liquidity-stress-early-warning-challenge
