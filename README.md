# Data Management and Business Intelligence Project  
## Brazilian E-Commerce Public Dataset (Olist)

**Name:** Kartik Prashar  
Academic Project 

---

## Project Overview

This project presents the design and implementation of a Data Management and Business Intelligence (BI) system using the Brazilian E-Commerce Public Dataset by Olist (sourced from Kaggle).  

The objective of this project is to apply data warehousing concepts and SQL-based analytics to transform raw transactional data into meaningful business insights for an e-commerce environment.

The dataset contains approximately 100,000 orders placed between 2016 and 2018 across multiple online marketplaces in Brazil. It includes information about:

- Customers  
- Orders  
- Products  
- Sellers  
- Payments  
- Reviews  
- Geolocation  

Since the dataset is structured across multiple related tables, it reflects a real-world enterprise database environment.

---

## Project Objectives

- Design a relational database schema
- Implement staging, fact, and dimension tables
- Enforce data integrity using primary and foreign keys
- Perform data cleaning and transformation using SQL
- Create analytical views for reporting
- Generate business insights using structured queries
- Visualize insights using Power BI dashboards

---

## Tools and Technologies Used

- SQLite (Database Management)
- SQL (Data Transformation and Analysis)
- DB Browser for SQLite
- Power BI (Data Visualization)
- Kaggle (Dataset Source)

---

## Database Design

The project follows a structured data warehousing approach:

### 1. Staging Layer
Raw CSV files were imported into staging tables, including:

- staging_customers  
- staging_orders  
- staging_payments  
- staging_products  
- staging_sellers  
- staging_geolocation  
- staging_category_translation  

The staging layer ensures:
- Clean data loading
- Data validation
- Structured transformation before warehouse integration

### 2. Data Warehouse Layer

Fact Tables:
- fact_orders
- fact_order_items

Dimension Tables:
- dm_sellers
- Customer and product related dimensions

Primary keys and foreign keys were defined to enforce referential integrity and maintain relational consistency.

---

## Data Transformation Process

All transformation processes were performed using SQL. Key steps included:

- Handling missing values
- Standardizing date formats
- Creating calculated fields such as delivery time
- Classifying delivery performance (Fast, Medium, Slow)
- Integrating payment data with order data
- Aggregating sales revenue by month and category

Derived metrics such as delivery delay were calculated using date comparisons between estimated and actual delivery dates.

---

## Analytical Views Created

- Monthly Sales Trend
- Product Category Revenue Analysis
- Delivery Performance Classification
- Payment Method Distribution

These views support business-level reporting and decision-making.

---

## Dashboard Insights (Power BI)

Three main dashboards were developed:

### 1. Executive Sales Overview
- Total Revenue: 15.42M
- Total Orders: ~96K
- Revenue trend over time
- Geographic revenue distribution

### 2. Product & Category Performance
- Top-performing categories
- Revenue contribution by category
- Payment method distribution
- Regional product demand analysis

### 3. Delivery & Logistics Performance
- Average delivery time: 12.09 days
- Delivery speed classification
- Regional delivery performance analysis
- Identification of delayed shipments

---

## Key Findings

- A small number of product categories contribute significantly to total revenue.
- Delivery delays strongly impact customer satisfaction.
- Credit card installment payments dominate customer payment behavior.
- Logistics performance varies by region.
- Most customers appear to be one-time buyers.

---

## Risk and Governance Considerations

- Referential integrity was enforced using constraints.
- Validation queries were used to detect inconsistencies.
- Ethical considerations were discussed regarding customer review bias.
- The importance of role-based access control and secure storage was highlighted for real-world applications.

---

## Conclusion

This project demonstrates how SQL-based relational data warehousing can support complete Business Intelligence workflows, from raw data ingestion to strategic insight generation.

By integrating transactional, payment, delivery, and review data into a structured warehouse, the system enables:

- Evidence-based decision making  
- Logistics performance monitoring  
- Revenue optimization  
- Customer satisfaction analysis  
- Scalable BI implementation  

The project highlights the importance of structured storage, data transformation, and integrity enforcement in modern digital commerce environments.

---

## Repository Structure
