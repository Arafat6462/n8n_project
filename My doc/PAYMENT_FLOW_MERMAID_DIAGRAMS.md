# 🎯 Noor Inc Payment Matching Flow - Mermaid Visualizations

> **How to View These Diagrams:**
> - GitHub: Renders automatically in `.md` files
> - VS Code: Install "Markdown Preview Mermaid Support" extension
> - Online: Paste code at [mermaid.live](https://mermaid.live)

---

## 1️⃣ High-Level Overview (Flowchart)

```mermaid
flowchart TB
    subgraph TRIGGER["🚀 TRIGGER"]
        A[/"When Executed by Another Workflow"\]
        A -->|"processPayment, userId, mainExecutionId"| B
    end

    subgraph INIT["📝 INITIALIZATION"]
        B[Edit Fields - Set Execution Context]
        B --> C[Insert Audit Log]
        B --> D[Track SubWorkflow Execution]
        B --> E[Get Aging Report from MongoDB]
    end

    subgraph DATA["📥 DATA INGESTION"]
        E --> F[Search Bank Statement in Google Drive]
        F --> G{File Type?}
        G -->|CSV| H[Download & Extract CSV]
        G -->|XLSX| I[Download & Extract XLSX]
        H --> J[Insert Bank Transactions to MongoDB]
        I --> J
    end

    subgraph FILTER["🔀 TRANSACTION FILTER"]
        J --> K{Filter by Description}
        K -->|"Contains 'ACH Deposit'"| L[ACH Branch]
        K -->|"Contains 'Lockbox Deposit'"| M[Lockbox Branch]
        K -->|Other| N[Skip/Ignore]
    end

    subgraph ACH["💳 ACH PROCESSING"]
        L --> O[Execute ACH Processing Workflow]
        O --> P[Remittance Aging Mapping]
        P --> Q[Format Remittance Data]
        Q --> R{Client Found?}
        R -->|Yes| S[Get/Create Client]
        R -->|No| T[Mark as Unmatched]
        S --> U[Insert/Update ACH Records]
        T --> U
        U --> V{Is Matched?}
        V -->|Yes| W[Delete from Aging Report]
        V -->|No| X[Keep for Review]
    end

    subgraph LOCKBOX["📦 LOCKBOX PROCESSING"]
        M --> Y[Fetch Lockbox Report]
        Y --> Z[Validate Lockbox Columns]
        Z -->|Invalid| AA[Stop & Error]
        Z -->|Valid| AB[Filter Check Items]
        AB --> AC[Match with OCR Extracted Data]
        AC --> AD{Match Found?}
        AD -->|Yes| AE[Map to Aging Report]
        AD -->|No| AF[Mark Unmatched]
        AE --> AG{All Invoices Matched?}
        AG -->|Yes| AH[Store & Delete Lockbox Entry]
        AG -->|Partial| AI[Store & Upload Unprocessed]
        AF --> AJ[Save Missing Check Record]
    end

    subgraph AI["🤖 AI RULES"]
        W --> AK[Get Matched Data]
        AH --> AK
        AK --> AL[AI Agent - GPT-4]
        AL --> AM[Generate 5 Payment Rules]
        AM --> AN{Rule Exists?}
        AN -->|No| AO[Insert New Rule]
        AN -->|Yes| AP[Skip]
    end

    subgraph OUTPUT["📤 FINAL OUTPUT"]
        X --> AQ[("💾 MongoDB: paymentrecords")]
        AI --> AQ
        AJ --> AQ
        AO --> AR[("💾 MongoDB: rules")]
        AP --> AR
        AA --> AS[("❌ Error Logged")]
    end

    style TRIGGER fill:#e1f5fe
    style INIT fill:#f3e5f5
    style DATA fill:#fff3e0
    style FILTER fill:#e8f5e9
    style ACH fill:#e3f2fd
    style LOCKBOX fill:#fce4ec
    style AI fill:#fff9c4
    style OUTPUT fill:#f5f5f5
```

---

## 2️⃣ Transaction Type Decision Flow

```mermaid
flowchart LR
    A[Bank Transaction] --> B{Description Contains?}
    
    B -->|"ACH Deposit"| C["💳 ACH Branch"]
    B -->|"Lockbox Deposit"| D["📦 Lockbox Branch"]
    B -->|"Wire Transfer"| E["🔌 Other - Skip"]
    B -->|"Miscellaneous"| E
    
    C --> F["Electronic Payment Processing"]
    D --> G["Check Payment Processing"]
    
    F --> H{Match to Invoice?}
    G --> I{Match to Check OCR?}
    
    H -->|✅ Yes| J["Status: MATCHED"]
    H -->|❌ No| K["Status: UNMATCHED"]
    
    I -->|✅ Yes| L{Invoice Found?}
    I -->|❌ No| M["Status: MISSING"]
    
    L -->|✅ Yes| J
    L -->|❌ No| K
    
    style C fill:#4fc3f7
    style D fill:#f48fb1
    style J fill:#81c784
    style K fill:#ffb74d
    style M fill:#e57373
```

---

## 3️⃣ Lockbox Processing Deep Dive

```mermaid
flowchart TD
    A["📦 Lockbox Deposit Detected"] --> B["Fetch Lockbox Report from Google Drive"]
    B --> C["Extract XLSX Data"]
    C --> D["Validate Required Columns"]
    
    D --> E{Valid?}
    E -->|"❌ Missing Columns"| F["Set Error Fields"]
    F --> G["Update Execution Record"]
    G --> H["🛑 Stop & Error"]
    
    E -->|"✅ All Columns Present"| I["Pull Lockbox Report Data"]
    I --> J["Insert to MongoDB: lockbox"]
    I --> K["Filter: Item Type = 'Check'"]
    
    K --> L["Get Previous Unmatched Records"]
    L --> M["Merge: New + Previous Checks"]
    M --> N["Find OCR Extracted Text"]
    
    N --> O["Remove Duplicate Files"]
    O --> P{Verified Data?}
    
    P -->|"No"| Q["Update: verified_data = 'yes'"]
    Q --> R["Group by File Prefix"]
    
    P -->|"Yes"| S["Skip Update"]
    S --> R
    
    R --> T["Match Check# with Extracted Data"]
    T --> U{Amount & Check# Match?}
    
    U -->|"✅ Match"| V["Has Invoice Numbers?"]
    U -->|"❌ No Match"| W["Check for Duplicates"]
    
    V -->|"Yes"| X["Map Invoices to Aging Report"]
    V -->|"No"| Y["Status: Invoice Missing"]
    
    X --> Z{All Invoices Matched?}
    Z -->|"✅ All"| AA["matched_status = 'matched'"]
    Z -->|"⚠️ Partial"| AB["matched_status = 'unmatched'\nreviewing = 'yes'"]
    
    AA --> AC["Store in paymentrecords"]
    AB --> AC
    Y --> AD["Store with 'Invoice Missing' status"]
    
    W -->|"Not Duplicate"| AE["Status: Missing Check"]
    W -->|"Is Duplicate"| AF["Status: Duplicate Found"]
    
    AE --> AG["Save to paymentrecords"]
    
    AC --> AH{matched_status?}
    AH -->|"matched"| AI["Delete from lockbox collection"]
    AH -->|"unmatched"| AJ["Upload to Unprocessed Folder"]
    
    AJ --> AK["Download from S3"]
    AK --> AL["Upload to Google Drive"]
    
    style H fill:#ef5350
    style AA fill:#66bb6a
    style AB fill:#ffa726
    style AE fill:#ef5350
```

---

## 4️⃣ ACH Processing Deep Dive

```mermaid
flowchart TD
    A["💳 ACH Deposit Detected"] --> B["Get Extracted Transactions"]
    B --> C["Loop Over Bank Transactions"]
    
    C --> D["Find Payment in MongoDB"]
    D --> E{Payment Exists?}
    
    E -->|"Yes - Historical"| F["Skip: Empty Transaction Item"]
    E -->|"No - New"| G["Set New Transaction Item"]
    
    F --> C
    G --> C
    
    C -->|"Loop Done"| H["Get New Transaction Items"]
    H --> I["Get Bank Transactions Code"]
    I --> J["Execute ACH Processing Sub-Workflow"]
    
    J --> K["Remittance Aging Mapping"]
    K --> L["Match invoice_number to Aging Report"]
    
    L --> M["Set Fields:\n- aging_status\n- match_status\n- batch_type\n- check#"]
    
    M --> N["Formatted Remittance Aging Data"]
    N --> O["Set type = 'ach'"]
    
    O --> P["Empty Transaction if No Client"]
    P --> Q{client_name & customer_id?}
    
    Q -->|"Both Empty"| R["Mark Unmatched\nreviewing = 'no'"]
    Q -->|"Has Values"| S["Keep Full Data"]
    
    R --> T["Check Customer ID"]
    S --> T
    
    T --> U{customer_id exists?}
    U -->|"Yes"| V["Get Client Data"]
    U -->|"No"| W["Direct to Merge"]
    
    V --> X["Loop Over Items"]
    X --> Y["Find Client in MongoDB"]
    
    Y --> Z{Client Exists?}
    Z -->|"No"| AA["Create New Client"]
    Z -->|"Yes"| AB["Get Client ID"]
    
    AA --> AC["Insert to clients collection"]
    AC --> AD["Edit Fields - Set client_id"]
    AB --> AD
    
    AD --> AE["Merge Results"]
    W --> AE
    
    AE --> AF["Edit Fields12 - Final Format"]
    AF --> AG["Insert/Update ACH Payment Records"]
    
    AG --> AH{remittance matched?}
    AH -->|"Yes"| AI["Delete from agingreports"]
    AH -->|"No"| AJ["Keep in aging"]
    
    style R fill:#ffa726
    style S fill:#66bb6a
    style AA fill:#42a5f5
    style AI fill:#66bb6a
```

---

## 5️⃣ AI Rule Generation Flow

```mermaid
flowchart LR
    A["Matched Payment Data"] --> B["Getting Aging Report Matched Data"]
    B --> C["Filter: matched_status = 'matched'"]
    
    C --> D["🤖 AI Agent\n(GPT-4.1-mini)"]
    
    D --> E["System Prompt:\nGenerate 5 Payment\nBehavior Rules"]
    
    E --> F["Format Values\n(Parse JSON)"]
    F --> G["Loop Through 5 Rules"]
    
    G --> H["Find Rule in MongoDB"]
    H --> I{Rule Exists?}
    
    I -->|"❌ No"| J["Insert New Rule"]
    I -->|"✅ Yes"| K["Skip - Don't Duplicate"]
    
    J --> L[("💾 MongoDB: rules")]
    K --> M["Continue Loop"]
    M --> G
    
    subgraph AI_OUTPUT["📝 AI Output Example"]
        N["RULE_NAME: 'Consistent Check Payer'"]
        O["DESCRIPTION: 'Client ABC always\npays via check within 30 days...'"]
    end
    
    style D fill:#fff59d
    style J fill:#81c784
    style K fill:#90a4ae
```

---

## 6️⃣ Database Interactions (Entity Relationship)

```mermaid
erDiagram
    PAYMENTRECORDS {
        ObjectId _id PK
        string type "ach | lockbox"
        string check_number
        string amount
        string matched_status "matched | unmatched"
        string transaction_status
        string client_id FK
        string client_name
        string check_status "found | Missing"
        array invoice_details
        string lockbox_date
        string reviewing "yes | no"
        string approved "AI | manual"
        string created_At
    }
    
    AGINGREPORTS {
        ObjectId _id PK
        string InvoiceNumber
        string CustomerID FK
        string CustomerName
        number InvoiceAmount
        number BalanceAmount
        string InvoiceDate
        string StaffingCompany
    }
    
    CLIENTS {
        ObjectId _id PK
        string code "CustomerID"
        string client_name
    }
    
    RULES {
        ObjectId _id PK
        string RULE_NAME
        string DESCRIPTION
    }
    
    LOCKBOX {
        ObjectId _id PK
        string Date
        string TransAmount
        string Item_Type
        string Check_Number
        string Amount
        string Sequence
    }
    
    EXTRACTED_TEXT {
        ObjectId _id PK
        string text
        string uploaded_file_name
        string verified_data "yes | no"
    }
    
    AUDITLOGS {
        ObjectId _id PK
        string executionId
        string userId
    }
    
    BANKTRANSACTIONS {
        ObjectId _id PK
        string Record_Type
        string Account_Number
        string Date
        number Credit_Amount
        string Description
        string Reference
        string Memo
    }

    PAYMENTRECORDS ||--o{ AGINGREPORTS : "matches invoices"
    PAYMENTRECORDS }o--|| CLIENTS : "belongs to"
    LOCKBOX ||--o{ EXTRACTED_TEXT : "OCR data"
    PAYMENTRECORDS ||--o{ LOCKBOX : "reconciles"
    BANKTRANSACTIONS ||--o{ PAYMENTRECORDS : "creates"
```

---

## 7️⃣ All Possible Routes (State Diagram)

```mermaid
stateDiagram-v2
    [*] --> Triggered: Execute Workflow Called
    
    Triggered --> Initialized: Set Context & Audit
    Initialized --> DataIngestion: Get Bank Statement
    
    DataIngestion --> ACH_Processing: Description = "ACH Deposit"
    DataIngestion --> Lockbox_Processing: Description = "Lockbox Deposit"
    DataIngestion --> Skipped: Other Transaction Type
    
    state ACH_Processing {
        [*] --> ExecuteSubWorkflow
        ExecuteSubWorkflow --> MapToAging
        MapToAging --> CheckClient
        CheckClient --> ClientFound: Has customer_id
        CheckClient --> NoClient: No customer_id
        ClientFound --> CreateOrGetClient
        NoClient --> DirectMerge
        CreateOrGetClient --> SaveACHRecord
        DirectMerge --> SaveACHRecord
        SaveACHRecord --> [*]
    }
    
    state Lockbox_Processing {
        [*] --> ValidateReport
        ValidateReport --> Invalid: Missing Columns
        ValidateReport --> ProcessChecks: Valid
        Invalid --> ErrorState
        ProcessChecks --> MatchOCR
        MatchOCR --> Matched: Check Found
        MatchOCR --> NotMatched: Check Missing
        Matched --> HasInvoices
        HasInvoices --> AllMatched: All Invoices OK
        HasInvoices --> PartialMatch: Some Missing
        HasInvoices --> NoInvoices: No Invoice Numbers
        AllMatched --> SaveAndDelete
        PartialMatch --> SaveAndUpload
        NoInvoices --> SaveAndUpload
        NotMatched --> SaveMissing
        SaveAndDelete --> [*]
        SaveAndUpload --> [*]
        SaveMissing --> [*]
    }
    
    ACH_Processing --> AI_Rules: If Matched Data
    Lockbox_Processing --> AI_Rules: If Matched Data
    
    state AI_Rules {
        [*] --> GenerateRules
        GenerateRules --> CheckDuplicate
        CheckDuplicate --> InsertRule: New Rule
        CheckDuplicate --> SkipRule: Exists
        InsertRule --> [*]
        SkipRule --> [*]
    }
    
    AI_Rules --> Complete
    Skipped --> Complete
    ErrorState --> [*]
    Complete --> [*]
```

---

## 8️⃣ Sequence Diagram (Time-based Flow)

```mermaid
sequenceDiagram
    autonumber
    participant Main as Main Workflow
    participant PMF as Payment Matching Flow
    participant GD as Google Drive
    participant S3 as AWS S3
    participant MDB as MongoDB
    participant ACH as ACH Sub-Workflow
    participant AI as OpenAI GPT-4
    
    Main->>PMF: Execute(processPayment, userId, mainExecutionId)
    
    PMF->>MDB: Insert Audit Log
    PMF->>MDB: Insert SubWorkflow Execution ID
    PMF->>MDB: Find Aging Reports
    MDB-->>PMF: Aging Report Data
    
    PMF->>GD: Search Bank Statement Files
    GD-->>PMF: File List (CSV/XLSX)
    PMF->>GD: Download Bank Statement
    GD-->>PMF: File Binary
    
    PMF->>PMF: Extract & Parse Transactions
    PMF->>MDB: Insert Bank Transactions
    
    alt ACH Deposit
        PMF->>ACH: Execute(bankStatementTransactions)
        ACH-->>PMF: Remittance Details
        PMF->>PMF: Map to Aging Report
        PMF->>MDB: Find/Create Client
        PMF->>MDB: Upsert Payment Record
        
        alt Matched
            PMF->>MDB: Delete from Aging Reports
        end
        
    else Lockbox Deposit
        PMF->>GD: Fetch Lockbox Report
        GD-->>PMF: Lockbox XLSX
        PMF->>PMF: Validate Columns
        
        alt Invalid
            PMF->>MDB: Update Error Status
            PMF-->>Main: Error: Invalid Lockbox
        else Valid
            PMF->>MDB: Find Extracted Text (OCR)
            MDB-->>PMF: OCR Data
            PMF->>PMF: Match Check Numbers
            
            alt Match Found
                PMF->>PMF: Map Invoices to Aging
                PMF->>MDB: Insert Payment Record
                
                alt All Matched
                    PMF->>MDB: Delete Lockbox Entry
                else Partial Match
                    PMF->>S3: Download Unprocessed Files
                    S3-->>PMF: File Binary
                    PMF->>GD: Upload to Unprocessed Folder
                end
                
            else No Match
                PMF->>MDB: Insert Missing Check Record
            end
        end
    end
    
    opt Has Matched Data
        PMF->>AI: Generate Payment Rules
        AI-->>PMF: 5 Rules (JSON)
        loop Each Rule
            PMF->>MDB: Check if Rule Exists
            alt New Rule
                PMF->>MDB: Insert Rule
            end
        end
    end
    
    PMF-->>Main: Workflow Complete
```

---

## 9️⃣ Component Diagram (System Architecture)

```mermaid
flowchart TB
    subgraph External["☁️ External Services"]
        GD["📁 Google Drive\n(File Storage)"]
        S3["🗄️ AWS S3\n(Check Images)"]
        OAI["🤖 OpenAI API\n(GPT-4.1-mini)"]
    end
    
    subgraph N8N["⚡ N8N Workflow Engine"]
        subgraph Main["Main Workflow"]
            MW["Payment Matching Flow\n(This Workflow)"]
        end
        
        subgraph Sub["Sub-Workflows"]
            ACH["ACH Processing"]
            UMD["Unmatched Data Handler"]
            ERR["Global Error Handler"]
        end
        
        MW -->|"ACH Transactions"| ACH
        MW -->|"Unmatched Data"| UMD
        MW -.->|"On Error"| ERR
    end
    
    subgraph Database["💾 MongoDB"]
        PR[("paymentrecords")]
        AG[("agingreports")]
        CL[("clients")]
        RU[("rules")]
        LB[("lockbox")]
        ET[("extracted_text")]
        BT[("bankTransactions")]
        AL[("auditlogs")]
    end
    
    MW <-->|"Download/Upload"| GD
    MW <-->|"Get Check PDFs"| S3
    MW <-->|"Generate Rules"| OAI
    
    MW <-->|"CRUD Operations"| PR
    MW <-->|"Read/Delete"| AG
    MW <-->|"Read/Create"| CL
    MW <-->|"Read/Create"| RU
    MW <-->|"Read/Delete"| LB
    MW <-->|"Read/Update"| ET
    MW -->|"Insert"| BT
    MW -->|"Insert"| AL
    
    style GD fill:#4285f4,color:#fff
    style S3 fill:#ff9900,color:#fff
    style OAI fill:#10a37f,color:#fff
    style MW fill:#ff6d5a,color:#fff
```

---

## 🔟 Matching Logic (Detailed)

```mermaid
flowchart TD
    subgraph ACH_MATCH["💳 ACH Matching Logic"]
        A1["Bank Statement\nReference: 50888\nMemo: 'Company XYZ'"] 
        A2["Aging Report\nCustomerID: 123\nCustomerName: 'Company XYZ'\nInvoiceNumber: INV-001"]
        
        A1 --> A3{Match Criteria}
        A2 --> A3
        
        A3 --> A4["1. Reference in Memo?"]
        A3 --> A5["2. Client Name Match?"]
        A3 --> A6["3. Amount Match?"]
        
        A4 --> A7{All Match?}
        A5 --> A7
        A6 --> A7
        
        A7 -->|"✅ Yes"| A8["matched_status = 'matched'"]
        A7 -->|"❌ No"| A9["matched_status = 'unmatched'"]
    end
    
    subgraph LOCKBOX_MATCH["📦 Lockbox Matching Logic"]
        L1["Bank Statement\nLockbox Deposit\n$170,759.83"]
        L2["Lockbox Report\nCheck #5970\nAmount: $1,067.41"]
        L3["OCR Extracted\ncheck_number: 5970\ninvoice_number: INV-100"]
        L4["Aging Report\nInvoiceNumber: INV-100\nAmount: $1,067.41"]
        
        L1 --> L5["Step 1:\nMatch Total Amount"]
        L2 --> L5
        
        L5 --> L6["Step 2:\nMatch Check Number"]
        L3 --> L6
        
        L6 --> L7["Step 3:\nMatch Invoice to Aging"]
        L4 --> L7
        
        L7 --> L8{All Steps Pass?}
        
        L8 -->|"✅ Yes"| L9["All invoice_details.status = 'matched'"]
        L8 -->|"⚠️ Partial"| L10["Some 'matched', Some 'unmatched'"]
        L8 -->|"❌ No"| L11["check_status = 'Missing'"]
    end
    
    style A8 fill:#66bb6a
    style A9 fill:#ffa726
    style L9 fill:#66bb6a
    style L10 fill:#ffa726
    style L11 fill:#ef5350
```

---

## 📋 How to Use These Diagrams

### In VS Code:
1. Install extension: `bierner.markdown-mermaid`
2. Open this file
3. Press `Ctrl+Shift+V` for preview

### In GitHub:
- Just push this file - GitHub renders Mermaid automatically!

### Export to PNG/SVG:
1. Go to [mermaid.live](https://mermaid.live)
2. Paste any diagram code
3. Click "Download PNG" or "Download SVG"

### In Notion:
- Use `/code` block with language `mermaid`
- Paste the diagram code

---

*Mermaid Diagrams - December 2025*
