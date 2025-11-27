# data-modeling-databricks
This repository provides a practical example of how to build a modern data warehouse in Databricks using the Medallion architecture. The Medallion design organizes data into three structured layers—Bronze, Silver, and Gold—to ensure scalability, reliability, and performance. By following this approach, raw data is ingested into the Bronze layer, refined and cleaned in the Silver layer, and transformed into business-ready datasets in the Gold layer.

In this project, you will learn how to build a complete e-commerce Data Warehouse using the Medallion architecture in Databricks, including:

- Bronze Layer: ingestion and storage of raw data

- Silver Layer: data cleaning, validation, and implementation of Slowly Changing Dimension (SCD) Type 2

- Gold Layer: dimensional modeling with a Star Schema
