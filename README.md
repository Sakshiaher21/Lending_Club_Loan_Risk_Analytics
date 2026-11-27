# LendingClub Credit Risk & Loan Default Analysis

**An End-to-End Data Analytics Project | Microsoft Fabric | PySpark | SQL | Power BI**

## Project Overview

This project analyzes historical LendingClub loan data to understand borrower characteristics associated with higher loan default rates and examine the financial performance of the loan portfolio.

The objective is to identify historical risk patterns that could support better credit-risk assessment and help lenders make more informed decisions.

## Business Questions

- Which borrower segments show higher historical default rates?
- How does the debt-to-income ratio relate to default rates?
- How do FICO scores and credit grades vary across default categories?
- Do bankruptcy records and tax liens show patterns associated with higher default rates?
- How does the loan portfolio perform in terms of repayments and recoveries?

## Technology Stack

- **Microsoft Fabric:** Data Pipelines, Lakehouse, Warehouse
- **PySpark:** Data cleaning and transformation
- **SQL:** Data analysis and querying
- **Power BI:** Interactive dashboards and visualization
- **Direct Lake:** Semantic model connectivity

## Project Architecture

The project follows the Medallion Architecture:

1. **Bronze Layer:** Ingested the historical LendingClub CSV dataset and converted it into a Delta table.
2. **Silver Layer:** Cleaned and transformed the data using PySpark, including handling missing values, changing data types, and removing duplicates.
3. **Gold Layer:** Created a star schema consisting of one fact table and five dimension tables.

The final structured tables were used in the Warehouse and Power BI semantic model.

## Power BI Dashboard

The report contains three analytical pages:

### 1. Executive Summary
- Total loans and funded amount
- Average loan amount
- Total recoveries and principal received
- Loan status distribution
- Funding trends and credit grade analysis

### 2. Credit Risk Analysis
- Default rate by DTI category
- Default rate by FICO score band
- Default rate by bankruptcy history
- Default rate by tax liens
- Default rate across credit grades
- Borrower and credit-related risk indicators

### 3. Financial Performance & Recovery Analysis
- Funded amount and principal received
- Outstanding principal
- Recoveries across credit grades
- Financial performance by loan status
- Charged-off loans by geographical area

## Key Findings

- The High DTI category showed approximately 31% default rate, compared with 17% for the Low DTI category.
- Lower FICO score bands showed higher historical default rates.
- Borrowers with recorded bankruptcy history showed higher default rates.
- Higher numbers of recorded tax liens were associated with higher default rates.
- Lower credit grades, particularly F and G, showed higher default rates.

These findings represent historical associations and do not establish causation.

## Business Takeaways

The analysis highlights borrower characteristics that could be considered during credit-risk assessment.

Combining multiple risk indicators may help credit teams identify applications that deserve additional affordability and credit-history checks.

The project focuses on historical risk analysis, not predicting the default probability of new individual loan applications.

## Future Scope

- Develop a predictive credit-risk model.
- Explore application-level data for individual risk assessment.
- Extend the analysis with additional borrower and repayment indicators.

## Project Learning

This project strengthened my practical understanding of end-to-end data workflows, data transformation, dimensional modelling, and business-focused analytics using Microsoft Fabric and Power BI.

# Project Video- https://www.linkedin.com/feed/update/urn:li:activity:7532122291699367937/
