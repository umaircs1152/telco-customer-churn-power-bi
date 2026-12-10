# Telecom Customer Churn & Retention Analysis — Power BI Dashboard

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Measures-0078D4?style=for-the-badge)
![Churn Rate](https://img.shields.io/badge/Churn_Rate-27%25-red?style=for-the-badge)

A two-page Power BI dashboard that explains **who is churning, why they are churning, and which customers are most at risk** — so a telecom team can act on retention before revenue is lost.

## 📊 Dashboard Preview

### Page 1 — Executive Overview

![Executive Overview](executive-overview.png)

### Page 2 — Risk & Churn Drivers

![Risk & Churn Drivers](risk-and-churn-drivers.png)

> Screenshots are of the live dashboard, with all filters set to All.

## 📌 Overview

- **Pages:** 2 — Executive Overview, and Risk & Churn Drivers (1920 × 1080, Fit to Page)
- **Customers:** ~7,000 in total — 5K active, 2K churned (KPI cards are rounded)
- **Churn rate:** 0.27 (27%)
- **Monthly revenue lost:** 139.13K
- **Total monthly charges:** 456.12K
- **Average tenure:** 32.37 months

This dashboard is built for a telecom manager / analyst who wants a quick answer to: *How much churn do we have, which segments drive it, and who should we retain first?*

## 🎯 Key KPIs — All Filters

| KPI | Value |
|---|---|
| **Active Customers** | 5K |
| **Churned Customers** | 2K |
| **Churn Rate** | 0.27 |
| **Monthly Revenue Lost** | 139.13K |
| **Average Tenure** | 32.37 months |
| **Total Monthly Charges** | 456.12K |
| **Highest Risk Segment** | Fiber optic |

## 📈 Page 1 — Executive Overview

| Visual | Type | What it shows |
|---|---|---|
| Churn by Contract Type | Donut chart | Month-to-month: 1,655 churned, One year: 166, Two year: 48 — short contracts churn far more |
| Churn Rate by Tenure Group | Bar chart | 0–6 months is by far the highest-churn tenure group (~800), followed by 13–24 months (~300); churn falls as tenure rises |
| Churn by Payment Method | Clustered column chart | Electronic check has the highest churn count (~1,100 churned vs ~1,400 active); Mailed check, Bank transfer and Credit card each have ~250–300 churned vs ~1,400 active |

### Filters — Page 1

Contract Type, Payment Method, and Paperless Billing (No / Yes) slicers filter the whole Executive Overview page.

## 📈 Page 2 — Risk & Churn Drivers

| Visual | Type | What it shows |
|---|---|---|
| Churn Rate by Internet Service | Column chart | Fiber optic ~0.42, DSL ~0.19, No Internet ~0.08 — fiber customers churn at more than double the DSL rate |
| Churn by Support & Security | Clustered column chart | Churned vs Active by support status — customers without security add-ons and without tech support show the highest churn counts |
| Churn by Monthly Bill Tier | Bar chart | High ($80+): ~0.31 churn rate, Medium ($40–$80): ~0.27, Low ($0–$40): ~0.13 — churn rises with the monthly bill |

### Risk Matrix: Contract vs Internet Service (Churn Rate)

| Contract | DSL | Fiber optic | No Internet |
|---|---:|---:|---:|
| **Two year** | 0.02 | 0.07 | 0.01 |
| **One year** | 0.09 | 0.19 | 0.02 |
| **Month-to-month** | 0.32 | **0.55** | 0.19 |

The highest-risk cell in the whole dashboard is **Month-to-month + Fiber optic at 0.55 (55%)**.

## ✨ Key Insights

- **Short contracts are the problem:** 1,655 of ~1,869 churned customers in the contract breakdown are month-to-month.
- **New customers churn first:** the 0–6 month tenure group dominates churn.
- **Fiber optic is the highest-risk segment:** ~42% churn rate overall, and 55% for month-to-month fiber customers.
- **Electronic check stands out:** far more churn than any other payment method, despite similar active customer counts.
- **Higher bills, higher churn:** churn rate rises from ~13% (low bill) to ~31% (high bill).
- **Support matters:** customers without security add-ons / tech support churn in the largest numbers.

## 🗂️ Data Model

- **Pages:** 2, with DAX measures including:
  - `Active Customers`
  - `Churned Customers`
  - `Churn Rate`
  - `Monthly Revenue Lost`
  - `Average Tenure`
  - `Total Monthly Charges`
  - `Highest Risk Segment`
- **Dimensions used:** Contract Type, Payment Method, Paperless Billing, Tenure Group, Internet Service, Support & Security status, Monthly Bill Tier

> Exact table names are inside the .pbix data model. Open it in Power BI Desktop > Model view to see the full model.

## 🛠️ Tools Used

- Power BI Desktop
- DAX (measures)
- Power Query (data preparation, as built into the .pbix)

## 📁 Files

```
Telco-Customer-Churn-Power-BI-Dashboard/
├── Telco-Customer-Churn.pbix          # Power BI report — open in Power BI Desktop
├── README.md                          # This documentation
└── screenshots/
    ├── executive-overview.jpeg        # Page 1 — Executive Overview
    └── risk-churn-drivers.jpeg        # Page 2 — Risk & Churn Drivers
```

## 🚀 How to Use

1. Download / clone this repository.
2. Open `Telco-Customer-Churn.pbix` in **Power BI Desktop**.
3. Start on Page 1 for the headline numbers, then go to Page 2 for the drivers.
4. Use the Contract Type, Payment Method, and Paperless Billing slicers to filter the Executive Overview.
5. Hover over any chart for exact values, and use the Risk Matrix to find the highest-risk contract × internet combinations.

## 💡 Possible Next Steps

- Add a retention-actions page: what to offer month-to-month fiber customers in their first 6 months
- Add churn by region / demographics if that data is available
- Track churn rate month-over-month after a retention campaign

## 👤 Author

**Umair Younus** — Computer Science Graduate | Data Analyst

- GitHub: [@Umair1152](https://github.com/Umair1152)
- Skills: Python, SQL, Excel, Pandas, NumPy, Matplotlib, Power BI
