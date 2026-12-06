# Aster Retail - Enterprise ELT Platform

## 1. Project Overview

An enterprise data engineering platform built using
AWS S3, Snowflake and GitHub.

The platform ingests data from multiple source systems,
transforms it into business-ready datasets and validates
data quality through a reusable quality framework.

## 2. Architecture

- AWS S3: Cloud object storage
- Snowflake: Data warehouse
- Snowpipe: Automated file ingestion
- Snowpipe Streaming: Low-latency ingestion
- Streams: Change data capture
- Tasks: Pipeline automation
- Task Graphs: Workflow orchestration
- Dynamic Tables: Managed transformations
- Data Guardian: Data quality platform
- GitHub Actions: CI/CD

## 3. Data Layers

- RAW
- STAGING
- CURATED
- QUALITY
- AUDIT

## 4. Development Environments

- DEV
- TEST
- PROD

## 5. Project Objectives

- Automated ELT pipelines
- Incremental data processing
- Data quality monitoring
- Pipeline observability
- Secure access management
- Automated deployment