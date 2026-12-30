
# Layer 01: Raw Data Ingestion Pipeline (ELT) Using SSIS and SQL Server

## Table of Contents
- [1. Phase Objectives](#1-phase-objectives)
- [2. Database Design Decisions (SQL Server)](#2-database-design-decisions-sql-server)
  - [2.1. Three-Layer Schema Architecture (`stg`, `core`, and `dwh`)](#21-three-layer-schema-architecture-stg-core-and-dwh)
  - [2.2. Flexible Staging Table Strategy (`stg.raw_lending_club`)](#22-flexible-staging-table-strategy-stgraw_lending_club)
  - [2.3. Excluding Non-Analytical Columns (`url`, `desc`)](#23-excluding-non-analytical-columns-url-desc)
  - [2.4. Adding Audit Columns for Data Lineage](#24-adding-audit-columns-for-data-lineage)
- [3. Technical Analysis and Implementation in SSIS](#3-technical-analysis-and-implementation-in-ssis)
  - [3.1. Checking File Encoding via PowerShell Before Configuration](#31-checking-file-encoding-via-powershell-before-configuration)
  - [3.2. Configuring Flat File Connection and Handling Row Delimiters](#32-configuring-flat-file-connection-and-handling-row-delimiters)
  - [3.3. Synchronizing Metadata Between SSIS and SQL Server](#33-synchronizing-metadata-between-ssis-and-sql-server)
  - [3.4. Preserving NULL Values from the Source](#34-preserving-null-values-from-the-source)
  - [3.5. Standardizing Data Flow and Creating Audit Columns](#35-standardizing-data-flow-and-creating-audit-columns)
  - [3.6. Optimizing Write Performance in SQL Server](#36-optimizing-write-performance-in-sql-server)
- [4. Results and Data Reconciliation](#4-results-and-data-reconciliation)
  - [4.1. Pipeline Execution](#41-pipeline-execution)
  - [4.2. Reconciliation in SQL Server (SSMS)](#42-reconciliation-in-sql-server-ssms)
  - [4.3. Sample Data Verification](#43-sample-data-verification)

---

## 1. Phase Objectives
This phase focuses on safely, accurately, and traceably ingesting raw Lending Club data (over 2.26 million rows) from a CSV file into a SQL Server staging area. Instead of cleaning data during ingestion (which easily causes pipeline failures), the pipeline follows an **ELT approach**: load the raw data intact into the staging layer first, then perform in-depth transformations in subsequent steps.

---

## 2. Database Design Decisions (SQL Server)

### 2.1. Three-Layer Schema Architecture (`stg`, `core`, and `dwh`)
In the `credit_risk_dwh` database, data is organized into three isolated schemas reflecting the end-to-end data lifecycle:
* **`stg` (Staging Layer):** Stores raw, temporary landing data ingested directly from source CSV files with minimal constraints.
* **`core` (Core / Normalized Layer):** Stores cleaned, validated, and normalized relational tables (5 tables with 1:1 foreign key integrity) populated in **Layer 02**.
* **`dwh` (Data Warehouse / Analytics Layer):** Stores analytics-ready structures (fact/dimension tables or marts) optimized for BI reporting and credit risk scorecard modeling.

This separation isolates raw ingestion issues in `stg` and ensures downstream `core` and `dwh` layers remain reliable.

### 2.2. Flexible Staging Table Strategy (`stg.raw_lending_club`)
The staging table is designed as a single table with no primary keys, foreign keys, or `CHECK` constraints. All columns use the `VARCHAR` data type grouped by width (`50`, `255`, `1000`, `MAX`) while retaining the original column names from the CSV file.

> **Reason:** During raw ingestion, the top priority is preventing pipeline failures caused by data type mismatches or character overflows. Keeping raw data as strings also makes it easier to cross-check against the source file when anomalies are detected during data cleaning.

### 2.3. Excluding Non-Analytical Columns (`url`, `desc`)
The `url` and `desc` columns do not provide quantitative value for credit risk scoring models, yet they contain long text strings and special characters that easily cause truncation errors or column misalignment in SSIS. Therefore, I intentionally excluded these two columns when loading into the staging table.

### 2.4. Adding Audit Columns for Data Lineage
Additional metadata columns—`LoadDate` (ingestion timestamp) and `SourceFile` (source file name)—are included to track load history, detect duplicate loads, and trace data origins when scaling to multiple source files over time.

---

## 3. Technical Analysis and Implementation in SSIS

### 3.1. Checking File Encoding via PowerShell Before Configuration
Instead of guessing the encoding in SSIS, I used a PowerShell command to read the first 4 bytes of the CSV file. The hex output returned `69 64 2C 6D` (corresponding to `"id,m"`), confirming that the file uses **UTF-8 without BOM**.

<p align="center">
  <img src="https://raw.githubusercontent.com/ThanhVanLe0605/credit-risk-scorecard/images/ssis/Figure04.jpg" alt="Figure 1" width="750"><br>
  <em>Figure 1. Checking CSV file encoding (UTF-8 without BOM) using PowerShell.</em>
</p>

### 3.2. Configuring Flat File Connection and Handling Row Delimiters
Based on the encoding check, I set the **Code page** to `65001 (UTF-8)` and defined the **Text qualifier** as double quotes (`"`) to prevent commas inside text strings from splitting columns incorrectly.

<p align="center">
  <img src="https://raw.githubusercontent.com/ThanhVanLe0605/credit-risk-scorecard/images/ssis/Figure06.jpg" alt="Figure 2" width="750"><br>
  <em>Figure 2. Configuring Flat File Connection Manager (Code page 65001, Text qualifier).</em>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/ThanhVanLe0605/credit-risk-scorecard/images/ssis/Figure07.jpg" alt="Figure 3" width="750"><br>
  <em>Figure 3. Previewing the data structure.</em>
</p>

### 3.3. Synchronizing Metadata Between SSIS and SQL Server
In the **Advanced** tab of the source connection, column data types are configured as `string [DT_STR]` with widths matching the `stg.raw_lending_club` table definition to avoid data type conflicts and truncation warnings during execution.

<p align="center">
  <img src="https://raw.githubusercontent.com/ThanhVanLe0605/credit-risk-scorecard/images/ssis/Figure08.jpg" alt="Figure 4" width="750"><br>
  <em>Figure 4. Synchronizing data types (DT_STR) and column widths with the staging table.</em>
</p>

### 3.4. Preserving NULL Values from the Source
In **Flat File Source**, I enabled the *"Retain null values from the source as null values in the data flow"* option. This clearly distinguishes true missing values (`NULL`) from empty strings (`""`), which is critical for handling missing values in downstream Credit Risk modeling.

<p align="center">
  <img src="https://raw.githubusercontent.com/ThanhVanLe0605/credit-risk-scorecard/images/ssis/Figure18.jpg" alt="Figure 5" width="750"><br>
  <em>Figure 5. Enabling "Retain null values" in Flat File Source to preserve missing data.</em>
</p>

### 3.5. Standardizing Data Flow and Creating Audit Columns
I used **Data Conversion** to ensure input columns strictly comply with the UTF-8 string standard (`Code page 65001`) before reaching the destination. Next, I used **Derived Column** to automatically generate the `LoadDate` value with the `GETDATE()` function and assign the source file name `"data.csv"`.

<p align="center">
  <img src="https://raw.githubusercontent.com/ThanhVanLe0605/credit-risk-scorecard/images/ssis/Figure19.jpg" alt="Figure 6" width="750"><br>
  <em>Figure 6. Standardizing input data via Data Conversion (excluding url and desc columns).</em>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/ThanhVanLe0605/credit-risk-scorecard/images/ssis/Figure20.jpg" alt="Figure 7" width="750"><br>
  <em>Figure 7. Creating audit columns (LoadDate, SourceFile) using Derived Column.</em>
</p>

### 3.6. Optimizing Write Performance in SQL Server
With over 2.26 million rows, row-by-row insertion is very slow. In **ADO.NET Destination**, I enabled **"Use Bulk Insert when possible"** to load data in batches and optimize ingestion performance.

<p align="center">
  <img src="https://raw.githubusercontent.com/ThanhVanLe0605/credit-risk-scorecard/images/ssis/Figure21.jpg" alt="Figure 8" width="750"><br>
  <em>Figure 8. Configuring the stg.raw_lending_club destination table and enabling Bulk Insert mode.</em>
</p>

---

## 4. Results and Data Reconciliation

### 4.1. Pipeline Execution
The entire Data Flow (`DF_Load_raw_lending_club`) executed successfully with zero errors or rejected rows, transferring all **2,260,701 rows** from **Flat File Source** through the transformation steps to **ADO.NET Destination**.

<p align="center">
  <img src="https://raw.githubusercontent.com/ThanhVanLe0605/credit-risk-scorecard/images/ssis/Figure23.jpg" alt="Figure 9" width="850"><br>
  <em>Figure 9. Successful Data Flow execution results (2,260,701 rows loaded).</em>
</p>

### 4.2. Reconciliation in SQL Server (SSMS)
Running `SELECT COUNT(*) FROM stg.raw_lending_club` directly in SSMS returned exactly **2,260,701 rows**, matching the exact row count reported by SSIS.

<p align="center">
  <img src="https://raw.githubusercontent.com/ThanhVanLe0605/credit-risk-scorecard/images/ssis/Figure24.jpg" alt="Figure 10" width="600"><br>
  <em>Figure 10. Row count reconciliation in SQL Server (SELECT COUNT(*)).</em>
</p>

### 4.3. Sample Data Verification
Querying the top 1,000 rows confirms that columns are properly aligned, numeric/text values remain in their original format, and missing values are accurately stored as `NULL`.

<p align="center">
  <img src="https://raw.githubusercontent.com/ThanhVanLe0605/credit-risk-scorecard/images/ssis/Figure25.jpg" alt="Figure 11" width="850"><br>
  <em>Figure 11. Verifying the first 1,000 rows in the stg.raw_lending_club table.</em>
</p>
