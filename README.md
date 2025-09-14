#  Serverless AWS ETL Pipeline

A fully **serverless, event-driven ETL pipeline** built on :contentReference[oaicite:0]{index=0} (AWS) to process, transform, and analyze JSON data — without managing any servers.

---

##  Architecture

![AWS Serverless ETL Architecture](architecture.png)

**Pipeline Flow**

1. **:contentReference[oaicite:1]{index=1} (Raw Zone)**  
   - Stores incoming JSON files  

2. **:contentReference[oaicite:2]{index=2} (Transform Zone)**  
   - Triggered automatically on file upload  
   - Flattens JSON and converts it to Parquet format  

3. **:contentReference[oaicite:3]{index=3} (Data Lake Zone)**  
   - Stores transformed Parquet data  

4. **:contentReference[oaicite:4]{index=4} Crawler**  
   - Scans Parquet data and builds the Data Catalog  

5. **:contentReference[oaicite:5]{index=5} (Analytics Zone)**  
   - Enables SQL querying directly on the data lake  

---

##  Why This Project is Useful

-  **Scalable** – Automatically scales with incoming data volume  
-  **Cost-Efficient** – Pay only for usage, no server maintenance  
-  **Fast Analytics** – Data available for querying within seconds  
-  **Flexible** – Easily adapt schema with Glue Crawler  
-  **Reliable** – Event-driven, less prone to human error  

---

##  Real-World Use Cases

- Centralized data lake for analytics teams  
- ETL pipelines for application or system logs  
- Automating e-commerce transaction data processing  
- Real-time dashboards and business KPI tracking  

---

##  Tech Stack

- **:contentReference[oaicite:6]{index=6}** – Data lake (Raw + Transformed)  
- **:contentReference[oaicite:7]{index=7}** – Roles and permissions  
- **:contentReference[oaicite:8]{index=8}** – ETL logic (Python)  
- **:contentReference[oaicite:9]{index=9}** – Schema discovery & Data Catalog  
- **:contentReference[oaicite:10]{index=10}** – Serverless SQL analytics  

---

##  How It Works

1. Upload JSON data to S3 (Raw Zone)  
2. S3 triggers Lambda automatically  
3. Lambda flattens JSON and writes Parquet to S3 (Data Lake Zone)  
4. Glue Crawler updates the catalog schema  
5. Athena queries the data using standard SQL  

---

##  Example SQL Query

```sql
SELECT customer_id, SUM(amount) AS total_spent
FROM transactions
GROUP BY customer_id
ORDER BY total_spent DESC;
