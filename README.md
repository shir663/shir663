![B Mubashshir Alam Khan · Data science, machine learning and business intelligence](./portfolio.svg)

[LinkedIn](https://www.linkedin.com/in/b-mubashshir-alam-khan-465b5a337/) · [Projects](https://github.com/shir663?tab=repositories) · [Dashboard demo ↓](https://github.com/shir663/ChurnLab/raw/refs/heads/main/ChurnLab.html)

I use data to answer practical questions. Which customers should a retention team contact first? How much stock should a planner order? Where do invoices fall short of contract terms?

My projects combine **Python, SQL and Power BI** with offline dashboards, reproducible code and tests. I document how I evaluate each model and where it can fail.

## Featured project · [ChurnLab](https://github.com/shir663/ChurnLab)

A retention team can contact only one customer in ten. On the IBM telecom test set, **106 of the 141 highest-risk customers churned**. That’s 75.2% of the shortlist, compared with 26.5% of all test accounts. The remaining 268 churners fell outside the shortlist.

I combined logistic regression and LightGBM, then built a dashboard to explore how adjusting the alert threshold affects precision, recall and workload.

[Download the dashboard](https://github.com/shir663/ChurnLab/raw/refs/heads/main/ChurnLab.html) · [Read the notebook](https://github.com/shir663/ChurnLab/blob/main/Walkthrough.ipynb) · [Inspect the training code](https://github.com/shir663/ChurnLab/blob/main/src/train.py)

## Machine learning

I evaluated these four projects on held-out simulated data.

| Project | What I tested | Tools |
| --- | --- | --- |
| [FraudSignal](https://github.com/shir663/FraudSignal) | Flagged **66 of 145 frauds** in 182 alerts. Replay transactions to see how the review queue changes. | XGBoost, Isolation Forest, Kafka, Spark |
| [StockPilot](https://github.com/shir663/StockPilot) | Forecast demand over 14 days. Weighted absolute percentage error was **12.5%** versus 22.4% for a weekly baseline. | XGBoost, PyTorch, Prophet |
| [AffinityRank](https://github.com/shir663/AffinityRank) | Compared four ranking methods. The TensorFlow hybrid placed the next product in the top ten **33.4%** of the time, versus 12.2% for popularity. | TensorFlow, PyTorch, FastAPI |
| [CreditLens](https://github.com/shir663/CreditLens) | Explained 12-month default risk and checked the gap in ROC AUC between limited and established credit histories, **0.743 vs. 0.796**. | CatBoost, XGBoost, SHAP |

## Business intelligence

| Project | Analysis on simulated data | Reports |
| --- | --- | --- |
| [RevenueAtlas](https://github.com/shir663/RevenueAtlas) | Reconciled **36,272 invoices** against contract terms and separated new, retained and returning customers. | [Power BI and DAX](https://github.com/shir663/RevenueAtlas/tree/main/bi) · [Excel](https://github.com/shir663/RevenueAtlas/raw/refs/heads/main/bi/RevenueAtlas.xlsx) |
| [CampaignValue](https://github.com/shir663/CampaignValue) | Compared acquisition cost, payback and 12-month contribution across **six campaigns and 8,760 buyers**. | [Power BI and Tableau](https://github.com/shir663/CampaignValue/tree/main/bi) · [Excel](https://github.com/shir663/CampaignValue/raw/refs/heads/main/bi/CampaignValue.xlsx) |

**Try a dashboard** · Download the HTML file linked at the top of any project README and open it in your browser. No installation is required.
