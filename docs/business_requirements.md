# Commerce360 - Business Requirements

## 1. Business Overview

Commerce360 is a fictional e-commerce company that
sells products through an online platform.

The company operates multiple systems for managing
customers, orders, payments, inventory and deliveries.

## 2. Problem Statement

- Data is scattered across multiple source systems.
- Business reporting requires manual effort.
- Duplicate and missing records affect data quality.
- Payment and order records are sometimes inconsistent.
- Business stakeholders lack timely insights.

## 3. Project Objective

Build a centralised, scalable and reliable data
platform to automate data ingestion, transformation,
validation and business reporting.

## 4. Functional Requirements

- FR-01: Ingest data from PostgreSQL, APIs and files.
- FR-02: Store raw data in a cloud data lake.
- FR-03: Support full and incremental data loading.
- FR-04: Clean and transform source data.
- FR-05: Implement dimensional data modelling.
- FR-06: Automate pipelines using Apache Airflow.
- FR-07: Validate and reconcile business data.
- FR-08: Provide business intelligence dashboards.
- FR-09: Monitor pipeline failures and send alerts.
- FR-10: Support change data capture and streaming.

## 5. Non-Functional Requirements

- NFR-01: Support testing with 1 million records per day.
- NFR-02: Execute batch pipelines every hour.
- NFR-03: Maintain reporting freshness within 2 hours.
- NFR-04: Target a 99% pipeline success rate.
- NFR-05: Implement secure access controls.
- NFR-06: Support safe pipeline reprocessing.
- NFR-07: Maintain modular and reusable code.
- NFR-08: Implement automated testing and CI/CD.

## 6. Business KPIs

- Total revenue
- Total orders
- Average order value
- Payment success rate
- Customer retention rate
- Order cancellation rate
- On-time delivery rate
- Inventory stock levels

## 7. Project Scope

### Phase 1 - Core Platform

Batch ingestion, cloud storage, data warehousing,
transformation, orchestration and reporting.

### Phase 2 - Advanced Platform

Real-time streaming, CDC, distributed processing
and performance optimisation.

## 8. Assumptions

- Historical data will come from public datasets.
- New operational transactions will be synthetic.
- Performance targets will be measured during testing.
- The platform is designed for educational purposes.