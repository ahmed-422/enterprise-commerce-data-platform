# Commerce360 | Enterprise Data Engineering Platform

## Overview

An end-to-end data engineering platform that simulates
a real-world e-commerce business, integrating multiple
data sources into a centralised cloud data warehouse.

## Business Problem

Commerce360 operates multiple disconnected systems
for orders, customers, payments, inventory and
deliveries, resulting in inconsistent data and
manual reporting processes.

This project aims to automate data integration,
transformation, validation and business reporting.

## Planned Architecture

```mermaid
flowchart LR
    A[Data Sources] --> B[Python]
    B --> C[AWS S3]
    C --> D[Snowflake]
    D --> E[dbt]
    E --> F[Power BI]
    G[Airflow] -. Orchestration .-> B
    G -. Orchestration .-> D
    G -. Orchestration .-> E
```

## Planned Technology Stack

| Category | Technology |
|---|---|
| Programming | Python, SQL |
| Source Database | PostgreSQL |
| Data Lake | AWS S3 |
| Data Warehouse | Snowflake |
| Transformation | dbt |
| Orchestration | Apache Airflow |
| Streaming | Apache Kafka, Debezium |
| Containerisation | Docker |
| CI/CD | GitHub Actions |
| Data Quality | Pytest, dbt Tests |
| Visualisation | Power BI |
| Development | GitHub Codespaces |

## Engineering Objectives

- Batch and streaming data ingestion
- Full and incremental data loading
- Medallion Architecture
- Dimensional data modelling
- Slowly Changing Dimensions
- Change Data Capture
- Data quality and reconciliation
- Pipeline monitoring and recovery
- Automated testing and CI/CD
- Performance and cost optimisation

## Project Roadmap

- [x] Business requirements
- [x] Technical architecture
- [x] Development environment
- [ ] Operational database
- [ ] Synthetic data generation
- [ ] Python data ingestion
- [ ] AWS S3 data lake
- [ ] Snowflake data warehouse
- [ ] dbt transformations
- [ ] Dimensional modelling
- [ ] Airflow orchestration
- [ ] Data quality and monitoring
- [ ] Kafka and CDC
- [ ] CI/CD and deployment
- [ ] Business intelligence dashboards

## Documentation

- [Business Requirements](docs/business_requirements.md)
- [Technical Architecture](docs/architecture.md)

## Development Environment

The project is developed entirely using GitHub
Codespaces, without local software installations.

## Project Status

Currently under active development.

## Disclaimer

This is an educational portfolio project using
publicly available and synthetic data.
