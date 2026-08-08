# Customer Shopping Behaviour Analysis

## Project Overview

The retail industry is increasingly driven by data, with companies collecting large volumes of customer information from transactions, product interactions, reviews, and purchasing behaviours. Understanding customer preferences and identifying patterns in shopping activities have become essential for improving sales performance, enhancing customer experiences, and building long-term customer relationships.

Customer shopping behaviour is influenced by several factors, including demographics, product preferences, pricing strategies, discounts, customer reviews, seasonal trends, payment methods, and purchasing frequency. By analyzing these factors, businesses can gain valuable insights into what motivates customers to make purchases, what encourages repeat buying behaviour, and how marketing strategies can be improved.

This project focuses on analyzing a customer shopping behaviour dataset to uncover meaningful patterns and trends that support data-driven decision-making. Through exploratory data analysis, statistical analysis, SQL analysis, and visualization, the project aims to provide insights into customer segments, purchasing habits, product performance, and factors affecting customer engagement and loyalty.

The findings from this analysis will help the retail company optimize marketing strategies, improve product offerings, enhance customer satisfaction, and develop targeted approaches to increase sales and customer retention.

---

# Problem Statement

The retail company has observed changes in customer purchasing patterns across different demographics, product categories, and shopping preferences. However, the company lacks sufficient insights into the key factors influencing customer decisions and repeat purchases.

Management requires a deeper understanding of the following business questions:

- Which customer groups generate the highest purchase activity?
- How do demographic factors such as age and gender influence shopping behaviour?
- Which products and categories perform best?
- Do discounts encourage higher purchase frequency or customer spending?
- How do customer reviews affect purchasing decisions?
- Are there seasonal patterns affecting product demand?
- Which payment methods are preferred by customers?
- What factors contribute to customer loyalty and repeat purchases?

Without a comprehensive analysis of customer shopping data, the company may struggle to:

- Effectively target customers.
- Personalize marketing campaigns.
- Improve product strategies.
- Maximize revenue opportunities.

Therefore, this project aims to analyze customer shopping behaviour data to identify key trends, uncover purchasing patterns, and generate actionable insights that improve customer engagement, optimize marketing strategies, and strengthen long-term customer loyalty.

---

# Business Objective

The primary objective of this project is:

> **To leverage customer shopping data to identify behavioural trends, understand factors influencing purchasing decisions, and provide actionable recommendations that improve sales performance, customer satisfaction, and customer retention.**

This project represents a complete, industry-standard, end-to-end data analytics workflow designed to reflect the responsibilities of professional data analysts in modern business environments.

The project covers all critical stages of analytics:

- Data preparation and cleaning.
- Data transformation and modeling.
- Business analysis.
- Data visualization.
- Insight generation.
- Reporting and recommendations.

---

# Project Deliverables

## 1. Data Preparation and Data Modeling (Python)

The raw customer shopping behaviour dataset will be cleaned, transformed, and prepared for analysis using Python.

This stage focuses on improving data quality, handling missing values, correcting data issues, and creating analysis-ready datasets.

### Key Activities:

- Load and explore the raw dataset.
- Assess data quality and identify:
  - Missing values.
  - Duplicate records.
  - Data inconsistencies.
- Clean and transform variables into suitable formats.
- Perform feature engineering to create meaningful customer segments and behavioural indicators.
- Prepare the final dataset for SQL analysis and visualization.

**Tools:**
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn

---

# 2. Data Analysis and Business Insights (SQL)

The cleaned dataset will be stored in a structured relational database environment using SQL.

SQL queries will be developed to analyze customer behaviour, identify purchasing patterns, and extract actionable business insights.

### Key Analysis Areas:

- Customer segmentation based on demographics and purchasing behaviour.
- Identification of high-value customers and loyalty patterns.
- Product performance and category analysis.
- Evaluation of factors influencing purchase decisions:
  - Discounts.
  - Customer reviews.
  - Seasonal trends.
  - Payment preferences.
- Investigation of repeat purchasing behaviour and customer engagement.

The SQL analysis will transform raw customer data into meaningful business insights that support strategic decision-making.

**Tools:**
- MySQL
- SQL Queries

---

# 3. Data Visualization and Interactive Dashboard (Power BI)

An interactive Power BI dashboard will be developed to communicate key findings and enable stakeholders to explore customer behaviour trends.

### Dashboard Components:

- Customer demographic analysis.
- Purchase behaviour and spending trends.
- Product and category performance.
- Customer satisfaction and review analysis.
- Customer loyalty and repeat purchase insights.
- Interactive filters for deeper exploration of customer segments.

The dashboard will enable management teams to:

- Identify business opportunities.
- Monitor customer trends.
- Understand purchasing behaviour.
- Make data-driven decisions.

**Tools:**
- Power BI

---

# 4. Final Report and Business Presentation

A comprehensive project report will document the analytical process, findings, insights, and recommendations.

### Report Contents:

- Project background and business objectives.
- Data preparation methodology.
- Exploratory data analysis findings.
- SQL analysis results.
- Power BI dashboard insights.
- Business recommendations.

A professional presentation will also be created to communicate key findings and actionable recommendations to stakeholders in a clear and visually engaging format.

---

# Expected Business Impact

The final analysis will provide actionable insights that enable the company to:

- Improve marketing strategies.
- Optimize product decisions.
- Increase customer engagement.
- Improve customer satisfaction.
- Strengthen customer loyalty.
- Support data-driven business growth.

---

# Analytics Workflow

```
Raw Dataset
     |
     ↓
Data Cleaning & Transformation (Python)
     |
     ↓
Database Storage & Analysis (SQL)
     |
     ↓
Visualization & Dashboard Development (Power BI)
     |
     ↓
Business Insights & Recommendations
```
# Customer Shopping Behavior Analysis — Key Findings

This analysis explores customer purchasing patterns, product performance, shipping preferences, discount usage, customer loyalty, subscription behavior, and revenue contribution across different customer segments.

---

## Q3. Top 5 Products by Average Review Rating

### Finding

**Gloves** received the highest average review rating at **3.86**, followed by Sandals (3.84), Boots (3.82), Hat (3.80), and Skirt (3.78).

### Business Insight

The consistently strong ratings indicate positive customer satisfaction across these top-performing products. **Gloves, in particular, stand out as the highest-rated product** and could be further analyzed to identify the factors contributing to stronger customer satisfaction.

---

## Q4. Average Purchase Amount by Shipping Type

### Finding

Customers who selected **Express Shipping** had an average purchase amount of **$60.48**, compared with **$58.46** for Standard Shipping customers.

This represents a difference of **$2.02 per purchase**.

### Business Insight

Customers choosing Express Shipping tend to have slightly higher-value purchases. This may indicate that customers making larger or more time-sensitive purchases are more likely to select expedited delivery.

---

## Q5. Subscriber vs. Non-Subscriber Spending

### Finding

Subscribers had an average purchase amount of **$59.49**, while non-subscribers averaged **$59.87**.

Despite having a similar average spend, non-subscribers generated significantly higher total revenue (**$170,436**) compared with subscribers (**$62,645**), largely because there were substantially more non-subscribers in the dataset.

### Business Insight

Subscription membership does **not appear to increase average customer spending** in this dataset. This presents an opportunity to evaluate subscription benefits and develop stronger incentives to encourage customers to subscribe.

---

## Q6. Products with the Highest Discount Usage

### Finding

**Hats had the highest discount rate at 50.00%**, followed by Sneakers (49.66%), Coat (49.07%), Sweater (48.17%), and Pants (47.37%).

### Business Insight

Discounts are heavily utilized across these products. The business should evaluate whether these promotions are generating sufficient additional sales to justify the potential reduction in profit margins.

---

## Q7. Customer Segmentation Based on Previous Purchases

### Finding

The customer base consists of:

* **Loyal Customers:** 3,116
* **Returning Customers:** 701
* **New Customers:** 83

Loyal customers represent by far the largest segment of the customer base.

### Business Insight

The high proportion of loyal customers suggests strong customer retention and repeat purchasing behavior. However, the relatively small number of new customers highlights a potential opportunity to strengthen **customer acquisition and first-time buyer conversion strategies**.

---

## Q8. Top Products Within Each Category

### Finding

The analysis identified the top three products by order volume within each category.

| Category    | Top Product | Orders |
| ----------- | ----------- | -----: |
| Accessories | Jewelry     |    171 |
| Clothing    | Blouse      |    171 |
| Footwear    | Sandals     |    160 |
| Outerwear   | Jacket      |    163 |

Jewelry led Accessories, while Blouse and Pants tied for the highest number of orders within Clothing.

### Business Insight

These products represent strong performers within their respective categories and could be prioritized for **inventory planning, merchandising, promotional campaigns, and product placement**.

---

## Q9. Repeat Buyers and Subscription Status

### Finding

Among customers with **more than five previous purchases**:

* **Subscribers:** 958
* **Non-Subscribers:** 2,518

Non-subscribers significantly outnumber subscribers among repeat buyers.

### Business Insight

A strong purchasing history does not necessarily translate into subscription adoption. This represents a significant opportunity to target frequent customers with **personalized subscription offers, loyalty rewards, and exclusive benefits**.

---

## Q10. Revenue Contribution by Age Group

### Finding

| Rank | Age Group   | Total Revenue |
| ---: | ----------- | ------------: |
|    1 | Young Adult |       $62,143 |
|    2 | Middle-age  |       $59,197 |
|    3 | Adult       |       $55,978 |
|    4 | Senior      |       $55,763 |

Young Adults generated the highest total revenue, while Seniors generated the lowest.

### Business Insight

Revenue is relatively evenly distributed across the age groups, indicating that the business has a broad customer base. **Young Adults represent the strongest revenue-generating segment** and may warrant additional targeted marketing attention.

---

# Overall Business Insights

The analysis highlights several key opportunities and patterns within the customer base:

* **Strong customer loyalty:** Loyal customers make up the largest customer segment.
* **Subscription opportunity:** Subscribers do not currently demonstrate higher average spending than non-subscribers.
* **Repeat-buyer conversion:** A significant number of frequent buyers remain non-subscribers, creating an opportunity for targeted subscription campaigns.
* **Product performance:** Gloves achieved the highest average review rating, while products such as Jewelry, Sandals, and Jacket demonstrated strong purchase volumes within their categories.
* **Discount strategy:** Several products have discount rates approaching 50%, making discount effectiveness an important area for further analysis.
* **Shipping behavior:** Express Shipping customers have a slightly higher average purchase value than Standard Shipping customers.
* **Revenue by age:** Young Adults generate the highest revenue, although revenue remains relatively balanced across age groups.

### Conclusion

Overall, the analysis demonstrates that customer loyalty is strong, but there are opportunities to improve **subscription adoption, customer acquisition, discount effectiveness, and targeted marketing**. The findings can support data-driven decisions around customer retention, promotional strategy, inventory planning, and revenue growth.
