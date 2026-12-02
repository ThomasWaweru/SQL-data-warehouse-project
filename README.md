# SQL Data Warehouse Project

Building a modern data warehouse with SQL Server, including ETL processes, data modeling, and analytics.

---

## 📖 Project Overview

This project demonstrates a complete end-to-end **Data Warehouse** built with SQL Server, following the **Medallion Architecture** (Bronze → Silver → Gold).

It takes raw CRM & ERP data, cleans it, and transforms it into a clean Star Schema ready for reporting and analytics.

## 🏗️ Data Architecture

### Bronze Layer - Raw Data
Stores raw data exactly as it comes from source systems (CRM & ERP CSV files). No transformations, just `TRUNCATE + BULK INSERT`.

- `bronze.crm_cust_info`
- `bronze.crm_prd_info`
- `bronze.crm_sales_details`
- `bronze.erp_cust_az12`
- `bronze.erp_loc_a101`
- `bronze.erp_px_cat_g1v2`

### Silver Layer - Cleaned Data
Cleans, standardizes and deduplicates Bronze data.
- Removes duplicates
- Trims spaces
- Standardizes values: `M -> Male`, `S -> Single`, `DE -> Germany`, `US -> United States`
- Fixes invalid dates & recalculates `sales = quantity * price`
- Handles NULLs and future birthdates

### Gold Layer - Business-Ready Data
Star Schema views for analytics:

- **Dimensions:**
    - `gold.dim_customers`
    - `gold.dim_products`
- **Fact:**
    - `gold.fact_sales`

## 📁 Project Structure
