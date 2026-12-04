# SQL Medallion Data Warehouse (MySQL)

An end-to-end **Data Warehouse & ETL pipeline** built in **MySQL** using the **Medallion Architecture (Bronze → Silver → Gold)**. It ingests raw CRM and ERP batch CSV datasets, cleans and standardizes records via a stored procedure, and exposes business-ready **Star Schema** analytical views.

---

## Architecture & Data Lineage

![Data Warehouse Architecture](docs/DWH_Project_Architecture.jpg)

![Data Lineage](docs/Data%20Lineage.jpg)

---

## Medallion Layers Implemented

| Layer | Purpose | Key SQL Techniques |
|---|---|---|
| **Bronze (`scripts/bronze/`)** | Raw ingestion of source CRM & ERP CSV files as-is | Table DDL (`db_tables_creation.sql`), bulk batch loading (`bnz_data_loading.sql`) |
| **Silver (`scripts/silver/`)** | Data cleaning, deduplication, standardization & validation | `LOAD_SILVER()` stored procedure, `ROW_NUMBER()` deduplication, `LEAD()` SCD Type-2 date derivation, `NULLIF()` safe division, date/string sanitization, pre & post-load QA checks |
| **Gold (`scripts/gold/`)** | Analytics-ready Star Schema views for BI & reporting | `GLD_DIM_CUSTOMERS`, `GLD_DIM_PRODUCTS`, `GLD_FACT_SALES` views with surrogate keys, `LEFT JOIN` preservation & FK null integrity checks |

---

## Repository Structure

```text
sql-data-warehouse-project/
├── datasets/
│   ├── source_crm/          # cust_info.csv, prd_info.csv, sales_details.csv
│   └── source_erp/          # CUST_AZ12.csv, LOC_A101.csv, PX_CAT_G1V2.csv
├── docs/
│   ├── DWH_Project_Architecture.jpg
│   ├── Data Lineage.jpg
│   └── data_catalog.md      # Column definitions & business rules
└── scripts/
    ├── bronze/              # Table schemas & raw data loading scripts
    ├── silver/              # Stored_Procedure.sql, table DDL & per-table QA checks
    └── gold/                # Star Schema views (gld_dim_customer, gld_dim_products, gld_fact_sales)
```

---

## Tech Stack

* **Database:** MySQL 8.0+
* **Core SQL:** Stored Procedures, Window Functions (`ROW_NUMBER`, `LEAD`), Subqueries, Views, Star Schema Modeling
* **Documentation & Diagrams:** Markdown Data Catalog (`docs/data_catalog.md`), Draw.io

---

## How to Run (Execution Order)

1. **Clone the repository**
   ```bash
   git clone [https://github.com/Kambam-M-S/sql-data-warehouse-project.git](https://github.com/Kambam-M-S/sql-data-warehouse-project.git)
   cd sql-data-warehouse-project
   ```
2. **Create database & Bronze tables**
   Run `scripts/bronze/db_tables_creation.sql` in MySQL Workbench or CLI.
3. **Load raw CRM & ERP CSV files into Bronze**
   Update local CSV paths in `scripts/bronze/bnz_data_loading.sql` and execute.
4. **Create Silver tables & run ETL Stored Procedure**
   * Run `scripts/silver/table_creation.sql`
   * Run `scripts/silver/Stored_Procedure.sql` (creates and executes `CALL LOAD_SILVER();`)
   * Optional: Run table-level `after_load_data_verification.sql` scripts inside `scripts/silver/*/` to audit data quality.
5. **Create Gold Star Schema Views**
   Run in order:
   * `scripts/gold/gld_dim_customer.sql`
   * `scripts/gold/gld_dim_products.sql`
   * `scripts/gold/gld_fact_sales.sql`

---

## Documentation

* Full schema definitions and business logic: [`docs/data_catalog.md`](docs/data_catalog.md)

## License

This project is licensed under the MIT License — see the [`LICENSE`](LICENSE) file for details.