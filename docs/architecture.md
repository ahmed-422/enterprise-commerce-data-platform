# Commerce360 - Technical Architecture

## 1. Architecture Overview

Commerce360 uses a cloud-based ELT architecture
to integrate operational data from multiple sources
into a centralised data warehouse.

The platform follows Medallion Architecture concepts
with Bronze, Silver and Gold data layers.

## 2. Architecture Diagram

```mermaid
flowchart TD
    A[PostgreSQL] --> D[Python Ingestion]
    B[REST APIs] --> D
    C[CSV and JSON Files] --> D
    D --> E[AWS S3 - Bronze]
    E --> F[Snowflake Raw Schema]
    F --> G[dbt - Silver Layer]
    G --> H[dbt - Gold Layer]
    H --> I[Power BI]
    J[Apache Airflow] -. Orchestrates .-> D
    J -. Orchestrates .-> F
    J -. Orchestrates .-> G
    J -. Orchestrates .-> H
```

## 3. Technology Stack

| Component | Technology |
|---|---|
| Operational Database | PostgreSQL |
| Programming | Python and SQL |
| Data Ingestion | Python and REST APIs |
| Data Lake | AWS S3 |
| Data Warehouse | Snowflake |
| Transformation | dbt |
| Orchestration | Apache Airflow |
| Containerisation | Docker |
| Version Control | Git and GitHub |
| CI/CD | GitHub Actions |
| Data Quality | dbt Tests and Pytest |
| Business Intelligence | Power BI |
| Development | GitHub Codespaces |

## 4. Data Architecture

### Bronze Layer

- Preserve raw source data.
- Store ingestion timestamps and source metadata.
- Support historical reprocessing.
- Use JSON, CSV and Parquet where appropriate.

### Silver Layer

- Remove duplicate records.
- Standardise column names and data types.
- Handle missing and invalid values.
- Validate business rules.
- Integrate data from multiple sources.

### Gold Layer

- Implement dimensional data models.
- Create fact and dimension tables.
- Build business-specific data marts.
- Provide reporting-ready datasets.

## 5. Data Ingestion Strategy

- Initial full data loads.
- Incremental extraction using watermarks.
- API pagination and retry mechanisms.
- Date-based partitioning.
- Idempotent pipeline execution.

## 6. Data Modelling Strategy

- Kimball dimensional modelling.
- Star schema.
- Fact and dimension tables.
- Surrogate keys.
- Slowly Changing Dimensions Type 1 and Type 2.

## 7. Data Quality Strategy

- Primary key uniqueness checks.
- Null value checks.
- Referential integrity checks.
- Source-to-target reconciliation.
- Data freshness checks.
- Invalid record quarantine.

## 8. Security and Governance

- Role-based access control.
- AWS IAM permissions.
- Environment variables and secure secrets.
- Least privilege access.
- Data lineage and documentation.
- No credentials stored in GitHub source code.

## 9. Monitoring and Recovery

- Pipeline execution logging.
- Failure notifications.
- Automated retries.
- Historical backfills.
- Audit tables.
- Root cause analysis.

## 10. Future Enhancements

- Apache Kafka for streaming.
- Debezium for Change Data Capture.
- PySpark for distributed processing.
- Azure Databricks and Delta Lake.
- Terraform for infrastructure automation.

## 11. Architecture Constraints

- Development is entirely browser-based.
- GitHub Codespaces is used for development,
  not permanent production hosting.
- Cloud costs must be monitored.
- Public and synthetic datasets will be used.
- Architecture components will be implemented
  incrementally.
