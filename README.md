<div align="center">

<h1>📚 Data Warehousing for an Online Learning Platform</h1>

<p>
<b>Cloud data warehouse project for an online learning platform using Apache Airflow, PySpark, AWS S3, Snowflake, Snowpipe, SQL analytics, and data visualizations.</b>
</p>

<p>
<img src="https://img.shields.io/badge/Apache%20Airflow-Orchestration-blue">
<img src="https://img.shields.io/badge/PySpark-Data%20Processing-orange">
<img src="https://img.shields.io/badge/AWS%20S3-Cloud%20Storage-green">
<img src="https://img.shields.io/badge/Snowflake-Data%20Warehouse-29B5E8">
<img src="https://img.shields.io/badge/Snowpipe-Auto%20Ingest-purple">
<img src="https://img.shields.io/badge/SQL-Analytics-red">
</p>

</div>

---

## 📌 Project Overview

This project builds a data warehouse for an online learning platform to analyze course enrollments, student progress, instructor performance, course ratings, and monthly enrollment trends.

The pipeline cleans raw CSV datasets using **PySpark**, orchestrates the workflow with **Apache Airflow**, uploads cleaned files to **Amazon S3**, ingests the files into **Snowflake** using **Snowpipe**, and runs analytical SQL queries on a star-schema warehouse model.

---

## 🎯 Objectives

- Build a data warehouse for online learning analytics
- Clean raw course, enrollment, instructor, and skill datasets
- Use PySpark for scalable data transformation
- Orchestrate ETL tasks with Apache Airflow
- Upload cleaned datasets to Amazon S3
- Ingest S3 files into Snowflake using Snowpipe
- Design fact and dimension tables
- Analyze student progress, course completion, and instructor performance
- Generate charts and visual reports

---

## 🏗️ Architecture Diagram

<p align="center">
<img src="architectures/Architecture-Diagram.png" alt="Architecture Diagram" width="900"/>
</p>

---

## 🧱 Schema Design

<p align="center">
<img src="architectures/Schema-Design.png" alt="Schema Design" width="900"/>
</p>

---

## 📊 Visualization Preview

### Bar Chart

<p align="center">
<img src="visualizations/bar.png" alt="Bar Chart" width="900"/>
</p>

### Line Chart

<p align="center">
<img src="visualizations/line.png" alt="Line Chart" width="900"/>
</p>

### Pie Chart

<p align="center">
<img src="visualizations/pie.png" alt="Pie Chart" width="900"/>
</p>

---

## 🔄 Pipeline Workflow

```text
Raw CSV Datasets
        │
        ▼
PySpark Data Cleaning
        │
        ▼
Cleaned CSV Datasets
        │
        ▼
Apache Airflow DAG
        │
        ▼
Amazon S3 Bucket
        │
        ▼
Snowflake External Stage
        │
        ▼
Snowpipe Auto Ingestion
        │
        ▼
Snowflake Data Warehouse
        │
        ▼
SQL Analytics + Visualizations
```

---

## 📁 Project Structure

```text
Data-Warehousing-for-an-Online-Learning-Platform/
│
├── airflow-logs/
│   └── process_data.log
│
├── architectures/
│   ├── Architecture-Diagram.png
│   └── Schema-Design.png
│
├── cleaned-datasets/
│   ├── courses.csv
│   ├── enrollments.csv
│   ├── instructors.csv
│   └── skills.csv
│
├── cleaning-test-notebooks/
│   ├── data-cleaning-test.ipynb
│   └── faker.ipynb
│
├── planing-&-steps/
│   └── project_pdflan.xlsx
│
├── python-scripts/
│   ├── data_pipeline.py
│   └── data_processing.py
│
├── raw-datasets/
│   ├── raw_courses.csv
│   ├── raw_enrollments.csv
│   ├── raw_instructors.csv
│   └── raw_skills.csv
│
├── sql-queries/
│   ├── learning-platform-tables-creation.sql
│   └── learning-platform-data-ingestion&analysis.sql
│
├── visualizations/
│   ├── bar.png
│   ├── charts.pdf
│   ├── line.png
│   └── pie.png
│
├── requirements.txt
├── README.md
├── LICENSE
└── .gitignore
```

---

## 🧩 Data Warehouse Model

The warehouse follows a star-schema style design.

### Dimension Tables

| Table | Purpose |
|---|---|
| `Dim_Courses` | Stores course details such as platform, category, level, price, duration, and certificate type |
| `Dim_Instructors` | Stores instructor information such as name, institution, experience, and email |
| `Dim_Skills` | Stores skills associated with courses |

### Fact Table

| Table | Purpose |
|---|---|
| `Fact_Enrollments` | Stores enrollment records, student details, completion status, ratings, and reviews |

---

## 🧾 Dataset Files

### Raw Datasets

```text
raw-datasets/
```

| File | Description |
|---|---|
| `raw_courses.csv` | Raw course records |
| `raw_enrollments.csv` | Raw enrollment records |
| `raw_instructors.csv` | Raw instructor records |
| `raw_skills.csv` | Raw course-skill mapping records |

### Cleaned Datasets

```text
cleaned-datasets/
```

| File | Description |
|---|---|
| `courses.csv` | Cleaned course dimension data |
| `enrollments.csv` | Cleaned fact enrollment data |
| `instructors.csv` | Cleaned instructor dimension data |
| `skills.csv` | Cleaned skills data |

---

## ⚙️ Airflow DAG

Main DAG file:

```text
python-scripts/data_pipeline.py
```

The DAG name is:

```text
learning_platform_etl
```

### DAG Tasks

```text
process_data
      │
      ├── upload_courses.csv
      ├── upload_enrollments.csv
      ├── upload_instructors.csv
      └── upload_skills.csv
```

The pipeline first processes raw data, then uploads cleaned files to the configured S3 bucket.

---

## 🔥 PySpark Data Processing

Main processing file:

```text
python-scripts/data_processing.py
```

The PySpark script performs:

- Raw CSV loading
- Missing certificate type handling
- Category normalization to lowercase
- Price conversion to float
- Rating missing value imputation
- Completed status missing value handling
- Enrollment date conversion
- Cleaned CSV export
- Upload of cleaned files to S3

---

## ❄️ Snowflake Setup

SQL scripts are stored in:

```text
sql-queries/
```

### 1. Table Creation

```text
learning-platform-tables-creation.sql
```

Creates:

- Database
- Schema
- `Dim_Courses`
- `Dim_Instructors`
- `Dim_Skills`
- `Fact_Enrollments`

### 2. Data Ingestion and Analytics

```text
learning-platform-data-ingestion&analysis.sql
```

Creates/configures:

- S3 storage integration
- Snowflake external stage
- Snowpipe ingestion pipes
- Data validation queries
- Student progress analytics
- Course completion analytics
- Instructor performance analytics
- Monthly enrollment trend analysis

---

## 📈 SQL Analytics

The project includes analytical SQL queries for:

### Student Progress

Tracks:

- Total courses enrolled
- Total courses completed
- Completion rate percentage
- Average rating given by student

### Course Enrollment and Completion

Tracks:

- Total enrollments per course
- Completed students per course
- Course completion percentage

### Instructor Performance

Tracks:

- Total students taught
- Total courses taught
- Average course rating
- Instructor experience

### Monthly Enrollment Trends

Tracks:

- Monthly enrollment count
- Enrollment growth over time

---

## 🚀 How to Run

### 1. Clone the repository

```bash
git clone https://github.com/CodeByMan/Data-Warehousing-for-an-Online-Learning-Platform.git
cd Data-Warehousing-for-an-Online-Learning-Platform
```

---

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate on Windows:

```bash
venv\Scripts\activate
```

Activate on macOS/Linux:

```bash
source venv/bin/activate
```

---

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

---

### 4. Configure AWS credentials

Configure AWS CLI or Airflow AWS connection:

```text
aws_default
```

The pipeline uses this Airflow connection for S3 upload.

---

### 5. Update S3 bucket name

Update the bucket name in:

```text
python-scripts/data_pipeline.py
python-scripts/data_processing.py
```

Current bucket variable:

```python
S3_BUCKET = "learning-platform-cleaned-data"
```

Replace it with your own bucket:

```python
S3_BUCKET = "<S3_BUCKET_NAME>"
```

---

### 6. Run data processing manually

```bash
python python-scripts/data_processing.py
```

---

### 7. Run Airflow DAG

Copy DAG and helper script to your Airflow DAGs folder if needed:

```bash
cp python-scripts/data_pipeline.py ~/airflow/dags/
cp python-scripts/data_processing.py ~/airflow/dags/
```

Start Airflow and trigger:

```text
learning_platform_etl
```

---

### 8. Configure Snowflake

Run SQL scripts in order:

```text
sql-queries/learning-platform-tables-creation.sql
sql-queries/learning-platform-data-ingestion&analysis.sql
```

Update placeholders:

```text
<your-arn>
s3://your-bucket-name/
```

---

## ⚠️ Important Before GitHub Push

Review and sanitize these files:

```text
python-scripts/data_pipeline.py
python-scripts/data_processing.py
sql-queries/learning-platform-data-ingestion&analysis.sql
airflow-logs/process_data.log
```

Replace real values with placeholders:

```text
<S3_BUCKET_NAME>
<IAM_ROLE_ARN>
<AWS_REGION>
<SNOWFLAKE_ACCOUNT>
<SNOWFLAKE_USER>
<SNOWFLAKE_PASSWORD>
```

Also consider renaming:

```text
planing-&-steps/
```

to:

```text
planning-and-steps/
```

for cleaner GitHub folder naming.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Pipeline scripting |
| PySpark | Data cleaning and transformation |
| Apache Airflow | ETL orchestration |
| Amazon S3 | Cloud storage for cleaned datasets |
| Boto3 | AWS SDK for Python |
| Snowflake | Data warehouse |
| Snowpipe | Auto-ingestion from S3 |
| SQL | Data modeling and analytics |
| Jupyter Notebook | Cleaning tests and data generation |
| CSV | Raw and cleaned datasets |
| PDF / PNG | Charts and visual reporting |

---

## 📌 Key Learning Outcomes

- Data warehouse design for learning analytics
- Star-schema modeling
- PySpark-based data cleaning
- Airflow DAG orchestration
- AWS S3 integration
- Snowflake external stages
- Snowpipe auto-ingestion
- SQL-based warehouse analytics
- Student and instructor performance analysis
- Portfolio-ready cloud data engineering workflow

---

## 👤 Author

**Muhammad Ali Nawaz**  
Cloud Data Engineer

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---

<p align="center">
<b>⭐ If you found this project useful, consider giving it a star!</b>
</p>
