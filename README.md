# TFL Unified Live Data Platform

## Project Overview

This project demonstrates an end-to-end Azure Data Engineering solution built using Azure Data Factory and Azure Databricks.

The pipeline processes live TFL (Transport for London) line status data, performs transformations using PySpark, and generates operational KPIs related to service delays.

Example KPI Output:
- Total Lines: 11
- Delayed Lines: 1
- Good Service Lines: 10
- Delay Percentage: 9.09%

---

## Architecture

Source API → Azure Data Factory → Azure Data Lake → Azure Databricks → KPI Reporting Layer

---

## Technologies Used

- Azure Data Factory
- Azure Databricks
- PySpark
- Azure Data Lake Storage
- SQL
- GitHub

---

## Project Workflow

1. Extract live TFL line status data
2. Store raw data in Azure Data Lake
3. Transform and analyze data using Databricks notebooks
4. Generate KPI metrics for operational monitoring
5. Store curated results for reporting and analytics