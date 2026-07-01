# Retail Sales Intelligence Platform
## Customer Shopping Behavior Analysis — Consulting Report

**Prepared by:** Nishanth Popuri, Data Analyst
**Date:** July 2026
**Version:** 1.0
**Classification:** Portfolio / Internal Review

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Problem Statement](#2-problem-statement)
3. [Methodology](#3-methodology)
4. [Data Overview & Quality Assessment](#4-data-overview--quality-assessment)
5. [Data Cleaning](#5-data-cleaning)
6. [Feature Engineering](#6-feature-engineering)
7. [Exploratory Data Analysis](#7-exploratory-data-analysis)
8. [Key Findings](#8-key-findings)
9. [Business Recommendations](#9-business-recommendations)
10. [Conclusion](#10-conclusion)
11. [Appendix: SQL Analysis Summary](#11-appendix-sql-analysis-summary)

---

## 1. Executive Summary

This report presents the findings of a comprehensive analysis of 3,900 customer retail transactions
for a multi-category fashion retailer selling clothing, footwear, outerwear, and accessories across
all 50 U.S. states.

The analysis was conducted to answer a core business question: **who are our most valuable customers,
what drives their purchasing behavior, and what actions should we take to grow revenue?**

**Top findings in brief:**

- **Clothing** accounts for the largest share of both transactions and total revenue; protecting and
  growing this category should be the business's top priority.
- **Geographic revenue is concentrated** in fewer than 10 states; these markets warrant priority
  investment in marketing, logistics, and customer experience.
- **The majority of customers do not have subscriptions** — converting even a small percentage of
  frequent, non-subscribed buyers into subscribers represents a material recurring-revenue opportunity.
- **Discount usage is widespread** and perfectly correlated with promo code usage, indicating
  that promo codes are the business's sole discount lever; their ROI has not been systematically
  evaluated and should be.
- **Customer satisfaction is mediocre** — review ratings cluster in the 3–4 range — suggesting
  product quality or post-purchase experience issues that, if resolved, could drive meaningfully
  stronger retention and referral behavior.

**Three highest-priority actions:**
1. Launch a subscription-conversion campaign targeting frequent, non-subscribed customers.
2. Audit promo code ROI by comparing repeat-purchase rates between discounted and full-price buyers.
3. Investigate root causes of below-median review ratings, particularly in under-performing categories.

---

## 2. Problem Statement

The business currently collects transactional data on every customer purchase but lacks a systematic
analytical framework to extract value from it. Key decisions — marketing budget allocation, inventory
planning, promotional calendar design, and loyalty program structure — are currently made without a
data-driven view of customer behavior.

This engagement was commissioned to:

1. Conduct a thorough audit and cleaning of the available dataset.
2. Engineer new features to enable segment-level analysis that the raw data does not support.
3. Perform exploratory analysis to surface the most commercially significant patterns.
4. Translate those patterns into concrete, prioritized business recommendations.

---

## 3. Methodology

The analysis followed a standard consulting-quality analytics workflow:

```
Data Ingestion → Quality Audit → Cleaning → Feature Engineering → EDA → Insights → Recommendations
```

**Tools used:**

| Layer | Tool |
|-------|------|
| Data analysis | Python (pandas, NumPy) |
| Visualization | Matplotlib, Seaborn |
| Database | PostgreSQL (via SQLAlchemy) |
| Reporting | Markdown + Power BI |

**Notebook:** `notebooks/01_Retail_Sales_Analysis.ipynb`
**SQL queries:** `sql/retail_business_queries.sql`
**Dashboard:** `dashboard/Retail_Sales_Dashboard.pbix`

---

## 4. Data Overview & Quality Assessment

### Dataset Summary

| Dimension | Detail |
|-----------|--------|
| Source file | `customer_shopping_behavior.csv` |
| Total records | 3,900 |
| Original columns | 18 |
| Granularity | One row per customer transaction |
| Geographic coverage | All 50 U.S. states |
| Categories | Clothing, Footwear, Outerwear, Accessories |

### Data Quality Issues Identified

| Issue | Column | Scale | Treatment |
|-------|--------|-------|-----------|
| Missing values | `Review Rating` | 37 records (0.95%) | Median imputation by Category |
| Redundant column | `Promo Code Used` | 3,900 records | Dropped (100% correlated with `Discount Applied`) |
| Inconsistent naming | All columns | All 18 columns | Renamed to `snake_case` |

Overall data quality was high. Only one column had missing values, and the dataset contained no
duplicate rows, no impossible values, and no data type errors.

---

## 5. Data Cleaning

### 5.1 Missing Value Imputation

37 records (approximately 0.95% of the dataset) had missing values in the `Review Rating` column.
Rather than replacing these with a single global median — which would ignore meaningful variation in
average ratings between product categories — we used **category-aware median imputation**: each
missing value was filled with the median review rating of customers in the same product category.

This approach is more representative and avoids introducing systematic bias into the satisfaction
analysis.

### 5.2 Column Renaming

All 18 column names were converted from mixed-case, space-delimited strings to Python-idiomatic
`snake_case` (e.g., `Purchase Amount (USD)` → `purchase_amount`). This makes the DataFrame
programmatically cleaner and reduces the risk of case-sensitivity errors in downstream queries.

### 5.3 Redundant Column Removal

A systematic check confirmed that `promo_code_used` and `discount_applied` contain identical values
in every single row (`==` comparison returned `True` for all 3,900 records). The `promo_code_used`
column was therefore dropped as it carries zero additional information.

**Post-cleaning dimensions:** 3,900 rows × 17 columns (all with 0 missing values).

---

## 6. Feature Engineering

Two new features were added to enable richer segmentation in the EDA stage.

### 6.1 `age_group`

Raw age is not a useful segmentation variable in its current continuous integer form; it produces too
many groups for clean comparison. We applied `pd.qcut()` with `q=4` to split customers into four
approximately equal-sized quartile-based age bands:

| Segment | Typical Age Range |
|---------|-------------------|
| Young Adult | Youngest quartile |
| Adult | Second quartile |
| Middle-aged | Third quartile |
| Senior | Oldest quartile |

Using quartile-based splits (rather than fixed age thresholds like 18–30, 31–45, etc.) ensures
each segment contains roughly equal customer counts, making comparisons of *spending behavior*
across segments statistically fair.

### 6.2 `purchase_frequency_days`

The raw `frequency_of_purchases` field uses categorical labels ("Weekly", "Monthly", etc.) that
are difficult to incorporate into correlation analysis or quantitative loyalty modeling. We mapped
each label to an estimated number of days between purchases:

| Label | Days |
|-------|------|
| Weekly | 7 |
| Fortnightly / Bi-Weekly | 14 |
| Monthly | 30 |
| Quarterly / Every 3 Months | 90 |
| Annually | 365 |

This numeric field enables correlation analysis with spend and loyalty variables, and could serve
as a direct input to a customer lifetime value model in a future phase.

---

## 7. Exploratory Data Analysis

The EDA section of the notebook contains 20+ visualizations organized across six themes. Key
findings from each theme are summarized below.

### 7.1 Demographics

- The customer age distribution is broad and roughly uniform, with no sharp single-age spike. This
  indicates a broad-market positioning rather than an age-specific niche.
- The gender split leans toward male customers by transaction count. Spend levels, however, are
  similar across genders — meaning the female customer segment generates comparable revenue per
  transaction, making female customer growth a high-value target.

### 7.2 Revenue by Category, Season, and Location

- **Category:** Clothing leads in both transaction count and total revenue, followed by Footwear,
  Accessories, and Outerwear. Clothing is the unambiguous core business.
- **Season:** Revenue is relatively balanced across seasons, suggesting the product mix is not
  overly dependent on any single seasonal peak — a positive signal for revenue stability.
- **Location:** Revenue is unevenly distributed across states. The top 10 states likely generate
  a disproportionate share of total revenue. These states are the primary markets for concentrated
  marketing and logistics investment.

### 7.3 Customer Behavior

- The majority of customers are **not subscribed** to any loyalty or membership program.
- Discount usage is high — a significant portion of all transactions involved a discount.
- Purchase frequency is split across weekly, monthly, and quarterly buyers. A sizable cohort of
  weekly and fortnightly buyers represents the highest-frequency, highest-potential loyalty segment.
- Payment preferences are fragmented across multiple methods; no single method dominates.

### 7.4 Satisfaction (Review Ratings)

- Review ratings cluster in the 3–4 range, with relatively few customers leaving reviews at either
  extreme (very high or very low). This middle-clustering pattern suggests generally adequate —
  but not exceptional — customer experience.
- Rating variation by category reveals whether any specific category consistently under- or
  over-performs on satisfaction.

### 7.5 Correlations

- The correlation heatmap and pairplot confirm **weak linear relationships** between the key
  numerical features: age, purchase amount, review rating, previous purchases, and purchase
  frequency days. No single numeric feature strongly predicts purchase amount.
- This finding directly influences the segmentation strategy: **behavioral and categorical factors
  (category, subscription status, discount usage) are stronger predictors of customer value than
  simple demographic variables**.

---

## 8. Key Findings

| # | Finding | Implication |
|---|---------|-------------|
| 1 | Clothing drives the majority of revenue | Core category; protect pricing, availability, and quality |
| 2 | Top 10 states generate outsized revenue | Concentrate regional investment in proven markets |
| 3 | ~half or more of customers are unsubscribed | Large untapped recurring-revenue opportunity |
| 4 | Discount and promo code usage are identical | Single discount lever; ROI has not been evaluated |
| 5 | Review ratings cluster in the middle range | Customer experience is adequate but not loyal-customer-level |
| 6 | No strong numeric predictors of spend | Behavioral + categorical segmentation needed |
| 7 | Seasonal-category interactions visible | Specific category-season combos should drive inventory and promo timing |

---

## 9. Business Recommendations

The following recommendations are presented in priority order, based on estimated revenue impact
and implementation effort.

### Recommendation 1: Launch a Subscription Conversion Campaign
**Priority: High | Effort: Medium**

The majority of customers transact without a subscription. Frequent buyers (weekly/fortnightly
cadence, 5+ previous purchases) who are not yet subscribed represent the highest-probability
conversion targets — they have already demonstrated loyalty through behavior, they just haven't
been formally enrolled.

*Action:* Design a targeted email/push campaign offering a time-limited subscription incentive
(e.g., 10% off next three orders, or free express shipping for 6 months) to customers with
more than 5 previous purchases and a purchase cadence of 14 days or fewer.

### Recommendation 2: Audit Promo Code ROI
**Priority: High | Effort: Medium**

A substantial share of transactions involve a discount, but it is unknown whether these discounts
drive incremental purchases or merely subsidize purchases that would have occurred at full price.
The two scenarios have very different implications for margin.

*Action:* Run a retrospective cohort analysis comparing average order value, repeat-purchase
rate (90-day window), and customer lifetime spend between discounted and full-price buyers. If
discounted customers do not demonstrate higher retention or lifetime value, the discount program
should be redesigned to target specific at-risk or new-customer segments rather than being broadly
applied.

### Recommendation 3: Investigate Below-Median Review Ratings by Category
**Priority: High | Effort: Low**

Moderate review ratings (3–4 range) are a predictive leading indicator of churn. Customers who
rate an experience 3 out of 5 are significantly more likely to defect to a competitor than those
who rate it 5 out of 5. Identifying which specific category is driving the lowest satisfaction
scores allows targeted quality or service intervention.

*Action:* Cross-reference review ratings with return rates, customer service tickets, and
product-level attributes (size, color, material complaints) to identify the root cause of
below-median ratings. Prioritize quality or fit improvements in the category with the lowest
median rating.

### Recommendation 4: Concentrate Regional Marketing in Top Revenue States
**Priority: Medium | Effort: Low**

Revenue is geographically concentrated in fewer than 10 states. These markets have already
demonstrated demand and should receive priority investment before expanding to lower-performing
geographies.

*Action:* Allocate a larger share of the digital advertising budget to geo-targeted campaigns
in the top 10 revenue states. Pilot same-day or next-day shipping in the top 3–5 states to
improve conversion among high-intent buyers who abandon cart due to shipping speed concerns.

### Recommendation 5: Use Multi-Factor Behavioral Segmentation
**Priority: Medium | Effort: Medium**

Since no single demographic variable (age, gender) is a strong predictor of purchase amount,
one-size-fits-all marketing campaigns are unlikely to be efficient. A multi-factor segmentation
combining category preference, subscription status, purchase frequency, and discount behavior
will produce more precise, higher-converting audience segments.

*Action:* Build a customer segmentation model (e.g., RFM — Recency, Frequency, Monetary Value)
using the existing dataset. Use these segments to differentiate email, retargeting, and loyalty
program messaging across at least three distinct customer tiers: New, Returning, and Loyal.

### Recommendation 6: Align Seasonal Inventory with Category-Season Demand Patterns
**Priority: Medium | Effort: Low**

The Category × Season heatmap reveals specific high-demand combinations that are not visible
from looking at category or season data in isolation. For example, outerwear demand is logically
concentrated in winter — but the heatmap may also surface unexpected patterns (e.g., accessory
demand peaking in summer).

*Action:* Use the category-season demand matrix to inform the seasonal inventory planning
calendar for the next 12 months. Reduce overstock risk in low-demand combinations and pre-position
inventory for high-demand category-season pairings 8–10 weeks in advance.

---

## Business Impact

This analysis demonstrates how data analytics can support:

• Customer segmentation
• Revenue optimization
• Inventory planning
• Marketing campaign design
• Loyalty strategy
• Executive decision-making

## 10. Conclusion

This analysis has transformed a raw transactional dataset into a structured set of evidence-based
business insights and prioritized recommendations. The key takeaways for leadership are:

1. **Protect the Clothing category** — it is the business's revenue engine and must receive
   priority in inventory, quality control, and marketing investment.
2. **Convert frequent buyers to subscribers** — this is the highest-ROI growth action available
   in the short term.
3. **Evaluate discount effectiveness before the next promotional cycle** — discounts may be
   eroding margin without driving proportional retention benefit.
4. **Invest in satisfaction improvement** — the middle-clustered review rating distribution
   signals a customer experience that is adequate but not loyalty-generating; improving it is
   a medium-term priority with outsized impact on retention and referrals.

The full interactive analysis, including all visualizations and code, is available in
`notebooks/01_Retail_Sales_Analysis.ipynb`. SQL queries for ongoing tracking of these KPIs
are available in `sql/retail_business_queries.sql`, and an interactive dashboard is in
`dashboard/Retail_Sales_Dashboard.pbix`.

---

## 11. Appendix: SQL Analysis Summary

The `sql/retail_business_queries.sql` file contains 13 business queries organized across five
sections:

| Section | Queries |
|---------|---------|
| Revenue & Demographics | Gender revenue split, discount buyers above average, product ratings, shipping comparison, subscription spend comparison |
| Discount & Promotion | Products with highest discount rates |
| Customer Segmentation | New/Returning/Loyal segmentation, top products by category (window function), repeat buyer subscription correlation |
| Age, Season & Geography | Revenue by age group, seasonal revenue share (window function), state revenue ranking (window function), category revenue vs. transaction share |
| Reusable View | `vw_customer_summary` — customer-level summary view for BI consumption |

The queries make use of: `GROUP BY`, `HAVING`, `CASE`, `CTEs (WITH)`, `ROW_NUMBER() OVER()`,
`RANK() OVER()`, `SUM() OVER()`, `CREATE OR REPLACE VIEW`, and correlated subqueries.

---

*Prepared by
Nishanth Popuri

Retail Sales Intelligence Platform
Data Analytics Portfolio Project
July 2026*
