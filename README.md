# Data Warehouse and Analytics Project  

## Project Overview  
Welcome to the Data Warehouse and Analytics Project repository! :rocket:  
This project demonstrates a comprehensive data warehousing and analytics solution, from building a data warehouse to generating actionable insights.  
The objective of this project is to develop a modern data warehouse using SQL Server to organize sales data, providing insights into customer behavior, product performance, and sales trends.  
These insights empower stakeholders with key business metrics, enabling strategic decision-making.
Designed as a portfolio project highlights industry best practices in data engineering and analytics.

## Dataset

The project uses data from two source systems:  
- ERP (Enterprise Resource Planning): Contains business data related to sales, products, and other operational processes.
- CRM (Customer Relationship Management): Contains customer-related data and information about customer interactions.
The source datasets are provided in CSV format and are used as input for the ETL process.
The source datasets are included in the repository under the datasets/ directory.

## Tools & Technologies  
To run this project, the following tools and resources are required:  
- SQL Server: database engine used to create and manage the Data Warehouse.
- SQL Server Management Studio (SSMS): environment for executing SQL scripts and managing the database.
- CRM and ERP Datasets: source data extracted from CRM (Customer Relationship Management) and ERP (Enterprise Resource Planning) systems, used for loading and transforming data in the Data Warehouse.

## Project Steps
1. **Database and Schema Creation**
2. **Bronze Layer**: Table Creation and Data Loading. Import data from two source systems (ERP and CRM) provided as CSV files.
3. **Silver Layer**: Table Creation. 
4. **Data Cleaning and Quality Checks.** Cleaning and checking data quality issue.
5. **ETL Process Implementation (Stored Procedure)**. Implement a stored procedure to extract, transform, and load data from the Bronze Layer into the Silver Layer.
6. **Gold Layer**: View Creation and Data Transformation. Combining  both sources into a single, user-friendly data model designed for analytical queries.
7. **Documentation**: Provide clear documentation of the data model to support both business stakeholders and analytics teams.

## Project Files

- `datasets`
  - `source_crm` - folder with csv files of CRM databases
    - `cust_info`
    - `prd_info`
    - `sales_details`
  - `source_erp` - folder with csv files of ERP databases
    - `CUST_AZ12`
    - `LOC_A101`
    - `PX_CAT_G1V2`
- `docs` 
  - `data_catalog.md` - documents the structure of the final Gold Layer.
- `scripts`
  - `bronze`
    - `ddl_bronze.sql` - creation tables in the 'bronze' schema
    - `proc_load_bronze.sql` - stored procedure loads data into the 'bronze' schema from external CSV files.
  - `silver`
    - `ddl_silver.sql` - creation tables in the 'silver' schema
    - `proc_load_silver.sql` - stored procedure performs the ETL process to insert the 'silver" schema tables from the 'bronze' schema.
  - `gold`
    - `ddl_gold.sql` - creation views for the Gold layer in the data warehouse with final dimension and fact tables (Star Schema).
  - `init_database.sql` - creation database named 'DataWarehouse' and schemas: 'bronze', 'silver', and 'gold'.
-  `tests`
    - `quality_checks_silver.sql` - performs various quality checks for data consistency, accuracy, and standardization across the 'silver' schemas.
    - `quality_checks_gold.sql` - performs quality checks to validate the integrity, consistency, and accuracy of the Gold Layer.
- `README.md` - information about project and the structure of the repository.
- `LICENCE` - this project is licensed under the [MIT License](LICENSE). You are free to use, modify, and share this project with proper attribution.



