# DataForge AI | Project 87
### Enterprise CRM & Advertising API Integration · ETL/ELT · SQL Analytics

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?logo=duckdb&logoColor=black) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white) ![Gradio](https://img.shields.io/badge/Gradio-FF7C00?logo=gradio&logoColor=white) ![Tests](https://img.shields.io/badge/Colab%20tests-18%2F18%20PASS-brightgreen) ![Scope](https://img.shields.io/badge/Data-Synthetic-blue)

## Business use case
DataForge AI is an independently executed portfolio implementation of a CRM and advertising analytics sandbox. It unifies synthetic lead, campaign and advertising data through authenticated, paginated source API contracts and produces reconciled campaign KPIs for business decision support. It demonstrates incremental ingestion, validation, duplicate prevention, stale-event handling and repeatable analytics delivery.

## Architecture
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
```

## Technology stack
Python, Pandas, NumPy, DuckDB, SQL, FastAPI, HTTPX/TestClient, Gradio, Matplotlib, JSON and CSV. SQLite fallback exists for environments without DuckDB; the submitted Colab run used DuckDB.

## Dataset and measured results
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

## Incremental processing and replay
| Batch | Raw CRM | Inserted | Updated | Stale/equal skipped | Rejected | Time (s) |
|---|---:|---:|---:|---:|---:|---:|
| Initial | 1,204 | 1,200 | 0 | 0 | 4 | 1.3976 |
| Incremental | 162 | 120 | 40 | 1 | 1 | 0.1678 |
| Replay | 162 | 0 | 0 | 161 | 1 | 0.0240 |

Five quarantine records were retained across the original batches; replay re-encountered one rejected record without appending it again. Total observed batch time: 1.5894 seconds. This is a small local workload, not a distributed benchmark. Independent verification of the submitted CSV exports found 1,320 unique lead IDs, zero orphan campaign references and exact lead, revenue and spend reconciliation between the Silver and Gold outputs.

## API contract and security
Source API: `GET /source/{entity}` with pagination and a demo API key. Analytics examples and the exported OpenAPI contract are in `evidence/`. Valid analytics requests returned HTTP 200; missing and invalid demo keys returned HTTP 401. The Search channel returned 330 leads and 101 conversions (30.61%). Demo authentication is not production security.

## Automated test evidence
| Test | Result |
|---|---|
| Source API authentication | PASS |
| Pagination completeness | PASS |
| Initial inserts | PASS |
| Quality quarantine | PASS |
| Incremental insert | PASS |
| Incremental update | PASS |
| Stale event ignored | PASS |
| Idempotent replay | PASS |
| Unique lead keys | PASS |
| No orphan CRM records | PASS |
| Revenue reconciliation | PASS |
| Ad spend reconciliation | PASS |
| API health | PASS |
| API valid summary | PASS |
| API auth enforcement | PASS |
| API input validation | PASS |
| API filter accuracy | PASS |
| Campaign endpoint | PASS |

## Gradio application screenshots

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

## Repository structure
```text
README.md
screenshots/          # Seven actual Colab UI screenshots
evidence/             # Test logs, audit, quarantine, API and run summary
gold/                 # Campaign KPIs and SQL query
```

## Execution and source access
The implementation was executed as a single-cell Google Colab notebook using a CPU runtime. To reproduce with authorized source access, install `pandas numpy duckdb fastapi httpx gradio matplotlib` in a compatible Python environment, run the notebook, confirm the automated tests and open the Gradio interface. The original notebook and Python source are retained privately and can be shared with recruiters on request. This public documentation package does not include executable source.

## Limitations and production roadmap
- Synthetic source APIs use in-process HTTP test clients; no live CRM or advertising accounts were connected.
- Incremental processing and replay are demonstrated within a single run. Notebook reruns rebuild the database; durable checkpoints, scheduling and production recovery are future work.
- No distributed Spark execution, production identity service, cloud deployment or performance SLA is claimed.
- Extend to real API integrations with secret management, rate limiting, durable state, orchestration and monitored production data contracts.

## Author
**Narendra Nandyala** — Former Junior Works Manager (Group-B Gazetted), Ministry of Defence, Government of India. MCA Cyber Security (Pursuing), SRM Institute of Science and Technology, Chennai.

[Professional portfolio](https://naren-profile2027.netlify.app/) · [GitHub](https://github.com/narenmrkp)

Former government designation is biographical information, not an official endorsement.
