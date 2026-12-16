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
  - `source_crm`
    - `cust_info`
    - `prd_info`
    - `sales_details`
  - `source_erp`
    - `CUST_AZ12`
    - `LOC_A101`
    - `PX_CAT_G1V2`
- `docs`
  - `data_catalog.md`
- `scripts`
  - `bronze`
    - `ddl_bronze.sql`
    - `proc_load_bronze.sql`
  - `silver`
    - `ddl_silver.sql`
    - `proc_load_silver.sql`
  - `gold`
    - `ddl_gold.sql`
  - `init_database.sql` 
-  `tests`
  - `quality_checks_silver.sql`
  - `quality_checks_gold.sql`
- `README.md` - project overview, objectives, findings, and structure.
- `LICENCE` - list of Python libraries which have been used.


## License
This project is licensed under the [MIT License](LICENSE). You are free to use, modify, and share this project with proper attribution.

