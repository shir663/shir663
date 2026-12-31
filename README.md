![B Mubashshir Alam Khan · AI Engineering](./portfolio.svg)

[Portfolio](https://shir663.github.io/) · [Interactive AI lab](https://shir663.github.io/#lab) · [LinkedIn](https://www.linkedin.com/in/b-mubashshir-alam-khan-465b5a337/) · [All repositories](https://github.com/shir663?tab=repositories)

I build AI applications with an emphasis on retrieval, model evaluation and deployment. I’m interested in forward deployed AI engineering, especially where I can work with users to turn a recurring decision into a tool they can test.

## AI engineering lab

Three projects explore decisions in video production, from checking a brief to measuring how audiences respond. The data is simulated. Each demo runs in the browser.

| Project | Engineering question | Try it |
|---|---|---|
| [TraceDesk](https://github.com/shir663/TraceDesk) | Can a LangGraph retrieval agent tell when to quote a rule, ask for clarification or escalate? Includes a LangChain adapter for a local LLM. | [Replay questions](https://shir663.github.io/?demo=TraceDesk#lab) |
| [FramePulse](https://github.com/shir663/FramePulse) | How do editing choices affect simulated completion? A two-hidden-layer network trained in Rust achieved a Brier score of 0.20031 against a 0.24962 baseline. | [Adjust an edit](https://shir663.github.io/?demo=FramePulse#lab) |
| [LakeRelay](https://github.com/shir663/LakeRelay) | Which plays count after retries and internal previews? A Delta Lake pipeline with optional Apache Kafka, Azure Databricks Spark and Lakebase paths. | [Compare cuts](https://shir663.github.io/?demo=LakeRelay#lab) |

**AI execution** · Agentic AI, RAG, LLMs, LangChain, LangGraph, MCP, model evaluation, Python, Rust, FastAPI and Docker.

**Business and creative work** · Business intelligence systems, SQL, Power BI, video editing, content creation, campaign strategy and multilingual communication.

## [Arbor](https://github.com/shir663/Arbor) · AI job matching

A guide with source-linked answers, local résumé parsing, MCP search and an explanation for each job match.

## Retention modeling · [ChurnLab](https://github.com/shir663/ChurnLab)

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
