# Automated B2B Invoice Extraction, Deduplication & Ledger Pipeline

An autonomous document intake and financial validation pipeline built in **n8n** for supply chain and B2B procurement teams—monitoring Google Drive for incoming PDF invoices, extracting structured headers and line-item arrays with AI, preventing duplicate ledger entries, archiving processed files, and dispatching formatted HTML summaries via Gmail.

![n8n](https://img.shields.io/badge/n8n-Workflow%20Automation-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-GPT--5--mini-412991?style=for-the-badge&logo=openai&logoColor=white)
![Google Drive](https://img.shields.io/badge/Google%20Drive-Intake%20%26%20Archive-4285F4?style=for-the-badge&logo=googledrive&logoColor=white)
![Google Sheets](https://img.shields.io/badge/Google%20Sheets-Financial%20Ledger-34A853?style=for-the-badge&logo=googlesheets&logoColor=white)
![Gmail](https://img.shields.io/badge/Gmail-HTML%20Notifications-EA4335?style=for-the-badge&logo=gmail&logoColor=white)

---

## Visual Workflow Preview

![Workflow Architecture](./assets/workflow-preview.png)

> **At a Glance (14 Nodes · 3 Stages):** **Schedule Trigger & Google Drive PDF Download** → **PDF Text Extraction & LangChain Information Extractor (`gpt-5-mini`)** → **Sequential Batch Deduplication (`Google Sheets`), File Archival (`Processed` / `Duplicates`), and Gmail HTML Summary**

---

## Key Features & Use Case

- **Zero Manual Invoice Data Entry:** Automatically parses multi-line PDF invoice tables, supplier/customer tax IDs, VAT calculations, payment terms, and itemized product arrays into 23 structured financial ledger columns.
- **Strict Duplicate Prevention:** Queries the active Google Sheets ledger by `Invoice Number` prior to insertion, quarantining repeated invoices into a dedicated `Duplicates` Google Drive folder instead of corrupting accounting totals.
- **Schema-Enforced AI Extraction:** Uses n8n's LangChain `Information Extractor` backed by `gpt-5-mini` to enforce strict nested JSON schema extraction across header metadata and line-item arrays.
- **Full Auditability & Stakeholder Alerts:** Automatically archives accepted PDFs into a `Processed` Google Drive directory and sends an itemized HTML financial summary email via Gmail upon every newly recorded invoice.

---

## How the Workflow Works

```mermaid
flowchart LR
    subgraph INGEST["1. File Ingestion"]
        ST["Schedule Trigger"] --> SF["Search Files and Folders (Google Drive)"]
        SF --> DF["Download File (Google Drive)"]
    end

    subgraph EXTRACT["2. AI Extraction"]
        DF --> PDF["Extract from File (PDF Text)"]
        PDF --> IE["Information Extractor (gpt-5-mini Strict Schema)"]
    end

    subgraph VALIDATE["3. Validation & Data Management"]
        IE --> LOOP["Loop Over Items (SplitInBatches)"]
        LOOP -->|done| NOOP["No Operation"]
        LOOP -->|loop| LOOKUP["Get Row in Sheet (By Invoice Number)"]
        LOOKUP --> IFDUP{"Duplicate Exists?"}
        IFDUP -->|true| MOVDUP["Move File to Duplicates (Google Drive)"]
        MOVDUP --> LOOP
        IFDUP -->|false| APPEND["Append 23 Fields to Ledger (Google Sheets)"]
        APPEND --> MOVPROC["Move File to Processed (Google Drive)"]
        MOVPROC --> EMAIL["Send HTML Summary (Gmail)"]
        EMAIL --> LOOP
    end
```

1. **File Ingestion (`Schedule Trigger` → Google Drive):** A `Schedule Trigger` periodically polls the designated Google Drive `Invoices` intake folder via `Search files and folders` and fetches each pending PDF binary using `Download file`.
2. **AI Schema Extraction (`Extract from File` → `Information Extractor`):** The native PDF parser (`Extract from File`) converts the binary document into raw text, which feeds into the LangChain `Information Extractor` connected to `OpenAI Chat Model` (`gpt-5-mini`). It enforces a strict nested JSON schema capturing invoice numbers, dates, supplier/customer tax details, itemized line-item arrays, VAT breakdowns, and grand totals.
3. **Batch Iteration & Deduplication Lookup:** `Loop Over Items` processes extracted invoice records sequentially, calling `Get row(s) in sheet` to search the active Google Sheets ledger by `Invoice Number`.
4. **Conditional Routing & Drive Archival:** The `If` node evaluates whether a matching `Invoice Number` already exists:
   - **Duplicate (`true`):** `Move file1` moves the PDF into the Google Drive `Duplicates` folder, skips ledger insertion, and returns control to `Loop Over Items`.
   - **Unique (`false`):** `Append row in sheet` writes all 23 structured fields and formatted line-item strings to the ledger, and `Move file` archives the source PDF into the `Processed` folder.
5. **Stakeholder HTML Notification:** After unique ledger insertion and archival, `Send a message` (Gmail) dispatches a formatted HTML email summary featuring a financial breakdown table and itemized details to the accounting/operations team before advancing the loop until `done` routes to `No Operation, do nothing`.

---

## Integrations & Tech Stack

| Component / Service | Role in Workflow | Authentication Type |
| :--- | :--- | :--- |
| **n8n** | Scheduled workflow orchestration, batch looping, and conditional routing | Self-hosted / Cloud Instance |
| **Google Drive API** | Polls `Invoices` folder, downloads PDFs, and moves files to `Processed` or `Duplicates` | Google OAuth2 |
| **OpenAI (`gpt-5-mini`)** | Powers the LangChain `Information Extractor` for strict JSON schema extraction | API Key |
| **Google Sheets API** | Queries existing `Invoice Number` records and appends 23-column invoice rows | Google OAuth2 |
| **Gmail API** | Sends dynamic HTML invoice summary emails to operations stakeholders | Google OAuth2 |
| **n8n PDF Extractor (`Extract from File`)** | Extracts raw text from downloaded PDF invoice binaries | Built-in n8n Core Node |

---

## Project Structure

```text
.
├── assets/
│   └── workflow-preview.png
├── .gitignore
└── README.md
```

---

## Setup & Usage

> **Note:** This repository provides the high-resolution workflow architecture diagram (`assets/workflow-preview.png`) and complete pipeline specification for building and configuring the 14-node workflow inside n8n.

### Prerequisites
- Running **n8n** instance (with LangChain `Information Extractor` node support)
- **Google Drive** directory structure containing three folders: `Invoices` (intake), `Processed` (archive), and `Duplicates` (quarantine)
- **Google Sheets** financial ledger prepared with `Invoice Number` and the 23 structured invoice/tax/line-item columns
- **OpenAI API** key with access to `gpt-5-mini`

### Required Credentials & Placeholders
Configure the following credentials inside n8n (never commit real values):

```env
OPENAI_API_KEY=YOUR_OPENAI_API_KEY
GOOGLE_DRIVE_OAUTH_CLIENT_ID=YOUR_GOOGLE_CLIENT_ID
GOOGLE_DRIVE_OAUTH_CLIENT_SECRET=YOUR_GOOGLE_CLIENT_SECRET
GOOGLE_SHEETS_OAUTH_CLIENT_ID=YOUR_GOOGLE_CLIENT_ID
GOOGLE_SHEETS_OAUTH_CLIENT_SECRET=YOUR_GOOGLE_CLIENT_SECRET
GMAIL_OAUTH_CLIENT_ID=YOUR_GOOGLE_CLIENT_ID
GMAIL_OAUTH_CLIENT_SECRET=YOUR_GOOGLE_CLIENT_SECRET
ACCOUNTING_NOTIFICATION_EMAIL=YOUR_ACCOUNTING_TEAM_EMAIL
```

### Deployment Steps
1. Recreate the 14-node layout shown in [the workflow diagram](./assets/workflow-preview.png) across the three stages (`File Ingestion`, `AI Extraction`, `Validation & Data Management`).
2. Point `Search files and folders`, `Move file`, and `Move file1` to your `Invoices`, `Processed`, and `Duplicates` Google Drive folder IDs.
3. Configure the `Information Extractor` JSON schema to output your 23 target ledger columns and itemized product arrays.
4. Bind the `Get row(s) in sheet` and `Append row in sheet` nodes to your Google Sheets ledger and verify duplicate vs. unique branches with sample PDF invoices before enabling the schedule.
