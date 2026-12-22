# SQL-Data-Warehouse-Project
Building a modern SQL Data Warehouse using SQL Server, implementing Medallion Architecture (Bronze, Silver and Gold layers), ETL processes, data cleaning and dimensional modelling for analytics.
## Project Overview

This project focuses on building a SQL-based data warehouse by bringing data from CRM and ERP systems into one place. It covers data loading, cleaning, transformation and organizing data into a structure that can be used for business analysis and reporting.
## Project Structure

The project is divided into three main data layers:

- **Bronze:** Stores the raw data from source systems.
- **Silver:** Cleans and prepares the data.
- **Gold:** Organizes the processed data for analysis and reporting.
## Repository Structure

```text
sql-data-warehouse-project/
│
├── 00_setup/
│
├── 01_datasets/
│   ├── source_crm/
│   └── source_erp/
│
├── 02_docs/
│
├── 03_scripts/
│   ├── init_database.sql
│   ├── bronze/
│   ├── silver/
│   └── gold/
│
└── 04_tests/
```

## Project Requirements

- Import data from CRM and ERP source files.
- Clean and handle data quality issues.
- Combine data from different sources.
- Build Bronze, Silver and Gold layers.
- Create fact and dimension tables.
- Prepare data for reporting and analysis.
- Document the database structure and data flow.
