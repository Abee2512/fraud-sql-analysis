# Fraud SQL Analysis: When and How Much Fraud Happens

SQL analysis of 284,807 card transactions (492 fraud, 0.17%) to answer two questions a fraud team asks: how big is fraud, and when does it happen? Built with Python and SQLite.

## Key findings

**1. Small amounts dominate fraud.** About half of fraud transactions (249 of 492) were under 10 euros (roughly ₹1,060). Only 9 were over 1,000 euros (about ₹1.06 lakh). This points to card testing, where small amounts check a stolen card before a big purchase. Even so, the average fraud transaction (about ₹12,954) was larger than the average genuine one (about ₹9,360), because a few large frauds pull it up.

**2. Fraud peaks in a few hours.** Hour 2 had the highest fraud rate: 1.71% of its transactions (57 of 3,328), about 10 times the overall rate of 0.17%. Hour 4 was about 6 times higher (1.04%). Hours 2 to 5 took four of the top five spots, so fraud is concentrated in a few overnight hours.

## SQL used
SELECT, WHERE, AND, GROUP BY, ORDER BY, LIMIT, COUNT, SUM, AVG, MIN, MAX, CAST, modulo (%), and a subquery for percentages.

## Limitations
- Hours are counted from the start of the data, not clock time, so "hour 2" is not necessarily 2 AM
- The data covers only about two days of European card transactions
- Some hours have few fraud cases (hour 5 has 11), so their rates are noisy
- Features V1-V28 are anonymised
- Amounts are in euros; the ₹106 per euro rate is my assumption

## Data and how to run
Dataset: [Credit Card Fraud Detection on Kaggle](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud). It isn't included here because of its size. Download `creditcard.csv`, put it in your Google Drive, update the path in the first cell, and run `fraud_sql_analysis.ipynb` top to bottom in Google Colab.

Related project: [Credit Card Fraud Detection: Logistic Regression vs Random Forest](https://github.com/Abee2512/credit-card-fraud-detection)
