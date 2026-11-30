# Telecom Customer Churn Analysis

## 1. Project Overview

This project analyses customer churn in a telecommunications business using Python, Pandas, Jupyter Notebook, and Power BI.

The objective is to understand customer churn patterns, identify customer segments with higher churn rates, investigate recorded reasons for customer departures, and develop data-driven recommendations to support customer retention.

**Project Type:** Business Intelligence / Exploratory Data Analysis  
**Role:** Data Analyst — Independent Portfolio Case Study  
**Tools:** Python, Pandas, Jupyter Notebook, Power BI

This is an independent portfolio case study based on a publicly available dataset. The business stakeholder scenario is hypothetical.

---

## 2. Business Problem

Customer churn can affect revenue, customer lifetime value, and long-term business growth.

A telecommunications business needs to understand which customers are more likely to leave, what factors are associated with their decisions, and where retention efforts could be prioritised.

This analysis investigates customer status, contract type, tenure, payment method, age group, internet service type, churn reasons, and monthly charges to identify patterns that may help the business improve customer retention.

### Business Objectives

- Measure the overall customer churn rate.
- Identify customer segments with comparatively high churn rates.
- Examine the relationship between customer tenure and churn.
- Investigate recorded reasons for customer departures.
- Understand the monthly charges associated with churned customers.
- Translate analytical findings into practical retention recommendations.

---

## 3. Dataset

**Source:** Maven Analytics — Telecom Customer Churn Dataset

The dataset contains customer-level information from a telecommunications business.

| Dataset Attribute | Value |
|---|---:|
| Total records | 7,043 |
| Total columns | 38 |
| Stayed customers | 4,720 |
| Churned customers | 1,869 |
| Joined customers | 454 |

The dataset includes customer demographics, service subscriptions, contract information, payment methods, revenue-related fields, customer status, and recorded churn reasons.

---

## 4. Data Preparation and Quality Assessment

The first notebook focused on understanding the dataset's structure, validating records, and investigating missing values before performing business analysis.

### Data Quality Checks

The following checks were performed:

- Inspected dataset dimensions and sample records.
- Checked duplicate customer IDs.
- Checked completely duplicated rows.
- Examined missing values and their percentages.
- Checked for empty strings and whitespace-only values.
- Investigated missing churn reasons by customer status.
- Examined missing internet-related information against internet service subscriptions.

### Data Quality Results

| Validation Check | Result |
|---|---:|
| Duplicate customer IDs | 0 |
| Completely duplicated rows | 0 |
| Empty strings | 0 |
| Whitespace-only values | 0 |
| Columns containing missing values | 15 |

### Understanding Missing Values

Missing values were investigated according to their business meaning rather than automatically replaced.

**1. Churn information**

The dataset contained 5,174 missing values in both `Churn Reason` and `Churn Category`.

These missing values corresponded to:
- 4,720 customers who stayed.
- 454 customers who joined.

There were no missing churn reasons among the 1,869 churned customers.

This pattern is consistent with churn reasons being recorded only for customers who had left.

**2. Internet service information**

A total of 1,526 customers had missing values in internet-related fields, including Internet Type, average monthly GB download, and internet service add-ons.

The cross-tabulation confirmed that all 1,526 customers without internet service had missing values in these fields, while all 5,517 customers with internet service had corresponding values.

These were treated as structurally missing values because the information was not applicable to customers without internet service.

**3. Other missing values**

The dataset also contained missing values in:
- Offer: 3,877 records.
- Average Monthly Long Distance Charges: 682 records.
- Multiple Lines: 682 records.

These were identified during the quality assessment and were not automatically imputed.

The original dataset was copied into a working DataFrame and exported as a cleaned CSV for subsequent analysis. The cleaning process prioritised validation and understanding missingness over unnecessary data alteration.

---

## 5. Business Questions and Analytical Approach

The second notebook used Python and Pandas to calculate churn rates, compare customer segments, and investigate recorded churn reasons.

A binary churn indicator was created:

- `1` = Churned
- `0` = Not churned

Churn rate was calculated as:

**Churn Rate = (Churned Customers / Total Customers) × 100**

The following business questions guided the analysis:

1. What percentage of customers churned?
2. Which contract type has the highest churn rate?
3. Does customer tenure relate to churn?
4. Which payment method has the highest churn rate?
5. Which age groups have higher churn?
6. Does churn vary by internet service type?
7. Why are customers leaving, according to their recorded reasons?
8. How much monthly charges are associated with churned customers?

---

## 6. Key Findings and Analysis

### 6.1 Overall Customer Churn

Out of 7,043 customers, 1,869 had churned.

| Metric | Result |
|---|---:|
| Total Customers | 7,043 |
| Churned Customers | 1,869 |
| Overall Churn Rate | 26.54% |

Approximately 26.54% of the customers in the dataset had churned.

This establishes the overall churn level and provides a baseline for comparing individual customer segments.

### 6.2 Churn by Contract Type

| Contract Type | Total Customers | Churned Customers | Churn Rate |
|---|---:|---:|---:|
| Month-to-Month | 3,610 | 1,655 | 45.84% |
| One Year | 1,550 | 166 | 10.71% |
| Two Year | 1,883 | 48 | 2.55% |

**Key Insight:**

Month-to-Month customers had the highest churn rate at 45.84%, compared with 10.71% for One Year contracts and 2.55% for Two Year contracts.

The results show a strong association between shorter contract commitments and higher customer churn.

**Business Implication:**

The business could prioritise Month-to-Month customers for retention initiatives and explore incentives that encourage customers to consider longer-term contracts.

### 6.3 Churn by Customer Tenure

Customers were grouped according to their tenure:

| Tenure Group | Total Customers | Churned Customers | Churn Rate |
|---|---:|---:|---:|
| 0–12 Months | 2,186 | 1,037 | 47.44% |
| 13–24 Months | 1,024 | 294 | 28.71% |
| 25–48 Months | 1,594 | 325 | 20.39% |
| 49–72 Months | 2,239 | 213 | 9.51% |

**Key Insight:**

The highest churn rate was observed among customers with 0–12 months of tenure, at 47.44%.

Churn rates decreased across the subsequent tenure groups, reaching 9.51% among customers with 49–72 months of tenure.

This suggests that the early customer lifecycle is an important period for retention.

**Business Implication:**

The business should consider strengthening onboarding, early customer support, service education, and follow-up communication during the first year of a customer's relationship.

### 6.4 Churn by Payment Method

| Payment Method | Total Customers | Churned Customers | Churn Rate |
|---|---:|---:|---:|
| Mailed Check | 385 | 142 | 36.88% |
| Bank Withdrawal | 3,909 | 1,329 | 34.00% |
| Credit Card | 2,749 | 398 | 14.48% |

**Key Insight:**

Customers using Mailed Check had the highest churn rate at 36.88%, followed by Bank Withdrawal at 34.00%.

Credit Card customers had a considerably lower churn rate of 14.48%.

**Business Implication:**

The business could investigate whether payment experience, billing preferences, or payment-related friction contributes to churn. Payment method alone should not be assumed to cause customer departures.

### 6.5 Churn by Age Group

| Age Group | Total Customers | Churned Customers | Churn Rate |
|---|---:|---:|---:|
| Under 30 | 1,529 | 342 | 22.37% |
| 30–45 | 1,943 | 457 | 23.52% |
| 46–60 | 1,909 | 464 | 24.31% |
| Above 60 | 1,662 | 606 | 36.46% |

**Key Insight:**

Customers above 60 years of age had the highest churn rate at 36.46%.

The other three age groups had relatively similar churn rates, ranging from 22.37% to 24.31%.

**Business Implication:**

The business could investigate the service expectations, support experience, and product requirements of older customers to understand the reasons behind their comparatively higher churn rate.

### 6.6 Churn by Internet Service Type

This analysis included customers with an active internet service subscription.

| Internet Type | Total Customers | Churned Customers | Churn Rate |
|---|---:|---:|---:|
| Fiber Optic | 3,035 | 1,236 | 40.72% |
| Cable | 830 | 213 | 25.66% |
| DSL | 1,652 | 307 | 18.58% |

**Key Insight:**

Fiber Optic customers had the highest churn rate at 40.72%, while DSL customers had the lowest at 18.58%.

This indicates that churn patterns vary considerably across internet service types.

**Business Implication:**

The business should investigate Fiber Optic customer feedback, pricing, service reliability, and competitor offerings before deciding which service improvements or retention initiatives are necessary.

### 6.7 Recorded Reasons for Customer Churn

The churn reason analysis considered only the 1,869 customers classified as Churned.

The most frequently recorded reasons were:

| Churn Reason | Customer Count | Percentage |
|---|---:|---:|
| Competitor had better devices | 313 | 16.75% |
| Competitor made better offer | 311 | 16.64% |
| Attitude of support person | 220 | 11.77% |
| Don't know | 130 | 6.96% |
| Competitor offered more data | 117 | 6.26% |
| Competitor offered higher download speeds | 100 | 5.35% |

**Key Insight:**

Competitive offerings were prominent among the recorded churn reasons.

The two most common reasons were better competitor devices (16.75%) and better competitor offers (16.64%). Together, they represented approximately 33.39% of churned customers.

Customer support experience was another important issue, with 11.77% citing the attitude of a support person.

**Business Implication:**

The business should review its competitive positioning, device offerings, pricing, and customer support experience.

A stronger understanding of competitor advantages and customer complaints could help the business develop more targeted retention strategies.

### 6.8 Monthly Charges Associated with Churned Customers

| Metric | Result |
|---|---:|
| Sum of Monthly Charges | 137,086.65 |
| Average Monthly Charge | 73.35 |

**Key Insight:**

The churned customer segment had combined monthly charges of 137,086.65, with an average monthly charge of 73.35 per customer.

This highlights the scale of monthly charges associated with the customers who had churned.

**Business Implication:**

The business should consider the potential financial importance of retaining customers, particularly when prioritising retention initiatives.

The combined monthly charge figure represents the sum of monthly charges for churned customers. It should not be interpreted as verified lost revenue or a forecast of future revenue.

---

## 7. Overall Business Recommendations

Based on the descriptive findings, the following actions could be considered by the telecommunications business.

### 1. Strengthen Early Customer Retention

The 0–12 month tenure group had a churn rate of 47.44%.

Introduce structured onboarding, early customer check-ins, and proactive support to identify customer concerns before they result in churn.

### 2. Prioritise Month-to-Month Customers

Month-to-Month customers had a churn rate of 45.84%.

Explore suitable contract incentives, loyalty benefits, and flexible upgrade options to encourage longer-term customer relationships.

### 3. Review Competitive Positioning

Competitor-related reasons represented a substantial share of recorded churn.

Review device offerings, pricing, data allowances, and download speeds against competing services.

### 4. Improve Customer Support Experience

The attitude of a support person was recorded as a reason for 11.77% of churned customers.

Review customer support feedback, staff training, complaint resolution processes, and service quality monitoring.

### 5. Investigate Fiber Optic Customer Churn

Fiber Optic customers had a churn rate of 40.72%.

Conduct further investigation into pricing, service reliability, customer expectations, and competitive alternatives for this segment.

### 6. Understand Payment-Related Churn Patterns

Mailed Check and Bank Withdrawal customers had higher churn rates than Credit Card customers.

Investigate billing experience and payment-related complaints before introducing changes to payment processes.

### 7. Develop Targeted Customer Retention Strategies

Customers above 60 had a churn rate of 36.46%.

Further research into customer needs, service expectations, and support preferences could help the business develop more relevant retention initiatives.

These recommendations are proposed actions based on observed associations. Their effectiveness should be tested using operational data and subsequent retention performance.


---

## 10. Project Outcome

This project demonstrates an end-to-end exploratory analytics workflow, including:

- Dataset inspection and data quality assessment.
- Missing-value investigation and documentation.
- Data preparation using Python and Pandas.
- Customer segmentation and churn-rate calculations.
- Business-focused exploratory data analysis.
- Interactive dashboard development using Power BI.
- Translation of analytical findings into practical business recommendations.

The analysis identified an overall churn rate of 26.54%, with particularly high churn among Month-to-Month customers, customers in their first year, and Fiber Optic subscribers.

The findings provide a starting point for further investigation into customer retention opportunities and demonstrate how data analysis can support business decision-making.


---

## 12. Dataset Attribution

Dataset: [Maven Analytics — Telecom Customer Churn](https://mavenanalytics.io/data-playground/telecom-customer-churn)

This project was completed independently for learning and portfolio development purposes.

---

## About the Author:

LinkedIn: www.linkedin.com/in/vishvi-vishvi-518046360
YouTube: https://youtube.com/@herbetterlife0807?si=b05mOzxeXaHSH0hF
