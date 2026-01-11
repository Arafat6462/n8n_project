# 🏦 Noor Inc - Payment Matching Flow
## Complete Architecture & Flow Documentation

---

## 📋 Table of Contents
1. [Executive Summary](#executive-summary)
2. [Workflow Goal & Purpose](#workflow-goal--purpose)
3. [Entry Point & Trigger](#entry-point--trigger)
4. [Data Sources](#data-sources)
5. [High-Level Architecture](#high-level-architecture)
6. [Detailed Flow Branches](#detailed-flow-branches)
7. [AI Usage](#ai-usage)
8. [Database Operations](#database-operations)
9. [All Possible Routes (Start to End)](#all-possible-routes-start-to-end)
10. [Final Outputs](#final-outputs)
11. [Visual Flow Diagrams](#visual-flow-diagrams)

---

## 📌 Executive Summary

**Workflow Name:** `Noor Inc-Payment-Matching-Flow`  
**Workflow ID:** `Z9qHdTuKmWgseMDN`  
**Status:** Inactive (designed to be triggered by another workflow)  
**Error Handler:** `yIenEB6wDJgCkTcs` (Global Error Handler)

This is a **Payment Reconciliation Automation System** that:
- Processes bank statements (CSV/XLSX files from Google Drive)
- Matches payments against aging reports (outstanding invoices)
- Handles two payment types: **ACH Deposits** and **Lockbox Deposits** (checks)
- Uses **AI (OpenAI GPT-4)** to generate payment behavior rules
- Stores results in **MongoDB** and manages files in **Google Drive** & **AWS S3**

---

## 🎯 Workflow Goal & Purpose

### Business Problem Solved:
Noor Inc (a staffing company) receives payments via multiple channels:
1. **ACH Deposits** - Electronic bank transfers
2. **Lockbox Deposits** - Physical checks deposited via bank lockbox service

The challenge is **matching these payments to outstanding invoices** in the aging report to:
- Identify which invoices are paid
- Detect unmatched/missing payments
- Track payment patterns for clients
- Automate reconciliation that was previously manual

### What This Workflow Does:
```
┌─────────────────────────────────────────────────────────────────┐
│                    PAYMENT MATCHING FLOW                        │
│                                                                 │
│  INPUT:                                                         │
│  ├── Bank Statement CSV/XLSX (from Google Drive)                │
│  ├── Lockbox Report (check details)                             │
│  ├── Aging Reports (outstanding invoices from MongoDB)          │
│  └── Extracted Text Data (OCR results from S3)                  │
│                                                                 │
│  PROCESSING:                                                    │
│  ├── Filter transactions by type (ACH vs Lockbox)               │
│  ├── Match payments to invoices using check numbers             │
│  ├── Validate amounts match between sources                     │
│  ├── AI generates payment behavior rules                        │
│  └── Handle duplicates and edge cases                           │
│                                                                 │
│  OUTPUT:                                                        │
│  ├── Matched payments → MongoDB (paymentrecords)                │
│  ├── Unmatched payments → MongoDB + Google Drive                │
│  ├── Payment rules → MongoDB (rules collection)                 │
│  └── Audit logs → MongoDB (auditlogs)                           │
└─────────────────────────────────────────────────────────────────┘
```

---

## 🚀 Entry Point & Trigger

### Trigger Type: **Execute Workflow Trigger** (Sub-Workflow)
This workflow is **NOT standalone** - it's called by another workflow (likely the main orchestrator).

```
┌──────────────────────────────────────────────────┐
│     "When Executed by Another Workflow"          │
│                                                  │
│     INPUT PARAMETERS:                            │
│     ├── processPayment (boolean)                 │
│     ├── userId (string)                          │
│     └── mainExecutionId (string)                 │
│                                                  │
│     Called by: Main Payment Processing Workflow  │
└──────────────────────────────────────────────────┘
                      │
                      ▼
         ┌────────────────────────┐
         │   Parallel Actions:    │
         │   ├── Log Audit Entry  │
         │   └── Track Execution  │
         └────────────────────────┘
```

---

## 📊 Data Sources

### 1. **Google Drive** (Input Files)
| Folder ID | Content | Purpose |
|-----------|---------|---------|
| `12B9A5PII7rjrS_ldzTYapb224TW64Fp6` | Bank Statement CSV | Main transaction data |
| `1-bmSPzleA4y6Qdg0sBW88BF-lvw-MTS0` | Lockbox Report XLSX | Check details |
| `1nw71WRd6DbTlQEiEbDo0xYyiddaxjMjz` | Unprocessed Folder | Store unmatched files |

### 2. **MongoDB Collections**
| Collection | Purpose |
|------------|---------|
| `paymentrecords` | Store matched/unmatched payment records |
| `agingreports` | Outstanding invoices to match against |
| `bankTransactions` | Raw bank transaction history |
| `clients` | Client master data (CustomerID, Name) |
| `rules` | AI-generated payment behavior rules |
| `auditlogs` | Execution tracking |
| `subWorkflowExecutionIds` | Sub-workflow tracking |
| `extracted_text` | OCR extracted data from check images |
| `lockbox` | Lockbox transaction details |
| `bankTotalTransactions` | Daily totals by payment type |

### 3. **AWS S3** (habibnoor-dev-sji bucket)
- Stores PDF/XLSX files of checks for OCR processing
- Used to retrieve binary files for unprocessed lockbox uploads

---

## 🏗 High-Level Architecture

```
                              ┌─────────────────────────────────┐
                              │    TRIGGER: Execute Workflow    │
                              │    (processPayment, userId)     │
                              └───────────────┬─────────────────┘
                                              │
                    ┌─────────────────────────┼─────────────────────────┐
                    │                         │                         │
                    ▼                         ▼                         ▼
           ┌────────────────┐      ┌──────────────────┐      ┌─────────────────┐
           │  Insert Audit  │      │ Track SubWorkflow│      │ Get Aging Report│
           │     Log        │      │   Execution ID   │      │  from MongoDB   │
           └────────────────┘      └──────────────────┘      └────────┬────────┘
                                                                      │
                                                                      ▼
                                                          ┌───────────────────────┐
                                                          │ Search Bank Statement │
                                                          │   in Google Drive     │
                                                          └───────────┬───────────┘
                                                                      │
                    ┌─────────────────────────────────────────────────┤
                    │                                                 │
                    ▼                                                 ▼
           ┌────────────────┐                                ┌────────────────┐
           │ CSV Format?    │                                │ XLSX Format?   │
           │ Download CSV   │                                │ Download XLSX  │
           └───────┬────────┘                                └───────┬────────┘
                   │                                                 │
                   └─────────────────────┬───────────────────────────┘
                                         │
                                         ▼
                              ┌─────────────────────────┐
                              │  Extract Transactions   │
                              │  from Bank Statement    │
                              └───────────┬─────────────┘
                                          │
                    ┌─────────────────────┴─────────────────────┐
                    │          FILTER BY TRANSACTION TYPE        │
                    └─────────────────────┬─────────────────────┘
                                          │
                    ┌─────────────────────┴─────────────────────┐
                    │                                           │
                    ▼                                           ▼
         ┌─────────────────────┐                     ┌─────────────────────┐
         │  ACH DEPOSIT BRANCH │                     │ LOCKBOX DEPOSIT     │
         │  (Electronic)       │                     │ BRANCH (Checks)     │
         └─────────┬───────────┘                     └─────────┬───────────┘
                   │                                           │
                   ▼                                           ▼
         ┌─────────────────────┐                     ┌─────────────────────┐
         │ Execute ACH         │                     │ Process Lockbox     │
         │ Processing Workflow │                     │ Report Data         │
         └─────────────────────┘                     └─────────────────────┘
```

---

## 🔀 Detailed Flow Branches

### Branch 1: ACH Deposit Processing
```
ACH Deposit Transaction
        │
        ▼
┌───────────────────────────────────────┐
│ Execute ACH Processing Workflow       │
│ (Calls: Noor-Inc-ACH-Processing)      │
└───────────────────┬───────────────────┘
                    │
                    ▼
┌───────────────────────────────────────┐
│ Remittance Aging Mapping              │
│ - Map remittance details to aging     │
│ - Match invoice numbers               │
│ - Calculate aging_status              │
│ - Add batch_type, check#, pay_amt     │
└───────────────────┬───────────────────┘
                    │
                    ▼
┌───────────────────────────────────────┐
│ Formatted Remittance Aging Data       │
│ - Set type = "ach"                    │
│ - Build invoice_details string        │
│ - Set transaction_status              │
└───────────────────┬───────────────────┘
                    │
                    ▼
┌───────────────────────────────────────┐
│ Empty Transaction Item if No Client   │
│ - If client_name/customer_id missing  │
│ - Mark as "unmatched"                 │
└───────────────────┬───────────────────┘
                    │
                    ▼
┌───────────────────────────────────────┐
│ Check Customer ID                     │
│ - If customer_id exists → Loop        │
│ - If missing → Skip to Merge          │
└───────────────────┬───────────────────┘
                    │
        ┌───────────┴───────────┐
        │                       │
        ▼                       ▼
┌─────────────────┐    ┌─────────────────────┐
│ Loop Over Items │    │ Direct to Merge     │
│ - Find Client   │    │ (No client lookup)  │
│ - Create if new │    └─────────────────────┘
└────────┬────────┘
         │
         ▼
┌───────────────────────────────────────┐
│ Insert or Update ACH Payment Records  │
│ Collection: paymentrecords            │
│ Fields: type, client_id, amount,      │
│         remittance_details, status    │
└───────────────────────────────────────┘
```

### Branch 2: Lockbox Deposit Processing
```
Lockbox Deposit Transaction
        │
        ▼
┌───────────────────────────────────────┐
│ Fetch Check Details from Google Drive │
│ (Lockbox Report XLSX)                 │
└───────────────────┬───────────────────┘
                    │
                    ▼
┌───────────────────────────────────────┐
│ Validate Lockbox Report Columns       │
│ Required: Date, Item Type, CHK Acct#, │
│           Amount, Check Number, etc.  │
└───────────────────┬───────────────────┘
                    │
        ┌───────────┴───────────┐
        │                       │
        ▼                       ▼
   Validation         Validation
   FAILED             PASSED
        │                       │
        ▼                       ▼
┌──────────────┐     ┌───────────────────────────┐
│ Stop & Error │     │ Filter: Item Type = Check │
│ Log Error    │     └─────────────┬─────────────┘
└──────────────┘                   │
                                   ▼
                    ┌───────────────────────────────┐
                    │ Map Data from Google Sheets   │
                    │ - Format dates (YYYYMMDD)     │
                    │ - Parse currency amounts      │
                    │ - Deduplicate checks          │
                    └───────────────┬───────────────┘
                                    │
                                    ▼
                    ┌───────────────────────────────┐
                    │ Merge with Previous Records   │
                    │ (from MongoDB paymentrecords) │
                    │ - Find unmatched lockbox type │
                    │ - Combine for processing      │
                    └───────────────┬───────────────┘
                                    │
                                    ▼
                    ┌───────────────────────────────┐
                    │ Find Extracted Text Documents │
                    │ (OCR data from check images)  │
                    │ Collection: extracted_text    │
                    └───────────────┬───────────────┘
                                    │
                                    ▼
                    ┌───────────────────────────────┐
                    │ Match Check# with Extracted   │
                    │ - Compare check numbers       │
                    │ - Verify amounts match        │
                    │ - Link invoices to checks     │
                    └───────────────┬───────────────┘
                                    │
                    ┌───────────────┴───────────────┐
                    │                               │
                    ▼                               ▼
          MATCHED = TRUE               MATCHED = FALSE
                    │                               │
                    ▼                               ▼
        ┌───────────────────┐           ┌─────────────────────┐
        │ Has Invoices?     │           │ Mark as Unmatched   │
        │ (If4 condition)   │           │ Save to MongoDB     │
        └─────────┬─────────┘           └─────────────────────┘
                  │
        ┌─────────┴─────────┐
        │                   │
        ▼                   ▼
   HAS_INVOICES=TRUE   HAS_INVOICES=FALSE
        │                   │
        ▼                   ▼
┌─────────────────┐  ┌──────────────────────┐
│ Map to Aging    │  │ Not found invoice    │
│ Report Data     │  │ numbers - Save to DB │
│ (Check invoice  │  │ Upload to S3         │
│ status matched) │  └──────────────────────┘
└────────┬────────┘
         │
         ▼
┌───────────────────────────────────────┐
│ Check Match Status                    │
│ (If3: matched_status == "matched"?)   │
└───────────────────┬───────────────────┘
                    │
        ┌───────────┴───────────┐
        │                       │
        ▼                       ▼
   MATCHED                NOT MATCHED
        │                       │
        ▼                       ▼
┌─────────────────┐    ┌───────────────────────┐
│ Delete lockbox  │    │ Upload unprocessed    │
│ entry from DB   │    │ file to Google Drive  │
│ (All invoices   │    │ (Unprocessed folder)  │
│ resolved)       │    └───────────────────────┘
└─────────────────┘
```

---

## 🤖 AI Usage

### AI Component: OpenAI GPT-4.1-mini
**Location in Flow:** After getting matched aging report data

```
┌───────────────────────────────────────────────────────────────────┐
│                        AI AGENT NODE                              │
│                                                                   │
│  PURPOSE: Generate Payment Behavior Rules                         │
│                                                                   │
│  INPUT:                                                           │
│  - Matched payment data from aging report                         │
│  - Historical payment patterns                                    │
│                                                                   │
│  PROMPT SUMMARY:                                                  │
│  "You are a financial payment behavior analyst that generates     │
│   validation rules from historical payment data..."               │
│                                                                   │
│  GENERATES EXACTLY 5 RULES covering:                              │
│  - Payment method preferences (lockbox vs ACH)                    │
│  - Payment timing behaviors                                       │
│  - Amount range patterns                                          │
│  - Account usage consistency                                      │
│  - Memo/description field patterns                                │
│                                                                   │
│  OUTPUT FORMAT (JSON):                                            │
│  [                                                                │
│    {                                                              │
│      "RULE_NAME": "...",                                          │
│      "DESCRIPTION": "..."                                         │
│    }                                                              │
│  ]                                                                │
│                                                                   │
│  STORAGE: MongoDB "rules" collection (if not duplicate)           │
└───────────────────────────────────────────────────────────────────┘
```

### AI Flow:
```
getting aging report matched data
            │
            ▼
       AI Agent (GPT-4.1-mini)
            │
            ▼
      Format values1 (Parse JSON)
            │
            ▼
      Finde Rule (Check if exists in MongoDB)
            │
            ▼
   If (Rule doesn't exist?)
            │
    ┌───────┴───────┐
    ▼               ▼
  EXISTS        NEW RULE
    │               │
    ▼               ▼
  SKIP         MongoDB2 (Insert)
```

---

## 💾 Database Operations

### Write Operations (Inserts/Updates)
```
┌────────────────────────────────────────────────────────────────────┐
│ COLLECTION: auditlogs                                              │
│ Operation: INSERT                                                  │
│ Fields: executionId, userId                                        │
│ When: At workflow start                                            │
├────────────────────────────────────────────────────────────────────┤
│ COLLECTION: subWorkflowExecutionIds                                │
│ Operation: INSERT                                                  │
│ Fields: workflowType, executionId, mainExecutionId                 │
│ When: At workflow start                                            │
├────────────────────────────────────────────────────────────────────┤
│ COLLECTION: bankTransactions                                       │
│ Operation: INSERT                                                  │
│ Fields: All bank statement columns                                 │
│ When: After extracting bank CSV/XLSX                               │
├────────────────────────────────────────────────────────────────────┤
│ COLLECTION: lockbox                                                │
│ Operation: INSERT                                                  │
│ Fields: Date, TransAmount, Item Type, Check Number, etc.           │
│ When: After processing lockbox report                              │
├────────────────────────────────────────────────────────────────────┤
│ COLLECTION: paymentrecords                                         │
│ Operation: INSERT / UPDATE / UPSERT                                │
│ Fields: check_number, amount, matched_status, type, client_name,   │
│         check_status, invoice_details, lockbox_date, reviewing,    │
│         approved, client_id, created_At                            │
│ When: For both ACH and Lockbox matched/unmatched records           │
├────────────────────────────────────────────────────────────────────┤
│ COLLECTION: clients                                                │
│ Operation: INSERT (if new)                                         │
│ Fields: code, client_name                                          │
│ When: New client discovered during matching                        │
├────────────────────────────────────────────────────────────────────┤
│ COLLECTION: rules                                                  │
│ Operation: INSERT                                                  │
│ Fields: RULE_NAME, DESCRIPTION                                     │
│ When: AI generates new unique rules                                │
├────────────────────────────────────────────────────────────────────┤
│ COLLECTION: bankTotalTransactions                                  │
│ Operation: FIND_ONE_AND_UPDATE (upsert)                            │
│ Fields: type, totalAmount, date, created_At                        │
│ When: Storing daily lockbox totals                                 │
└────────────────────────────────────────────────────────────────────┘
```

### Delete Operations
```
┌────────────────────────────────────────────────────────────────────┐
│ COLLECTION: lockbox                                                │
│ Operation: DELETE                                                  │
│ Query: {type: "lockbox", "Check Number": check_number}             │
│ When: All invoices for a check are matched                         │
├────────────────────────────────────────────────────────────────────┤
│ COLLECTION: agingreports                                           │
│ Operation: DELETE                                                  │
│ Query: {InvoiceNumber: matched_invoice}                            │
│ When: Invoice is fully paid (ACH match)                            │
└────────────────────────────────────────────────────────────────────┘
```

---

## 🛤 All Possible Routes (Start to End)

### Route 1: ACH Deposit - Full Match
```
START → Trigger
  │
  ├→ Audit Log + Execution Tracking
  │
  ├→ Get Aging Report from MongoDB
  │
  ├→ Download Bank Statement (CSV/XLSX)
  │
  ├→ Extract & Filter → "ACH Deposit" detected
  │
  ├→ Execute ACH Processing Workflow (sub-workflow)
  │
  ├→ Remittance Aging Mapping (match invoices)
  │
  ├→ Client Exists? 
  │    YES → Get Client Data
  │    NO  → Create Client in MongoDB
  │
  ├→ Insert/Update ACH Payment Records
  │
  ├→ If Matched → Delete from agingreports
  │
  └→ END (paymentrecords updated, aging cleaned)
```

### Route 2: ACH Deposit - No Match (Unmatched)
```
START → Trigger
  │
  ├→ ... (same as above until matching)
  │
  ├→ No invoice match found
  │
  ├→ Set transaction_status = "unmatched"
  │
  ├→ reviewing = "no"
  │
  ├→ Insert into paymentrecords with unmatched status
  │
  └→ END (unmatched ACH stored for manual review)
```

### Route 3: Lockbox Deposit - Matched with All Invoices Found
```
START → Trigger
  │
  ├→ Audit Log + Execution Tracking
  │
  ├→ Get Aging Report
  │
  ├→ Download Bank Statement
  │
  ├→ Filter → "Lockbox Deposit" detected
  │
  ├→ Fetch Lockbox Report (check details)
  │
  ├→ Validate Lockbox Columns → PASSED
  │
  ├→ Filter for Item Type = "Check"
  │
  ├→ Get OCR Extracted Text from MongoDB
  │
  ├→ Match Check Numbers with Extracted Data → MATCH FOUND
  │
  ├→ Has Invoices? → YES
  │
  ├→ Map Invoices to Aging Report
  │
  ├→ All Invoice Status = "matched"
  │
  ├→ Store in paymentrecords
  │
  ├→ Delete lockbox entry (fully reconciled)
  │
  └→ END (fully matched lockbox payment)
```

### Route 4: Lockbox Deposit - Partial Match (Some Invoices Missing)
```
START → Trigger
  │
  ├→ ... (same as above until invoice mapping)
  │
  ├→ Some invoices matched, some not
  │
  ├→ Set matched_status = "unmatched"
  │
  ├→ Set reviewing = "yes" (needs manual review)
  │
  ├→ Store in paymentrecords
  │
  ├→ If not duplicate:
  │    ├→ Create/Find "Unprocessed" folder in Drive
  │    └→ Upload check file to folder (via S3)
  │
  └→ END (partial match, files uploaded for review)
```

### Route 5: Lockbox Deposit - No Invoice Numbers Found
```
START → Trigger
  │
  ├→ ... (same as above until invoice check)
  │
  ├→ Has Invoices? → NO
  │
  ├→ Set status = "Invoice numbers missing"
  │
  ├→ Store in paymentrecords (MongoDB)
  │
  ├→ Create "Unprocessed_Lockbox" folder in Google Drive
  │
  ├→ Upload check PDF/XLSX from S3 to Drive
  │
  └→ END (no invoices, file saved for manual entry)
```

### Route 6: Lockbox Deposit - Check Not Found in Extracted Data
```
START → Trigger
  │
  ├→ ... (same as above until matching)
  │
  ├→ Match Check Number → NO MATCH IN EXTRACTED DATA
  │
  ├→ Check for duplicates in paymentrecords
  │
  ├→ If not duplicate:
  │    ├→ Set check_status = "Missing"
  │    ├→ Set status = "unmatched"
  │    └→ Store in paymentrecords
  │
  ├→ Output message: "Workflow Executed Successfully"
  │
  └→ END (unmatched check saved)
```

### Route 7: Lockbox Validation Failed
```
START → Trigger
  │
  ├→ ... (same as above until validation)
  │
  ├→ Validate Lockbox Columns → FAILED
  │    (Missing: Date, Check Number, etc.)
  │
  ├→ Set executionError = true
  │
  ├→ Update subWorkflowExecutionIds with error
  │
  ├→ Stop & Error Node → Throw Error
  │
  └→ END (workflow stopped, error logged)
```

### Route 8: Duplicate Payment Detection
```
START → Trigger
  │
  ├→ ... (same as above until duplicate check)
  │
  ├→ Compare with existing paymentrecords:
  │    - Same check_number
  │    - Same lockbox_date
  │    - Same amount
  │
  ├→ If DUPLICATE FOUND:
  │    ├→ Set historical = "no"
  │    ├→ Update existing record (not insert)
  │    └→ Preserve approved status
  │
  └→ END (duplicate handled, record updated)
```

---

## 📤 Final Outputs

### 1. MongoDB Records Created/Updated
```
┌─────────────────────────────────────────────────────────────────┐
│ paymentrecords (Main Output)                                    │
│                                                                 │
│ Matched ACH Payment:                                            │
│ {                                                               │
│   type: "ach",                                                  │
│   transaction_status: "matched",                                │
│   client_id: "64abc...",                                        │
│   client_name: "ABC Company",                                   │
│   total_amount: "5000.00",                                      │
│   invoice_details: "INV-001,INV-002",                           │
│   remittance_details: [...],                                    │
│   reviewing: "no",                                              │
│   approved: "AI",                                               │
│   created_At: "2025-12-18"                                      │
│ }                                                               │
│                                                                 │
│ Matched Lockbox Payment:                                        │
│ {                                                               │
│   type: "lockbox",                                              │
│   matched_status: "matched",                                    │
│   check_number: "5970",                                         │
│   amount: "1067.41",                                            │
│   client_name: "XYZ Corp",                                      │
│   check_status: "found",                                        │
│   invoice_details: [                                            │
│     { invoiceNumber: "INV-100", status: "matched", ... }        │
│   ],                                                            │
│   lockbox_date: "2025-06-10",                                   │
│   reviewing: "no",                                              │
│   approved: "AI"                                                │
│ }                                                               │
│                                                                 │
│ Unmatched Payment:                                              │
│ {                                                               │
│   type: "lockbox",                                              │
│   matched_status: "unmatched",                                  │
│   check_status: "Missing",                                      │
│   status: "unmatched",                                          │
│   reviewing: "no"                                               │
│ }                                                               │
└─────────────────────────────────────────────────────────────────┘
```

### 2. Google Drive Uploads
```
/Unprocessed/
  └── 2025-12-18_UnProcessed_Lockbox/
        ├── check_5970.pdf
        ├── check_1975699.pdf
        └── ...
```

### 3. AI-Generated Rules (MongoDB: rules)
```json
{
  "RULE_NAME": "Lockbox Check Consistency Pattern",
  "DESCRIPTION": "Customer ABC Corp consistently pays via lockbox 
                  checks within 30 days of invoice date, typically 
                  matching invoice amounts exactly."
}
```

### 4. Audit Trail
```
auditlogs: { executionId: "xxx", userId: "user123" }
subWorkflowExecutionIds: { workflowType: "PROCESS_PAYMENT", ... }
```

---

## 📊 Visual Flow Diagrams

### Master Flow Diagram
```
                                    ┌─────────────────────┐
                                    │ 🚀 WORKFLOW START   │
                                    │ (Sub-workflow call) │
                                    └──────────┬──────────┘
                                               │
                     ┌─────────────────────────┼─────────────────────────┐
                     │                         │                         │
                     ▼                         ▼                         ▼
              ┌─────────────┐          ┌─────────────┐          ┌─────────────────┐
              │ 📝 Audit    │          │ 📊 Track    │          │ 📄 Get Aging    │
              │    Log      │          │ Execution   │          │    Report       │
              └─────────────┘          └─────────────┘          └────────┬────────┘
                                                                         │
                                                                         ▼
                                                          ┌──────────────────────────┐
                                                          │ 📁 Get Bank Statement    │
                                                          │    from Google Drive     │
                                                          └──────────────┬───────────┘
                                                                         │
                                                           ┌─────────────┴─────────────┐
                                                           │     FILE TYPE CHECK       │
                                                           └─────────────┬─────────────┘
                                                                         │
                                               ┌─────────────────────────┼─────────────────────────┐
                                               │                         │                         │
                                               ▼                         ▼                         ▼
                                        ┌─────────────┐          ┌─────────────┐          ┌─────────────┐
                                        │ 📄 CSV      │          │ 📑 XLSX     │          │ Other       │
                                        │ Extract     │          │ Extract     │          │ (Skip)      │
                                        └──────┬──────┘          └──────┬──────┘          └─────────────┘
                                               │                         │
                                               └─────────────┬───────────┘
                                                             │
                                                             ▼
                                              ┌──────────────────────────┐
                                              │ 🔍 FILTER BY DESCRIPTION │
                                              │ "ACH Deposit" OR         │
                                              │ "Lockbox Deposit"        │
                                              └──────────────┬───────────┘
                                                             │
                               ┌─────────────────────────────┼─────────────────────────────┐
                               │                             │                             │
                               ▼                             ▼                             ▼
                    ┌──────────────────┐          ┌──────────────────┐          ┌──────────────────┐
                    │ 💳 ACH DEPOSIT   │          │ 📦 LOCKBOX       │          │ Other (Skip)     │
                    │    BRANCH        │          │    BRANCH        │          └──────────────────┘
                    └────────┬─────────┘          └────────┬─────────┘
                             │                             │
                             ▼                             ▼
        ┌────────────────────────────────┐   ┌────────────────────────────────┐
        │ Execute ACH Processing         │   │ Get Lockbox Report             │
        │ Sub-workflow                   │   │ from Google Drive              │
        └─────────────┬──────────────────┘   └─────────────┬──────────────────┘
                      │                                    │
                      ▼                                    ▼
        ┌────────────────────────────────┐   ┌────────────────────────────────┐
        │ Remittance → Aging Mapping     │   │ Validate Lockbox Columns       │
        │ Match invoices to payments     │   │ (Date, Check#, Amount, etc.)   │
        └─────────────┬──────────────────┘   └─────────────┬──────────────────┘
                      │                                    │
                      ▼                                    ▼
        ┌────────────────────────────────┐   ┌────────────────────────────────┐
        │ Find/Create Client             │   │ Filter: Item Type = "Check"   │
        │ Loop through transactions      │   │ Get check numbers & amounts   │
        └─────────────┬──────────────────┘   └─────────────┬──────────────────┘
                      │                                    │
                      ▼                                    ▼
        ┌────────────────────────────────┐   ┌────────────────────────────────┐
        │ 💾 Insert/Update ACH Records   │   │ Match with Extracted Text      │
        │ (paymentrecords collection)    │   │ (OCR data from check images)   │
        └─────────────┬──────────────────┘   └─────────────┬──────────────────┘
                      │                                    │
                      ▼                           ┌────────┴────────┐
        ┌────────────────────────────────┐        │                 │
        │ If Matched → Delete from       │        ▼                 ▼
        │ agingreports (invoice paid)    │   MATCHED           NOT MATCHED
        └─────────────┬──────────────────┘        │                 │
                      │                           ▼                 ▼
                      │            ┌─────────────────────┐  ┌─────────────────────┐
                      │            │ Map to Aging Report │  │ Mark as Unmatched   │
                      │            │ Check invoice status│  │ Save to DB          │
                      │            └──────────┬──────────┘  │ Upload to Drive/S3  │
                      │                       │             └─────────────────────┘
                      │            ┌──────────┴──────────┐
                      │            │                     │
                      │            ▼                     ▼
                      │      ALL MATCHED          PARTIAL/NONE
                      │            │                     │
                      │            ▼                     ▼
                      │  ┌─────────────────────┐  ┌─────────────────────┐
                      │  │ 💾 Store as matched │  │ 💾 Store + Upload   │
                      │  │ Delete lockbox entry│  │    unprocessed file │
                      │  └──────────┬──────────┘  └──────────┬──────────┘
                      │             │                        │
                      └─────────────┼────────────────────────┘
                                    │
                                    ▼
                      ┌────────────────────────────────┐
                      │ 🤖 AI: Generate Payment Rules  │
                      │ (If matched data available)    │
                      └─────────────┬──────────────────┘
                                    │
                                    ▼
                      ┌────────────────────────────────┐
                      │ 💾 Store Rules in MongoDB      │
                      │ (if unique)                    │
                      └─────────────┬──────────────────┘
                                    │
                                    ▼
                          ┌─────────────────┐
                          │  ✅ WORKFLOW    │
                          │     COMPLETE    │
                          └─────────────────┘
```

---

## 📚 Key Takeaways

### 1. **Two Main Payment Types**
- **ACH** = Electronic transfers (matched via reference, memo, client name)
- **Lockbox** = Physical checks (matched via check number from OCR)

### 2. **Three Data Matching Levels**
- Bank Statement → Lockbox Report (amount & date)
- Lockbox Report → Extracted Text (check number)
- Extracted Text → Aging Report (invoice numbers)

### 3. **AI Role**
- Generates payment behavior rules for pattern recognition
- Uses GPT-4.1-mini
- Rules stored in MongoDB for future validation

### 4. **File Storage Strategy**
- Unmatched/unprocessed files → Google Drive (organized by date)
- Original check images → AWS S3
- All transaction data → MongoDB

### 5. **Status Fields**
| Field | Values | Meaning |
|-------|--------|---------|
| `matched_status` | matched / unmatched | Overall payment match |
| `check_status` | found / Missing | Check file located |
| `transaction_status` | matched / unmatched | Transaction level match |
| `reviewing` | yes / no | Needs manual review |
| `approved` | AI / manual | Approval source |

---

## 🔗 Related Workflows

This workflow interacts with:
1. **Noor-Inc-ACH-Processing** (`p8z3PYepGY4nKJ07`) - ACH sub-workflow
2. **Noor-Inc-unmatched-data** (`1cCkpHqMbnlhSI8g`) - Unmatched data handler
3. **Global Error Handler** (`yIenEB6wDJgCkTcs`) - Error management

---

*Documentation generated: December 18, 2025*
