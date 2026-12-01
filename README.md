# ImpactIQ — Code Impact Analysis & AI Review Assistant

**Institution:** Vardhaman College of Engineering  
**Team Members:**
- Lattala Abhiram Sadgun (`24881A05GE`)
- Turupinti Harsha Vardhan Reddy (`24881A05EL`)
- Kostu Rahul Satyam (`24881A05AM`)
- Khushi (`24881A05AG`)

---

## 1. Project Overview

**ImpactIQ** is an intelligent, enterprise-ready developer and business-analysis support platform that connects **business requirements (BRDs / Jira stories)** directly to **source code impact**, performs **automated AI pre-reviews on Git diffs**, and provides **full requirement traceability** before code is merged.

### Core Problems Solved
1. **Predictive Blindspots:** Helps teams identify impacted files, callers, and test suites from a BRD or Jira ticket *before* development begins.
2. **Manual Review Bottlenecks:** Automates security scans, lint/safety rules, and regression-risk scoring before human review.
3. **Test Gap Vulnerabilities:** Detects downstream callers and missing unit tests when business logic changes.
4. **Hallucination & Privacy Risks:** Grounds AI outputs in AST graphs and local vector search (`all-MiniLM-L6-v2` + `ChromaDB`) so proprietary code is never leaked for indexing.

---

## 2. System Architecture & Tech Stack

ImpactIQ runs as a **Dockerized 3-service architecture**:

| Service | Port | Stack & Responsibility |
| :--- | :--- | :--- |
| **Frontend UI** (`impactiq-frontend`) | `5173` | React 19, Vite 6, Nginx reverse proxy (`/api`, `/webhooks`, `/socket.io`) |
| **API & Webhook Gateway** (`impactiq-backend`) | `5000` | Node.js, Express 5, Socket.io, Mongoose (MongoDB), Babel/AST Parser, Dependency Graph, Rule & Risk Engines, Nodemailer |
| **Python AI Agent Service** (`impactiq-agent-review`) | `8000` | FastAPI, Pydantic, Multi-Agent Pipeline, ChromaDB, `sentence-transformers` (`all-MiniLM-L6-v2`), Gemini / OpenAI / Anthropic / Azure OpenAI support |

---

## 3. Key Implemented Features

### A. Requirement & Jira Impact Analysis (Pre-Development)
- Ingests plain-text BRDs, uploaded Word documents (`.docx` via Mammoth), or live **Jira Cloud** issues (via issue key or JQL).
- Parses Atlassian Document Format (ADF) into structured requirements.
- Maps requirements to candidate codebase files, functions, and downstream callers using AST metadata + BFS dependency graph traversal.

### B. 7-Stage Hybrid Pre-Review Pipeline (Post-Code / Git Diff)
1. **Repo Indexing:** Scans and indexes repository files, functions, classes, imports, and exports.
2. **Git Diff Ingestion:** Parses unified diffs (from local `git diff` or GitHub PR/push webhooks).
3. **AST & Dependency Graph:** Identifies touched symbols and traces direct callers, downstream dependents, and affected test suites.
4. **Deterministic Rule Engine:** Zero-latency checks for exposed secrets (AWS keys, GitHub tokens, Stripe live keys, private keys), `eval()`, command/SQL injection patterns, and missing tests.
5. **Risk Calculation:** Computes a `0–100` regression risk score and quality score.
6. **Semantic AI Reasoning:** Generates senior-level review findings, remediation suggestions, and unit test stubs.
7. **Delivery & PR Synthesis:** Drafts GitHub PR titles/descriptions and posts formatted analyses to GitHub PRs, Jira tickets, Slack, and SMTP email.

### C. Local Zero-Leakage Embeddings (`all-MiniLM-L6-v2` + `ChromaDB`)
- **`all-MiniLM-L6-v2`:** Runs locally (`EMBEDDING_PROVIDER=local`) to convert code chunks and requirements into **384-dimensional semantic vectors** without sending proprietary code to external embedding APIs.
- **`ChromaDB`:** Persists code chunk vectors locally on disk (`CHROMA_PERSIST_DIR`) using HNSW cosine similarity (`top_k = 10`) to retrieve real repository context and prevent AI hallucinations.

### D. Bidirectional Jira & GitHub Webhooks
- **Inbound Webhooks:** `POST /webhooks/github` (HMAC SHA-256 verified `push` & `pull_request`), `POST /webhooks/jira`, `POST /webhooks/gitlab`, `POST /webhooks/stripe`, plus local webhook simulation for demos.
- **Outbound Actions:** Posts impact analyses back to Jira issues, comments on GitHub PRs, creates draft/ready PRs, and dispatches real-time Socket.io + email alerts.

### E. Company-Managed Access Control & `Track` Audit Trail
- **Public Auth Restriction:** Public self-registration is disabled; users can only **Sign In** (`/login`) or recover access via **Forgot Password** (`/forgot-password`).
- **Separate Company Admin Portal (`/company/login` → `/company`):** Dedicated admin-only login (`POST /api/company/login` with separate `jwt-company-*` tokens; standard users are blocked). Admins create, suspend/activate, promote/demote, reset passwords, and remove company users.
- **`Track` Sidebar (Users & Admin):**
  - **User `Track` (`/track`):** Shows each user's added requirements, pre-review runs, impacted files, and full previous AI reports with reload-to-workspace support.
  - **Company Admin `Track` (`/company`):** Gives administrators an organization-wide view of all requirements and previous records across every user, filterable by user, type, and search query.

---

## 4. Running the Application (Docker Compose)

```bash
docker compose up --build -d
```

- **Frontend UI:** `http://localhost:5173`
- **Company Admin Portal:** `http://localhost:5173/company/login`
- **Backend API & Webhooks:** `http://localhost:5000`
- **Python AI Agent Docs:** `http://localhost:8000/docs`

---

## 5. Queries for SPOC Review

1. **BRD & Jira Template Alignment:** What standard sections or formats do your Life & DI / Sales Illustration BRDs and Jira stories follow so we can fine-tune our requirement parser and prompts?
2. **Target Tech Stack & Languages:** Which primary programming languages, frameworks, and insurance domain terms should our AST parser and dependency graph prioritize next?
3. **Compliance & Security Guardrails:** Beyond leaked secrets and injection checks, are there organization-specific coding standards, PII/PHI checks, or calculation validations we should add to the deterministic rule engine?
4. **LLM & Data Privacy Policy:** Our system already uses local embeddings (`all-MiniLM-L6-v2` + `ChromaDB`) for zero data leakage. For enterprise review, is an internal/Azure OpenAI endpoint mandatory over external Gemini/LLM APIs?
5. **Jira & PR Automation Scope:** Should AI impact analyses and pre-review comments be posted automatically on incoming Jira/GitHub webhook events, or held for human approval first?
6. **Audit & `Track` Requirements:** Beyond tracking user-submitted requirements, diffs, and AI reports under **Track**, are there specific audit fields, approval states, or export formats (CSV/PDF) you would expect?
7. **Sample Data & Acceptance Criteria:** Could you share 1–2 sanitized sample BRDs or PR scenarios we can benchmark against, and let us know the key success criteria for final evaluation?
