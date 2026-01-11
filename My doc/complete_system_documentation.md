# 📚 Noor Staffing Payment Matching System
## Complete Technical & Business Documentation

---

# 🎯 EXECUTIVE SUMMARY

## What This System Does

**Noor Staffing** receives payments from 900+ clients. Each payment needs to be matched to the correct invoice(s). This n8n automation system:

1. **Ingests** daily payment data (Bank Statement, Lockbox, Check PDFs, Aging Reports)
2. **Extracts** invoice numbers from documents using OCR + AI
3. **Matches** payments to outstanding invoices
4. **Flags** unmatched items for manual review

## Key Numbers
- **2,200+ invoices/week** generated
- **3 payment types:** Lockbox Checks, ACH/Wire, Credit Card
- **Goal:** Reduce manual work by auto-matching as many payments as possible

---

# 🏗️ SYSTEM ARCHITECTURE

## Component Overview

```
┌─────────────────────────────────────────────────────────────────────┐
│                          DATA SOURCES                                │
├─────────────────────────────────────────────────────────────────────┤
│  📁 Google Drive              📧 Email (ar.hub)      📊 Avionte     │
│  ├── /Aging (invoices)        ar.ai@noorstaffing.com (Master ERP)   │
│  ├── /Bank_Statement          Remittance emails                      │
│  ├── /Lockbox (Excel)                                                │
│  └── /Check_PDF (scans)                                              │
└─────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────┐
│                       PROCESSING LAYER                               │
├─────────────────────────────────────────────────────────────────────┤
│  🔄 n8n Workflows              ☁️ External Services                 │
│  ├── Main Orchestrator         ├── cashappbk.noorstaffing.com/api   │
│  ├── PDF Batch Processing      │   ├── /ocr/upload                  │
│  ├── Payment Matching          │   ├── /pdf/split                   │
│  ├── ACH Processing            │   └── /db-executions/aging-report  │
│  └── Email Processing          ├── AWS S3 (habibnoor-dev-sji)       │
│                                ├── AWS Textract (backup OCR)        │
│                                └── OpenAI GPT-4 (extraction)        │
└─────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────┐
│                         DATA STORAGE                                 │
├─────────────────────────────────────────────────────────────────────┤
│  🍃 MongoDB Collections:                                             │
│  ├── agingreports    (open invoices from Avionte)                   │
│  ├── paymentrecords  (matched payment history)                      │
│  ├── lockbox         (lockbox check data)                           │
│  ├── clients         (client info & aliases)                        │
│  ├── rules           (AI-generated matching rules)                  │
│  ├── extracted_text  (OCR results from PDFs)                        │
│  └── auditlogs       (workflow execution tracking)                  │
└─────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────┐
│                          USER INTERFACE                              │
├─────────────────────────────────────────────────────────────────────┤
│  💻 CashApp UI (cashapp.noorstaffing.com)                           │
│  ├── View Matched payments                                           │
│  ├── View Unmatched payments (needs manual review)                  │
│  ├── View Partially Matched payments                                │
│  └── Filter by: Lockbox / ACH                                       │
└─────────────────────────────────────────────────────────────────────┘
```

---

# 💰 PAYMENT TYPES EXPLAINED

## 1. LOCKBOX (Physical Checks) ✅ Easiest to Match

### What Happens
1. Client mails check to bank lockbox address
2. Bank scans check and creates:
   - **Check PDF** (scanned image with remittance stub)
   - **Lockbox Excel** (check number, amount - NO invoice number)
3. Files appear in Google Drive `/Lockbox` and `/Check_PDF`

### Data Available

| Source | Contains |
|--------|----------|
| **Lockbox Excel** | Date, Check#, Amount, R/T# |
| **Check PDF** | Check image + Remittance stub with invoice numbers |

### Where Invoice Number Is Found
- **In the PDF** - usually on remittance stub attached to check
- **In memo line** - sometimes handwritten
- **corro = 0**, **coupon = remittance info** (bank terminology)

### Processing Flow
```
Check PDF → CashApp API (/pdf/split) → Split pages
         → CashApp API (/ocr/upload) → Extract text
         → OpenAI GPT-4 → Extract invoice numbers
         → Match to agingreports collection
```

---

## 2. ACH (Electronic Transfer) ⚠️ Harder to Match

### What Happens
1. Client sends electronic payment (no paper)
2. Appears in Bank Statement as "ACH Deposit"
3. **No remittance attached** to the bank entry

### Data Available

| Source | Contains |
|--------|----------|
| **Bank Statement CSV** | Date, Amount, Code (142=ACH), Description, Memo |
| **ar.hub Email** | Remittance details (may or may not exist) |

### Where Invoice Number Is Found
- **In ar.hub (email inbox)** - client emails remittance
- **Sometimes in bank Memo** - partial info like "INV 123456"
- **In VMS portal** - if client uses a Vendor Management System

### The ACH Problem
```
Bank Statement shows: $18,572.75 from "R365 Payments STAR STAFFING"
Aging Report shows:   Client name = "Star Staffing Group LLC"

→ Names don't match exactly!
→ No invoice number in bank statement!
→ Must search ar.hub email by amount to find remittance
```

### Manual Process When System Fails
1. Find amount in bank statement
2. Search ar.hub (Gmail) by that amount
3. Find remittance email with invoice list
4. Manually match invoices

---

## 3. Wire Transfer

- Similar to ACH (electronic)
- Appears in Bank Statement with Code 195
- Same challenges as ACH

---

## 4. Credit Card (Square)

- Square CSV export contains invoice numbers in Description field
- **Easiest to match** - invoice# clearly visible
- Example: `Description: "4801473, Processing Fee"`

---

# 📂 GOOGLE DRIVE FILE STRUCTURE

Files must be uploaded by **ar.ai@noorstaffing.com** every morning:

```
📁 Google Drive
│
├── 📁 Aging/
│   └── AgingReport.xlsx (from Avionte)
│       ├── InvoiceNumber
│       ├── CustomerID  
│       ├── CustomerName
│       ├── InvoiceAmount (original)
│       ├── BalanceAmount (outstanding)
│       └── StaffingCompany
│
├── 📁 Bank Statement/
│   └── NSGBalanceTransactionReporting.csv
│       ├── Credit Amount
│       ├── Code (115=Lockbox, 142=ACH, 195=Wire)
│       ├── Description
│       └── Memo (client hint)
│
├── 📁 Lockbox/
│   └── LockboxReport.xlsx (from bank portal)
│       ├── Check Number
│       ├── Amount  
│       └── (NO invoice numbers!)
│
└── 📁 Check_PDF/
    └── Scanned check images
        ├── Check image (page 1)
        └── Remittance stub (page 2+) ← Invoice#s here!
```

---

# 🔄 N8N WORKFLOW OVERVIEW

## Main Workflows (25 total)

| Category | Workflow | Purpose |
|----------|----------|---------|
| **Orchestration** | Payment Matching Main Flow | Entry point, triggers sub-workflows |
| **Core Processing** | Payment-Matching-Flow | Main matching engine (253 nodes!) |
| **PDF Processing** | Pdf-in-batches-flow | Download PDFs, run OCR, extract text |
| **ACH Specific** | ACH-Processing | Handle electronic payments |
| **Email** | Email Processing | Read ar.hub for remittances |
| **Data Load** | aging-report-processing | Load Avionte aging data |
| **Review** | Update-Payment-Review | Handle manual review updates |
| **Error Handling** | Global Error Handler | Catch and log errors |

## Trigger Flow

```mermaid
flowchart LR
    A["🌐 Webhook POST<br/>/v1/process-payments"] --> B["Main Flow"]
    B --> C["File Presence<br/>Checker"]
    C --> D["PDF Batch<br/>Processing"]
    D --> E["Payment<br/>Matching"]
    E --> F["Save Results<br/>to MongoDB"]
```

---

# 🔌 EXTERNAL SERVICES

## 1. CashApp Backend API

| Endpoint | Purpose |
|----------|---------|
| `/api/ocr/upload` | OCR processing of PDF/images |
| `/api/pdf/split` | Split multi-page PDFs into batches |
| `/api/db-executions/aging-report` | Store aging data to MongoDB |

> **Note:** This is a custom backend, not the Square Cash App

## 2. AWS S3 (habibnoor-dev-sji bucket)

- Stores uploaded PDF files
- Used for Textract integration
- Files named with timestamp: `live-20251012143256-filename.pdf`

## 3. AWS Textract

- Backup OCR service for unmatched data
- Used when initial OCR fails
- Calls `StartDocumentAnalysis` → `GetDocumentAnalysis`

## 4. OpenAI GPT-4

- Extracts structured data from OCR text
- Model: `gpt-4.1-mini-2025-04-14`
- Prompt extracts: invoice_number, check_number, amount, client_name

---

# 🎯 MATCHING LOGIC

## Step 1: Extract Invoice Numbers

From Check PDFs:
```javascript
// OpenAI prompt extracts:
{
  "invoice_number": "51558826",
  "check_number": "754163",
  "net_amount": "2930.77",
  "client_name": "XYZ Corp"
}
```

## Step 2: Match to Aging Report

```javascript
// Create lookup map from aging report
const sheetMap = {};
sheetData.forEach(row => {
  const invoiceNum = row.InvoiceNumber?.toString().trim();
  if (invoiceNum) {
    sheetMap[invoiceNum] = row;
  }
});

// Check if invoice exists
const sheet = sheetMap[invNum];
if (sheet) {
  status = "matched";
} else {
  status = "unmatched";
}
```

## Step 3: Determine Overall Status

```javascript
const allMatched = invoice_details.every(inv => inv.status === "matched");
const matchedStatus = allMatched ? "matched" : "unmatched";

// If some matched, some not → needs review
const hasMatched = invoice_details.some(inv => inv.status === "matched");
const hasUnmatched = invoice_details.some(inv => inv.status === "unmatched");
const reviewing = hasMatched && hasUnmatched ? "yes" : "no";
```

---

# ❌ WHY MATCHING FAILS

## 1. Identifier Confusion
- System confuses **check number** with **invoice number**
- Both are 6-8 digit numbers
- OCR extracts all numbers, doesn't know which is which

## 2. Client Name Mismatch (ACH)
- Bank shows: `"R365 Payments STAR STAFFING"`
- Aging report: `"Star Staffing Group LLC"`
- **No alias mapping** → fails to match

## 3. Invoice Not in Email
- ACH payment arrives
- Client didn't send remittance email
- System can't find invoice numbers
- Creates **dummy invoice** with total amount

## 4. OCR Format Errors
- Invoice written as: `"INV 4801797"`
- OCR reads as: `"INV4801797"` or `"INV 480 1797"`
- No normalization → fails to match

## 5. VMS Fees Not Handled
- Client pays $950 for $1000 invoice (VMS fee deducted)
- System expects exact match
- **Not yet implemented**

---

# 📊 SAMPLE DATA ANALYSIS

## Bank Statement Entry (ACH)
```csv
Credit Amount: $18,572.75
Code: 142 (ACH Deposit)
Description: "DDA ACH Deposit"
Memo: "R365 Payments PAYMENT STAR STAFFING WALKER R"
```

## Bank Statement Entry (Lockbox)
```csv
Credit Amount: $170,759.83
Code: 115 (Lockbox Deposit)
Reference: 847621
Memo: "LOCKBOX DEPOSIT"
```
→ Must look at Check PDFs for invoice details

## Lockbox CSV Entry
```csv
Date: 20250610
Amount: $2,930.77
Check Number: 754163
R/T: 11201539
```
→ No invoice number! Must OCR the PDF.

---

# 🔧 CURRENT LIMITATIONS

| Issue | Impact | Status |
|-------|--------|--------|
| No client alias mapping | ACH matching fails | ❌ Not fixed |
| VMS fees not calculated | Amount mismatch | ❌ Not implemented |
| Invoice# vs Check# confusion | Wrong matches | ⚠️ Partial |
| No feedback loop | AI doesn't learn from corrections | ❌ Not implemented |
| 9 AM cutoff | Late files deferred | ⚠️ By design |

---

# 🎯 IMPROVEMENT OPPORTUNITIES

## Priority 1: Client Alias Mapping
```javascript
// Add to clients collection
{
  client_id: "1234",
  client_name: "Star Staffing Group LLC",
  aliases: ["R365 Payments STAR STAFFING", "StarStaff", "STAR STAFFING"]
}
```

## Priority 2: Invoice Number Validation
```javascript
// Distinguish invoice# from check#
function isInvoiceNumber(text) {
  // Invoice: 7-8 digits, starts with 4 or 5
  return /^(4|5)\d{6,7}$/.test(text);
}

function isCheckNumber(text) {
  // Check: usually 5-7 digits, any pattern
  return /^\d{5,7}$/.test(text) && !isInvoiceNumber(text);
}
```

## Priority 3: Confidence Scoring
```javascript
// Instead of binary matched/unmatched
{
  status: "matched",
  confidence: 0.95,  // High confidence
  match_type: "invoice_number_exact"
}

{
  status: "matched",
  confidence: 0.65,  // Low confidence - flag for review
  match_type: "amount_only"
}
```

---

# 📋 DAILY OPERATIONS

## Morning Routine (Manual)
1. Download Aging Report from Avionte
2. Download Bank Statement from bank portal
3. Download Lockbox files from bank portal
4. Upload all to Google Drive (4 folders)
5. Press trigger button in CashApp UI

## After Processing (Manual)
1. Review unmatched items in CashApp UI
2. Search ar.hub (email) for missing remittances
3. Contact clients if remittance not found
4. **Update Avionte manually** (no API integration)

---

# 🔑 KEY INSIGHT

> **Avionte is the master system.** Everything must eventually be updated there manually. The n8n system just helps identify which invoices to update faster.

---

# 📚 REFERENCE: MongoDB Collections

| Collection | Purpose | Key Fields |
|------------|---------|------------|
| `agingreports` | Open invoices | InvoiceNumber, CustomerID, BalanceAmount |
| `paymentrecords` | Matched payments | check_number, invoice_details, matched_status |
| `lockbox` | Lockbox check data | check_number, amount, client_name |
| `clients` | Client info | client_id, client_name, aliases |
| `rules` | AI-generated rules | RULE_NAME, DESCRIPTION |
| `extracted_text` | OCR results | text, uploaded_file_name |
| `auditlogs` | Workflow tracking | executionId, status, timestamp |
