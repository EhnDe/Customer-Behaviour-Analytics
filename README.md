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

Customer Shopping Behavior Analysis — Key Findings
Q1. Top 5 Products by Average Review Rating

The analysis shows that Gloves received the highest average customer rating at 3.86, followed by Sandals (3.84), Boots (3.82), Hat (3.80), and Skirt (3.78).

This indicates that these products generally received positive customer feedback, with Gloves standing out as the highest-rated product among the items analyzed. These products could be further investigated to understand the factors contributing to their stronger customer satisfaction.

Q2. Average Purchase Amount by Shipping Type

Customers who selected Express Shipping spent more on average ($60.48) compared with customers who selected Standard Shipping ($58.46).

The $2.02 difference suggests that customers choosing Express Shipping tend to have slightly higher-value purchases. This could indicate that customers making larger or more time-sensitive purchases may be more willing to select expedited shipping.

Q3. Subscriber vs. Non-Subscriber Spending

The analysis shows that subscribers do not spend more on average than non-subscribers. Subscribers had an average purchase amount of $59.49, compared with $59.87 for non-subscribers.

However, non-subscribers generated significantly more total revenue ($170,436) than subscribers ($62,645). This difference is primarily associated with the much larger number of non-subscribers in the dataset.

Business insight: Subscription membership does not appear to be associated with higher individual spending in this dataset. The business could investigate whether subscription benefits, discounts, or other incentives could encourage more customers to subscribe.

Q4. Products with the Highest Discount Usage

Hats had the highest discount rate at 50%, meaning half of the recorded Hat purchases were made with a discount. Sneakers followed at 49.66%, while Coats, Sweaters, and Pants also had discount rates above 47%.

This suggests that discounts are heavily used across these products. The business could evaluate whether these discounts are effectively increasing sales volume and revenue or simply reducing profit margins.

Q5. Customer Segmentation

The customer base is heavily concentrated in the Loyal customer segment, with 3,116 customers. This is followed by 701 Returning customers and only 83 New customers.

This indicates a strong presence of customers with established purchasing histories. The relatively small number of New customers may suggest an opportunity to focus more heavily on customer acquisition and converting first-time buyers into returning customers.

Q6. Top Products Within Each Category

The analysis identified the three most frequently purchased products within each product category.

Jewelry was the leading product in Accessories with 171 orders, while Blouse and Pants tied for the top position in Clothing with 171 orders each. In Footwear, Sandals led with 160 orders, while Jacket was the most purchased product in Outerwear with 163 orders.

These products represent strong performers within their respective categories and could be prioritized for inventory planning, promotions, and merchandising strategies.

Q7. Repeat Buyers and Subscription Status

Among customers with more than five previous purchases, 958 were subscribers while 2,518 were non-subscribers.

This shows that a large proportion of repeat customers have not subscribed despite having a strong purchasing history.

Business insight: Repeat purchasing does not necessarily translate into subscription adoption. This presents an opportunity to target frequent buyers with personalized subscription offers, loyalty benefits, or exclusive incentives.

Q8. Revenue Contribution by Age Group

Young Adults generated the highest total revenue at $62,143, followed by Middle-age customers at $59,197, Adults at $55,978, and Seniors at $55,763.

Although Young Adults generated the most revenue, the difference between the age groups is relatively small. This suggests that revenue is fairly well distributed across the customer age groups rather than being concentrated in a single demographic.

Business insight: The company can maintain a broad age-based marketing strategy while giving additional attention to Young Adults because they currently represent the highest revenue-generating segment.

## Overall Business Insights

The analysis reveals several important patterns in customer shopping behavior:

Customer loyalty is strong, with Loyal customers representing the largest segment.
Subscription membership does not currently translate into higher average spending.
Repeat buyers present a significant opportunity for subscription conversion.
Express Shipping customers have slightly higher average purchase values.
Certain products consistently perform well, particularly Gloves, Jewelry, Sandals, and Jacket.
Discounting is highly prevalent for products such as Hats, Sneakers, and Coats.
Young Adults are the highest-revenue age group, although revenue is relatively balanced across all age groups.
Overall, the findings highlight opportunities to improve customer acquisition, subscription conversion, targeted promotions, inventory planning, and customer retention strategies.
