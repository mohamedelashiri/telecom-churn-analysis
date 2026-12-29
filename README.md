# Telecom Customer Churn & Retention

Who leaves, why, and what to do next. Python, machine learning and Power BI.

**Data:** Maven Analytics public sample (fictional telecom), 7,043 customers, one quarter.
https://mavenanalytics.io/data-playground/telecom-customer-churn

## Workflow
Data cleaning → EDA → Chi-square test → Logistic regression → 4-page Power BI dashboard

## Key findings
- Churn rate 28.4% (new joiners excluded)
- Monthly contracts 51.7% vs two-year 2.6%
- First-year customers 59.9%
- San Diego 66.5%; 79% of its leavers cited a better competitor offer
- Competitors drive 45% of churn

## Model
Logistic regression: ROC AUC 0.905, recall 70%, precision 74%, accuracy 84% (baseline 72%).
469 current customers flagged, $35K in monthly charges.

## Recommended actions
- Reward moving to yearly contracts
- Follow up with new customers at months 1 and 3
- Local retention offer in San Diego
- A/B test Offer D against Offer E

## Limitations
One-quarter snapshot; results show relationships, not proven causes.

## Dashboard
![Overview](overview.jpg)
![Why](why.jpg)
![Who](who.jpg)
![Follow-up](followup.jpg)

---
**Mohamed Elashiri** | Data Analyst | [LinkedIn](https://linkedin.com/in/mohamed-elashiri-1b5930227)
