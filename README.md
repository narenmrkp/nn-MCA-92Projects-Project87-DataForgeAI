<div align="center">

# 🚀 DataForge AI | Project 87/92
### Enterprise CRM & Advertising API Integration • ETL/ELT • SQL Analytics

<img src="assets/DataForgeAI_Cover.png" alt="DataForge AI project cover" width="100%" />

[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=for-the-badge&logo=duckdb&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Gradio](https://img.shields.io/badge/Gradio-FF7C00?style=for-the-badge&logo=gradio&logoColor=white)

![Tests](https://img.shields.io/badge/Automated_Tests-18%2F18_PASS-16A34A?style=for-the-badge)
![Leads](https://img.shields.io/badge/Unique_Leads-1320-7C3AED?style=for-the-badge)
![Data](https://img.shields.io/badge/Dataset-Synthetic-F59E0B?style=for-the-badge)
![Runtime](https://img.shields.io/badge/Runtime-CPU-2563EB?style=for-the-badge)

[🌐 Portfolio](https://naren-profile2027.netlify.app/) • [💻 Project Repository](https://github.com/narenmrkp/nn-MCA-92Projects-Project87-DataForgeAI)

</div>

---

---

## 🎯 Business Use Case
DataForge AI is an independently executed portfolio implementation of a CRM and advertising analytics sandbox. It unifies synthetic lead, campaign and advertising data through authenticated, paginated source API contracts and produces reconciled campaign KPIs for business decision support. It demonstrates incremental ingestion, validation, duplicate prevention, stale-event handling and repeatable analytics delivery.

---

## 🏗️ System Architecture
```mermaid
flowchart TD
 A[Synthetic CRM REST API] --> C[Authenticated paginated extraction]
 B[Synthetic advertising and campaign REST API] --> C
 C --> D[Bronze JSON]
 D --> E[Quality gates and deduplication]
 E --> Q[Quarantine audit]
 E --> F[Silver DuckDB tables and incremental upserts]
 F --> G[Gold SQL campaign aggregates]
 G --> H[FastAPI analytics API]
 H --> I[Gradio dashboard]
 classDef source fill:#dbeafe,stroke:#2563eb,color:#172554
 classDef process fill:#ede9fe,stroke:#7c3aed,color:#312e81
 classDef quality fill:#ffedd5,stroke:#ea580c,color:#7c2d12
 classDef output fill:#dcfce7,stroke:#16a34a,color:#14532d
 class A,B source
 class C,D,F,G process
 class E,Q quality
 class H,I output
```

---

## 🛠️ Technology Stack
Python, Pandas, NumPy, DuckDB, SQL, FastAPI, HTTPX/TestClient, Gradio, Matplotlib, JSON and CSV. SQLite fallback exists for environments without DuckDB; the submitted Colab run used DuckDB.

---

## 📊 Dataset & Verified Results
| Metric | Observed result |
|---|---:|
| Unique leads | 1,320 |
| Campaigns | 12 |
| Advertising records | 360 |
| Conversions | 340 |
| Conversion rate | 25.76% |
| Synthetic spend | 161,662.76 |
| Synthetic revenue | 251,431.80 |
| ROAS | 1.555x |
| Automated tests | 18/18 PASS |

All data and monetary units are synthetic. Results are from the submitted DuckDB Colab execution on 10 December 2026 (IST screenshot timestamps).

---

## 🔁 Incremental Processing & Replay
| Batch | Raw CRM | Inserted | Updated | Stale/equal skipped | Rejected | Time (s) |
|---|---:|---:|---:|---:|---:|---:|
| Initial | 1,204 | 1,200 | 0 | 0 | 4 | 1.3976 |
| Incremental | 162 | 120 | 40 | 1 | 1 | 0.1678 |
| Replay | 162 | 0 | 0 | 161 | 1 | 0.0240 |

Five quarantine records were retained across the original batches; replay re-encountered one rejected record without appending it again. Total observed batch time: 1.5894 seconds. This is a small local workload, not a distributed benchmark. Independent verification of the submitted CSV exports found 1,320 unique lead IDs, zero orphan campaign references and exact lead, revenue and spend reconciliation between the Silver and Gold outputs.

---

## 🔐 API Contract & Security
Source API: `GET /source/{entity}` with pagination and a demo API key. Analytics examples and the exported OpenAPI contract are in `evidence/`. Valid analytics requests returned HTTP 200; missing and invalid demo keys returned HTTP 401. The Search channel returned 330 leads and 101 conversions (30.61%). Demo authentication is not production security.

---

## ✅ Automated Test Evidence
| Test | Result |
|---|---|
| Source API authentication | ✅ PASS |
| Pagination completeness | ✅ PASS |
| Initial inserts | ✅ PASS |
| Quality quarantine | ✅ PASS |
| Incremental insert | ✅ PASS |
| Incremental update | ✅ PASS |
| Stale event ignored | ✅ PASS |
| Idempotent replay | ✅ PASS |
| Unique lead keys | ✅ PASS |
| No orphan CRM records | ✅ PASS |
| Revenue reconciliation | ✅ PASS |
| Ad spend reconciliation | ✅ PASS |
| API health | ✅ PASS |
| API valid summary | ✅ PASS |
| API auth enforcement | ✅ PASS |
| API input validation | ✅ PASS |
| API filter accuracy | ✅ PASS |
| Campaign endpoint | ✅ PASS |

---

## 🖥️ Gradio Application Screenshots

### 1. Business analytics dashboard
![Business analytics dashboard](screenshots/Project-87.1.png)

### 2. Data quality, audit and automated tests
![Data quality, audit and automated tests](screenshots/Project-87.2.png)

### 3. Authenticated Search summary — HTTP 200
![Authenticated Search summary — HTTP 200](screenshots/Project-87.3.png)

### 4. Invalid API key — HTTP 401
![Invalid API key — HTTP 401](screenshots/Project-87.4.png)

### 5. Missing API key — HTTP 401
![Missing API key — HTTP 401](screenshots/Project-87.5.png)

### 6. Campaign listing — HTTP 200
![Campaign listing — HTTP 200](screenshots/Project-87.6.png)

### 7. Architecture, SQL and downloadable evidence
![Architecture, SQL and downloadable evidence](screenshots/Project-87.7.png)

---

## 📂 Repository Structure
```text
README.md
assets/               # Project cover and biographical emblems
screenshots/          # Seven actual Colab UI screenshots
evidence/             # Test logs, audit, quarantine, API and run summary
gold/                 # Campaign KPIs and SQL query
```

---

## 🚀 Execution & Source Access
The implementation was executed as a single-cell Google Colab notebook using a CPU runtime. To reproduce with authorized source access, install `pandas numpy duckdb fastapi httpx gradio matplotlib` in a compatible Python environment, run the notebook, confirm the automated tests and open the Gradio interface. The original notebook and Python source are retained privately and can be shared with recruiters on request. This public documentation package does not include executable source.

---

## ⚠️ Limitations & Production Roadmap
- Synthetic source APIs use in-process HTTP test clients; no live CRM or advertising accounts were connected.
- Incremental processing and replay are demonstrated within a single run. Notebook reruns rebuild the database; durable checkpoints, scheduling and production recovery are future work.
- No distributed Spark execution, production identity service, cloud deployment or performance SLA is claimed.
- Extend to real API integrations with secret management, rate limiting, durable state, orchestration and monitored production data contracts.

---

## 👨‍💻 Author & Professional Background

<div align="center">
<img src="assets/Government_of_India_Emblem.png" alt="Government of India emblem, portfolio reference" height="105" />
&nbsp;&nbsp;&nbsp;
<img src="assets/Ordnance_Factories_Emblem.png" alt="Ordnance Factories emblem, portfolio reference" height="105" />

### Narendra Nandyala
**Former Junior Works Manager (Group-B Gazetted), Ministry of Defence, Government of India**

**Former Ordnance Factories Professional**

🎓 MCA (Cyber Security) — Pursuing | SRM Institute of Science and Technology, Chennai

[![Portfolio](https://img.shields.io/badge/Professional_Portfolio-7C3AED?style=for-the-badge)](https://naren-profile2027.netlify.app/)
[![GitHub](https://img.shields.io/badge/GitHub-narenmrkp-181717?style=for-the-badge&logo=github)](https://github.com/narenmrkp)

</div>

> The emblems are decorative extracts from the supplied portfolio reference, shown solely in the context of former government employment. They do not imply government affiliation, sponsorship or official endorsement of this independent project. The illustrative cover is a branding asset; the verified technology stack and synthetic monetary units are documented above. No GitHub Actions execution is claimed.
