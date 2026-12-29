# Azure Banking Lakehouse — End-to-End Data Engineering & CI/CD

An end-to-end banking analytics lakehouse built on **Azure Data Factory**, **ADLS Gen2**, and **Azure Databricks (Unity Catalog)** following the **Medallion Architecture** (`Bronze` → `Silver` → `Gold`), complete with data quality checks, automated reconciliation, PII governance, AI/BI dashboard, and passwordless GitHub Actions CI/CD.

---

## What This Project Does

1. **Multi-Source Ingestion (ADF → ADLS Gen2):** Ingests relational core-banking tables from Azure SQL Database and event-triggered flat files (Card / UPI) into ADLS Gen2 landing storage, with credentials managed through Azure Key Vault.
2. **Medallion Processing (Databricks / PySpark & Delta Lake):**
   * **Bronze (`01_nb_bronze_ingest`):** Raw ingestion into Delta tables with run tracking and sequential `run_id` logging.
   * **Silver (`02_nb_silver_transform`):** Schema standardization, cleansing, deduplication, quarantine handling, and configurable reject-threshold validation (`max_reject_pct`).
   * **Gold (`03_nb_gold_star`, `04_nb_gold_marts`):** Dimensional star schema (e.g., `dim_customer`) and reporting marts optimized for BI consumption.
   * **Reconciliation (`06_nb_reconciliation`):** Automated cross-layer count/integrity reconciliation logged to `governance.recon_log_table` and surfaced via `governance.v_recon_latest`, with an environment-driven `fail_on_error` toggle.
3. **Governance & Security (Unity Catalog):**
   * Centralized audit and rule tracking (`audit_table`, `dq_rules`, `recon_log_table`).
   * Column-level PII masking UDFs (`mask_pan`, `mask_email`, `mask_phone`, `mask_full_name`, `mask_sha256`) and row-level filtering (`filter_customer_by_city`).
   * Least-privilege service principal access across Unity Catalog objects and ADLS external locations.
4. **Analytics & Monitoring (Databricks AI/BI):** Published 2-page **`Banking Lakehouse - Executive & Ops`** dashboard tracking business KPIs alongside pipeline health and reconciliation status.
5. **Automated CI/CD (GitHub Actions):**
   * **ADF CI (`.github/workflows/adf-ci.yml`):** Validates all ADF JSON definitions and exports ARM templates on changes to `adf/` using `@microsoft/azure-data-factory-utilities` (Node.js 22).
   * **Databricks CI/CD (`.github/workflows/databricks-ci-cd.yml`):** Uses **Databricks Declarative Automation Bundles** (`databricks/databricks.yml`) and passwordless **Microsoft Entra ID OIDC** federation (zero stored PATs or client secrets) to validate and deploy `dev` and `prod` job definitions automatically on merge to `main`.

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Sources** | Azure SQL Database, Flat Files (Card / UPI) |
| **Orchestration & Ingestion** | Azure Data Factory (Event Triggers, Parameterized Pipelines) |
| **Storage & Table Format** | Azure Data Lake Storage Gen2 (ADLS Gen2), Delta Lake |
| **Compute & Transformation** | Azure Databricks, PySpark, Databricks SQL |
| **Governance & Security** | Unity Catalog, External Volumes, PII Masking & Row-Filter UDFs, Azure Key Vault |
| **BI & Reporting** | Databricks AI/BI Dashboards |
| **CI/CD & Identity** | GitHub Actions, Databricks Declarative Automation Bundles, Microsoft Entra ID Service Principal (OIDC) |

---

## Repository Structure

```text
azure-banking-lakehouse/
├── .github/workflows/
│   ├── adf-ci.yml                    # ADF validation & ARM template export
│   └── databricks-ci-cd.yml          # OIDC login + Databricks bundle validate & deploy
├── adf/                              # Azure Data Factory Git-backed JSON definitions
├── build/
│   └── package.json                  # ADF validation/export build dependencies
└── databricks/
    ├── databricks.yml                # Declarative Automation Bundle (dev & prod targets)
    └── notebooks/
        ├── 00_set_up.ipynb           # Unity Catalog, schemas & external volume setup
        ├── 00_nb_setup_tables_1.ipynb
        ├── 00_nb_common_2.ipynb      # Shared widgets, dynamic ADLS paths & audit logger
        ├── 01_nb_bronze_ingest.ipynb
        ├── 02_nb_silver_transform.ipynb
        ├── 03_nb_gold_star.ipynb
        ├── 04_nb_gold_marts.ipynb
        ├── 05_nb_uc_governance.ipynb
        └── 06_nb_reconciliation.ipynb
