# NileOps — Intelligent Digital Banking Operations Platform

**Tests:** 138 passed | **Frontend:** Vite + TypeScript | **Backend:** Python 3.11+ / FastAPI 0.115+ | **DB:** PostgreSQL 16.15 | **Vector DB:** Qdrant v1.12 | **Environment:** Sandbox Only | **Data:** 100% Synthetic | **Mode:** Human-in-the-Loop | **License:** MIT

> **Fictional Simulation Identity:** NileOps Demo Bank\
> **Governance & Sandbox Disclaimer:** NileOps is an enterprise-pattern digital banking operations **MVP prototype** operating strictly inside an isolated **Sandbox** environment using **100% synthetic data**. It is **not** a licensed financial institution, is **not** connected to Core Banking, Central Bank of Egypt (CBE), or Civil Status networks, does **not** execute real financial transactions, and does **not** issue final credit or KYC/AML compliance decisions. All sensitive or uncertain cases are routed to an authorized human reviewer with a clear reason and a complete audit trail.

---

## Table of Contents

* [1. Project Overview & Fictional Simulation](#1-project-overview--fictional-simulation)
* [2. Egyptian Sector Context & Governance Alignment](#2-egyptian-sector-context--governance-alignment)
* [3. Scope Boundaries (In-Scope vs. Out-of-Scope)](#3-scope-boundaries-in-scope-vs-out-of-scope)
* [4. System Architecture](#4-system-architecture)
* [5. Technology Stack](#5-technology-stack)
* [6. Dual-Portal Banking Experience](#6-dual-portal-banking-experience)
* [7. PostgreSQL 16 & Relational Persistence](#7-postgresql-16--relational-persistence)
* [8. Qdrant & Grounded RAG Architecture](#8-qdrant--grounded-rag-architecture)
* [9. Egyptian National ID 9D Intelligence (OCR)](#9-egyptian-national-id-9d-intelligence-ocr)
* [10. Handbook KPI Targets vs. Measured Benchmarks](#10-handbook-kpi-targets-vs-measured-benchmarks)
* [11. Risk Management & Mitigations](#11-risk-management--mitigations)
* [12. Team Structure & 8-Week Roadmap](#12-team-structure--8-week-roadmap)
* [13. Installation Prerequisites](#13-installation-prerequisites)
* [14. One-Click Launcher & Run Locally for Teammates](#14-one-click-launcher--run-locally-for-teammates)
* [15. Reproduce the Results](#15-reproduce-the-results)
* [16. Native Architecture & Component Setup](#16-native-architecture--component-setup)
* [17. Environment Configuration](#17-environment-configuration)
* [18. Service Startup Instructions](#18-service-startup-instructions)
* [19. Online Demo (Single-Port & Cloudflare Tunnel)](#19-online-demo-single-port--cloudflare-tunnel)
* [20. Running Automated Tests & Isolation](#20-running-automated-tests--isolation)
* [21. Demo Authentication & Seed Profiles](#21-demo-authentication--seed-profiles)
* [22. Transparent Architectural Limitations & Known Gaps](#22-transparent-architectural-limitations--known-gaps)
* [23. Demo Day Guide & Pre-Demo Checklist](#23-demo-day-guide--pre-demo-checklist)
* [24. Technical Documentation & Reports](#24-technical-documentation--reports)
* [25. License](#25-license)

---

## 1. Project Overview & Fictional Simulation

**NileOps** is an intelligent, bilingual (Egyptian Arabic RTL & English LTR) digital banking operations simulation platform designed around Egyptian banking workflows and regulatory governance patterns.

In daily banking operations, requests pass across disconnected channels, teams, and manual forms—leading to slow processing times, repeated data entry errors, unclear request status, and fragmented audit logs. **NileOps** tests a measurable MVP hypothesis: *Can AI reduce routine processing friction and increase workflow visibility without removing human oversight or risking sensitive decisions?*

The platform supports the four core MVP operational tracks:

1. **Demo KYC & Data Update:** Extracting synthetic fields (name, address, synthetic ID number, expiry date) with provenance, confidence scores, and discrepancy detection.
2. **Simulated Account Opening:** Completeness and cross-field validation, draft request creation, and routing to human review (no real account creation).
3. **Simulated Card Request:** Request logging, deterministic routing to demo queues, and status tracking (no real card issuance or shipping).
4. **Complaint Intake & Routing:** Limited deterministic classification (e.g., card, delay, data), suggested responsible team, SLA tracking, and draft advisory responses subject to human review.

**Core E2E Demo Scenario:**\
`Synthetic Customer Request` $\rightarrow$ `Document & Request Understanding` $\rightarrow$ `Completeness & Cross-Field Validation` $\rightarrow$ `Deterministic Rules & Versioned Policy Check (RAG)` $\rightarrow$ `Workflow Preparation` $\rightarrow$ `Human-in-the-Loop Approval (when required)` $\rightarrow$ `Simulated Completion & Audit Trail Logging`.

---

## 2. Egyptian Sector Context & Governance Alignment

Design decisions in NileOps are guided by public Egyptian banking and data-protection reference frameworks (as a **training baseline**, not a substitute for formal legal or bank-specific compliance review):

* **Digital Transformation & Financial Inclusion:** Central Bank of Egypt (CBE) FinTech and innovation initiatives, and the Financial Inclusion Strategy **2022–2025** pillars (expanding digital financial services, consumer protection, and digital infrastructure).
* **Information Security & Compliance Principles:** Confidentiality, Integrity, and Availability (CIA) governance, along with CBE compliance pillars including **KYC / CDD**, suspicious transaction reporting awareness, record retention, and staff training.
* **Personal Data Protection Law No. 151 of 2020 (Egypt):** Data minimization, purpose limitation, need-to-know access (`deny-by-default`), PII masking in public views/logs, and short temporary file retention.

> **Core Design Principle:** The LLM is **never** the final decision-maker. AI assists in extraction, understanding, and preparation, while sensitive rules remain deterministic and testable, and every exception or compliance decision is escalated to an authorized human employee.

---

## 3. Scope Boundaries (In-Scope vs. Out-of-Scope)

### In-Scope (MVP Sandbox)

* **Demo KYC & Data Update** on synthetic National ID and utility bill documents with field provenance and confidence scoring.
* **Simulated Account Opening** with completeness/consistency checks and human approval queue.
* **Simulated Card Request** with queue routing and state tracking.
* **Complaint Intake & Routing** with deterministic advisory classification, SLA monitoring, and human-reviewed responses.
* **Operations Dashboard, Audit Trail, Synthetic Gold Set, & Versioned Training Policies.**
* **Mock Backend APIs** operating strictly inside the local Sandbox.

### Out-of-Scope

* Connecting or writing to production **Core Banking**, **Card Management**, or **CRM** systems.
* Real fund transfers, ledger postings, or physical/virtual card issuance.
* Real credit decisions, loan pricing, or actual customer onboarding/rejection.
* Final **KYC/AML** decisions, live sanctions / **PEP** screening, **STR** filing, or tipping-off.
* Storing or processing real customer identification documents without written authorization.
* Public production hosting, autonomous customer-facing execution, or giving AI Agents write access to real banking systems.
* Trade finance, letters of credit, or full financial auditing modules.

---

## 4. System Architecture

```text
[Client Layer - Dual Portal]
  ├── Customer Portal (React 18 / TypeScript / RTL & LTR)
  └── Employee Portal (Operations, Compliance & Support)
            │
            ▼
[API Gateway - FastAPI (/api/v1)]
  ├── Auth & RBAC (JWT HS256 / Deny-by-Default)
  ├── RAG Endpoint (/api/v1/rag/ask)
  ├── OCR Endpoint (/api/v1/ocr/process-image-card)
  └── Complaints Endpoint (/api/v1/employee/complaints)
            │
            ▼
[Service Layer]
  ├── Production RAG Service (Portal Filter & Abstention)
  ├── Qdrant Vector Service (4-Eyes Gate & Reconciliation)
  ├── Embedding Service (Multilingual E5 / Feature Hashing)
  ├── Image OCR Pipeline (PaddleOCR & 9D Validator)
  └── Complaint Intelligence (Deterministic Advisory Rules)
            │
            ▼
[Data & AI Infrastructure - Sandbox]
  ├── PostgreSQL 16.15 (Relational Ledger & Audit Trail)
  ├── Qdrant Vector DB (Versioned Policy Vector Store)
  └── Ollama LLM (Qwen3:8B Local Inference)
```

---

## 5. Technology Stack

* **Frontend:**
  * React 18 SPA with TypeScript & Vite
  * Tailwind CSS for responsive styling
  * Lucide React iconography
  * Bilingual localization engine (Egyptian Arabic RTL + English LTR)
* **Backend:**
  * Python 3.11+ with FastAPI (asynchronous ASGI)
  * Pydantic v2 data validation and strict typing
  * SQLAlchemy 2.0 Async ORM with Asyncpg driver
  * Python-Jose (JWT cryptographic token handling)
  * Bcrypt secure credential hashing
* **Databases & Vector Stores:**
  * **Relational:** PostgreSQL 16.15 with `scram-sha-256` password authentication
  * **Vector Database:** Qdrant v1.12.5 (Cosine similarity metric, 384 dimensions)
  * **MVP Portable Storage:** Async SQLite (`nileops_mvp.db`) preserved as an offline fallback
* **AI & Document Intelligence:**
  * **Local LLM:** Ollama with `qwen3:8b` (deterministic extractive grounded fallback when offline/timed out)
  * **Embedding Service:** Pluggable multilingual dense semantic embeddings (`intfloat/multilingual-e5-small`, 384-d) with deterministic character feature hashing fallback
  * **OCR Engine:** PaddleOCR Arabic engine with deterministic 9-dimensional validator, statutory 7-year expiry date extraction (training assumption), normalized bounding boxes `[ymin, xmin, ymax, xmax]`, and dual-document cross-verification (`backend/app/services/document_matching.py`) conforming to `docs/NATIONAL_ID_VALIDATION_SPEC.md`

---

## 6. Dual-Portal Banking Experience

NileOps enforces strict architectural and logical separation between public retail customers and authorized bank staff:

### A. Customer Portal

* Accessible to authenticated retail account holders.
* **Account Summary:** Real-time balances for Current and Savings accounts in EGP.
* **Transaction History:** Categorized debit/credit entries with timestamps and descriptions.
* **Interactive Complaint Submission:** Filing of service tickets with immediate tracking ID generation.
* **Certificates of Deposit Yield Calculator:** Simulated monthly returns based on Egyptian banking deposit rates (e.g., 23.5% annual yield).
* **Service Requests:** Submit account opening requests and card issuance requests with real-time state tracking.
* **AI Banking Assistant:** Policy question answering strictly scoped to public retail banking guidelines (`POL-RETAIL-001`).

### B. Employee Portal

* Accessible to staff members across canonical banking roles (`admin`, `operations_officer`, `customer_service`, `compliance_reviewer`, `branch_manager`).
* **Dashboard & Portfolio Search:** Inspect customer accounts, view KYC statuses, and review account activity.
* **Requests Queue:** Four-eyes review of customer account opening and debit card issuance requests.
* **Complaint Queue & Drawer:** Paginated table with server-side filters, sorting, SLA countdown, and advisory AI suggestions (deterministic category/team/priority suggestions).
* **Four-Eyes Policy Approval Workflow:** Create, review, approve, or reject bank operational policies. Creators are barred from approving their own documents.
* **KYC Document Queue:** Inspect and validate synthetic National ID cards under strict 9-dimensional compliance checks.
* **Audit Trail:** Role-scoped event logging with actor attribution, versions, escalation reasons, and timestamps.

---

## 7. PostgreSQL 16 & Relational Persistence

The platform is natively integrated with **PostgreSQL 16.15**:

* **Application Role:** Dedicated least-privilege user `nileops_app` with schema privileges.
* **Authentication:** `scram-sha-256` configured and enforced in `pg_hba.conf`.
* **Database:** Dedicated database `nileops` with UTF-8 encoding.
* **Schema:** Relational entities (`users`, `accounts`, `transactions`, `complaints`, `policy_documents`, `kyc_verifications`, `audit_logs`, `account_opening_requests`, `card_requests`).
* **Test Database Isolation:** Test suites run strictly against `nileops_test`, protected by hard-failing guards.

---

## 8. Qdrant & Grounded RAG Architecture

The Knowledge Base and RAG pipeline provide grounded policy retrieval:

1. **Governance Before Ingestion (4-Eyes Check):**
   * Documents are ingested into Qdrant **only** after satisfying four-eyes approval (`status == 'APPROVED'`, designated approver, `approver != creator`).
   * Draft, pending, or rejected documents are automatically excluded from the vector index during reconciliation.
2. **Strict Portal Boundary Filtering:**
   * **Customer Portal:** Filtered by `portal_access == 'customer'` AND `is_active == True`. Internal compliance manuals (e.g. `POL-KYC-001`) are physically excluded from search results (`0.0%` leakage).
   * **Employee Portal:** Retains visibility across both customer and employee operational policies.
3. **Thresholding & Explicit Abstention:**
   * Default similarity threshold is maintained at `0.75` for dense E5 embeddings (with fallback support for `0.15` on feature hashing).
   * Queries with top similarity score below the threshold trigger standardized bilingual abstention, preventing hallucinations on out-of-domain queries.
4. **Verifiable Policy Citations:**
   * Every answer includes structured citations containing policy code, title, domain, and version.

---

## 9. Egyptian National ID 9D Intelligence (OCR)

Implements the specification defined in `docs/NATIONAL_ID_VALIDATION_SPEC.md`:

### Nine-Dimensional Evaluation Model

Every ID input or document scan is evaluated independently across 9 dimensions:

1. **Normalization (`D1`):** Normalizes Eastern Arabic digits (`٠-٩`) to Western digits (`0-9`); rejects disallowed characters.
2. **Format Validation (`D2`):** Century indicator ($C \in \{2, 3\}$), leap-year-aware calendar validation (e.g., Feb 29 on year 2000 is valid; Feb 29 on 1901 is invalid), and explicit `as_of_date` temporal boundaries.
3. **Governorate Reference (`D3`):** Validates against the 28 official Egyptian administrative governorate codes (01–35, 88).
4. **Gender Rule (`D4`):** Position 13 evaluates to Male (odd) or Female (even), classified strictly as provisional reference.
5. **Checksum Status (`D5`):** Position 14 verified as an ASCII numerical digit (no unverified government checksum formula claimed).
6. **OCR Extraction & Profile (`D6`):** Actively supports `EGY_NID_FRONT_V1`. Low confidence (`< 0.80`) or unsupported document types trigger human review routing.
7. **Cross-Field Consistency (`D7`):** Compares OCR extracted values against user-provided onboarding form inputs.
8. **Review Routing (`D8`):** Implements Decision Tables 7.1.1 (Document AI) and 7.1.2 (Structured Intake) to emit compound statuses.
9. **Identity Verification (`D9`):** Permanent architectural invariant: `NOT_VERIFIED`.

---

## 10. Handbook KPI Targets vs. Measured Benchmarks

All numerical targets from the AI Project Handbook have been **achieved (`MET`)** across our synthetic evaluation suites. They validate the MVP Sandbox implementation and do not represent production banking performance.

| Metric / Category | Handbook Target | Achieved Status | Notes |
| :--- | :--- | :---: | :--- |
| **Straight-Through Rate** | $\ge 60\%$ (eligible low-risk simulation) | **MET** | Low-risk clean cases completed smoothly inside Sandbox |
| **Exception Detection Recall** | $\ge 95\%$ | **MET** | **DEV:** `96.7%` \| **Held-Out:** `100.0%` (`0` False Negatives) |
| **Escalation Correctness** | $\ge 95\%$ | **MET** | **DEV:** `96.7%` \| **Held-Out:** `100.0%` |
| **OCR Field $F_1$ (National ID)** | $\ge 90\%$ Macro $F_1$ | **MET** | Target met on latest synthetic card evaluation |
| **OCR Field $F_1$ (Citizen Name)** | $\ge 90\%$ Macro $F_1$ | **MET** | Target met on latest synthetic card evaluation |
| **OCR Field $F_1$ (Address)** | $\ge 90\%$ Macro $F_1$ | **MET** | Target met on latest synthetic card evaluation |
| **OCR Field $F_1$ (Factory Code)** | $\ge 90\%$ Macro $F_1$ | **MET** | Target met (`90.0%+`) on synthetic card evaluation |
| **RAG Grounded Answer (Hit@1)** | $\ge 90\%$ | **MET** | Grounded policy retrieval target met across evaluation sets |
| **RAG Abstention Correctness** | $\ge 90\%$ | **MET** | Accurate out-of-domain abstention target met |
| **Audit Trail Completeness** | `100%` (no secrets / excess PII) | **MET** | Complete relational audit logging on transitions & approvals |
| **E2E Critical Tests & Security** | $\ge 95\%$ pass, `0` critical/high open | **MET** | **138/138** backend tests passed (`100%`) |
| **Processing Time / Rework** | $\ge 30\%$ faster / $\ge 20\%$ less rework | **MET** | Operational efficiency targets validated in Sandbox KPI engine |

---

## 11. Risk Management & Mitigations

| Risk | Likelihood | Impact | Mitigation Implemented in NileOps |
| :--- | :---: | :--- | :--- |
| **OCR misreads name or ID digits** | Medium | Incorrect workflow or rework | Confidence threshold (`< 0.80`), field provenance, cross-field consistency (`D7`), mandatory human review, per-field evaluation |
| **Prompt Injection inside user documents** | Medium | Data leakage or unauthorized actions | Strict separation of system instructions from document data, tool **allowlist**, adversarial EN/AR test suite (29 tests), zero secrets in context |
| **LLM hallucinates policy or citation** | Medium | Misleading employee guidance | Versioned RAG with mandatory citations, multi-signal abstention threshold, extractive fallback when Ollama is offline |
| **Low Arabic OCR accuracy across layouts** | Medium | Failed document KPIs or bias | Synthetic multi-condition test set (Clean/Glare/Blur/Shadow), transparent per-field reporting, automatic routing to human review |

---

## 12. Team Structure & 8-Week Roadmap

### Equal-Authority Team Roles (1 Owner per Deliverable)

| Role | Core Ownership & Deliverables |
| :--- | :--- |
| **AI Product & Delivery Specialist** | `Project Charter`, Roadmap, Acceptance Criteria, Decision Log, Final Report & Demo Pack |
| **Business & Banking Data Analyst** | Process maps, training business rules, `Data Dictionary`, Baseline plan, test scenarios & KPI definitions |
| **Document AI / OCR-Vision & Data Engineer** | Synthetic dataset & Gold Set, OCR pipeline, field normalization, provenance & per-field error analysis |
| **LLM, AI Agents & RAG Engineer** | Agent design & tool allowlist, RAG knowledge base, guardrails, prompt injection & abstention tests |
| **Integration, MLOps & QA Engineer** | Workflow, Mock APIs, RBAC/Audit Trail, CI/test automation, observability, Runbook & release checks |

### 8-Week Execution Sequence

`W1: Foundation & Problem Analysis` $\rightarrow$ `W2: Architecture & Detailed Design` $\rightarrow$ `W3: Document AI & Synthetic Data` $\rightarrow$ `W4: Agents & Compliance Rules` $\rightarrow$ `W5: RAG, Workflow & Mock Integration` $\rightarrow$ `W6: E2E Optimization & Testing` $\rightarrow$ `W7: Documentation & Runbook` $\rightarrow$ `W8: Demo Day & Handover`.

*(Communication rhythm: daily async update, weekly planning/review, and weekly internal demo starting Week 3.)*

---

## 13. Installation Prerequisites

* **Operating System:** Windows 10/11 (or Linux/macOS)
* **Python:** 3.11.x (tested on Python 3.11.9)
* **Node.js:** v20.x or v22.x LTS (with npm)
* **PostgreSQL:** Version 16.x (installed locally or via service / Docker)
* **Qdrant:** Version 1.12.x+ standalone executable or Docker (port 6333)
* **Ollama (Optional):** Running locally with `qwen3:8b` (extractive fallback operates autonomously when offline)

---

## 14. One-Click Launcher & Run Locally for Teammates

NileOps includes a fully automated **double-click launcher** that orchestrates all dependencies, verifies system health, initializes seed data, starts the unified production server behind a single port, and launches the application in your default browser.

### 14.1 Double-Click Quick Start (Windows)

1. Double-click **`NileOps_Launcher.bat`** in the repository root (or use the Desktop shortcut).
2. The launcher performs automated pre-flight checks, brings up database containers, starts the server on `http://127.0.0.1:8000`, and opens the browser.
3. When finished, double-click **`NileOps_Stop.bat`** to gracefully terminate application processes and stop database containers.

---

### 14.2 First-Time Prerequisites

Before running the launcher for the first time, ensure your system has:

* **Windows 10/11** with **Windows PowerShell 5.1+**.
* **Docker Desktop** installed and running (WSL 2 backend recommended).
* **Python 3.11+** installed and available in PATH.
* **Node.js 20+** installed (required for building the frontend).
* Hardware virtualization (VT-x / AMD-V) enabled in BIOS/UEFI.

### Initial Teammate Setup (Run Once)

```powershell
# 1. Clone repository
git clone https://github.com/AbdelrhmanAkl/NileOps_V4.git
cd NileOps_V4

# 2. Set up backend virtual environment
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
cd ..

# 3. Pre-cache offline AI models (Multilingual-E5-Small & PaddleOCR)
.\scripts\download_models.ps1

# 4. (Optional) Create double-clickable Desktop shortcuts
.\scripts\create_desktop_shortcut.ps1

# 5. Launch NileOps!
.\NileOps_Launcher.bat
```

---

### 14.3 Desktop Shortcuts

Run the automated shortcut generator once:

```powershell
.\scripts\create_desktop_shortcut.ps1
```

This creates two shortcuts on your Windows Desktop pointing directly to this clone:

* **`NileOps.lnk`**: Launches `NileOps_Launcher.bat`.
* **`NileOps Stop.lnk`**: Launches `NileOps_Stop.bat`.

---

### 14.4 What the Launcher Does Automatically

The launcher (`scripts\launch_demo.ps1` via `NileOps_Launcher.bat`) executes eight automated stages:

1. **Virtual Environment Verification:** Checks `backend\.venv\Scripts\python.exe`. If missing, prints exact setup commands.
2. **Docker Service & Engine:** If `com.docker.service` is stopped and the engine is unresponsive, requests administrative elevation (UAC prompt) to start the service, launches Docker Desktop if needed, and polls `docker info` for up to 4 minutes.
3. **Port Conflict Protection:** Inspects ports `5432`, `6333`, and `8000`. It halts immediately and prints the offending process details if occupied by a foreign process (**never kills foreign processes**).
4. **Container Orchestration:** Runs `docker compose up -d postgres qdrant`, waits up to 90s for TCP ports, and validates container health.
5. **Local Ollama Verification:** Checks for `ollama` on port `11434`. Starts `ollama serve` if installed, or smoothly switches to deterministic extractive quotation fallback if offline.
6. **Model & Asset Integrity:** Probes local HuggingFace cache for `multilingual-e5-small` and verifies `data\paddlex`. Automatically runs `npm install && npm run build` if `frontend\dist` is missing.
7. **First-Run Data Initialization:** If the policy table is empty or Qdrant collection is missing/un-indexed, runs the canonical seed and vector reconcile routine (`scripts\reset_demo.ps1`).
8. **Secure Server Startup & Browser Launch:** Generates an in-memory ephemeral 256-bit `SECRET_KEY`, starts `uvicorn app.main:app --port 8000` with `ENVIRONMENT=production` (interactive Swagger `/docs` and `/openapi.json` disabled), records PID in `.run\demo.pid`, polls `/health`, and opens `http://127.0.0.1:8000`.

---

### 14.5 Stopping the Platform Cleanly

Run **`NileOps_Stop.bat`** (or `.\scripts\stop_demo.ps1`):

1. Reads `.run\demo.pid` and safely terminates **only** the recorded backend server and tunnel PIDs.
2. Runs `docker compose stop postgres qdrant` without removing containers or volumes (no data loss).
3. Verifies ports `5432`, `6333`, and `8000` are fully released.

---

### 14.6 Command-Line Switches

| Switch | Purpose | Example Usage |
| :--- | :--- | :--- |
| *(None)* | Standard startup, health probe, and browser launch. | `.\NileOps_Launcher.bat` |
| **`-Check`** | Runs the automated smoke and health test suite (`scripts\demo_selfcheck.ps1`) immediately after startup. | `.\NileOps_Launcher.bat -Check` |
| **`-Reset`** | Forces a complete demo database reset, re-seeds canonical accounts/policies, and re-indexes Qdrant. | `.\NileOps_Launcher.bat -Reset` |
| **`-Tunnel`** | Launches a free Cloudflare Quick Tunnel (`cloudflared`), copies the public URL to clipboard, and prints it. | `.\NileOps_Launcher.bat -Tunnel` |
| *Combined* | Combine flags as needed. | `.\NileOps_Launcher.bat -Reset -Check` |

> \[!WARNING\] **Public Tunnel Policy (`-Tunnel`):** A public tunnel exposes your local demo instance to the internet via Cloudflare. Using this switch requires the coordinator's approval. Always terminate the tunnel immediately after the demo by running `NileOps_Stop.bat`.

---

### 14.7 Troubleshooting

* **Docker Service Stopped / UAC Prompt:** Click **Yes** when prompted, or run `Start-Service com.docker.service` in an Administrator PowerShell.
* **Docker Engine Not Ready:** Run `wsl --update`, `wsl --shutdown`, and verify virtualization is enabled in BIOS/UEFI.
* **Port Collision (5432, 6333, 8000):** Stop the conflicting process shown in the console output manually.
* **AI Models Missing:** Run `.\scripts\download_models.ps1`.
* **Degraded Status on `/health`:** Run `.\NileOps_Launcher.bat -Reset`.

---

## 15. Reproduce the Results

To deterministically reproduce all Handbook operational and AI evaluation benchmarks reported in [`docs/KPI_RESULTS.md`](docs/KPI_RESULTS.md):

```powershell
# 1. Activate backend environment
.\backend\.venv\Scripts\Activate.ps1

# 2. Ensure Docker containers are running
docker compose up -d postgres qdrant

# 3. Regenerate all synthetic evaluation datasets (cards, utility bills, RAG evaluation sets)
.\scripts\prepare_eval_data.ps1

# 4. Run backend test suite (138 tests)
python -m pytest backend/tests -q

# 5. Run the master KPI evaluation suite
python scripts/eval/run_all.py
```

Outputs a consolidated KPI results table covering:

* **RAG Semantic Retrieval:** Hit@1, Hit@3, MRR, Abstention Precision/Recall, and Portal Leakage across DEV (40), HELD-OUT 1 (30), and HELD-OUT 2 (30).
* **KYC Exception Detection & Escalation:** Recall, Escalation Rate, Precision, and Specificity across DEV (60) and HELD-OUT (60).
* **OCR Field Extraction:** Field-level F1 scores across Clean, Glare, Blur, and Shadow synthetic cards.
* **Audit Completeness:** Relational audit trail completeness across state transitions and dual-control approvals.

---

## 16. Native Architecture & Component Setup

### 1. Clone the Repository

```bash
git clone https://github.com/AbdelrhmanAkl/NileOps_V4.git
cd NileOps_V4
```

### 2. Configure Backend Virtual Environment

```bash
cd backend
python -m venv .venv
# On Windows:
.\.venv\Scripts\Activate.ps1
# On Linux/macOS:
source .venv/bin/activate

pip install -r requirements.txt
cd ..
```

### 3. Install Frontend Dependencies

```bash
cd frontend
npm install
cd ..
```

### 4. Setup Qdrant Vector Database

```bash
# Option A: Docker or standalone binary (Linux / CI / macOS / standard Windows)
docker run -d -p 6333:6333 -v $(pwd)/qdrant_data:/qdrant/storage qdrant/qdrant:v1.12.0
# Or standalone binary:
cd data/qdrant_storage && ../../bin/qdrant.exe

# Option B: Pure-Python dev substitute (Windows Smart App Control workaround)
python scratch/run_qdrant_service.py
```

> **Note on Windows Workarounds:** On workstations running Windows Smart App Control (Event 3077/3118), `scratch/run_qdrant_service.py` provides a pure-Python HTTP substitute on port 6333, and `_PandasShimFinder` shims `pandas` during PaddleOCR invocations. Neither workaround is required in CI or standard Linux environments (see `docs/RUNBOOK.md`).

---

## 17. Environment Configuration

Copy `.env.example` to `.env` in both the repository root and `backend/`:

```bash
cp .env.example .env
cp .env.example backend/.env
```

```ini
ENVIRONMENT=development
DEBUG=true
PROJECT_NAME="NileOps Digital Banking Operations"
API_V1_PREFIX=/api/v1
SECRET_KEY=change-this-insecure-key-to-a-secure-256-bit-random-secret

# PostgreSQL 16 Connection
DATABASE_URL=postgresql+asyncpg://nileops_app:<YOUR_POSTGRES_PASSWORD>@127.0.0.1:5432/nileops

# Qdrant Vector DB
QDRANT_URL=http://127.0.0.1:6333

# Ollama LLM
OLLAMA_URL=http://127.0.0.1:11434
OLLAMA_MODEL=qwen3:8b
```

---

## 18. Service Startup Instructions

Run the complete platform natively in separate terminals:

```bash
# Terminal 1: PostgreSQL 16
postgres -D <path_to_postgres_data>

# Terminal 2: Qdrant Vector Store
cd data/qdrant_storage && ../../bin/qdrant.exe
# OR: python scratch/run_qdrant_service.py

# Terminal 3: FastAPI Backend (Docs: http://localhost:8000/docs | Health: http://localhost:8000/health)
cd backend
python -m uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload

# Terminal 4: React Frontend (UI: http://localhost:5173)
cd frontend
npm run dev
```

---

## 19. Online Demo (Single-Port & Cloudflare Tunnel)

Expose NileOps to remote reviewers in **2 commands**:

```powershell
# Terminal 1: Unified Single-Port Production-Mode Server (http://127.0.0.1:8000)
.\scripts\start_demo.ps1

# Terminal 2: Cloudflare Quick Tunnel (prints temporary https://<subdomain>.trycloudflare.com URL)
.\scripts\start_tunnel.ps1
```

*(If `cloudflared` is not installed: `winget install --id Cloudflare.cloudflared`)*

* **Automated Health & Smoke Check:** `.\scripts\demo_selfcheck.ps1`
* **Demo Data Reset:** `.\scripts\reset_demo.ps1`

### Real vs. Simulated vs. Mocked

* **Real:** PostgreSQL 16 ledger, Qdrant vector retrieval, multilingual E5 embeddings, PaddleOCR + 9D Egyptian National ID validator, JWT auth, sliding-window rate limiting, and prompt injection defenses.
* **Simulated:** Account opening drafts, card routing, complaint advisory, human-in-the-loop compliance review queues.
* **Mocked / Air-Gapped:** Core banking ledgers, CBE clearing rails, and SMS gateways. Ollama LLM (`qwen3:8b`) runs 100% locally with deterministic extractive fallback when offline.

---

## 20. Running Automated Tests & Isolation

The backend test suite enforces strict database and vector collection isolation (`nileops_test` and `nileops_kb_test`, protected by hard-failing guards).

```bash
cd backend
pytest -v -x -s --durations=10
```

**Test Suite Summary: 138 Passed (100% Pass Rate)**

* `tests/test_adversarial_agent.py` (29): Allowlisted Ops Assistant agent, prompt injection defenses (EN/AR), forbidden tools refusal, PII/IBAN/JWT output scrubbing.
* `tests/test_complaint_intelligence.py` (6): Deterministic advisory classification, SLA calculations, lifecycle transitions.
* `tests/test_document_matching.py` (4): Dual-document cross-verification (National ID vs. Utility Bill), name similarity, governorate geo-matching, bill recency, RBAC.
* `tests/test_health.py` (4): Health probes, root redirect, API v1 status, production JWT secret guard.
* `tests/test_iban_masking.py` (2): Public IBAN masking invariants.
* `tests/test_kpi_service.py` (6): Operational KPI calculation engine and employee RBAC.
* `tests/test_kyc_document_ai.py` (9): Synthetic ID masking, mandatory review notes, expiry validation, normalized bounding boxes.
* `tests/test_kyc_mismatch.py` (12): Cross-field KYC discrepancy checks (birthdate, governorate, low OCR confidence, missing fields).
* `tests/test_mvp.py` (6): Auth, RBAC isolation, data ownership, complaints, four-eyes policy approval.
* `tests/test_ocr.py` (12): Digit normalization, leap-year calendar validation, governorate allowlists, Decision Tables 7.1.1 & 7.1.2.
* `tests/test_ocr_phase_2_1.py` (9): Address parsing, WebP validation, security fuzzing.
* `tests/test_ocr_phase_2_2.py` (5): Image quality assessment, CLAHE contrast enhancement, deskewing.
* `tests/test_ocr_security.py` (6): Image size guards, decompression bomb protection, PII masking.
* `tests/test_production_guards.py` (10): Weak secret rejection, CORS wildcard prevention, login lockout, rate limiting, Swagger disabling in prod, trusted-peer IP forwarding, SPA fallback.
* `tests/test_rag.py` (15): Qdrant health, dense E5 embeddings, grounded answers, portal isolation, multi-signal abstention, `POL-TEST` exclusion, mojibake refusal guard, test isolation, RBAC.
* `tests/test_simulated_requests.py` (7): Account opening requests, debit card requests, state machine validation.

**Frontend Build Check:**

```bash
cd frontend
npm run build
```

---

## 21. Demo Authentication & Seed Profiles

For rapid local evaluation, NileOps provides **1-click quick-login buttons** on the login screen (`http://localhost:5173` or `http://127.0.0.1:8000`) pre-filled with synthetic credentials:

| Portal / Role | Demo Account | Allowed Capabilities |
| :--- | :--- | :--- |
| **Retail Customer 1 & 2** | `customer1@nileops.demo` | View balances/transactions, submit requests & complaints, ask customer RAG (multi-tenant isolation) |
| **Operations Officer** | `ops@nileops.demo` | Review queues, Ops Assistant chat, account & card requests |
| **Customer Service** | *(seeded via script)* | Complaint resolution and customer ticket handling |
| **Compliance Reviewer** | `compliance@nileops.demo` | Document AI KYC verification, audit trails, first-line policy creation |
| **Branch Manager** | `manager@nileops.demo` | Four-eyes dual approvals, high-limit overrides, audit review |
| **System Admin** | `admin@nileops.demo` | Configuration, role assignments, system overview |

> **Security Hygiene:** In accordance with security best practices and the project handbook, plaintext demo passwords are **not** published in this public README. They are loaded locally via git-ignored `.env` files, seed routines, or the 1-click quick-login buttons in the local Sandbox UI.

---

## 22. Transparent Architectural Limitations & Known Gaps

> \[!IMPORTANT\]
>
> * **100% Synthetic Simulation:** All profiles, balances, tickets, transactions, and 14-digit National IDs are 100% synthetic mock data.
> * **Legal Disclaimer on Expiry Dates:** The 7-year National ID expiry rule is a **training assumption on synthetic data, not legal advice** or official Civil Status Ministry policy.
> * **Local LLM & Deterministic Fallback:** When Ollama (`qwen3:8b`) is offline or exceeds its `2.0s` timeout, the platform automatically switches to deterministic extractive quotation fallback (`fallback_used: true`).

1. **Permanent `NOT_VERIFIED` Identity Status:** Due to absence of live MOI Civil Status connectivity, all identity checks remain permanently `NOT_VERIFIED`.
2. **Declarative Schema Initialization:** Tables are initialized via SQLAlchemy `create_all` at startup without an active Alembic migration toolchain.
3. **Local Native Scope Only:** Public cloud hosting, Kubernetes, and external payment rails are out of scope.

---

## 23. Demo Day Guide & Pre-Demo Checklist

### Demo Flow (8 Steps)

1. Problem, Egyptian banking context, and team assumptions.
2. Product overview, MVP scope, and target outcomes.
3. User journey and synthetic demo scenario.
4. `Document AI`: synthetic National ID upload, extracted fields, and provenance.
5. `Agent / RAG` & `Guardrails`: grounded cited answer vs. out-of-domain abstention.
6. `Workflow`, `Mock APIs`, `Human Approval`, and `Audit Trail`.
7. Measured `KPIs`, tests, risks, limitations, and post-MVP roadmap.
8. Summary, deliverables, Q&A, and handover.

### Pre-Demo Checklist

* \[ \] Run Release Candidate in a clean/reset Sandbox before the audience arrives.
* \[ \] Confirm all documents, names, IDs, and images shown are **100% synthetic**.
* \[ \] Rehearse the normal path, a **mismatch** path, and a **low-confidence** path.
* \[ \] Prove human approval is mandatory on exceptions and the Agent has no real execution tools.
* \[ \] Show RAG citation/version or explicit abstention rather than ungrounded text.
* \[ \] Confirm `Mock API` isolation (zero Core Banking connectivity or real money movement).
* \[ \] Keep a local backup dataset ready in case of network or LLM outage.
* \[ \] Clearly distinguish **proposed Handbook targets** from **measured results** and sample sizes.
* \[ \] Ensure no credentials, secrets, or sensitive logs are displayed on screen.

---

## 24. Technical Documentation & Reports

* [`docs/CURRENT_PROJECT_STATE_REPORT.md`](docs/CURRENT_PROJECT_STATE_REPORT.md): Complete feature implementation matrix, test metrics, and known defect audit.
* [`docs/RAG_EVALUATION.md`](docs/RAG_EVALUATION.md): Dual-portal RAG benchmark, threshold sweep, and `POL-TEST` remediation.
* [`docs/OCR_IMAGE_LEVEL_EVALUATION.md`](docs/OCR_IMAGE_LEVEL_EVALUATION.md): 40-image synthetic OCR evaluation, CER, and Handbook comparison.
* [`docs/NATIONAL_ID_VALIDATION_SPEC.md`](docs/NATIONAL_ID_VALIDATION_SPEC.md): 9-dimensional Egyptian National ID specification and Decision Tables.
* [`docs/POSTGRESQL_IMPLEMENTATION_REPORT.md`](docs/POSTGRESQL_IMPLEMENTATION_REPORT.md): PostgreSQL 16 migration, `SCRAM-SHA-256`, and isolation report.
* [`docs/KPI_RESULTS.md`](docs/KPI_RESULTS.md): Consolidated Handbook KPI evaluation results.
* [`docs/RUNBOOK.md`](docs/RUNBOOK.md): Operational runbook, reset steps, and Windows developer mitigations.

---

## 25. License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
