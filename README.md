# Task 1

### What can be considered "Big Data"?
   - Big Data = data that is too large, too fast, or too complex for traditional systems to handle efficiently

**Real-world examples**

📱 Social media (Instagram, TikTok, X)

🛒 E-commerce (Amazon transactions)

🏦 Banking fraud detection systems

🚗 GPS + ride-sharing apps (Uber, Bolt)

🎥 Streaming platforms (Netflix recommendations)

🏥 Healthcare records and medical imaging


### What is OLTP?

- OLTP stands for Online Transaction Processing,OLTP systems are built to run daily operations quickly, safely, and reliably

- An OLTP system is used when you need to:
   - Insert data quickly
   - Update data frequently
   - Retrieve single or small sets of records
   - Ensure data is always accurate and consistent

### What is OLAP?

- OLAP stands for Online Analytical Processing. It refers to systems designed for analyzing large amounts of data to find trends, patterns, and insights.
- OLAP systems are built for understanding data, not just storing it

- OLAP systems are used when you want to:
  - Read large datasets
  - Run complex queries
  - Analyze historical data
  - Create reports and dashboards

**OLTP vs OLAP (difference)**

| Feature    | OLTP                      | OLAP                     |
| ---------- | ------------------------- | ------------------------ |
| Purpose    | Transactions              | Analysis                 |
| Data type  | Current data              | Historical data          |
| Operations | Insert/Update/Delete      | Read & Analyze           |
| Speed      | Very fast (small queries) | Slower (complex queries) |
| Example    | Banking system            | Data warehouse           |



### What is ACID? 
 - ACID ensures your data is safe, consistent, and never corrupted—even in complex systems

### ACID Properties Table
| Letter | Property    | Meaning                                               | Simple Example                                           |
| ------ | ----------- | ----------------------------------------------------- | -------------------------------------------------------- |
| **A**  | Atomicity   | Transaction happens fully or not at all               | Money transfer: debit + credit both succeed or both fail |
| **C**  | Consistency | Data must always follow rules and stay valid          | You cannot withdraw more money than available balance    |
| **I**  | Isolation   | Multiple transactions don’t interfere with each other | Two users booking the last seat → only one succeeds      |
| **D**  | Durability  | Once saved, data is permanent even after crash        | Payment confirmation stays even if system crashes        |

### Real-world example
- Banking system:
  - Transfer money
  - Book transactions
  - ATM withdrawals

- All use ACID to prevent errors like:
  - Lost money
  - Duplicate transactions
  - Corrupted data


### What are Data Warehouses? How do they work?
- A Data Warehouse is a system that stores large amounts of structured, cleaned, and organized data so it can be used for reporting, analytics, and decision-making. A data warehouse is a central place where a company stores historical data for analysis.
- Data Sources → ETL/ELT → Data Warehouse → BI Tools / Analytics
  
### What are Data Lakes? How do they work?
- A Data Lake is a storage system where you can store huge amounts of data in its raw form, without needing to structure or clean it first. A data lake is a big storage place for all types of raw data.
- Data Sources → Data Lake Storage → Processing (Spark/ETL) → Analytics / ML / BI

### What are Data Lakehouses?
- A Data Lakehouse is a modern data architecture that combines the best features of a Data Lake and a Data Warehouse., A lakehouse lets you store raw data like a data lake, but also query it with warehouse-level reliability and performance.
  
### What are Delta Lakes?
- Delta Lake turns a messy data lake into a clean, reliable, and query-friendly system. a layer that adds database features (like ACID transactions) to a data lake
- Delta Lake is a reliable storage layer that adds ACID, versioning, and structure to data lakes

  
- What is Apache Spark?
  - What problem did it solve?
    
  - How does it work? What is the architecture behind the scenes?
    
  - Why did it become popular?
    
- What is PySpark? Why do we tend to use that?
  

- What is Databricks?
  - What problems did it solve?
  - How does it work?
  - Why has it become popular?
  - What are it's key features?

- Where to sign up for Databricks
- Show how to ingest data
- Show how to create a notebook
