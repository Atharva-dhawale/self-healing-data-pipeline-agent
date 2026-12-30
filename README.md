

# Self-Healing Data Pipeline Agent

**An Evidence-Grounded Diagnostic Agent for Automated Fault Detection and Remediation Proposals**

## Problem Statement

ETL pipelines frequently fail because of schema drift, missing values, incorrect data types, late-arriving data and duplicate records.

Data engineers often investigate logs, identify root causes and manually modify pipeline code. This consumes time and delays downstream data availability.

Our project aims to build an AI-powered agent that detects pipeline failures, analyses structured evidence, identifies likely causes and proposes corrective code changes through GitHub pull requests.

## Why This Project?

- Reduce manual debugging.
- Improve data pipeline reliability.
- Detect data-quality issues.
- Provide evidence-based diagnosis.
- Suggest fixes with human approval.

## Technology Stack

- Python
- Apache Airflow
- DuckDB
- Pandera
- Large Language Model (LLM)
- Git and GitHub API
- Docker Compose

## Existing Solutions

Monte Carlo, Bigeye and IBM Instana operate in related observability and incident-investigation areas.

Our project focuses on structured diagnostic evidence, ranked fault identification, human-approved GitHub pull requests and measurable sandbox repair success.

## Objectives

1. Build an ETL pipeline.
2. Detect five or more failure types.
3. Collect structured diagnostic evidence.
4. Develop an AI diagnostic agent.
5. Generate remediation proposals.
6. Evaluate diagnosis accuracy and repair success.

## Safety

The agent will never automatically modify production pipelines. All proposed fixes require human review and sandbox testing.

## Project Details

- Project ID: MP-01.3
- Domains: Agentic AI, Data Engineering, MLOps
- Team size: 3 members
- Status: Planning


