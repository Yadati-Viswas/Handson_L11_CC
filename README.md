# Handson_L11_CC
# 📊 AWS Data Processing & SQL Analysis Project
📌 Overview

This project demonstrates an end-to-end data processing workflow using AWS services and SQL queries. The goal was to ingest data, store it in S3, process/catalog it, and execute SQL queries to extract insights.

All SQL query scripts and their corresponding outputs are included in the document.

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

# Screenshots

## 🪣 S3 Bucket

 
 
<img width="468" height="317" alt="image" src="https://github.com/user-attachments/assets/62c55bb1-a042-41a0-bdc9-8d6b6bbb4d08" />
 
<img width="468" height="280" alt="image" src="https://github.com/user-attachments/assets/8f88b688-dda0-4ac4-9f1a-1fef995a5c29" />

<img width="468" height="317" alt="image" src="https://github.com/user-attachments/assets/3bac52f4-b4fa-43e3-818a-3b0dd17951c2" />


## 🧬 Glue Crawler

<img width="468" height="284" alt="image" src="https://github.com/user-attachments/assets/9dfa253b-109b-43e3-83ca-b76d87cc1796" />


## 🔐 IAM Role

<img width="468" height="288" alt="image" src="https://github.com/user-attachments/assets/eba404de-4a72-4d0b-946b-82f318298884" />


## 📈 CloudWatch Logs

<img width="468" height="286" alt="image" src="https://github.com/user-attachments/assets/bb5eabdb-81b1-4bb1-810a-c83d890a24cb" />

## SQL Query Execution in AWS Athena

<img width="468" height="305" alt="image" src="https://github.com/user-attachments/assets/f5c0d55d-dc69-4ea9-ad92-8357459cfb4a" />

<img width="468" height="302" alt="image" src="https://github.com/user-attachments/assets/d954498a-ee4b-4a3e-a3f7-e08fdb16ab4a" />

<img width="468" height="310" alt="image" src="https://github.com/user-attachments/assets/3d60ed63-9040-4169-a64f-34ac75830eef" />

<img width="468" height="274" alt="image" src="https://github.com/user-attachments/assets/c04dbfc0-d932-48a8-b7c2-ed9a8bde51d1" />

<img width="468" height="317" alt="image" src="https://github.com/user-attachments/assets/e99cd995-f2ae-464f-8cc6-46170b607e9d" />

<img width="468" height="317" alt="image" src="https://github.com/user-attachments/assets/4d1351a3-9889-4287-8767-eab1e036a216" />

<img width="468" height="317" alt="image" src="https://github.com/user-attachments/assets/9ee3a088-629c-4212-beb2-5699b12f2394" />

<img width="468" height="317" alt="image" src="https://github.com/user-attachments/assets/146c2040-52f4-475b-b307-c7d65108351e" />

<img width="468" height="317" alt="image" src="https://github.com/user-attachments/assets/6d6bb8ac-3bd5-4c6f-a4ff-173320b1e003" />
 
<img width="468" height="317" alt="image" src="https://github.com/user-attachments/assets/b9a31a3f-576a-4f27-8bfc-93d752ffba3b" />



## ✅ Key Highlights

End-to-end AWS data pipeline setup
Automated schema detection using Glue
Secure role-based access via IAM
Query execution with exportable results
Monitoring via CloudWatch
