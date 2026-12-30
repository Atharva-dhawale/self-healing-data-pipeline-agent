

# System Architecture

## 1. Overview

The system consists of an ETL pipeline, monitoring and validation module, AI diagnostic agent and GitHub integration.

## 2. Workflow

```text
Public Dataset
      |
      v
Data Extraction
      |
      v
Data Transformation
      |
      v
Data Loading (DuckDB)
      |
      v
Data Validation (Pandera)
      |
      v
Failure Detection
      |
      v
Structured Evidence Collection
      |
      v
AI Diagnostic Agent
      |
      v
Ranked Diagnosis + Suggested Fix
      |
      v
GitHub Pull Request
      |
      v
Human Review and Approval
```

## 3. Main Components

1. **Data Source:** Public datasets such as NYC TLC trip records.
2. **ETL Pipeline:** Extracts, transforms and loads data.
3. **Validation Module:** Checks schema, null values, types and duplicates.
4. **Fault Injector:** Creates controlled pipeline failures.
5. **Evidence Collector:** Captures schema differences and data profiles.
6. **Diagnostic Agent:** Analyses evidence and ranks possible causes.
7. **GitHub Integration:** Publishes proposed fixes as pull requests.
8. **Human Review:** Reviews and tests fixes before approval.

## 4. Safety

The agent will never automatically modify production pipelines or merge its own pull requests. All proposed fixes require human review and sandbox testing.

## 5. Expected Result

A system that detects pipeline failures, explains their likely causes and provides evidence-backed remediation proposals.

