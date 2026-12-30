<div align="center">

# 🏦 NileOps

### Intelligent Digital Banking Operations Platform

***AI assists. Rules stay deterministic. Humans approve what matters.***

`Python 3.11+` `FastAPI 0.115+` `React 18` `TypeScript` `PostgreSQL 16` `Qdrant 1.12` `MIT`

<table>
<tr>
<td align="center" width="180"><h2>4</h2>Operational tracks</td>
<td align="center" width="180"><h2>2</h2>Separate portals</td>
<td align="center" width="180"><h2>9D</h2>National ID checks</td>
<td align="center" width="180"><h2>100%</h2>Held-out exception recall<br><sub>synthetic data</sub></td>
</tr>
</table>

[🎯 Overview](#-overview) &nbsp;|&nbsp; [✨ Features](#-features) &nbsp;|&nbsp; [🧩 Architecture](#-architecture) &nbsp;|&nbsp; [🚀 Quick Start](#-quick-start) &nbsp;|&nbsp; [📊 Results](#-results) &nbsp;|&nbsp; [🚧 Limitations](#-limitations) &nbsp;|&nbsp; [📚 Docs](#-documentation)

</div>

---

> [!IMPORTANT]
> **NileOps Demo Bank is a fictional identity.** NileOps is an MVP prototype, not a licensed financial institution. It is not connected to Core Banking, the Central Bank of Egypt (CBE) or Civil Status networks, executes no real transactions, and issues no final credit or KYC/AML decisions. Sensitive or uncertain cases go to an authorized human reviewer with a stated reason and an audit trail.

## 🎯 Overview

Banking requests often cross disconnected channels, teams and manual forms. The result is slow processing, repeated data entry, unclear status and fragmented audit logs.

NileOps tests one measurable hypothesis:

> **Can AI reduce routine processing friction and increase workflow visibility without removing human oversight or risking sensitive decisions?**

The core design rule is that **the LLM is never the final decision-maker**. AI assists with extraction, understanding and preparation. Sensitive rules stay deterministic and testable.

### End-to-end flow

```mermaid
flowchart LR
    A["Customer request"] --> B["Document and request understanding"]
    B --> C["Completeness and cross-field validation"]
    C --> D["Rules and versioned policy check (RAG)"]
    D --> E["Workflow preparation"]
    E --> F{"Review required?"}
    F -- Yes --> G["Human approval"]
    F -- No --> H["Simulated completion"]
    G --> H
    H --> I["Audit trail"]
```

## ✨ Features

### Operational tracks

| Track | What it does | What it never does |
| :--- | :--- | :--- |
| **KYC and data update** | Extracts name, address, ID number and expiry date with provenance, confidence scores and discrepancy detection | Verify a real identity |
| **Account opening** | Validates completeness and consistency, creates a draft, routes it to review | Create a real account |
| **Card request** | Logs the request, routes it to a demo queue, tracks status | Issue or ship a card |
| **Complaint intake** | Classifies deterministically, suggests a team, tracks SLA, drafts an advisory reply | Send a reply without human review |

### Two separate portals

| Customer Portal | Employee Portal |
| :--- | :--- |
| Current and Savings balances in EGP | Portfolio search and KYC status |
| Categorized transaction history | Account and card request queues with four-eyes review |
| Complaint filing with tracking ID | Complaint queue with filters, sorting and SLA countdown |
| Certificate of Deposit yield calculator (simulated) | Policy approval workflow (creators cannot approve their own) |
| Account and card requests with status tracking | National ID review queue |
| Assistant scoped to public retail policy (`POL-RETAIL-001`) | Role-scoped audit trail |

Staff roles: `admin`, `operations_officer`, `customer_service`, `compliance_reviewer`, `branch_manager`.

## 🧩 Architecture

```mermaid
flowchart TB
    subgraph Client["Client layer"]
        CP["Customer Portal"]
        EP["Employee Portal"]
    end
    subgraph API["FastAPI gateway /api/v1"]
        AUTH["Auth and RBAC (JWT, deny by default)"]
    end
    subgraph Services["Service layer"]
        RAG["RAG service"]
        VEC["Vector service (four-eyes gate)"]
        OCR["OCR pipeline and 9D validator"]
        CMP["Complaint intelligence"]
    end
    subgraph Data["Data and AI (Sandbox)"]
        PG[("PostgreSQL 16")]
        QD[("Qdrant")]
        LLM["Ollama qwen3:8b"]
    end
    CP --> AUTH
    EP --> AUTH
    AUTH --> RAG & OCR & CMP
    AUTH --> PG
    RAG --> VEC --> QD
    RAG --> LLM
```

### Technology stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 18, TypeScript, Vite, Tailwind CSS, Lucide React, bilingual localization |
| **Backend** | Python 3.11+, FastAPI, Pydantic v2, SQLAlchemy 2.0 Async, asyncpg |
| **Security** | JWT (HS256, python-jose), bcrypt, RBAC, rate limiting |
| **Database** | PostgreSQL 16.15 with `scram-sha-256`; async SQLite (`nileops_mvp.db`) as offline fallback |
| **Vector store** | Qdrant 1.12.5, cosine similarity, 384 dimensions |
| **Embeddings** | `intfloat/multilingual-e5-small`, with character feature hashing fallback |
| **LLM** | Ollama `qwen3:8b`, with extractive grounded fallback |
| **OCR** | PaddleOCR (Arabic) with a deterministic 9-dimension validator |

## 🔎 Grounded RAG and Guardrails

- **Governance before ingestion:** only `APPROVED` documents with an approver different from the creator are indexed.
- **Portal isolation:** customer searches see only active, customer-facing policies, so internal manuals such as `POL-KYC-001` are never returned.
- **Explicit abstention:** results below the similarity threshold (`0.75` for E5, `0.15` for feature hashing) return a bilingual refusal.
- **Verifiable citations:** every answer carries policy code, title, domain and version.
- **Injection defenses:** instructions are separated from document data, agent tools are allowlisted, and no secrets enter the context.

## 🪪 Egyptian National ID Intelligence

Each ID is evaluated on nine independent dimensions, as defined in [`NATIONAL_ID_VALIDATION_SPEC.md`](docs/NATIONAL_ID_VALIDATION_SPEC.md).

| # | Dimension | Check |
| :---: | :--- | :--- |
| D1 | Normalization | Eastern Arabic digits to Western digits; disallowed characters rejected |
| D2 | Format | Century digit (2 or 3), leap-year-aware dates, `as_of_date` boundaries |
| D3 | Governorate | 28 reference codes (01–35, 88) |
| D4 | Gender | Position 13, odd or even (provisional reference) |
| D5 | Checksum | Position 14 is a digit; no government formula is claimed |
| D6 | OCR extraction | `EGY_NID_FRONT_V1`; confidence below `0.80` goes to review |
| D7 | Cross-field consistency | OCR values compared with form inputs |
| D8 | Review routing | Decision Tables 7.1.1 and 7.1.2 |
| D9 | Identity verification | Always `NOT_VERIFIED` |

> [!NOTE]
> The 7-year expiry rule is a training assumption on synthetic data. It is not legal advice or official Civil Status policy.

## 🚀 Quick Start

### Prerequisites

- Windows 10/11 with PowerShell 5.1+
- Docker Desktop (WSL 2 backend recommended) with virtualization enabled
- Python 3.11+
- Node.js 20+
- Ollama with `qwen3:8b` (optional)

### First-time setup

```powershell
# 1. Clone
git clone https://github.com/AbdelrhmanAkl/NileOps_V4.git
cd NileOps_V4

# 2. Backend environment
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
cd ..

# 3. Cache the offline AI models
.\scripts\download_models.ps1

# 4. Launch
.\NileOps_Launcher.bat
```

The app opens at **http://127.0.0.1:8000**. To stop it, run `NileOps_Stop.bat`; your data is kept.

### Launcher options

| Command | Purpose |
| :--- | :--- |
| `.\NileOps_Launcher.bat` | Start, health-check and open the browser |
| `.\NileOps_Launcher.bat -Check` | Run smoke and health tests after startup |
| `.\NileOps_Launcher.bat -Reset` | Reset demo data and re-index Qdrant |
| `.\NileOps_Launcher.bat -Tunnel` | Publish a temporary Cloudflare URL |
| `.\scripts\create_desktop_shortcut.ps1` | Create Start and Stop desktop shortcuts |

> [!WARNING]
> `-Tunnel` exposes your local instance to the internet. Get the coordinator's approval first, and run `NileOps_Stop.bat` right after the demo.

<details>
<summary><b>What the launcher does automatically</b></summary>

1. Verifies the backend virtual environment.
2. Starts the Docker service and engine if needed (may show a UAC prompt).
3. Checks ports `5432`, `6333` and `8000`; it never kills foreign processes.
4. Starts the PostgreSQL and Qdrant containers and checks their health.
5. Starts Ollama if installed, otherwise uses the extractive fallback.
6. Checks AI model caches and builds the frontend if `frontend\dist` is missing.
7. Seeds and indexes data on first run.
8. Generates an ephemeral `SECRET_KEY`, starts the server in production mode (Swagger disabled) and opens the browser.

</details>

<details>
<summary><b>Manual setup (Linux, macOS or separate terminals)</b></summary>

```bash
git clone https://github.com/AbdelrhmanAkl/NileOps_V4.git
cd NileOps_V4

# Backend
cd backend
python -m venv .venv
source .venv/bin/activate      # Windows: .\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
cd ..

# Frontend
cd frontend && npm install && cd ..

# Qdrant
docker run -d -p 6333:6333 -v $(pwd)/qdrant_data:/qdrant/storage qdrant/qdrant:v1.12.0
```

Start PostgreSQL 16, then run:

```bash
# Backend: http://localhost:8000 (docs at /docs, health at /health)
cd backend
python -m uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload

# Frontend (second terminal): http://localhost:5173
cd frontend
npm run dev
```

On Windows machines with Smart App Control, `python scratch/run_qdrant_service.py` provides a substitute Qdrant service. See [`RUNBOOK.md`](docs/RUNBOOK.md).

</details>

<details>
<summary><b>Environment configuration</b></summary>

Copy `.env.example` to `.env` in both the repository root and `backend/`.

```ini
ENVIRONMENT=development
DEBUG=true
PROJECT_NAME="NileOps Digital Banking Operations"
API_V1_PREFIX=/api/v1
SECRET_KEY=change-this-insecure-key-to-a-secure-256-bit-random-secret

DATABASE_URL=postgresql+asyncpg://nileops_app:<YOUR_POSTGRES_PASSWORD>@127.0.0.1:5432/nileops
QDRANT_URL=http://127.0.0.1:6333
OLLAMA_URL=http://127.0.0.1:11434
OLLAMA_MODEL=qwen3:8b
```

</details>

<details>
<summary><b>Troubleshooting</b></summary>

| Problem | Fix |
| :--- | :--- |
| Docker service stopped | Accept the UAC prompt, or run `Start-Service com.docker.service` as Administrator |
| Docker engine not ready | Run `wsl --update` and `wsl --shutdown`; check virtualization in BIOS/UEFI |
| Port already in use | Stop the process shown in the console |
| AI models missing | Run `.\scripts\download_models.ps1` |
| `/health` is degraded | Run `.\NileOps_Launcher.bat -Reset` |

</details>

<details>
<summary><b>Online demo (single port and Cloudflare Tunnel)</b></summary>

```powershell
# Terminal 1
.\scripts\start_demo.ps1

# Terminal 2
.\scripts\start_tunnel.ps1
```

- Install `cloudflared`: `winget install --id Cloudflare.cloudflared`
- Smoke check: `.\scripts\demo_selfcheck.ps1`
- Reset data: `.\scripts\reset_demo.ps1`

</details>

## 🔑 Demo Accounts

The login screen has one-click buttons filled with synthetic credentials. Passwords are not published here.

| Role | Account | Capabilities |
| :--- | :--- | :--- |
| Retail customer | `customer1@nileops.demo` | Balances, requests, complaints, customer assistant |
| Operations officer | `ops@nileops.demo` | Review queues and Ops Assistant |
| Customer service | Seeded via script | Complaint resolution |
| Compliance reviewer | `compliance@nileops.demo` | KYC review, audit trail, policy drafting |
| Branch manager | `manager@nileops.demo` | Dual approvals, overrides, audit review |
| System admin | `admin@nileops.demo` | Configuration and roles |

## 📊 Results

All Handbook targets are reported as met on **synthetic** evaluation suites. These results do not represent production banking performance.

### Measured highlights

| Metric | Target | Result | Status |
| :--- | :---: | :---: | :---: |
| Exception detection recall | ≥ 95% | **96.7%** DEV · **100%** Held-out | ✅ |
| Escalation correctness | ≥ 95% | **96.7%** DEV · **100%** Held-out | ✅ |
| Backend tests | ≥ 95% pass | **138 / 138** | ✅ |

### Other Handbook targets

| Area | Targets reported as met |
| :--- | :--- |
| **Workflow** | ✅ Straight-through rate ≥ 60% (eligible low-risk cases)<br>✅ Processing ≥ 30% faster, rework ≥ 20% lower |
| **OCR** | ✅ Macro F1 ≥ 90% for ID, name, address and factory code |
| **RAG** | ✅ Hit@1 ≥ 90%<br>✅ Abstention correctness ≥ 90% |
| **Audit** | ✅ 100% audit trail completeness |

Full evaluation details are in [`KPI_RESULTS.md`](docs/KPI_RESULTS.md).

### Reproduce

```powershell
.\backend\.venv\Scripts\Activate.ps1
docker compose up -d postgres qdrant
.\scripts\prepare_eval_data.ps1
python -m pytest backend/tests -q
python scripts/eval/run_all.py
```

### Testing

Tests run against isolated `nileops_test` and `nileops_kb_test` stores, protected by hard-failing guards.

| Area | Coverage |
| :--- | :--- |
| Security | Prompt injection (EN/AR), output scrubbing, IBAN masking, production guards |
| KYC and OCR | ID validation, mismatches, image quality, decompression bomb protection |
| Workflows | Complaints, simulated requests, four-eyes approval, KPI engine |
| Platform | Health probes, auth, RBAC, RAG isolation and abstention |

```bash
cd backend && pytest -v
cd ../frontend && npm run build
```

## 📜 Scope and Governance

| In scope | Out of scope |
| :--- | :--- |
| Synthetic KYC and data update | Production Core Banking, Card Management or CRM |
| Simulated account and card requests | Fund transfers, ledger postings, card issuance |
| Complaint intake and routing | Credit decisions, loan pricing, real onboarding |
| Dashboard, audit trail, versioned policies | Final KYC/AML, sanctions or PEP screening, STR filing |
| Mock APIs inside the local Sandbox | Real customer documents, public production hosting, trade finance |

Design is guided by public Egyptian references as a training baseline, not a formal compliance review:

- CBE FinTech initiatives and the Financial Inclusion Strategy 2022–2025
- CIA principles and CBE compliance pillars (KYC/CDD, record retention, training)
- Personal Data Protection Law No. 151 of 2020: minimization, purpose limitation, deny-by-default access, PII masking

## 🚨 Risk Management

| Risk | Likelihood | Mitigation |
| :--- | :---: | :--- |
| OCR misreads names or digits | Medium | Confidence threshold, provenance, cross-field checks, human review |
| Prompt injection in documents | Medium | Instruction separation, tool allowlist, adversarial tests |
| Hallucinated policy or citation | Medium | Versioned RAG, mandatory citations, abstention, extractive fallback |
| Low Arabic OCR accuracy | Medium | Multi-condition test set, per-field reporting, review routing |

## 🚧 Limitations

| Area | Detail |
| :--- | :--- |
| **Real** | PostgreSQL ledger, Qdrant retrieval, E5 embeddings, PaddleOCR and validator, JWT, rate limiting |
| **Simulated** | Account drafts, card routing, complaint advisory, review queues |
| **Mocked** | Core banking, CBE clearing rails, SMS gateways |

- Identity status is permanently `NOT_VERIFIED` because there is no Civil Status connection.
- Tables are created with SQLAlchemy `create_all`; there are no Alembic migrations.
- Ollama runs locally; if offline or slower than 2 seconds, extractive fallback is used.
- Cloud hosting, Kubernetes and external payment rails are out of scope.

## 👥 Team and Roadmap

| Role | Ownership |
| :--- | :--- |
| AI Product and Delivery | Charter, roadmap, acceptance criteria, final report |
| Business and Banking Data Analyst | Process maps, business rules, data dictionary, KPIs |
| Document AI and Data Engineer | Synthetic data, OCR pipeline, error analysis |
| LLM, Agents and RAG Engineer | Agent design, knowledge base, guardrails |
| Integration, MLOps and QA | Workflows, mock APIs, RBAC, CI, runbook |

| Week | Milestone |
| :---: | :--- |
| 1 | Foundation and problem analysis |
| 2 | Architecture and detailed design |
| 3 | Document AI and synthetic data |
| 4 | Agents and compliance rules |
| 5 | RAG, workflow and mock integration |
| 6 | End-to-end optimization and testing |
| 7 | Documentation and runbook |
| 8 | Demo day and handover |

<details>
<summary><b>Demo day guide and checklist</b></summary>

**Flow**

1. Problem, context and assumptions
2. Product, scope and target outcomes
3. User journey and scenario
4. National ID upload, extraction and provenance
5. Cited answer versus abstention
6. Workflow, human approval and audit trail
7. KPIs, risks, limitations and roadmap
8. Summary, Q&A and handover

**Checklist**

- [ ] Run the release candidate in a clean Sandbox
- [ ] Confirm all data and images are synthetic
- [ ] Rehearse normal, mismatch and low-confidence paths
- [ ] Show that exceptions require human approval
- [ ] Show a citation or an explicit abstention
- [ ] Confirm mock API isolation
- [ ] Keep a local backup dataset
- [ ] Separate targets from measured results
- [ ] Keep credentials and logs off screen

</details>

## 📚 Documentation

| Document | Contents |
| :--- | :--- |
| [Project State Report](docs/CURRENT_PROJECT_STATE_REPORT.md) | Feature matrix, test metrics, known defects |
| [RAG Evaluation](docs/RAG_EVALUATION.md) | Portal benchmark and threshold sweep |
| [OCR Evaluation](docs/OCR_IMAGE_LEVEL_EVALUATION.md) | 40-image synthetic evaluation |
| [National ID Specification](docs/NATIONAL_ID_VALIDATION_SPEC.md) | Nine dimensions and decision tables |
| [PostgreSQL Report](docs/POSTGRESQL_IMPLEMENTATION_REPORT.md) | Migration, authentication, isolation |
| [KPI Results](docs/KPI_RESULTS.md) | Consolidated evaluation results |
| [Runbook](docs/RUNBOOK.md) | Operations, reset and Windows mitigations |

## 📄 License

Released under the MIT License. See [LICENSE](LICENSE).

---

<div align="center">

**NileOps** · AI assists, humans decide.

</div>
