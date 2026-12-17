## Ojong Bessong

I design and build data-intensive systems, from real-time streaming pipelines to machine learning classifiers on medical imaging data. Strong emphasis on automated testing, reproducibility, and production-grade code.

This year I built eight systems: two at Boston University School of Medicine applying deep learning to lung cancer whole-slide images, and six data engineering projects covering streaming, orchestration, cloud infrastructure, and observability. 300+ automated tests across all repos.

BSc Computer Science & Engineering, DSTI Paris (Summa Cum Laude, December 2026). Pre-admitted to MSc Data Engineering for AI, March 2027.

---

### Research -- Boston University School of Medicine

**[WSI Processing Pipeline](https://github.com/OjongBessongNKONGHO/wsi-processing-pipeline)** -- End-to-end pipeline for gigapixel whole-slide pathology images on a GPU HPC cluster. Tissue segmentation, artifact removal, patch extraction, and deep learning feature embedding across three foundation models (CONCH v1.5, UNI v2, TITAN). Parameter validation against an encoder registry of 45 models before any computation runs. 33 tests, CI on every push.

**[VI-LUAD Classifier](https://github.com/OjongBessongNKONGHO/vi-luad-classifier)** -- Trained and evaluated attention-based deep learning classifiers (ABMIL) and MLP classifiers (TITAN) for lung adenocarcinoma histopathology on 562 NLST whole-slide images. 5-fold cross-validation with 5-seed ensembling (25 models per encoder per task), temperature calibration, patient-level aggregation. Best slide AUC: 0.978, best patient AUC: 0.944. External validation running on three independent cohorts.

*Previously Data Analyst at BU (Summer 2025), processing bulk RNA-seq genomic datasets in R on the same HPC cluster.*

### Data Engineering Projects

**[Spark Streaming Pipeline](https://github.com/OjongBessongNKONGHO/spark-streaming-pipeline)** -- Kafka, Spark Structured Streaming, Delta Lake on S3, dbt transformations, Airflow orchestration, Terraform provisioning. 56 tests.

**[Kafka Streaming Pipeline](https://github.com/OjongBessongNKONGHO/kafka-streaming-pipeline)** -- Real-time pipeline for 21 cities across 6 continents. Avro schema contracts, dead letter queue, data contract validation. 93 tests.

**[Weather API](https://github.com/OjongBessongNKONGHO/weather-api)** -- FastAPI, PostgreSQL, async SQLAlchemy 2.0, Prometheus + Grafana monitoring. [Live](https://weather-api-rvit.onrender.com/docs). 41 tests.

**[AWS Data Platform](https://github.com/OjongBessongNKONGHO/aws-data-platform)** -- 44 resources across 5 Terraform modules. VPC, RDS, encrypted S3, CloudWatch alerting. 16 tests.

**[DuckDB Analytics](https://github.com/OjongBessongNKONGHO/duckdb-analytics)** -- 14 OLAP queries, data quality validation, Parquet export. 37 tests.

**[Weather ETL Pipeline](https://github.com/OjongBessongNKONGHO/weather-etl-pipeline)** -- Hourly Airflow ETL pipeline collecting live weather data for 21 cities with a validation task between transform and load. Seven quality checks ensure bad data does not reach PostgreSQL. The foundation that feeds the Kafka, Spark, and DuckDB projects downstream. 37 tests.

---

### Stack

**ML/AI:** PyTorch, ABMIL, foundation model embeddings (CONCH, UNI, TITAN), cross-validation, model calibration, ensemble inference

**Data Engineering:** Kafka, Spark, Airflow, dbt, Delta Lake, DuckDB, PostgreSQL, FastAPI, SQLAlchemy

**Infrastructure:** AWS, Terraform, Docker, SGE/HPC, GitHub Actions CI, Prometheus, Grafana

**Certifications:** Azure Fundamentals (AZ-900) | [AWS Certified Cloud Practitioner](https://www.credly.com/badges/a82a5fc0-f89a-496c-b83a-f5ebeb532a5f) | AWS Academy Data Engineering | [Microsoft Office Specialist MO-200](https://www.credly.com/badges/b9476cb0-73d9-42b7-8a35-e5769e392052)
