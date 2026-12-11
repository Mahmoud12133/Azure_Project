# CareSync Health Network — Metadata-Driven Data Platform

An end-to-end, metadata-driven data platform built on Azure and Databricks for a multi-hospital healthcare network. The system ingests relational data from an internal hospital PostgreSQL database alongside recurring CSV drops from external partners, then processes everything through a Bronze–Silver–Gold medallion architecture on Databricks.

Instead of maintaining separate pipelines for every table, a single parameterized Azure Data Factory pipeline drives all ingestion using a SQL control table, with automated run auditing and email notifications.

---

## Case Study

### Problem
Multi-hospital healthcare networks receive clinical and operational data from both internal databases and external partner file feeds. Hardcoding individual ETL pipelines for each source makes onboarding slow, creates repetitive maintenance work, and makes it difficult to track failures across runs.

### Approach
We built a metadata-driven framework that separates pipeline orchestration from table-level logic:

* **Single-Pipeline Ingestion:** One reusable Azure Data Factory (ADF) pipeline reads source connection details, load types (`full-reload`, `append`, or `watermark-based merge`), and target paths from an Azure SQL control schema (`ctrl`). Adding a new table or partner CSV feed only requires inserting a row into `ctrl.table_config`.
* **Generic Medallion Processing:** Landed files move through modular PySpark and Delta Lake notebooks on Databricks (`Landing -> Bronze -> Silver -> Gold`), supported by a generated calendar dimension table.
* **Auditing and Alerting:** Every pipeline step logs execution metrics to `ctrl.audit_log`. When a run finishes—whether it succeeds or fails—an Azure Logic App sends a status email with a dynamic subject line and an HTML summary table.
* **Credential-Less Security:** All storage and service connections rely on Unity Catalog storage credentials, Azure Managed Identities, and Azure Key Vault, keeping secrets out of pipeline definitions and notebooks.

---

## Architecture

![CareSync End-to-End Architecture](assets/architecture.png)

Data moves from source systems through ingestion, transformation, and BI/AI consumption, with orchestration, governance, and CI/CD wrapped around the pipeline:

| Component | Tools Used | Responsibility |
| :--- | :--- | :--- |
| **Sources** | PostgreSQL, ADLS Gen2 (CSV) | Internal hospital relational tables and external partner file drops. |
| **Ingestion & Orchestration** | Azure Data Factory, Azure SQL Database | Metadata-driven ingestion and pipeline control (`table_config`, `watermark`, `audit_log`). |
| **Transformation & Storage** | Databricks, PySpark, Delta Lake | Bronze (raw), Silver (cleaned/merged), and Gold (dimensional reporting) layers. |
| **Governance & Alerting** | Unity Catalog, Azure Key Vault, Logic Apps | Managed-identity access control, secret management, and HTML email notifications. |
| **CI/CD** | GitHub | Feature-branch and pull-request workflows for both ADF and Databricks Repos. |
| **Consumption** | Databricks AI/BI Dashboards, Genie Agents, Genie ONE | Multi-page operational dashboards and natural-language querying over Gold tables. |

---

## Key Features

* **Metadata-driven ingestion:** One ADF pipeline handles both JDBC (PostgreSQL) and file-based (CSV) sources dynamically from SQL control table entries.
* **Full and incremental loads:** Generic notebooks support full reloads, appends, and watermark-based merges without table-specific code changes.
* **Bronze–Silver–Gold medallion layout:** Raw, standardized, and curated reporting layers stored in Delta Lake, paired with a supporting calendar dimension.
* **Run-level auditing and email reporting:** Stage-by-stage logging into SQL with automated HTML status tables sent via Azure Logic Apps on success or failure.
* **No stored credentials:** Unity Catalog storage credentials and managed identities are used throughout; no account keys or passwords appear in any pipeline JSON.
* **Multiple reporting surfaces:** Feeds a multi-page Databricks dashboard, a scoped Genie Agent, and a workspace-wide Genie ONE natural-language interface from the same Gold tables.

---

## Repository Structure

```text
├── 01_Sources Data/                  # PostgreSQL DDL/seed scripts & initial/incremental partner CSV drops
├── 02_Metadata Table Queries/        # DDL & seed scripts for ctrl schema (table_config, watermark, audit_log)
├── 03_Gold STTM/                     # Source-to-Target Mapping workbook used to design Gold notebooks
├── 04_Azure Data Factory Repository/ # Git-integrated ADF pipelines, datasets, linked services & publish configs
└── 05_Databricks_Repository/         # Databricks notebooks (Landing-to-Bronze, Bronze-to-Silver, Calendar, Gold)
