# DSA-Data-Science-Machine-learning
DSA Data science and Machine Learning project. Financial Stress project.
# Customer Liquidity Stress Prediction (liquidity_stress_next_30d)
## Business Problem
* Financial institutions and mobile money operators need early visibility into customers at risk of short-term cash-flow shortages. This project develops a supervised machine learning pipeline to predict whether a customer will experience *liquidity stress within the next 30 days (liquidity_stress_next_30d)* using 6-month historical transaction activity and daily average account balances, enabling proactive credit interventions and customer retention strategies.
## Dataset Overview
* Features:* 6 months (m1–m6) of mobile money and banking transaction totals (deposits, withdrawals, paybill, merchant payments, peer-to-peer transfers, and bank transfers) alongside monthly daily average balances (m1_daily_avg_bal to m6_daily_avg_bal).
* Target Variable:* liquidity_stress_next_30d (binary classification: 1 = liquidity stress, 0 = stable liquidity). 
## Key Insights & Feature Engineering
* Account Balance Velocity Drives Risk:* Feature importance analysis revealed that *6-month percentage balance change (balance_change_pct)* and *absolute balance change (balance_change from Month 1 to Month 6)* are the #1 and #2 strongest predictors of upcoming liquidity stress, followed by mid-period daily average balances (m4_daily_avg_bal, m2_daily_avg_bal) and deposit inflows.
* Aggregated Cash-Flow Signals:* Engineering 6-month cumulative inflow and outflow volumes (total_deposit_volume, total_withdraw_volume, total_paybill_volume, total_merchantpay_volume, total_mm_send_volume, total_transfer_from_bank_volume, total_received_volume, and average_balance) captured multi-month financial momentum more effectively than single-month snapshots alone.
* ## Modeling & Business Recommendations
* Pipeline & Threshold Optimization:* Preprocessed numerical features within a scikit-learn Pipeline and tuned the classification probability threshold (best_threshold) to balance precision and recall for business risk management.
* Actionable Recommendations:*
  * *Automated Early-Warning Alerts:* Trigger customer check-ins or financial wellness prompts when balance_change_pct declines sharply across consecutive months.
  * Targeted Micro-Credit & Overdrafts:* Pre-qualify high-activity merchant and paybill users flagged with elevated stress probabilities for short-term liquidity buffers before default or churn occurs.
## Team Members & Contributions
* Adetolani * – Data Cleaning, Exploratory Data Analysis, Feature Engineering & Model Pipeline
* Peace* – Test Inference Pipeline Alignment (feature_engineering on X_test) & Business Interpretation
* Jennifer* – Project Documentation (README.md) & Repository Management.
 ## How to Run
1. Clone the repository and ensure the training and test dataset files are placed in the working directory.
2. Open financialProject.ipynb in Jupyter Notebook or Google Colab and run all cells sequentially to generate liquidity_stress_test_predictions.csv.
