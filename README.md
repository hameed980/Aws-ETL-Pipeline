#  Serverless AWS ETL Pipeline

A fully **serverless, event-driven ETL pipeline** built on AWS to process, transform, and analyze JSON data — without managing any servers.

---

##  Architecture
![AWS Serverless ETL Architecture](architecture.png)

**Pipeline Flow**

1. **Amazon S3 (Raw Zone)**  
   - Stores incoming JSON files  

2. **AWS Lambda (Transform Zone)**  
   - Triggered automatically on file upload  
   - Flattens JSON and converts to Parquet  

3. **Amazon S3 (Data Lake Zone)**  
   - Stores transformed Parquet data  

4. **AWS Glue Crawler**  
   - Scans Parquet data and builds Data Catalog  

5. **Amazon Athena (Analytics Zone)**  
   - Enables SQL querying directly on the data lake  

---

##  Why This Project is Useful

- **Scalable** – Automatically scales with incoming data volume  
- **Cost-Efficient** – Pay only for usage, no server maintenance  
- **Fast Analytics** – Data available for querying within seconds  
- **Flexible** – Easily adapt schema with Glue Crawler  
- **Reliable** – Event-driven, less prone to human error

---

##  Real-World Use Cases

- Central data lake for analytics teams  
- ETL pipelines for application logs  
- Automating e-commerce transaction data processing  
- Real-time dashboards and business KPIs

---

##  Tech Stack

- **Amazon S3** – Data lake (raw + transformed)  
- **AWS IAM Role** - For 
- **AWS Lambda** – ETL logic (Python)  
- **AWS Glue** – Schema discovery & Data Catalog  
- **Amazon Athena** – Serverless SQL analytics  

---

##  How It Works

1. Upload JSON data to S3 (Raw Zone)  
2. S3 triggers Lambda  
3. Lambda transforms data into Parquet  
4. Glue Crawler updates catalog  
5. Query data in Athena using SQL  

---

##  Example Query

```sql
SELECT customer_id, SUM(amount) AS total_spent
FROM transactions
GROUP BY customer_id
ORDER BY total_spent DESC;
