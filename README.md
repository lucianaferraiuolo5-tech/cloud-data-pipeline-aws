# Cloud Data Pipeline (AWS + Python)

This project implements an automated data pipeline that ingests financial data, processes it, and uploads it to AWS S3.

# Technologies
- Python
- AWS S3
- boto3
- yfinance
- Task Scheduler (Windows)

# Features
- Fetches stock market data using APIs
- Processes and structures the data into CSV format
- Automatically uploads data to AWS S3
- Scheduled to run daily without manual intervention

# How it works
1. Data is fetched using Python
2. Data is processed and saved locally
3. The script uploads the file to AWS S3
4. A scheduled task runs the pipeline automatically

# Security
AWS credentials are managed using environment variables (.env) and are not exposed in the repository.

#  Future Improvements
- Add orchestration with Airflow or Prefect
- Integrate a data warehouse (Redshift / BigQuery)
- Add logging and monitoring

# Author
Luciana Ferraiuolo
