# Marketing Funnel & Conversion Performance Analysis

## 1. Project Overview

This project analyses the performance of bank marketing campaigns using the UCI Bank Marketing dataset. The objective is to understand customer conversion patterns, identify factors associated with successful subscriptions, and recommend improvements to future marketing campaigns.

## 2. Project Objectives

- Analyse overall campaign conversion performance.
- Identify successful and unsuccessful customer contacts.
- Compare conversion rates across contact channels and months.
- Study customer segments based on age and occupation.
- Analyse previous campaign outcomes.
- Understand the relationship between contact frequency and conversion.
- Develop data-driven business recommendations.

## 3. Dataset Description

**Dataset:** Bank Marketing – Bank Additional Full Dataset

**Source:** UCI Machine Learning Repository

**Original records:** 41,188

**Features:** 21 columns

**Target variable:** `y`

- `yes` – Customer subscribed to a term deposit.
- `no` – Customer did not subscribe.

The dataset includes customer demographics, contact information, campaign details and previous campaign outcomes.

## 4. Data Cleaning and Preparation

The following preparation steps were performed using Python:

1. Loaded the dataset using Pandas.
2. Inspected the dataset structure and data types.
3. Checked for missing values.
4. Identified and removed 12 duplicate records.
5. Created a conversion status column.
6. Created age groups for customer segmentation.
7. Calculated conversion rates across different categories.

**Final cleaned dataset:** 41,176 records and 21 original columns, with additional analysis columns.

## 5. Key Performance Indicators

| Metric | Result |
|---|---:|
| Total campaign contacts | 41,176 |
| Successful subscriptions | 4,639 |
| Unsuccessful contacts | 36,537 |
| Overall conversion rate | 11.27% |
| Non-conversion rate | 88.73% |

## 6. Key Analysis and Findings

### 6.1 Overall Conversion Performance

The overall campaign conversion rate was 11.27%. This indicates that a relatively small proportion of contacted customers subscribed to the term deposit.

### 6.2 Monthly Conversion Analysis

Monthly conversion rates varied across the year. March, September, October and December showed comparatively strong conversion performance, while May showed weaker performance.

Campaign contact volumes should also be considered before making budget allocation decisions.

### 6.3 Previous Campaign Performance

| Previous Outcome | Conversion Rate |
|---|---:|
| Success | 65.11% |
| Failure | 14.23% |
| Nonexistent | 8.83% |

Customers with a successful previous campaign outcome showed a substantially higher conversion rate.

### 6.4 Conversion by Occupation

| Occupation | Conversion Rate |
|---|---:|
| Student | 31.43% |
| Retired | 25.26% |
| Unemployed | 14.20% |
| Admin | 12.97% |
| Management | 11.22% |
| Technician | 10.83% |
| Blue-collar | 6.90% |

Students and retired customers showed comparatively higher conversion rates.

### 6.5 Conversion by Age Group

| Age Group | Conversion Rate |
|---|---:|
| 18–25 | 20.96% |
| 26–35 | 11.72% |
| 36–45 | 8.51% |
| 46–55 | 8.69% |
| 56–65 | 15.22% |
| 66+ | 46.93% |

The 66+ age group showed the highest conversion rate, although it contained only 618 contacts. This result should be interpreted carefully because of its smaller sample size.

### 6.6 Contact Channel Analysis

Conversion rates were compared between cellular and telephone contacts to evaluate channel performance.

### 6.7 Campaign Contact Frequency

The analysis showed a general decline in conversion rates as the number of contacts increased. Excessive follow-ups may be less effective and should be monitored.

## 7. Business Recommendations

1. **Prioritise previously successful customers:** Use previous campaign outcomes to identify promising customer segments.
2. **Improve customer targeting:** Develop suitable campaign messages for different age and occupation groups.
3. **Optimise contact frequency:** Avoid unnecessary repeated calls and monitor customer response.
4. **Evaluate monthly performance:** Investigate stronger-performing months while considering campaign volumes.
5. **Compare contact channels:** Allocate resources based on conversion rates as well as the number of successful subscriptions.
6. **Monitor campaign KPIs:** Track conversion rates and unsuccessful contacts regularly.

## 8. Dashboard

The interactive Tableau dashboard presents:

- Overall conversion status
- Overall conversion rate
- Monthly conversion performance
- Previous campaign performance
- Conversion by occupation
- Conversion by age group
- Conversion by contact channel
- Conversion by campaign contact frequency

**Tableau Public Dashboard:**

https://public.tableau.com/views/Bank1_17970753531440/MarketingFunnelDashboard

## 9. Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- Tableau Public
- Microsoft Excel / CSV

## 10. Dataset Limitations

The dataset records bank campaign contacts and term-deposit subscription outcomes. It does not contain website visitor counts or intermediate website funnel stages.

Therefore, this project measures campaign contact-to-subscription conversion rather than a complete website visitor-to-customer funnel.

The observed relationships are descriptive and do not establish causation.

## 11. Conclusion

The analysis identified an overall conversion rate of 11.27% and highlighted differences in campaign performance across customer segments, months, previous campaign outcomes and contact frequency.

The findings can help marketing teams improve customer targeting, optimise follow-up strategies and monitor campaign effectiveness.

The project demonstrates the use of Python for data preparation and analysis and Tableau for interactive business performance visualisation.
