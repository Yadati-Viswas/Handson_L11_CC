# Handson_L11_CC
📊 AWS Data Processing & SQL Analysis Project
📌 Overview

This project demonstrates an end-to-end data processing workflow using AWS services and SQL queries. The goal was to ingest data, store it in S3, process/catalog it, and execute SQL queries to extract insights.

All SQL query scripts and their corresponding CSV outputs are included in this repository.

🧰 Tech Stack
AWS S3 – Data storage
AWS Glue (Crawler) – Data cataloging
AWS Athena / SQL Engine – Query execution
AWS IAM – Access management
AWS CloudWatch – Logging & monitoring

⚙️ Approach
1. Data Storage (S3)
Created an S3 bucket to store raw data files.
Uploaded dataset in structured format (CSV).
2. Data Cataloging (Glue Crawler)
Configured a Glue Crawler to scan the S3 bucket.
Automatically inferred schema and created metadata tables.
3. Access Control (IAM Role)
Created an IAM role with required permissions:
S3 access
Glue execution
Athena query execution
CloudWatch logging
4. Query Execution
Used SQL queries to analyze the dataset.
Queries were executed using Athena (or equivalent SQL engine).
Results were exported as CSV files.
5. Monitoring (CloudWatch)
Logs were monitored using CloudWatch to ensure:
Successful query execution
Debugging failures (if any)
🧾 SQL Queries & Results
All SQL queries are available in the /sql folder.
Corresponding outputs (CSV format) are available in the /results folder.

Each query was designed to:

Extract meaningful insights
Perform aggregations and filtering
Validate data consistency

### Screenshots

# 🪣 S3 Bucket

 
 
 
<img width="468" height="609" alt="image" src="https://github.com/user-attachments/assets/38650f30-1fc4-409c-a0b6-d8c750a64ff4" />
<img width="468" height="317" alt="image" src="https://github.com/user-attachments/assets/3bac52f4-b4fa-43e3-818a-3b0dd17951c2" />


# 🧬 Glue Crawler

<img width="468" height="284" alt="image" src="https://github.com/user-attachments/assets/9dfa253b-109b-43e3-83ca-b76d87cc1796" />


# 🔐 IAM Role

<img width="468" height="288" alt="image" src="https://github.com/user-attachments/assets/eba404de-4a72-4d0b-946b-82f318298884" />


# 📈 CloudWatch Logs

<img width="468" height="286" alt="image" src="https://github.com/user-attachments/assets/bb5eabdb-81b1-4bb1-810a-c83d890a24cb" />

# SQL Query Execution in AWS Athena
 
 
<img width="468" height="627" alt="image" src="https://github.com/user-attachments/assets/1a311b54-ca9b-435f-b425-a849718e9592" />

 
 
<img width="468" height="605" alt="image" src="https://github.com/user-attachments/assets/bf9ff29a-0c9c-42de-aa78-20484044b1c5" />

<img width="468" height="317" alt="image" src="https://github.com/user-attachments/assets/2458e792-c91a-49df-ac6f-5e5040596ca8" />


<img width="468" height="317" alt="image" src="https://github.com/user-attachments/assets/97ed9343-daf7-498c-85d0-319db1f18146" />

<img width="468" height="317" alt="image" src="https://github.com/user-attachments/assets/8a384e0f-38fd-462b-be4a-6c7ff462447a" />


✅ Key Highlights
End-to-end AWS data pipeline setup
Automated schema detection using Glue
Secure role-based access via IAM
Query execution with exportable results
Monitoring via CloudWatch
