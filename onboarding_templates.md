# Customer Onboarding Template Package — AI Financial Insights Platform

This document provides a **comprehensive, production-ready onboarding toolkit** for customers integrating with the AI Financial Insights Platform. These templates ensure smooth onboarding, accelerate mapping and validation, and maintain compliance throughout the process.

---

## Onboarding Process Overview

```text
+---------------------------------------------------------------------------------+
|                        ONBOARDING WORKFLOW (4 PHASES)                           |
+---------------------------------------------------------------------------------+
|                                                                                 |
|  Phase 1: DISCOVERY & PRE-ONBOARDING (Week 1)                                  |
|  +-- System Discovery Questionnaire                                            |
|  +-- Data Source Inventory                                                     |
|  +-- Security & Compliance Acknowledgment                                      |
|  +-- Customer Onboarding Checklist (Master Tracker)                            |
|                                                                                 |
|  Phase 2: DATA MAPPING & VALIDATION (Week 2-3)                                 |
|  +-- Chart of Accounts (COA) Template                                          |
|  +-- General Ledger (GL) Extract Template                                      |
|  +-- P&L, Budget, Inventory Mapping Templates                                  |
|  +-- Data Dictionary & Field Mapping                                           |
|  +-- Schema Compliance Report (Auto-Generated)                                 |
|  +-- Data Quality Report (Auto-Generated)                                      |
|                                                                                 |
|  Phase 3: CONFIGURATION & TESTING (Week 3-4)                                   |
|  +-- Connection Configuration                                                  |
|  +-- Role & Access Matrix                                                      |
|  +-- KPI & Visualization Mapping                                               |
|  +-- Integration Test Plan                                                     |
|  +-- Dashboard Layout Approval                                                 |
|                                                                                 |
|  Phase 4: GO-LIVE & HANDOVER (Week 4-5)                                        |
|  +-- Customer Handover Document                                                |
|  +-- Training & User Guide                                                     |
|  +-- Feedback & Improvement Form                                               |
|  +-- Scheduled Refresh & Monitoring Setup                                      |
|                                                                                 |
+---------------------------------------------------------------------------------+
```

---

## PHASE 1: DISCOVERY & PRE-ONBOARDING

### **Template 1: Customer Onboarding Checklist (Master Tracker)**

**Purpose:** Master checklist to track all onboarding steps and ensure nothing is missed.

**Owner:** Both (Customer + Our Team)

**Format:** Excel / Google Sheet with Status Tracking

**Template Structure:**

| Step # | Phase | Task Description | Owner | Status | Due Date | Completion Date | Notes |
|--------|-------|------------------|-------|--------|----------|-----------------|-------|
| 1.1 | Discovery | Complete System Discovery Questionnaire | Customer | Not Started | 2024-01-05 | | |
| 1.2 | Discovery | Provide Data Source Inventory | Customer | Not Started | 2024-01-05 | | |
| 1.3 | Discovery | Sign Security & Compliance Acknowledgment | Customer | Not Started | 2024-01-08 | | |
| 1.4 | Discovery | Kickoff Meeting & Walkthrough | Both | Not Started | 2024-01-10 | | |
| 2.1 | Mapping | Upload Chart of Accounts (COA) | Customer | Pending | 2024-01-12 | | |
| 2.2 | Mapping | Upload Sample GL Extract (1 month) | Customer | Pending | 2024-01-12 | | |
| 2.3 | Mapping | Review Auto-Mapping Suggestions | Both | Pending | 2024-01-15 | | |
| 2.4 | Mapping | Confirm Field Mappings | Customer | Pending | 2024-01-17 | | |
| 2.5 | Mapping | Review Data Quality Report | Both | Pending | 2024-01-18 | | |
| 3.1 | Config | Configure Connector Credentials | Customer | Pending | 2024-01-20 | | |
| 3.2 | Config | Define User Roles & Permissions | Customer | Pending | 2024-01-22 | | |
| 3.3 | Config | Select KPIs & Dashboard Widgets | Customer | Pending | 2024-01-24 | | |
| 3.4 | Config | Run Integration Tests | Both | Pending | 2024-01-26 | | |
| 4.1 | Go-Live | Approve Dashboard Preview | Customer | Pending | 2024-01-29 | | |
| 4.2 | Go-Live | Schedule Automated Refresh | Both | Pending | 2024-01-30 | | |
| 4.3 | Go-Live | User Training Session | Our Team | Pending | 2024-01-31 | | |
| 4.4 | Go-Live | Go-Live Sign-Off | Customer | Pending | 2024-02-02 | | |

**Status Values:** Not Started | In Progress | Blocked | Completed | Skipped

---

### **Template 2: System Discovery Questionnaire**

**Purpose:** Capture high-level system and architecture information to plan integration strategy.

**Owner:** Customer

**Format:** Word / Google Form / PDF

**Example Questions:**

```text
===============================================================================
                      SYSTEM DISCOVERY QUESTIONNAIRE
===============================================================================

SECTION A: COMPANY INFORMATION
-------------------------------------------------------------------------------
1. Company Name: _____________________________________________________________
2. Industry: _________________________________________________________________
3. Fiscal Year End: __________________________________________________________
4. Primary Currency: _________________________________________________________
5. Number of Legal Entities: _________________________________________________
6. Number of Users (Estimated): ______________________________________________

SECTION B: ERP & FINANCE SYSTEMS
-------------------------------------------------------------------------------
7. Primary ERP System:
   [ ] SAP (Version: ________)    [ ] Oracle Financials (Version: ________)
   [ ] NetSuite                   [ ] Microsoft Dynamics (Version: ________)
   [ ] QuickBooks                 [ ] Sage Intacct
   [ ] Custom/Other: _________________________________________________________

8. Additional Finance Systems in Use:
   [ ] Salesforce CRM             [ ] Workday HCM
   [ ] Anaplan (Planning)         [ ] Adaptive Insights
   [ ] Excel-based systems        [ ] Other: _____________________________________

9. Database Type (if applicable):
   [ ] PostgreSQL   [ ] MySQL   [ ] SQL Server   [ ] Oracle DB   [ ] SAP HANA
   [ ] Other: _________________________________________________________________

10. Current Data Extraction Method:
    [ ] Manual CSV/Excel exports
    [ ] Scheduled batch jobs (SFTP)
    [ ] Direct database connection
    [ ] API integration
    [ ] Don't know / Need guidance

SECTION C: DATA LANDSCAPE
-------------------------------------------------------------------------------
11. Chart of Accounts (COA) Structure:
    - Number of GL Accounts: _________________________________________________
    - Number of Levels in Hierarchy: _________________________________________
    - Custom Fields/Dimensions: ______________________________________________

12. Historical Data Availability:
    - How many years of historical data? _____________________________________
    - Data completeness: [ ] Complete  [ ] Partial  [ ] Unknown

13. Data Refresh Frequency Requirement:
    [ ] Real-time (streaming)      [ ] Hourly
    [ ] Daily                      [ ] Weekly
    [ ] Monthly                    [ ] On-demand only

14. Data Volume (Estimated):
    - GL Transactions per month: _____________________________________________
    - Total data size: [ ] < 1 GB  [ ] 1-10 GB  [ ] 10-100 GB  [ ] > 100 GB

SECTION D: SECURITY & COMPLIANCE
-------------------------------------------------------------------------------
15. Authentication Method:
    [ ] SSO/SAML (Provider: ___________________________________________________)
    [ ] Username/Password
    [ ] OAuth 2.0
    [ ] Client Certificates

16. Data Residency Requirements:
    [ ] No restrictions (SaaS default)
    [ ] Must remain in specific region: ________________________________________
    [ ] Must be hosted in our VPC/VNet (customer-hosted data layer)

17. Compliance Requirements:
    [ ] SOC 2 Type II              [ ] GDPR
    [ ] HIPAA                      [ ] PCI-DSS
    [ ] ISO 27001                  [ ] Other: ____________________________________

SECTION E: USE CASES & REQUIREMENTS
-------------------------------------------------------------------------------
18. Primary Use Cases (Select all that apply):
    [ ] Monthly/Quarterly financial close reporting
    [ ] Budget vs Actual analysis
    [ ] Executive dashboards for board meetings
    [ ] Ad-hoc financial analysis (LLM chatbot)
    [ ] Automated presentation generation
    [ ] Forecasting & predictive analytics
    [ ] Other: _________________________________________________________________

19. Key Stakeholders & Roles:
    - Executive Sponsor: _____________________________________________________
    - Finance Lead: __________________________________________________________
    - IT/Data Lead: __________________________________________________________
    - End Users (Departments): _______________________________________________

20. Success Criteria:
    - What does success look like in 3 months? _______________________________
    ________________________________________________________________________
    ________________________________________________________________________

===============================================================================
```

---

### **Template 3: Data Source Inventory Sheet**

**Purpose:** Record all data sources, ownership, and access details.

**Owner:** Customer

**Format:** Excel

**Example:**

| Source System | Data Owner | Contact Email | Access Method | Credentials Location | Update Frequency | Data Types | Priority | Notes |
|---------------|------------|---------------|---------------|---------------------|------------------|------------|----------|-------|
| SAP ERP | John Doe (CFO) | john.doe@company.com | Database Direct | Vault Entry #1234 | Daily | GL, COA, P&L | High | Production instance |
| Salesforce CRM | Jane Smith (VP Sales) | jane.smith@company.com | REST API | API Key in Portal | Real-time | Revenue, Customers | High | |
| Excel Budgets | Finance Team | finance@company.com | SFTP Upload | N/A | Monthly | Budgets, Forecasts | Medium | Shared drive location |
| NetSuite | Accounting | accounting@company.com | SFTP Export | Vault Entry #1235 | Daily | AP, AR, Inventory | High | |

---

### **Template 4: Security & Compliance Acknowledgment Form**

**Purpose:** Ensure SOC2/GDPR alignment and mutual understanding of data handling.

**Owner:** Customer (to sign)

**Format:** PDF / DocuSign

**Example Content:**

```text
===============================================================================
           SECURITY & COMPLIANCE ACKNOWLEDGMENT FORM
===============================================================================

Customer: ___________________________________________________________________
Date: _______________________________________________________________________

This form confirms mutual understanding of data handling, security, and 
compliance requirements for the AI Financial Insights Platform integration.

SECTION 1: DATA HANDLING ACKNOWLEDGMENTS
-------------------------------------------------------------------------------
[ ] I acknowledge that raw transactional data is processed in-memory with no 
  retention of untransformed source data.

[ ] I understand that transformed financial data is stored in three encrypted 
  databases: Metadata DB, Unified Data DB, and Aggregates DB.

[ ] I acknowledge the option to host Unified Data DB and Aggregates DB in our 
  own VPC/VNet for data residency (if selected: [ ] Yes [ ] No).

[ ] I understand that audit logs store metadata and aggregated counters, not 
  raw PII or financial rows.

SECTION 2: ACCESS CONTROL
-------------------------------------------------------------------------------
[ ] We will implement SSO/SAML for user authentication (if applicable).

[ ] We will define role-based access control (RBAC) with least privilege.

[ ] We acknowledge that all access events are logged for audit purposes.

SECTION 3: COMPLIANCE REQUIREMENTS
-------------------------------------------------------------------------------
[ ] We require SOC 2 Type II compliance evidence (provided annually).

[ ] We require GDPR data subject request automation (if applicable).

[ ] We require data retention policies aligned with our internal policies 
  (default: 13 months rolling + prior year).

SECTION 4: DATA PROCESSING AGREEMENT (DPA)
-------------------------------------------------------------------------------
[ ] We have reviewed and agree to the Data Processing Agreement (DPA).

[ ] We acknowledge that data exports require explicit user action and are 
  subject to DLP controls.

SIGNATURES
-------------------------------------------------------------------------------
Customer Authorized Signatory:

Name: _______________________________________________________________________
Title: ______________________________________________________________________
Signature: __________________________________________________________________
Date: _______________________________________________________________________

Platform Provider:

Name: _______________________________________________________________________
Title: ______________________________________________________________________
Signature: __________________________________________________________________
Date: _______________________________________________________________________

===============================================================================
```

---

## PHASE 2: DATA MAPPING & VALIDATION

### **Template 5: Chart of Accounts (COA) Template**

**Purpose:** Standardize account hierarchy mapping to Unified Financial Schema (UFS).

**Owner:** Customer

**Format:** Excel / CSV

**Example with Sample Data:**

| Account Code | Account Name | Account Type | Parent Account | Level | Description | UFS Mapping | Mapping Confidence | Notes |
|--------------|--------------|--------------|----------------|-------|-------------|-------------|-------------------|-------|
| 1000 | Assets | Asset | | 1 | Top-level Assets | ASSET | 100% | Root account |
| 1100 | Current Assets | Asset | 1000 | 2 | Short-term assets | CURRENT_ASSET | 100% | |
| 1110 | Cash & Cash Equivalents | Asset | 1100 | 3 | Bank accounts, petty cash | CASH | 100% | |
| 1111 | Bank Account - USD | Asset | 1110 | 4 | Primary operating account | CASH_BANK | 100% | Chase Bank |
| 1112 | Bank Account - EUR | Asset | 1110 | 4 | European operations | CASH_BANK | 100% | Deutsche Bank |
| 1120 | Accounts Receivable | Asset | 1100 | 3 | Customer invoices | ACCOUNTS_RECEIVABLE | 100% | |
| 1130 | Inventory | Asset | 1100 | 3 | Raw materials, finished goods | INVENTORY | 100% | |
| 1200 | Fixed Assets | Asset | 1000 | 2 | Long-term assets | FIXED_ASSET | 100% | |
| 1210 | Property, Plant & Equipment | Asset | 1200 | 3 | Buildings, machinery | PPE | 100% | |
| 2000 | Liabilities | Liability | | 1 | Top-level Liabilities | LIABILITY | 100% | Root account |
| 2100 | Current Liabilities | Liability | 2000 | 2 | Short-term obligations | CURRENT_LIABILITY | 100% | |
| 2110 | Accounts Payable | Liability | 2100 | 3 | Vendor invoices | ACCOUNTS_PAYABLE | 100% | |
| 2120 | Accrued Expenses | Liability | 2100 | 3 | Payroll, taxes | ACCRUED_EXPENSES | 100% | |
| 3000 | Equity | Equity | | 1 | Owner's equity | EQUITY | 100% | Root account |
| 3100 | Retained Earnings | Equity | 3000 | 2 | Accumulated profits | RETAINED_EARNINGS | 100% | |
| 4000 | Revenue | Revenue | | 1 | Income from operations | REVENUE | 100% | Root account |
| 4100 | Product Sales | Revenue | 4000 | 2 | Product revenue | PRODUCT_REVENUE | 100% | |
| 4200 | Service Revenue | Revenue | 4000 | 2 | Service contracts | SERVICE_REVENUE | 100% | |
| 5000 | Cost of Goods Sold | Expense | | 1 | Direct costs | COGS | 100% | Root account |
| 5100 | Materials | Expense | 5000 | 2 | Raw materials | COGS_MATERIALS | 100% | |
| 5200 | Labor | Expense | 5000 | 2 | Direct labor | COGS_LABOR | 100% | |
| 6000 | Operating Expenses | Expense | | 1 | Indirect costs | OPEX | 100% | Root account |
| 6100 | Salaries & Wages | Expense | 6000 | 2 | Employee compensation | OPEX_SALARIES | 100% | |
| 6200 | Rent | Expense | 6000 | 2 | Office rent | OPEX_RENT | 100% | |
| 6300 | Marketing | Expense | 6000 | 2 | Advertising, promotions | OPEX_MARKETING | 100% | |

**UFS Standard Account Types:**
- ASSET, CURRENT_ASSET, FIXED_ASSET, CASH, CASH_BANK, ACCOUNTS_RECEIVABLE, INVENTORY, PPE
- LIABILITY, CURRENT_LIABILITY, LONG_TERM_LIABILITY, ACCOUNTS_PAYABLE, ACCRUED_EXPENSES
- EQUITY, RETAINED_EARNINGS, COMMON_STOCK
- REVENUE, PRODUCT_REVENUE, SERVICE_REVENUE, OTHER_INCOME
- COGS, COGS_MATERIALS, COGS_LABOR, COGS_OVERHEAD
- OPEX, OPEX_SALARIES, OPEX_RENT, OPEX_MARKETING, OPEX_R&D, OPEX_ADMIN

---

### **Template 6: General Ledger (GL) Extract Template**

**Purpose:** Upload GL transaction data for validation and transformation.

**Owner:** Customer

**Format:** CSV / Excel / Parquet

**Example with Sample Data:**

| Transaction Date | Journal ID | Account Code | Account Name | Debit | Credit | Entity | Department | Cost Center | Currency | Exchange Rate | Description | Reference | Created By |
|------------------|------------|--------------|--------------|-------|--------|--------|------------|-------------|----------|---------------|-------------|-----------|------------|
| 2024-01-15 | JE-2024-001 | 1111 | Bank Account - USD | 50000.00 | 0.00 | US-CORP | Finance | CC-100 | USD | 1.0000 | Customer payment received | INV-12345 | john.doe |
| 2024-01-15 | JE-2024-001 | 1120 | Accounts Receivable | 0.00 | 50000.00 | US-CORP | Finance | CC-100 | USD | 1.0000 | Customer payment received | INV-12345 | john.doe |
| 2024-01-16 | JE-2024-002 | 6100 | Salaries & Wages | 25000.00 | 0.00 | US-CORP | HR | CC-200 | USD | 1.0000 | January payroll | PAY-2024-01 | jane.smith |
| 2024-01-16 | JE-2024-002 | 1111 | Bank Account - USD | 0.00 | 25000.00 | US-CORP | HR | CC-200 | USD | 1.0000 | January payroll | PAY-2024-01 | jane.smith |
| 2024-01-17 | JE-2024-003 | 6200 | Rent | 10000.00 | 0.00 | US-CORP | Admin | CC-300 | USD | 1.0000 | January office rent | RENT-2024-01 | admin |
| 2024-01-17 | JE-2024-003 | 1111 | Bank Account - USD | 0.00 | 10000.00 | US-CORP | Admin | CC-300 | USD | 1.0000 | January office rent | RENT-2024-01 | admin |
| 2024-01-18 | JE-2024-004 | 4100 | Product Sales | 0.00 | 75000.00 | US-CORP | Sales | CC-400 | USD | 1.0000 | Product sales - January | ORD-5678 | sales.team |
| 2024-01-18 | JE-2024-004 | 1120 | Accounts Receivable | 75000.00 | 0.00 | US-CORP | Sales | CC-400 | USD | 1.0000 | Product sales - January | ORD-5678 | sales.team |
| 2024-01-19 | JE-2024-005 | 5100 | Materials | 30000.00 | 0.00 | US-CORP | Production | CC-500 | USD | 1.0000 | Raw materials purchase | PO-9876 | procurement |
| 2024-01-19 | JE-2024-005 | 2110 | Accounts Payable | 0.00 | 30000.00 | US-CORP | Production | CC-500 | USD | 1.0000 | Raw materials purchase | PO-9876 | procurement |

**Required Fields:**
- Transaction Date (YYYY-MM-DD format)
- Journal ID (unique identifier)
- Account Code (must match COA)
- Debit OR Credit (at least one must be non-zero)
- Currency (ISO 4217 code)

**Optional but Recommended:**
- Entity, Department, Cost Center (for multi-dimensional analysis)
- Exchange Rate (for multi-currency)
- Description, Reference, Created By (for audit trail)

---

### **Template 7: P&L Mapping Template**

**Purpose:** Define how customer P&L structure maps to standardized model.

**Owner:** Both (Customer provides structure, we suggest mappings)

**Format:** Excel

**Example:**

| Customer P&L Line Item | Customer Account Codes | Standard P&L Category | UFS Mapping | Formula/Logic | Notes |
|------------------------|------------------------|----------------------|-------------|---------------|-------|
| Gross Revenue | 4100, 4200 | Revenue | REVENUE | SUM(4100, 4200) | Excludes returns |
| Sales Returns | 4300 | Revenue Adjustments | REVENUE_RETURNS | SUM(4300) | Negative value |
| **Net Revenue** | **Calculated** | **Net Revenue** | **NET_REVENUE** | **Gross Revenue - Sales Returns** | **Key metric** |
| Cost of Materials | 5100 | COGS | COGS_MATERIALS | SUM(5100) | |
| Direct Labor | 5200 | COGS | COGS_LABOR | SUM(5200) | |
| Manufacturing Overhead | 5300 | COGS | COGS_OVERHEAD | SUM(5300) | |
| **Total COGS** | **Calculated** | **COGS** | **COGS** | **SUM(5100, 5200, 5300)** | |
| **Gross Profit** | **Calculated** | **Gross Profit** | **GROSS_PROFIT** | **Net Revenue - Total COGS** | **Key metric** |
| **Gross Margin %** | **Calculated** | **Gross Margin** | **GROSS_MARGIN_PCT** | **(Gross Profit / Net Revenue) * 100** | **KPI** |
| Salaries & Benefits | 6100, 6110 | Operating Expenses | OPEX_SALARIES | SUM(6100, 6110) | |
| Rent & Utilities | 6200, 6210 | Operating Expenses | OPEX_FACILITIES | SUM(6200, 6210) | |
| Marketing & Advertising | 6300 | Operating Expenses | OPEX_MARKETING | SUM(6300) | |
| R&D Expenses | 6400 | Operating Expenses | OPEX_R&D | SUM(6400) | |
| General & Administrative | 6500 | Operating Expenses | OPEX_ADMIN | SUM(6500) | |
| **Total Operating Expenses** | **Calculated** | **OPEX** | **OPEX** | **SUM(6100-6500)** | |
| **Operating Income (EBIT)** | **Calculated** | **Operating Income** | **EBIT** | **Gross Profit - Total OPEX** | **Key metric** |
| **Operating Margin %** | **Calculated** | **Operating Margin** | **OPERATING_MARGIN_PCT** | **(EBIT / Net Revenue) * 100** | **KPI** |
| Interest Income | 7100 | Other Income | OTHER_INCOME_INTEREST | SUM(7100) | |
| Interest Expense | 7200 | Other Expenses | OTHER_EXPENSE_INTEREST | SUM(7200) | |
| **Net Income Before Tax** | **Calculated** | **Pre-Tax Income** | **INCOME_BEFORE_TAX** | **EBIT + Other Income - Other Expenses** | |
| Income Tax Expense | 8000 | Tax | TAX_EXPENSE | SUM(8000) | |
| **Net Income** | **Calculated** | **Net Income** | **NET_INCOME** | **Income Before Tax - Tax Expense** | **Key metric** |
| **Net Margin %** | **Calculated** | **Net Margin** | **NET_MARGIN_PCT** | **(Net Income / Net Revenue) * 100** | **KPI** |

---

### **Template 8: Data Dictionary & Field Mapping**

**Purpose:** Define attribute-level metadata and mapping from source to UFS.

**Owner:** Customer (provides source), Our Team (suggests UFS mapping)

**Format:** Excel

**Example:**

| Source System | Source Table | Source Field Name | Data Type | Mandatory? | Example Value | UFS Table | UFS Field Name | Transformation Logic | Data Quality Check | Notes |
|---------------|--------------|-------------------|-----------|------------|---------------|-----------|----------------|---------------------|-------------------|-------|
| SAP ERP | BSEG | BUKRS | VARCHAR(4) | Yes | 1000 | gl_transactions | company_code | Direct mapping | Not null | Company code |
| SAP ERP | BSEG | GJAHR | CHAR(4) | Yes | 2024 | gl_transactions | fiscal_year | Direct mapping | Valid year (2000-2099) | Fiscal year |
| SAP ERP | BSEG | BELNR | VARCHAR(10) | Yes | 1900000001 | gl_transactions | document_number | Direct mapping | Not null, unique | Document number |
| SAP ERP | BSEG | BUZEI | CHAR(3) | Yes | 001 | gl_transactions | line_item | Direct mapping | Not null | Line item |
| SAP ERP | BSEG | BUDAT | DATE | Yes | 2024-01-15 | gl_transactions | posting_date | Convert to ISO 8601 | Valid date, not future | Posting date |
| SAP ERP | BSEG | HKONT | VARCHAR(10) | Yes | 1111 | gl_transactions | account_code | Direct mapping | Must exist in COA | GL account |
| SAP ERP | BSEG | DMBTR | DECIMAL(23,2) | Yes | 50000.00 | gl_transactions | amount_local | Direct mapping | Not null, >= 0 | Amount in local currency |
| SAP ERP | BSEG | SHKZG | CHAR(1) | Yes | S | gl_transactions | debit_credit_indicator | Map: S=Debit, H=Credit | Must be S or H | Debit/Credit indicator |
| SAP ERP | BSEG | WAERS | CHAR(5) | Yes | USD | gl_transactions | currency_code | Direct mapping | Valid ISO 4217 code | Currency |
| SAP ERP | BSEG | KOSTL | VARCHAR(10) | No | CC-100 | gl_transactions | cost_center | Direct mapping | | Cost center |
| SAP ERP | BSEG | SGTXT | VARCHAR(50) | No | Customer payment | gl_transactions | description | Trim whitespace | Max 255 chars | Item text |
| NetSuite | transaction | tranid | VARCHAR(20) | Yes | INV-12345 | gl_transactions | reference | Direct mapping | | Transaction ID |
| NetSuite | transaction | trandate | DATE | Yes | 01/15/2024 | gl_transactions | posting_date | Convert MM/DD/YYYY to ISO 8601 | Valid date | Transaction date |
| NetSuite | transaction | account | INT | Yes | 1111 | gl_transactions | account_code | Convert to string, pad zeros | Must exist in COA | Account ID |
| NetSuite | transaction | debitamount | DECIMAL(18,2) | No | 50000.00 | gl_transactions | debit_amount | Direct mapping | >= 0 if not null | Debit amount |
| NetSuite | transaction | creditamount | DECIMAL(18,2) | No | 0.00 | gl_transactions | credit_amount | Direct mapping | >= 0 if not null | Credit amount |

**Common Transformation Logic:**
- Date formats: Convert all to ISO 8601 (YYYY-MM-DD)
- Debit/Credit: Standardize to separate columns or indicator field
- Currency: Validate against ISO 4217 codes
- Account codes: Pad with leading zeros if needed, trim whitespace
- Amounts: Ensure non-negative, handle null vs. zero

---

### **Template 9: Schema Compliance Report (Auto-Generated)**

**Purpose:** Summarize schema validation results after file upload.

**Owner:** Our Team (auto-generated by platform)

**Format:** Excel / PDF (downloadable from portal)

**Example:**

```text
===============================================================================
                        SCHEMA COMPLIANCE REPORT
===============================================================================

Customer: Acme Corporation
Upload Date: 2024-01-20 14:35:22 UTC
File Name: GL_Extract_2024-01.csv
File Size: 2.3 MB
Total Rows: 15,247

-------------------------------------------------------------------------------
OVERALL COMPLIANCE SCORE: 92% (GOOD)
-------------------------------------------------------------------------------

SECTION 1: REQUIRED FIELDS
-------------------------------------------------------------------------------
[OK] Transaction Date: PRESENT (15,247 rows, 100% populated)
[OK] Journal ID: PRESENT (15,247 rows, 100% populated)
[OK] Account Code: PRESENT (15,247 rows, 100% populated)
[OK] Debit: PRESENT (7,823 rows with values)
[OK] Credit: PRESENT (7,424 rows with values)
[OK] Currency: PRESENT (15,247 rows, 100% populated)
[WARN] Exchange Rate: PARTIAL (12,150 rows populated, 3,097 missing)
  -> Action: Missing exchange rates for EUR and GBP transactions
  -> Impact: Multi-currency conversions may be inaccurate

SECTION 2: DATA TYPE VALIDATION
-------------------------------------------------------------------------------
[OK] Transaction Date: Valid date format (YYYY-MM-DD)
[OK] Debit: Valid decimal (precision 18, scale 2)
[OK] Credit: Valid decimal (precision 18, scale 2)
[FAIL] Account Code: 23 rows with invalid characters (special chars: @, #, $)
  -> Rows: 145, 892, 1203, 1456, 2341, ... (see detailed log)
  -> Action: Clean account codes or provide mapping
[OK] Currency: Valid ISO 4217 codes (USD, EUR, GBP, JPY)

SECTION 3: BUSINESS RULE VALIDATION
-------------------------------------------------------------------------------
[OK] Debit/Credit Balance: All journal entries balanced (15,247 rows)
[FAIL] Account Code Existence: 47 account codes not found in COA
  -> Missing Accounts: 9999, 8888, 7777, ... (see detailed list)
  -> Action: Add missing accounts to COA or remap
[WARN] Future Dates: 12 transactions dated in the future
  -> Dates: 2024-02-15, 2024-03-01, ... (see detailed list)
  -> Action: Confirm if these are accruals or data entry errors
[OK] Duplicate Detection: No duplicate journal IDs found

SECTION 4: DATA QUALITY METRICS
-------------------------------------------------------------------------------
Completeness:
  - Transaction Date: 100%
  - Account Code: 100%
  - Debit/Credit: 100% (at least one populated per row)
  - Description: 87% (1,982 rows missing)
  - Cost Center: 65% (5,336 rows missing)
  
Uniqueness:
  - Journal ID: 100% unique
  - Transaction combinations: 99.8% unique (32 potential duplicates)

Validity:
  - Date range: 2024-01-01 to 2024-01-31 (as expected)
  - Currency codes: 100% valid
  - Account codes: 99.7% valid (47 invalid)

SECTION 5: AUTO-MAPPING SUGGESTIONS
-------------------------------------------------------------------------------
High Confidence (>95%):
  [OK] Account 1111 -> UFS: CASH_BANK (100% confidence)
  [OK] Account 1120 -> UFS: ACCOUNTS_RECEIVABLE (100% confidence)
  [OK] Account 4100 -> UFS: PRODUCT_REVENUE (98% confidence)
  [OK] Account 5100 -> UFS: COGS_MATERIALS (97% confidence)

Medium Confidence (80-95%):
  [WARN] Account 6350 -> UFS: OPEX_MARKETING (85% confidence)
    -> Alternate: OPEX_SALES (82% confidence)
    -> Action: Please confirm mapping

Low Confidence (<80%):
  [WARN] Account 9999 -> UFS: UNKNOWN (0% confidence)
    -> Action: Manual mapping required

SECTION 6: RECOMMENDED ACTIONS
-------------------------------------------------------------------------------
Priority 1 (Blocker):
  1. Provide exchange rates for 3,097 multi-currency transactions
  2. Clean or remap 23 account codes with invalid characters
  3. Add 47 missing accounts to COA or provide mapping

Priority 2 (High):
  4. Confirm 12 future-dated transactions (accruals vs. errors)
  5. Confirm mapping for 3 medium-confidence accounts

Priority 3 (Medium):
  6. Populate missing descriptions (1,982 rows) for better audit trail
  7. Populate missing cost centers (5,336 rows) for dimensional analysis

SECTION 7: NEXT STEPS
-------------------------------------------------------------------------------
1. Review this report with your team
2. Address Priority 1 blockers
3. Schedule mapping confirmation session (30 min)
4. Re-upload corrected file OR confirm "proceed with warnings"
5. Once approved, we will transform data to Unified Financial Schema (UFS)

===============================================================================
Report Generated: 2024-01-20 14:35:45 UTC
Contact: support@platform.com | Slack: #customer-acme
===============================================================================
```

---

### **Template 10: Data Quality Report (Auto-Generated)**

**Purpose:** Track validation results per dataset with detailed metrics.

**Owner:** Our Team (auto-generated)

**Format:** Excel / Dashboard

**Example:**

| Metric Category | Metric Name | Expected | Actual | Pass/Fail | Score | Details |
|-----------------|-------------|----------|--------|-----------|-------|---------|
| **Completeness** | Transaction Date populated | 100% | 100% | [OK] Pass | 100% | 15,247 / 15,247 |
| | Account Code populated | 100% | 100% | [OK] Pass | 100% | 15,247 / 15,247 |
| | Description populated | 80% | 87% | [OK] Pass | 109% | 13,265 / 15,247 |
| | Cost Center populated | 70% | 65% | [WARN] Warning | 93% | 9,911 / 15,247 |
| **Validity** | Valid date format | 100% | 99.9% | [WARN] Warning | 99.9% | 12 future dates |
| | Valid currency codes | 100% | 100% | [OK] Pass | 100% | All ISO 4217 |
| | Valid account codes | 100% | 99.7% | [WARN] Warning | 99.7% | 47 not in COA |
| | Debit/Credit balance | 100% | 100% | [OK] Pass | 100% | All balanced |
| **Uniqueness** | Unique journal IDs | 100% | 100% | [OK] Pass | 100% | No duplicates |
| | Unique transactions | 99% | 99.8% | [OK] Pass | 101% | 32 potential dupes |
| **Accuracy** | Exchange rate present | 100% | 79.7% | [FAIL] Fail | 79.7% | 3,097 missing |
| | Account code format | 100% | 99.8% | [WARN] Warning | 99.8% | 23 invalid chars |
| **Consistency** | Currency consistency | 100% | 100% | [OK] Pass | 100% | USD, EUR, GBP, JPY |
| | Entity consistency | 100% | 100% | [OK] Pass | 100% | US-CORP only |
| **Overall Score** | | | | | **96%** | **GOOD** |

**Score Interpretation:**
- 95-100%: Excellent (Green)
- 85-94%: Good (Yellow)
- 70-84%: Fair (Orange)
- <70%: Poor (Red)

---

## PHASE 3: CONFIGURATION & TESTING

### **Template 11: Connection Configuration Sheet**

**Purpose:** Capture details for connecting data sources securely.

**Owner:** Customer

**Format:** Excel / Secure Form (credentials encrypted)

**Example:**

| Connection Name | Source System | Connection Type | Host/Endpoint | Port | Database/Schema | Authentication Method | Username | Password/Key Location | IP Whitelist | Data Refresh Schedule | Test Status | Notes |
|-----------------|---------------|-----------------|---------------|------|-----------------|----------------------|----------|----------------------|--------------|----------------------|-------------|-------|
| SAP-PROD | SAP ERP | Database Direct | sap-prod.company.com | 30015 | SAPABAP1 | Database User | SAPUSER01 | Vault Entry #1234 | 203.0.113.0/24 | Daily at 02:00 UTC | [OK] Passed | Production instance |
| NetSuite-API | NetSuite | REST API | https://api.netsuite.com | 443 | Account 12345 | OAuth 2.0 | | API Key in Portal | N/A | Real-time | [OK] Passed | |
| SFTP-Budgets | File Server | SFTP | sftp.company.com | 22 | /finance/budgets | SSH Key | finance_user | SSH Key in Vault | 198.51.100.0/24 | Monthly on 1st | Pending | |

---

### **Template 12: Role & Access Matrix**

**Purpose:** Define user roles and permissions for dashboard & chatbot.

**Owner:** Customer

**Format:** Excel

**Example:**

| User Name | Email | Role | Access Scope (Entity) | Access Scope (Region) | Access Scope (KPI) | Dashboard Access | LLM Chatbot Access | Export Permissions | Notes |
|-----------|-------|------|----------------------|----------------------|-------------------|-----------------|-------------------|-------------------|-------|
| John Doe | john.doe@company.com | Admin | All | All | All | Full | Yes | All formats | CFO |
| Jane Smith | jane.smith@company.com | Analyst | US-CORP, EU-CORP | Americas, EMEA | All | Full | Yes | CSV, PDF | VP Finance |
| Bob Johnson | bob.johnson@company.com | Analyst | US-CORP | Americas | Revenue, COGS, OPEX | Full | Yes | CSV only | Controller |
| Alice Williams | alice.williams@company.com | Viewer | US-CORP | Americas | Revenue only | View only | No | None | Sales Manager |
| Charlie Brown | charlie.brown@company.com | Viewer | EU-CORP | EMEA | All | View only | Yes | None | EMEA Finance |

**Role Definitions:**
- **Admin:** Full access to all features, configurations, and data
- **Analyst:** Create/edit dashboards, use LLM chatbot, export data (scoped)
- **Viewer:** View dashboards only, no editing or export
- **Auditor:** Read-only access to audit logs and compliance reports

---

### **Template 13: KPI & Visualization Mapping Sheet**

**Purpose:** Define which KPI maps to which visualization type.

**Owner:** Both

**Format:** Excel

**Example:**

| KPI Name | KPI Formula | Data Source | Chart Type | Filters | Drill-Down Dimensions | Refresh Frequency | Dashboard Section | Priority | Notes |
|----------|-------------|-------------|------------|---------|----------------------|-------------------|-------------------|----------|-------|
| Net Revenue | SUM(Revenue) - SUM(Returns) | Unified Data DB | Line Chart (Trend) | Date Range, Entity | Region, Product Line | Daily | Executive Summary | High | Key metric |
| Gross Margin % | (Gross Profit / Net Revenue) * 100 | Aggregates DB | Gauge | Date Range | Entity | Daily | Executive Summary | High | Target: >40% |
| Operating Expenses | SUM(OPEX) | Aggregates DB | Waterfall Chart | Date Range, Entity | Department, Cost Center | Daily | P&L Analysis | High | |
| Revenue by Region | SUM(Revenue) GROUP BY Region | Aggregates DB | Bar Chart | Date Range | Product Line | Daily | Sales Dashboard | High | |
| Top 10 Customers | SUM(Revenue) GROUP BY Customer LIMIT 10 | Unified Data DB | Horizontal Bar | Date Range, Region | Customer Details | Weekly | Sales Dashboard | Medium | |
| Cash Flow | Cash Inflows - Cash Outflows | Unified Data DB | Area Chart | Date Range | Entity | Daily | Treasury Dashboard | High | |
| Inventory Turnover | COGS / Average Inventory | Aggregates DB | KPI Card | Date Range, Entity | Product Category | Weekly | Operations Dashboard | Medium | Target: >6x |
| Budget vs Actual | Actual - Budget | Unified Data DB | Variance Chart | Date Range, Entity, Department | Account | Monthly | Budget Dashboard | High | Highlight variances >10% |

---

### **Template 14: Integration Test Plan**

**Purpose:** Verify connection, data pull, and validation before go-live.

**Owner:** Both

**Format:** Excel / Test Management Tool

**Example:**

| Test ID | Test Case | Expected Result | Actual Result | Status | Tested By | Test Date | Notes |
|---------|-----------|-----------------|---------------|--------|-----------|-----------|-------|
| TC-001 | Connect to SAP ERP via database | Connection successful, no errors | Connection successful | [OK] Pass | John Doe | 2024-01-22 | |
| TC-002 | Pull sample GL data (100 rows) | 100 rows retrieved, all fields populated | 100 rows retrieved | [OK] Pass | Jane Smith | 2024-01-22 | |
| TC-003 | Validate GL data schema | All required fields present, valid data types | All fields valid | [OK] Pass | Our Team | 2024-01-22 | |
| TC-004 | Auto-map COA to UFS | 95%+ confidence for all accounts | 97% confidence | [OK] Pass | Our Team | 2024-01-23 | |
| TC-005 | Transform GL to UFS | All transactions transformed, no errors | 98 of 100 transformed | [WARN] Warning | Our Team | 2024-01-23 | 2 rows failed (invalid account codes) |
| TC-006 | Load data to Unified Data DB | All data loaded, row counts match | Row counts match | [OK] Pass | Our Team | 2024-01-23 | |
| TC-007 | Generate aggregates | Aggregates created for all KPIs | All KPIs generated | [OK] Pass | Our Team | 2024-01-24 | |
| TC-008 | Dashboard preview | All widgets render correctly | All widgets OK | [OK] Pass | Both | 2024-01-24 | |
| TC-009 | LLM chatbot query | "Show Q4 revenue by region" returns correct data | Correct data returned | [OK] Pass | Both | 2024-01-25 | |
| TC-010 | Export to CSV | CSV export completes, data accurate | Export successful | [OK] Pass | Jane Smith | 2024-01-25 | |
| TC-011 | Scheduled refresh | Daily refresh runs at 02:00 UTC | Refresh completed | [OK] Pass | Our Team | 2024-01-26 | Monitored for 3 days |
| TC-012 | User access control | Viewer role cannot export data | Export blocked | [OK] Pass | Alice Williams | 2024-01-26 | |

**Test Status:** [PASS] | [WARNING] | [FAIL] | [BLOCKED] | [SKIPPED]

---

## PHASE 4: GO-LIVE & HANDOVER

### **Template 15: Customer Handover Document**

**Purpose:** Summarize onboarding completion and provide go-live checklist.

**Owner:** Our Team

**Format:** PDF / Doc

**Example Content:**

```text
===============================================================================
                    CUSTOMER HANDOVER DOCUMENT
===============================================================================

Customer: Acme Corporation
Project: AI Financial Insights Platform Onboarding
Go-Live Date: 2024-02-02
Project Manager: John Smith (our team)
Customer Lead: Jane Doe (Acme CFO)

-------------------------------------------------------------------------------
SECTION 1: ONBOARDING SUMMARY
-------------------------------------------------------------------------------
Start Date: 2024-01-05
End Date: 2024-02-02
Duration: 4 weeks
Status: [OK] Completed Successfully

Phase 1 (Discovery): [OK] Completed on 2024-01-12
Phase 2 (Mapping): [OK] Completed on 2024-01-24
Phase 3 (Configuration): [OK] Completed on 2024-01-30
Phase 4 (Go-Live): [OK] Completed on 2024-02-02

-------------------------------------------------------------------------------
SECTION 2: CONNECTED SYSTEMS
-------------------------------------------------------------------------------
[OK] SAP ERP (Production) - Database Direct Connection
  - Refresh Schedule: Daily at 02:00 UTC
  - Data Types: GL, COA, P&L
  - Status: Active

[OK] NetSuite - REST API Connection
  - Refresh Schedule: Real-time
  - Data Types: AP, AR, Inventory
  - Status: Active

[OK] Excel Budgets - SFTP Upload
  - Refresh Schedule: Monthly on 1st
  - Data Types: Budgets, Forecasts
  - Status: Active

-------------------------------------------------------------------------------
SECTION 3: VALIDATED KPIs
-------------------------------------------------------------------------------
[OK] Net Revenue
[OK] Gross Profit & Gross Margin %
[OK] Operating Expenses (OPEX)
[OK] Operating Income (EBIT) & Operating Margin %
[OK] Net Income & Net Margin %
[OK] Revenue by Region
[OK] Revenue by Product Line
[OK] Budget vs Actual Variance
[OK] Cash Flow
[OK] Inventory Turnover

Total: 25 KPIs configured and validated

-------------------------------------------------------------------------------
SECTION 4: DASHBOARDS DEPLOYED
-------------------------------------------------------------------------------
[OK] Executive Summary Dashboard
[OK] P&L Analysis Dashboard
[OK] Sales Dashboard
[OK] Budget Dashboard
[OK] Treasury Dashboard
[OK] Operations Dashboard

Total: 6 dashboards, 42 widgets

-------------------------------------------------------------------------------
SECTION 5: USER ACCESS
-------------------------------------------------------------------------------
Total Users: 25
  - Admins: 2
  - Analysts: 8
  - Viewers: 15

SSO/SAML: [OK] Configured (Okta)
MFA: [OK] Enabled for all users

-------------------------------------------------------------------------------
SECTION 6: REMAINING ISSUES & FOLLOW-UPS
-------------------------------------------------------------------------------
None - All blockers resolved

-------------------------------------------------------------------------------
SECTION 7: SUPPORT & ESCALATION
-------------------------------------------------------------------------------
Support Email: support@platform.com
Support Slack: #customer-acme
Account Manager: Sarah Johnson (sarah.johnson@platform.com)
Technical Support: 24/7 (Enterprise tier)

Escalation Path:
  Level 1: Support team (response: 1 hour)
  Level 2: Engineering team (response: 4 hours)
  Level 3: VP Engineering (response: 8 hours)

-------------------------------------------------------------------------------
SECTION 8: NEXT STEPS
-------------------------------------------------------------------------------
1. Monitor daily refresh for first week
2. Schedule 30-day check-in (2024-03-02)
3. Quarterly business review (2024-05-02)
4. Provide feedback via survey (link sent separately)

-------------------------------------------------------------------------------
SIGN-OFF
-------------------------------------------------------------------------------
Customer Approval:

Name: Jane Doe
Title: CFO
Signature: ___________________________
Date: 2024-02-02

Platform Provider:

Name: John Smith
Title: Project Manager
Signature: ___________________________
Date: 2024-02-02

===============================================================================
```

---

## DELIVERY STRATEGY

### **Folder Structure:**

```
Customer_Onboarding_Kit/
+-- 1_PreOnboarding/
    +-- 01_Customer_Onboarding_Checklist.xlsx
    +-- 02_System_Discovery_Questionnaire.docx
    +-- 03_Data_Source_Inventory.xlsx
    +-- 04_Security_Compliance_Acknowledgment.pdf
+-- 2_DataMapping/
    +-- 05_Chart_of_Accounts_Template.xlsx
    +-- 06_General_Ledger_Extract_Template.csv
    +-- 07_PL_Mapping_Template.xlsx
    +-- 08_Budget_Data_Template.xlsx
    +-- 09_Inventory_Data_Template.xlsx
    +-- 10_Data_Dictionary_Template.xlsx
    +-- Examples/
        +-- COA_Example_SAP.xlsx
        +-- COA_Example_NetSuite.xlsx
        +-- GL_Example_SAP.csv
        +-- GL_Example_NetSuite.csv
+-- 3_Validation/
    +-- 11_Schema_Compliance_Report_Sample.pdf
    +-- 12_Data_Quality_Report_Sample.xlsx
    +-- 13_Data_Reconciliation_Sheet.xlsx
+-- 4_Configuration/
    +-- 14_Connection_Configuration_Sheet.xlsx
    +-- 15_Role_Access_Matrix.xlsx
    +-- 16_KPI_Visualization_Mapping.xlsx
    +-- 17_Integration_Test_Plan.xlsx
+-- 5_Dashboards/
    +-- 18_Dashboard_Layout_Template.pptx
    +-- 19_Insight_Narrative_Preference_Form.docx
+-- 6_Presentations/
    +-- 20_Presentation_Template_Branded.pptx
    +-- 21_AI_Presentation_Instruction_Sheet.pdf
+-- 7_Compliance/
    +-- 22_Data_Processing_Agreement.pdf
    +-- 23_Audit_Log_Format_Spec.xlsx
    +-- 24_Compliance_Evidence_Checklist.xlsx
+-- 8_Handover/
    +-- 25_Customer_Handover_Document.docx
    +-- 26_Training_User_Guide.pdf
    +-- 27_Feedback_Improvement_Form.docx
+-- README.md (This document)
```

---

## QUICK START GUIDE

### **For Customers:**

1. **Week 1:** Complete templates in `1_PreOnboarding/`
2. **Week 2:** Fill out templates in `2_DataMapping/` and upload sample data
3. **Week 3:** Review auto-generated reports in `3_Validation/` and complete `4_Configuration/`
4. **Week 4:** Test, approve dashboards, and complete `8_Handover/`

### **For Our Team:**

1. Provide this kit to customer at kickoff
2. Schedule weekly check-ins to review progress
3. Generate auto-reports (Schema Compliance, Data Quality) after data upload
4. Facilitate mapping confirmation sessions
5. Conduct training and handover

---

## BEST PRACTICES & TIPS

### **For Successful Onboarding:**

1. **Start Early with Discovery**
   - Complete all discovery templates before Week 1 ends
   - Identify data quality issues early to avoid delays
   - Engage IT/Security teams from day one

2. **Data Quality is Critical**
   - Provide complete Chart of Accounts with hierarchies
   - Ensure GL extracts include all required fields
   - Test with at least 3 months of historical data

3. **Communication & Collaboration**
   - Assign a single point of contact per phase
   - Schedule recurring check-ins (weekly recommended)
   - Use shared workspace for all templates (Google Drive, SharePoint)

4. **Testing Before Go-Live**
   - Run full integration tests with production-like data
   - Validate all KPIs match existing reports
   - Test user access controls thoroughly

5. **Change Management**
   - Train end-users before go-live
   - Provide cheat sheets and quick reference guides
   - Plan for parallel run period (1-2 weeks recommended)

### **Common Pitfalls to Avoid:**

- **Incomplete COA Mapping:** Missing account hierarchies cause aggregation errors
- **Missing Exchange Rates:** Multi-currency transactions fail without proper rates
- **Inadequate Access Controls:** Define roles before configuration phase
- **Skipping Integration Tests:** Always test with real data before go-live
- **No Validation Against Existing Reports:** Reconcile against current financial reports

### **Accelerated Onboarding Options:**

**Standard Onboarding (4-5 weeks):**
- Full discovery and mapping process
- Comprehensive testing and validation
- Included in all pricing tiers

**Accelerated Onboarding (2-3 weeks):**
- Pre-configured templates for common ERP systems (SAP, Oracle, NetSuite)
- Dedicated implementation engineer
- Daily check-ins and expedited support
- Available as add-on service

**White Glove Onboarding (1-2 weeks):**
- Full-service implementation by our team
- We handle all data extraction and mapping
- Custom integration development if needed
- Available for Enterprise tier only

---

## TROUBLESHOOTING & FAQ

### **Common Issues:**

**Q: My GL extract has more than 50 columns. Do I need all of them?**
A: No. Only required fields are: Transaction Date, Journal ID, Account Code, Debit, Credit, Currency. All other fields are optional but recommended (Cost Center, Department, Project, etc.)

**Q: Can I upload data incrementally?**
A: Yes. Start with 1 month of data for initial mapping. Once validated, upload full historical dataset (recommended: 13 months minimum).

**Q: What if my account codes don't match the Unified Financial Schema?**
A: Our auto-mapping engine will suggest mappings with confidence scores. You'll review and approve all mappings during Phase 2.

**Q: How do I handle multiple entities/subsidiaries?**
A: Each entity can have its own COA mapping. We support multi-entity consolidation with intercompany eliminations.

**Q: Can I customize KPIs beyond the standard set?**
A: Yes. Custom KPIs can be defined during Phase 3 configuration. Our team will help build formulas and validate calculations.

**Q: What happens if I need to change mappings after go-live?**
A: Mappings can be updated anytime. Historical data will be reprocessed automatically within 24 hours.

**Q: Is my data encrypted during transfer and storage?**
A: Yes. All data is encrypted in transit (TLS 1.3) and at rest (AES-256). Raw transactional data is processed in-memory and never persisted.

**Q: Can I host the semantic layer in my own environment?**
A: Yes. Customer-hosted deployment options are available for Professional and Enterprise tiers (Metadata DB, Unified Data DB, and Aggregates DB can all be deployed in your VPC/VNet).

---

## DATA GOVERNANCE & COMPLIANCE

### **Data Handling Policies:**

1. **Data Minimization**
   - Only required fields are processed
   - PII is automatically masked unless explicitly needed
   - Raw transactional data is not persisted (ephemeral processing)

2. **Data Retention**
   - **Metadata DB:** Retained for duration of subscription + 90 days
   - **Unified Data DB:** Configurable retention (default: 13 months rolling)
   - **Aggregates DB:** Configurable retention (default: 13 months rolling)
   - **Audit Logs:** Retained for 7 years (compliance requirement)

3. **Data Access Controls**
   - Row-level security enforced in Unified Data DB
   - All queries logged with user attribution
   - Export controls with DLP scanning

4. **Compliance Certifications**
   - SOC 2 Type II (in progress)
   - GDPR compliant (EU data residency available)
   - CCPA compliant
   - ISO 27001 (planned)

### **Customer Responsibilities:**

- Ensure legal authority to share financial data
- Obtain necessary approvals from legal/compliance teams
- Maintain secure credentials and access controls
- Report security incidents within 24 hours
- Conduct periodic access reviews (quarterly recommended)

---

## INTEGRATION PATTERNS

### **Supported Integration Methods:**

1. **Database Direct Connect (Recommended)**
   - **Pros:** Real-time data, no file transfers, automated
   - **Cons:** Requires database credentials, network access
   - **Best For:** SAP, Oracle ERP, Microsoft Dynamics

2. **REST API**
   - **Pros:** Standard protocol, secure, real-time
   - **Cons:** May have rate limits, requires API credentials
   - **Best For:** NetSuite, Salesforce, modern cloud ERPs

3. **SFTP/File Upload**
   - **Pros:** Simple, no direct system access needed
   - **Cons:** Manual, not real-time, file format dependencies
   - **Best For:** Legacy systems, periodic batch loads

4. **Event Streaming (Kafka)**
   - **Pros:** Real-time, high throughput, event-driven
   - **Cons:** Complex setup, requires streaming infrastructure
   - **Best For:** High-volume transactional systems

5. **GraphQL API**
   - **Pros:** Flexible queries, efficient data transfer
   - **Cons:** Less common, requires GraphQL support
   - **Best For:** Modern microservices architectures

### **Data Refresh Schedules:**

- **Real-time:** Streaming/API (as events occur)
- **Near Real-time:** Database direct (every 15 minutes)
- **Daily:** Typical for GL, budget data (overnight batch)
- **Weekly:** Typical for slow-moving data (forecasts, plans)
- **Monthly:** Typical for closing cycles (actuals, adjustments)

---

## POST GO-LIVE SUPPORT

### **Support Tiers:**

**Starter:**
- Email support (24-hour response SLA)
- Self-service knowledge base
- Community forum access

**Professional:**
- Email + chat support (8-hour response SLA)
- Monthly check-ins
- Quarterly business reviews

**Enterprise:**
- 24/7 phone + email + chat (2-hour response SLA for critical issues)
- Dedicated customer success manager
- Weekly check-ins during first 90 days
- Quarterly business reviews with executive sponsor
- Custom training sessions (up to 4 per year)

### **Ongoing Optimization:**

- **Month 1-3:** Stabilization period, daily monitoring
- **Month 3-6:** Optimization of KPIs, dashboard refinements
- **Month 6+:** Advanced features (predictive models, AI insights, custom presentations)

### **Success Metrics:**

We track the following metrics post go-live:
- Time to first insight (target: < 1 minute)
- Dashboard load time (target: < 3 seconds)
- Data freshness (target: < 24 hours for daily refresh)
- User adoption rate (target: 80% within 90 days)
- Query accuracy (target: 99%+ vs existing reports)

---

## SUPPORT

For questions or assistance with any template:
- **Email:** 
- **Slack:** 
- **Documentation:** 
- **Emergency Support:**  (Enterprise tier only)
- **Office Hours:** 

---
