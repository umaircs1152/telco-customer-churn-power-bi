# Telecom Customer Churn & Retention Analysis

A Power BI churn and retention dashboard for a telecom company, built on the Telco Customer Churn dataset (`WA_Fn-UseC_-Telco-Customer-Churn.csv`, table `WA_Fn-UseC_-Telco-Customer-Churn` in Power BI).

## Executive Overview

![Executive Overview](executive-overview.png)

## Risk & Churn Drivers

![Risk & Churn Drivers](risk-and-churn-drivers.png)

## Key Metrics

| Metric | Value |
|---|---|
| Total Customers | 7,043 |
| Active Customers | 5,174 |
| Churned Customers | 1,869 |
| Churn Rate | 26.5% (shown as 0.27 on the dashboard) |
| Monthly Revenue | $456,117 |
| Monthly Revenue Lost | $139,131 |
| Average Tenure | 32.37 months |

## Key Insights

- **Highest-risk segment:** Fiber optic — churn rate ~42%, vs DSL ~19% and No Internet ~8%
- **Riskiest combination:** Month-to-month contract + Fiber optic — 55% churn (54.6% in the underlying data)
- **New customers churn most:** 0–6 month tenure has the highest churn; 53% of new customers churn
- **Contract matters:** Month-to-month churned customers 1,655, vs One year 166 and Two year 48
- **Payment method:** Electronic Check users churn 45.3% — the highest of any payment method
- **Support & security:** Customers without Online Security churn 41.8% vs 14.6% with it
- **Bill tier:** High bills ($80+) churn ~31%, Medium ($40–$80) ~27%, Low ($0–$40) ~13%

### Risk Matrix — Churn Rate by Contract vs Internet Service

| Contract | DSL | Fiber optic | No Internet |
|---|---|---|---|
| Two year | 0.02 | 0.07 | 0.01 |
| One year | 0.09 | 0.19 | 0.02 |
| Month-to-month | 0.32 | 0.55 | 0.19 |

## What's in this repo

- `Telco-Customer-Churn.pbix` — the Power BI report file (2 pages: Executive Overview, Risk & Churn Drivers)
- `executive-overview.png` — Executive Overview screenshot
- `risk-and-churn-drivers.png` — Risk & Churn Drivers screenshot
- `README.md` — this documentation

## How to use

1. Download `Telco-Customer-Churn.pbix`
2. Open it in Power BI Desktop
3. Use the Contract Type, Payment Method, and Paperless Billing filters to explore churn by segment

## Tools

Power BI, DAX
