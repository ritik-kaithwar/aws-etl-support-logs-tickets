# ETL Pipeline: Support Logs & Tickets Data on AWS

## Project Overview
This project demonstrates a complete **ETL (Extract, Transform, Load) pipeline** for processing support logs and ticket data using AWS services. The pipeline handles ingestion of raw data, transformation for quality and structure, and loading into a cloud data warehouse (Redshift Serverless). The project showcases skills in **data engineering, AWS cloud services, and Python-based data workflows**, making it suitable for real-world enterprise scenarios.

---

## Key Skills Demonstrated
- **Data Engineering:** ETL pipeline design, incremental ingestion, data transformation, schema management  
- **AWS Cloud:** S3, Redshift Serverless, Lambda, Glue  
- **Python & Data Tools:** pandas, pyarrow, boto3, psycopg2, SQLAlchemy  
- **Data Quality & Validation:** Schema checks, null handling, deduplication, data type conversions  
- **Automation:** Scripted ingestion and transformation, serverless architecture  

---

## Tech Stack
| Layer | Technology / Tools | Purpose |
|-------|------------------|---------|
| Ingestion | Python, boto3 | Upload raw logs & tickets from local system to AWS S3 |
| Transformation | AWS Glue (PySpark), Lambda, Python | Clean, parse, normalize, and transform data into structured format |
| Data Warehouse | Amazon Redshift Serverless | Store transformed data for analytics and reporting |
| Data Validation | pandas, pyarrow | Inspect and verify transformed data schema and quality |
| Workflow Automation | AWS Lambda, Python scripts | Incremental ETL execution and S3-triggered transformations |

---

## Pipeline Workflow

### Architecture Diagram
The following diagram illustrates the high-level architecture of the ETL pipeline, showing how raw support logs and tickets flow from ingestion to transformation and finally into Redshift Serverless for analytics:

![ETL Pipeline Architecture](/assets/etl_pipeline_architecture.PNG)

### Workflow Steps
1. **Raw Data Ingestion**  
   - Python scripts read support logs and ticket files from local storage.  
   - Data is uploaded to **S3 buckets** in a structured, date-wise folder hierarchy.  

2. **Data Transformation**  
   - **AWS Lambda & Glue jobs** parse raw log and ticket data.  
   - Transformations include:  
     - Parsing log lines with regex  
     - Converting data types (timestamps, integers, percentages)  
     - Dropping duplicates and null columns  
     - Normalizing categorical fields (e.g., priority levels)  
   - Transformed data is saved back to **S3 in Parquet format** for efficiency.  

3. **Load to Redshift Serverless**  
   - Python Lambda functions connect to **Redshift Serverless** using `psycopg2`.  
   - Data is loaded via **COPY commands** from S3 Parquet files to Redshift tables (`support_logs` and `support_tickets`).  

4. **Data Validation & Inspection**  
   - Pandas and PyArrow are used to inspect the schema, check data types, and verify row counts.  
   - Ensures the pipeline produces clean, accurate, and query-ready data for analytics.  

5. **Automation & Incremental Updates**  
   - Date tracker files are used to process **daily incremental data**.  
   - Entire ETL pipeline can be triggered automatically via S3 events or scheduled Lambda functions.  

---

## How to Use
1. **Configure environment variables** in `.env` (AWS keys, Redshift credentials, bucket names).  
2. **Upload raw data** from local files to S3 using the ingestion scripts.  
3. **Run transformation scripts** (Lambda or Glue) to clean and structure data.  
4. **Load data into Redshift** with the COPY commands via Lambda scripts.  
5. **Validate the transformed data** using the inspection notebooks.  

> **Note:** All sensitive data such as AWS keys, Redshift credentials, and licensed datasets should be replaced with placeholders in public repositories.

---

## Project Highlights
- Demonstrates **end-to-end ETL capabilities** from raw ingestion to warehouse loading.  
- Uses **AWS serverless services**, showing cloud engineering proficiency.  
- Handles **structured and semi-structured data**, showcasing Python scripting and data transformation skills.  
- Implements **automation and incremental processing**, highlighting real-world operational skills.  
- Clear separation of ingestion, transformation, load, and validation layers, showing **modular and maintainable code design**.  