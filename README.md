# Marketplace Revenue Leakage & Gap Analysis Using SQL

## Project Overview
This project focuses on analysing an e-commerce marketplace using MySQL to understand sales, profitability, discounts, returns, logistics costs, and payment gateway fees.

The main objective is to identify revenue leakage areas and understand how operational expenses affect overall business profitability.

**Submitted by:** Sumithra S  
**Course:** Business Analytics  
**Domain:** E-commerce and Marketplace Analytics  
**Database:** MySQL

## Problem Statement
Online marketplaces may generate high sales but still experience reduced profitability due to excessive discounts, product returns, logistics expenses, and payment gateway fees.

This project uses SQL analysis to identify these factors and provide recommendations to improve profitability.

## Project Objectives
- Calculate total sales revenue, cost, and profit.
- Analyse category-wise sales and profitability.
- Identify loss-making products.
- Evaluate discount usage and its impact on profit.
- Analyse payment method popularity and payment fees.
- Measure revenue and profit loss from returns.
- Identify high logistics-cost orders.
- Analyse major revenue leakage factors.
- Identify customers with high return rates.
- Provide business recommendations.

## Dataset Description
The project uses six CSV datasets:

1. Products
2. Orders
3. Discounts
4. Returns
5. Logistics Cost
6. Payment Fees

## Database Design
The database contains six relational tables connected using primary keys and foreign keys.

The Orders table acts as the main transaction table and connects with product, discount, return, logistics, and payment fee information.

## Data Validation
The following data quality checks were performed:
- Record count validation
- Duplicate ID checks
- NULL value checks
- Invalid quantity and selling price checks
- Negative cost and discount checks
- Negative logistics cost checks
- Foreign key validation
- Order status and payment method checks

## SQL Analysis – 15 Tasks
1. Revenue vs Profit Reality
2. Category-wise Sales & Profit
3. Loss-Making Products
4. Discount Usage Overview
5. Payment Method Popularity
6. Discount vs Profit Gap
7. Return Impact on Revenue
8. Return Reason Analysis
9. Logistics Cost Burden
10. Payment Fee Leakage
11. Revenue Leakage Breakdown
12. Product Profit Ranking
13. Category Margin Stability
14. High-Risk Customers
15. Executive Profitability Summary

## Key Business Insights
- The marketplace generates sales with positive overall product profit.
- Some products generate negative profit and require pricing or cost review.
- Discounts affect profit margins.
- Returns create revenue and profit leakage.
- Some orders have high logistics costs compared with their order value.
- Payment gateway fees create additional business costs.
- High-return customers and products require monitoring.

## Strategic Recommendations
- Review and reprice loss-making products.
- Control excessive discounts.
- Improve product quality and product descriptions.
- Reduce avoidable returns.
- Improve packaging and delivery operations.
- Monitor high logistics-cost orders.
- Review payment gateway charges.
- Monitor customers with unusually high return rates.
- Track revenue leakage through regular SQL reports.
- Focus marketing and inventory on high-profit products.

## Tools & Technologies
- MySQL
- MySQL Workbench
- SQL
- Relational Database Concepts
- Common Table Expressions (CTEs)
- Joins and Aggregate Functions
- Window Functions
- Data Validation and Business Analysis

## Conclusion
This project demonstrates how SQL can be used to analyse marketplace performance beyond basic sales reporting.

The analysis identifies the impact of discounts, returns, logistics costs, and payment fees on profitability. It also highlights loss-making products, category margin differences, and high-return customers.

The project shows that improving profitability requires not only increasing sales but also controlling revenue leakage and operational costs.

## Project Limitations
- The analysis is based on an available simulated marketplace dataset.
- Customer analysis is limited to the information available in the Orders table.
- Payment fees are calculated using the provided fee structure.
- Return and logistics analysis depends on available dataset records.
- Competitor analysis is outside the scope of the SQL dataset.
