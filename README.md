# AdventureWorks End-to-End Data Engineering Project

Developed an end-to-end Data Engineering solution using Microsoft Azure Databricks and Azure Data Lake Storage Gen2 (ADLS Gen2) to process and analyze AdventureWorks retail and sales data.

Implemented the Medallion Architecture (Bronze, Silver, and Gold) to build a structured and scalable data processing pipeline.

- **Bronze Layer:** Ingested raw AdventureWorks datasets, including Sales, Returns, Customers, Products, Categories, Subcategories, Territories, and Calendar data, into ADLS Gen2.
- **Silver Layer:** Used PySpark to perform data cleaning, handle missing values, remove duplicates, convert data types, validate records, and standardize datasets.
- **Gold Layer:** Created business-ready analytical datasets, including Gold Sales, Customers, Products, Calendar, Territories, Returns, and KPI Summary tables.
- **Data Storage:** Used Delta Lake format for reliable and efficient data storage.
- **Data Governance:** Configured Azure Databricks Unity Catalog with managed identity and external locations for secure access to ADLS Gen2.

Developed business metrics such as Total Revenue, Total Cost, Gross Profit, Total Returned Quantity, and Estimated Return Value.

Connected the Gold layer to Power BI Desktop to develop interactive dashboards and visualize business performance.

**Technologies Used:** Azure Databricks, ADLS Gen2, PySpark, Delta Lake, Unity Catalog, Azure Managed Identity, and Power BI.
