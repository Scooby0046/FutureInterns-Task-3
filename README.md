# Marketing Funnel & Conversion Performance Analysis

## Future Interns – Data Science & Analytics Internship | Task 3

## 1. Project Overview

This project focuses on analysing bank marketing campaign performance using Python and Tableau. The objective is to understand customer conversion behaviour, identify successful customer segments and provide data-driven recommendations to improve marketing effectiveness.

## 2. Objectives

- Analyse overall campaign conversion rates.
- Identify successful and unsuccessful customer contacts.
- Compare monthly campaign performance.
- Analyse customer segments by age and occupation.
- Evaluate previous campaign outcomes.
- Understand the impact of campaign contact frequency.
- Develop business recommendations.

## 3. Dataset Information

- **Dataset:** Bank Marketing – Bank Additional Full Dataset
- **Source:** UCI Machine Learning Repository
- **Original records:** 41,188
- **Cleaned records:** 41,176
- **Features:** 21 original columns
- **Target variable:** `y`

The dataset contains customer demographics, contact details, campaign information and subscription outcomes.

## 4. Tools and Technologies

- Python 3.12
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- Tableau Public
- VS Code

## 5. Data Preparation

The following steps were performed:

1. Loaded the dataset using Pandas.
2. Inspected the dataset structure.
3. Checked missing values.
4. Removed 12 duplicate records.
5. Created conversion status categories.
6. Created customer age groups.
7. Calculated conversion rates across multiple segments.

## 6. Key Performance Indicators

| Metric | Result |
|---|---:|
| Total campaign contacts | 41,176 |
| Successful subscriptions | 4,639 |
| Unsuccessful contacts | 36,537 |
| Conversion rate | 11.27% |
| Non-conversion rate | 88.73% |

## 7. Key Findings

- The overall campaign conversion rate was 11.27%.
- Customers with a successful previous campaign outcome had a 65.11% conversion rate.
- Students and retired customers showed comparatively higher conversion rates.
- The 66+ age group had a 46.93% conversion rate, but a smaller sample size.
- Conversion rates generally declined as campaign contact frequency increased.
- Monthly campaign performance varied considerably.

## 8. Business Recommendations

1. Prioritise customer segments with positive previous campaign outcomes.
2. Develop targeted marketing strategies for different age and occupation groups.
3. Optimise follow-up frequency to avoid unnecessary repeated contacts.
4. Evaluate monthly performance before allocating campaign resources.
5. Compare contact channels using both conversion rates and contact volumes.
6. Monitor campaign performance regularly using KPIs.

## 9. Tableau Dashboard

**Interactive Dashboard:**  
[View Marketing Funnel Dashboard on Tableau Public](https://public.tableau.com/views/Bank1_17970753531440/MarketingFunnelDashboard)

The dashboard includes:

- Marketing campaign conversion status
- Overall conversion rate
- Monthly conversion analysis
- Previous campaign performance
- Conversion by occupation
- Conversion by age group
- Conversion by contact channel
- Conversion by campaign frequency

## 10. Project Structure

```text
FUTURE_DS_03/
│
├── dataset/
│   ├── bank-marketing.zip
│   ├── bank-additional-full.csv
│   └── bank_marketing_cleaned.csv
│
├── notebooks/
│   └── 01_Marketing_Funnel_Analysis.ipynb
│
├── visualizations/
│   └── marketing_kpi_summary.csv
│
├── dashboard/
│   └── Marketing_Funnel_Conversion_Analysis.twbx
│
├── report/
│   ├── MARKETING_FUNNEL_ANALYSIS_REPORT.md
│   └── MARKETING_FUNNEL_ANALYSIS_REPORT.pdf
│
└── README.md
```

## 11. Limitations

The dataset contains bank campaign contacts and term-deposit subscription outcomes. It does not include website visitor counts or intermediate website funnel stages.

Therefore, this analysis measures campaign contact-to-subscription conversion rather than a complete website visitor-to-customer funnel.

The observed relationships are descriptive and do not establish causation.

## 12. Conclusion

This project demonstrates how data analytics can be used to evaluate marketing campaign performance, understand customer conversion patterns and identify opportunities for improvement.

Python was used for data cleaning and analysis, while Tableau Public was used to create an interactive business dashboard.

## 13. Dataset Source

UCI Machine Learning Repository – Bank Marketing Dataset:

https://archive.ics.uci.edu/dataset/222/bank+marketing

