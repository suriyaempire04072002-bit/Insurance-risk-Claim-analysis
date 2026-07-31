# Insurance Risk & Claims Analysis

An end-to-end analytics project analyzing a car insurance company's policyholder and claims data — built as an interactive Power BI dashboard, backed by a formal business requirements process and an independent statistical validation of the underlying data.

## 🔑 Key Insight

Before trusting any "risk factor" story from the dashboard, I ran a correlation check between Claim Amount / Claim Frequency and every other field in the dataset (age, car make, car year, coverage zone, education, marital status, kids driving, household income).

**Result: every correlation is effectively zero (|r| < 0.01).** Claim Amount is close to uniformly distributed between $0–$10,000 for every policy, regardless of who holds it.

This means the large dollar differences the dashboard shows between categories (e.g. Ford's $16.6M in total claims vs. BMW's $5.6M) are driven almost entirely by **how many policies each group has** (Ford: 3,302 policies vs. BMW: 1,120) — not by any group actually carrying more risk. It's a reminder that a dashboard can be visually complete and still need a validation pass before its breakdowns are read as risk signals.

Full write-up: [`reports/Project_Analysis_Report.pdf`](./reports/Project_Analysis_Report.pdf)

## 📊 Project Overview

| | |
|---|---|
| **Dataset** | 37,542 policies · 16 attributes |
| **Tool** | Power BI (Power Query, DAX, custom Canva-styled layout) |
| **Process** | Business Requirements Document → Domain Documentation → Dashboard Build → Data Validation Report |

### KPIs Delivered
- Total Policies
- Total Claim Amount
- Claim Frequency
- Average Claim Amount
- Gender-wise Total Policies

### Visuals Delivered
Claims by Car Use, Car Make, Coverage Zone, Age Group, Car Year, Kids Driving, Education, and Education × Marital Status.

## 🗂️ Repository Structure

```
insurance-risk-claims-analysis/
├── README.md
├── power-bi/
│   ├── Insurance_Risk_Claims_Analysis.pbix
│   └── dashboard_screenshot.png
├── data/
│   └── insurance_policies_data.xlsx
├── documentation/
│   ├── Business_Requirements.docx
│   ├── Domain_Dictionary.docx
│   └── Dashboard_Build_Guide.docx
└── reports/
    └── Project_Analysis_Report.pdf
```

## 🧪 Data Quality Notes

- Dataset is fully complete — no missing values across any of the 37,542 rows.
- One duplicate policyholder ID was identified and flagged (`56-5402470`, assigned to two different records) — see the analysis report for details.

## 📄 Reports

- **[Business Requirements Document](./documentation/Business_Requirements.docx)** — original KPI and chart requirements
- **[Domain Dictionary](./documentation/Domain_Dictionary.docx)** — field-level definitions and business use for every column
- **[Project Analysis Report](./reports/Project_Analysis_Report.pdf)** — requirements coverage check, data quality audit, and the correlation-based risk validation above

## 👤 Author

Suri
[LinkedIn](https://www.linkedin.com/in/igsuri03)
