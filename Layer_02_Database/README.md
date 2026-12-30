# Layer 02: Database Design (Schema `core`) & Data Ingestion (SSIS)

## 1. Objectives
* Transform cleaned raw data from Python into a normalized relational database schema in SQL Server (`credit_risk_dwh`, schema `core`).
* Enforce referential integrity (Foreign Keys) via a **1:1 relationship** across 5 business tables linked by the primary key `id`.
* Automate the ETL data ingestion pipeline of **1,345,349 rows per table** using an SSIS package (`02_Load_Core_Cleaned.dtsx`).

---

## 2. Database Architecture (ER Diagram – 1:1 Relationship)

![Entity-Relationship Diagram (ERD) of the core schema](https://raw.githubusercontent.com/ThanhVanLe0605/credit-risk-scorecard/images/Layer_02_database/Figure_01.png)
*Figure 1: Entity-Relationship Diagram (ERD) of the `core` schema (1:1 relationship).*

| No. | Table Name (`core`) | Business Role | Key Columns | Key & Relationship |
| :-: | :--- | :--- | :--- | :--- |
| 1 | `loan_applications` | Loan application & borrower info | `id`, `emp_length`, `addr_state`, `annual_inc`, `loan_amnt`, `purpose`, `home_ownership` | **PK:** `id` (Parent table) |
| 2 | `credit_bureau_checks` | Credit history & FICO score | `id`, `verification_status`, `fico_range_low`, `fico_range_high`, `delinq_2yrs`, `pub_rec`, `inq_last_6mnths`, `earliest_cr_line`, `total_acc`, `open_acc`, `mort_acc`, `dti`, `revol_bal`, `revol_util` | **PK/FK:** `id` → `loan_applications` (1:1) |
| 3 | `loan_approvals` | Underwriting & approval details | `id`, `grade`, `sub_grade`, `funded_amnt`, `term`, `int_rate`, `installment` | **PK/FK:** `id` → `credit_bureau_checks` (1:1) |
| 4 | `loan_disbursements` | Disbursement details | `id`, `issue_d` | **PK/FK:** `id` → `loan_approvals` (1:1) |
| 5 | `loan_performances` | Loan status & repayment performance | `id`, `loan_status`, `out_prncp`, `total_rec_prncp`, `last_pymnt_d`, `recoveries`, `collection_recovery_fee` | **PK/FK:** `id` → `loan_disbursements` (1:1) |

---

## 3. Implementation Workflow (SSIS Pipeline)

### Step 1: Create the `core` Schema and 5 Database Tables
* Initialize the `core` schema within the `credit_risk_dwh` database on SQL Server (`DESKTOP-QA9OPRB\MCPRESS`).
* Execute DDL scripts to create the 5 tables sequentially according to foreign key dependencies:
  `loan_applications` → `credit_bureau_checks` → `loan_approvals` → `loan_disbursements` → `loan_performances`.

### Step 2: Create a New SSIS Package
* Reopen the `CreditRisk_SSIS` project in Visual Studio and create a new package named **`02_Load_Core_Cleaned.dtsx`** inside the `SSIS Packages` folder (kept separate from `01_Load_Staging_Raw.dtsx`).

![SSIS Packages structure after creating 02_Load_Core_Cleaned.dtsx](https://raw.githubusercontent.com/ThanhVanLe0605/credit-risk-scorecard/images/Layer_02_database/Figure_02.jpg)
*Figure 2: SSIS Packages structure after creating `02_Load_Core_Cleaned.dtsx`.*

### Step 3: Configure SQL Server Connection (OLE DB Connection)
* Configure the `OLE DB Connection Manager` to point to server `DESKTOP-QA9OPRB\MCPRESS`, database `credit_risk_dwh` (using *Windows Authentication*).
* Verify the connection status displays **`Test connection succeeded`**.

![OLE DB connection to SQL Server](https://raw.githubusercontent.com/ThanhVanLe0605/credit-risk-scorecard/images/Layer_02_database/Figure_03.jpg)
*Figure 3: OLE DB connection to SQL Server.*

### Step 4: Configure Connections to the 5 Cleaned Data Files
* Create 5 `Flat File Connection Managers` corresponding to the 5 `.csv` files exported from the Python cleaning pipeline: `FF_01_loan_applications`, `FF_02_credit_bureau_checks`, `FF_03_loan_approvals`, `FF_04_loan_disbursements`, and `FF_05_loan_performances`.
* Align the code page (**Code page `1252`**), adjust column widths (e.g., `addr_state` set to length `2`), and enable **`Retain null values`**.

![List of 6 Connection Managers](https://raw.githubusercontent.com/ThanhVanLe0605/credit-risk-scorecard/images/Layer_02_database/Figure_04.jpg)
*Figure 4: List of 6 Connection Managers (1 SQL Server + 5 Flat Files).*

### Step 5: Map Data Inside Each Data Flow Task
* Inside each `Data Flow Task`, connect **`Flat File Source`** → **`OLE DB Destination`** (using **`Fast Load`** mode, keeping `NULL` values, and setting `AlwaysUseDefaultCodePage = True`) and map all source columns accurately to their destination columns.

![Sample data flow structure inside DF_01_loan_applications](https://raw.githubusercontent.com/ThanhVanLe0605/credit-risk-scorecard/images/Layer_02_database/Figure_05.jpg)
*Figure 5: Sample data flow structure inside `DF_01_loan_applications`.*

### Step 6: Package into a Sequence Container & Execute
* Arrange the 5 `Data Flow Tasks` sequentially (`DF_01` → `DF_05`) to ensure parent tables are populated before child tables.
* Group all 5 tasks inside a single **`Sequence Container`** to execute the entire pipeline in one run (`Execute Container`).

![Complete pipeline packaged inside the Sequence Container](https://raw.githubusercontent.com/ThanhVanLe0605/credit-risk-scorecard/images/Layer_02_database/Figure_06.jpg)
*Figure 6: Complete pipeline packaged inside the `Sequence Container`.*

---

## 4. Verification Results on SQL Server
After successfully executing the `Sequence Container`, run a `COUNT(*)` query across all 5 tables in the `core` schema to reconcile record counts. All 5 tables match exactly **1,345,349 rows**, confirming zero data loss and intact 1:1 foreign key integrity.

![Row count reconciliation across the 5 tables in the core schema](https://raw.githubusercontent.com/ThanhVanLe0605/credit-risk-scorecard/images/Layer_02_database/Figure_07.jpg)
*Figure 7: Row count reconciliation across the 5 tables in the `core` schema.*

| Table (`core`) | Row Count | Status |
| :--- | :---: | :---: |
| `core.loan_applications` | **1,345,349** | Success |
| `core.credit_bureau_checks` | **1,345,349** | Success |
| `core.loan_approvals` | **1,345,349** | Success |
| `core.loan_disbursements` | **1,345,349** | Success |
| `core.loan_performances` | **1,345,349** | Success |
