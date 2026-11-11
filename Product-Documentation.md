<html>
<body>
<!--StartFragment--><html><head></head><body><h1></h1>
<h2>About Índice</h2>
<p>Índice is a tool developed in partnership with Akaer — an engineering and technology company in the aerospace, defense, and industrial sectors — to optimize the reading, cross-referencing, and interpretation of technical, legal, normative, and qualitative documentation. Its goal is to reduce document analysis time and accelerate decision-making securely, replacing manual, error-prone processes with an automated, AI-assisted workflow.</p>

<p>This documentation was created to provide a complete reference on Índice, its features, and how to make the most of its potential, ensuring clarity, security, and efficiency in the management of technical documentation.</p>

<h2>Functional Requirements (RFs)</h2>

<details>
<summary>Click here</summary>

<ul>
<li>RF1 – Multidimensional Search &amp; Filtering</li>
<li>RF2 – Document Ingestion &amp; Processing</li>
<li>RF3 – AI Analysis &amp; Summarization</li>
<li>RF4 – Access Management &amp; Permissions</li>
<li>RF5 – Audit Trail &amp; Compliance</li>
<li>RF6 – Smart Navigation &amp; Notifications</li>
</ul>

</details>

<h2>Non-Functional Requirements (NFRs)</h2>

<details>
<summary>Click here</summary>

<ul>
<li>RNF1 – Search Performance &amp; Low Latency</li>
<li>RNF2 – Asynchronous Document &amp; Ingestion Processing</li>
<li>RNF3 – AI Privacy &amp; Data Isolation</li>
<li>RNF4 – Corporate Intranet Security &amp; Need-to-Know Access</li>
<li>RNF5 – Immutable Audit Trails &amp; Regulatory Compliance</li>
<li>RNF6 – Document Integrity &amp; Revision Status Feedback</li>
</ul>

</details>

<h2>Key Features</h2>

<details>
<summary>Click here</summary>

Índice replaces manual reading, labeling and cross-referencing of technical documents with a pipeline that ingests, classifies, indexes and protects every file. The features below are grouped by the functional requirement they serve.

### Document ingestion and registration (RF2)

- **Three-step registration:** upload, metadata and confirmation. The file is validated (type, size up to 100 MB, SHA-256 and duplicate check) before anything is stored.
- **Automatic text extraction** from PDF and Word files (PyPDF2, python-docx), normalized with NLTK so it can be searched and classified.
- **Standardized document code** in the pattern `PROJECT-DISCIPLINE-TYPE-NNNN` (for example `AK-2100-EST-DWG-0002`). The code stays the same across revisions.
- **Revision control:** every change creates a new revision (`PENDING`, `APPROVED`, `REJECTED` or `OBSOLETE`). Only the latest approved revision is the official one.
- **In-browser overview:** documents open inside the application, with no download needed.

### AI-assisted classification and summaries (RF3)

- **Metadata suggestions:** a local classifier (TF-IDF + PyTorch) reads the extracted text and pre-fills discipline, document type and area, with a confidence value for each. It runs inside the server, so document content never leaves the infrastructure.
- **Search summaries:** a local LLM (Ollama) summarizes the highlighted excerpts of a search. If the model is unreachable the API returns a fallback text.

### Search and filtering (RF1)

- **Attribute filters:** text on title, code, description and tags, plus type, area, discipline, status, responsible user and dates, with pagination.
- **Content search:** PostgreSQL full-text search over the document content, with Portuguese stemming without accents, ranked results and highlighted excerpts.
- **Thematic tags** extracted from the text feed the search index.

### Access management and permissions (RF4)

- **Role-based access (RBAC):** `AUTHOR` and `VIEWER` are collaborators; `AUDITOR` and `ADMIN` are technical managers.
- **Confidentiality levels:** `PUBLIC`, `CONFIDENTIAL` and `SECRET`, each with its own visibility rule.
- **Access requests:** any user can ask for access to a restricted document from its details page; a manager approves or rejects it.
- **Access groups** by area or project, up to a confidentiality level (currently managed in the Django admin).
- **Protected previews:** `CONFIDENTIAL` and `SECRET` previews show the viewer's name and email as watermarks and discourage copying.

### Audit trail and governance (RF5)

- **Append-only audit log:** a database trigger rejects any update or delete. Sensitive actions are written in the same transaction as the action itself, and if the audit entry fails the action fails too.
- **Manager activity feed:** shows uploads, ingestion outcomes, classifications and reviews as they happen.
- **LGPD compliance:** consent per clause of the legal terms (with revocation), personal data editing, account deletion with anonymization, and a hashed blacklist that prevents re-registration without storing readable data.

### Personal workspace (RF6)

- **Favorites:** users save documents to a personal library to reach them without repeating the search.

### Current status and known limitations

| Area | Status |
|---|---|
| Upload, classification, filters, content search, summaries, review panel, activity feed | Delivered (Sprints 1 and 2) |
| Personal library (favorites) | Available |
| Access requests | Available on the document details page |
| Access groups | Data model and rules in place; managed in the Django admin; no management screen yet |
| Search summary on the UI | The endpoint exists; the frontend does not call it yet |
| Document archiving | Backend only (`DELETE /documents/<id>`, restore); no screen yet |
| Search type | Full-text search (lexical). Semantic/vector search is not implemented yet |
| Ingestion pipeline | Synchronous today; an asynchronous pipeline is planned (RNF2) |

</details>
</details>


<h2>User Guide</h2>

<details>
<summary>Click here</summary>

The interface is organized by profile. **Collaborators** (`AUTHOR`, `VIEWER`) find and register documents. **Technical managers** (`AUDITOR`, `ADMIN`) review revisions and decide access requests. Routes are protected: a collaborator cannot open manager screens and a manager is redirected away from collaborator-only screens. The interface labels are in Portuguese; the names below match what you see on screen.

### 1. Signing in

1. Open `http://localhost:5173/` and sign in with your email and password.
2. You land on **Home**. Legal terms and personal data are managed in **Profile** (see section 4).

### 2. Collaborator

**Finding documents**

1. On **Home**, type a term in the search box to search titles, codes, tags and document content. Results show highlighted excerpts.
2. Use **Documents** (collaborator screen) to browse the full list and filter by type, area, discipline, status, responsible user and date.
3. Open a result to see its details, revisions and files.

**Reading a document**

- Everyone sees the public metadata. The description and files are available to the responsible user and to users with an approved access request.
- Without permission, use **Solicitar Acesso** on the details screen and write a justification. You will see the status change when a manager decides.
- On `CONFIDENTIAL` and `SECRET` documents the preview carries your name and email as a watermark. Every denied file read is audited.

**Registering a new document**

1. **Upload:** choose the file. The system checks type, size and duplicates.
2. **Metadados:** review the suggestions generated by the classifier (discipline, type, area) and complete project, confidentiality level, responsible user and tags.
3. **Confirmação:** review the summary and publish. The document is created with revision 1 as `PENDING`.

**Sending a new revision** (collaborators only)

1. Open the document and choose **Nova revisão**.
2. Attach the file and describe what changed.
3. The revision stays `PENDING` until a manager approves it.

**Favorites**

- Mark documents as favorites on the search results, the documents list or the details screen, and reach them later through **Favoritos** in the top menu.

### 3. Technical manager

**Review panel (`/revisions`)**

1. **Pending revisions:** open one, read it and approve or reject it. Approval makes it the current revision and the previous one `OBSOLETE`. Rejection requires a justification. You cannot decide on your own revisions.
2. **Access requests:** approve or reject the requests for documents you manage, with a justification when rejecting.
3. **Activity feed:** follow uploads, ingestion results, classifications and decisions to check that the pipeline is healthy.

### 4. Data subject management (Profile)

All users can, from **Profile**:

- View and update their personal data;
- Review the legal terms, accept or revoke consent per clause, and see the acceptance history;
- Request account deletion (**Solicitar Exclusão da Conta**). The account is anonymized and its identifier is blocked from re-registration.

### 5. Common errors

| Message | Meaning |
|---|---|
| `AuthenticationRequired` | The session expired. Sign in again. |
| `PermissionDenied` | Your role or access level does not allow this action. |
| `DocumentNotFound` | The document does not exist or was archived. |
| `AuditUnavailable` | The action was blocked because the audit entry could not be written. Try again. |

</details>

<h2>Technical Manual</h2>

<details>
<summary>Click here</summary>

### 1. Technology stack

| Layer | Technology | Role |
|---|---|---|
| Frontend | Vue 3.5, Vite 7, Pinia, Vue Router, `docx-preview`, Vitest, ESLint, Prettier | SPA served by the Vite dev server on `:5173`. |
| Backend | Python 3.12, Django 5.2, `django-cors-headers`, plain `JsonResponse` views (no Django REST Framework) | API, session authentication, business rules, Django admin. |
| Relational database | PostgreSQL 17 (`psycopg` 3 with connection pool), extensions `unaccent` and `pg_trgm` | Users, areas, catalogs, documents, revisions, files, access, legal terms, audit trail, full-text index. |
| Document database | MongoDB 8.2 (`pymongo`) | `temp_uploads` (files uploaded but not yet registered) and `document_vectors` (classifier training vectors). |
| File storage | Docker volumes `tmp_uploads/` and `media/` | File bytes, served by `GET /files/<id>/view`. |
| Text processing | PyPDF2, python-docx, NLTK | Extraction, normalization, thematic tags. |
| Machine learning | scikit-learn (TF-IDF) + PyTorch | Local classifier for discipline, document type and area. |
| LLM | Ollama (`llama3.2:1b` by default) | Summaries of search excerpts. |
| Infrastructure | Docker Compose, GitHub Actions | Local environment and CI. |

### 2. Backend structure

The backend follows a layered organization inside the `core/` app. A view never holds business rules, and a model never holds the whole business logic.

​```
backend-indice/
├── api6/                    # Django project: settings, urls, asgi, wsgi
├── core/
│   ├── views/               # HTTP only: one module per resource
│   ├── services/            # Business rules, one topic per module
│   ├── serializers/         # Model <-> JSON and input validation
│   ├── models/              # Entities by subject: organization, catalog, document,
│   │                        # revision, access, access_group, legal, audit, search, library
│   ├── middleware/          # LoginRequiredJsonMiddleware
│   ├── management/commands/ # seed, ensure_superuser, index_documents, delete_user
│   ├── migrations/          # 0001 schema, 0002 database triggers
│   ├── mongo.py             # MongoDB integration
│   └── tests/
├── classifier/              # TF-IDF + PyTorch: vectorize, train, predict
├── classifier_artifacts/    # model.pt, vectorizer.joblib, metadata.json
├── scripts/                 # setup_env.py and dataset tooling
├── docs/architecture/       # Mermaid diagrams
└── docker-compose.yml
​```

Conventions: `snake_case` for files and folders, one responsibility per file, specific names such as `access_request_service.py` and no generic `utils.py`. `AGENTS.md` lists the rules for contributors and AI assistants.

### 3. Frontend structure

​```
frontend-indice/src/
├── api/          # client.js (CSRF, JSON, errors) + one module per backend resource
├── components/   # common/, layout/, document-upload/
├── composables/  # reusable composition logic
├── router/       # routes and guards (managerOnly, collaboratorOnly, public)
├── stores/       # Pinia: authStore, documentFormStore, uploadStore, searchStore, notificationStore
├── views/        # login, home, document, manager, user-management
├── styles/       # global CSS and design tokens
└── utils/
​```

Tests live in `tests/` and mirror `src/`, written in the Given/When/Then style.

### 4. Authentication and authorization

- **Session:** Django session with an `HttpOnly` `sessionid` cookie and a `csrftoken` cookie. Passwords use PBKDF2.
- **CSRF:** the client calls `GET /auth/csrf`, then sends `X-CSRFToken` on every write. `DJANGO_CSRF_TRUSTED_ORIGINS` and `DJANGO_CORS_ALLOWED_ORIGINS` list the allowed frontend origins.
- **Login required:** `LoginRequiredJsonMiddleware` answers `401 AuthenticationRequired` on every route without a session, except `/health/`, the read-only `/legal-documents` routes and the admin.
- **Roles:** stored in `app_user.role`. `ADMIN` also enters the Django admin.
- **Document content rule (checked on the server):** the responsible user, a user with an approved access request, or a manager while the revision is pending.
- **Errors:** `{"error": "<Name>"}` for single conditions and `{"errors": {"<field>": {"code", "message"}}}` for validation. Unexpected failures return `500` with only the exception name; details stay in the server log (LGPD).

### 5. Main flows

**Document registration (ingestion pipeline)**

1. `POST /documents/upload`: validate type and size, compute SHA-256, check for duplicates, write `tmp_uploads/<temp_file_id>.<ext>`, extract and normalize the text, save metadata and text in MongoDB `temp_uploads`, and write `DOC_UPLOAD_SUCCESS` to the audit log.
2. `POST /documents/<temp_file_id>/suggestions`: read the text from MongoDB, run the classifier and save the suggestion. The outcome is audited as `AI_CLASSIFICATION`.
3. `POST /documents`: in one transaction create the document, revision 1 (`PENDING`) and the file rows. Then move the file to `media/<code>/v1/`, delete the `temp_uploads` record and write the search index (`document_content`).

**Revision review.** Approval makes a revision current and the previous one `OBSOLETE`. Rejection requires a justification. Managers cannot decide their own revisions.

**Search.** `GET /documents` filters by metadata. `GET /documents/search` runs PostgreSQL full-text search (`document_content.search_vector`, GIN index, configuration `portuguese_unaccent`). Content and tags only count for users who can read the document. `POST /documents/search/ai-summary` asks Ollama for a short summary of the excerpts.

**Audit.** Sensitive actions write to `audit_log` inside the same transaction. A trigger makes the table append-only. If the entry cannot be written the API answers `503 AuditUnavailable`.

### 6. Main API endpoints

| Area | Endpoints |
|---|---|
| Auth and user | `GET /auth/csrf`, `POST /auth/login`, `POST /auth/logout`, `GET`/`PUT /users/me`, `POST /users/me/request-deletion` |
| Personal library | `/users/me/library` |
| Legal terms | `GET /legal-documents`, `GET`/`POST /users/me/legal-acceptances`, `POST /users/me/legal-acceptances/<id>/revoke` |
| Documents | `GET`/`POST /documents`, `GET /documents/<id>`, `POST /documents/upload`, `POST /documents/<temp_file_id>/suggestions`, `POST /documents/<id>/revisions`, `POST /documents/<id>/request-access`, `GET /files/<id>/view` |
| Search | `GET /documents/simple-filters`, `GET /documents/search`, `POST /documents/search/ai-summary` |
| Archiving | `DELETE /documents/<id>`, `GET /documents/archived`, `POST /documents/<id>/restore` |
| Manager | `GET /manager/pending-revisions`, `POST /manager/revisions/<id>/decision`, `GET /manager/pending-access-requests`, `POST /manager/access-requests/<id>/decision`, `GET /manager/activities` |
| Catalogs | `GET /projects/`, `/disciplines/`, `/areas/`, `/documents/types` |
| Health | `GET /health/` |

The complete contract of every endpoint (parameters, responses and errors) is in the backend README.

### 7. Database notes

- `audit_log` is append-only at the database level and `document.updated_at` is maintained by a trigger. Enumerations are guarded by `CHECK` constraints.
- `secrecy_level` holds the three confidentiality levels and their visibility rule (everyone, users of the document areas, selected users). `access_group` and `access_group_member` gather users by area or project; `access_group_service.py` evaluates who can see a document.
- `excluded_identifier` stores only an HMAC-SHA256 of the email of removed accounts. Keep `EXCLUDED_IDENTIFIER_HMAC_KEY` stable, otherwise existing hashes stop matching.
- File bytes never go to a database. They stay in `tmp_uploads/` and `media/<document code>/v<version>/`.

### 8. Classifier

One PyTorch network returns discipline, document type and area at once from the raw text. The trained model ships in `classifier_artifacts/`, so suggestions work without any training. Retraining is optional and uses the scripts in `scripts/dataset/` and the `classifier.vectorize`, `classifier.tuning` and `classifier.train` modules, always run inside the `api` container.

### 9. Management commands

​```bash
docker compose exec api python manage.py seed              # demo dataset (idempotent)
docker compose exec api python manage.py index_documents   # (re)build the full-text index
docker compose exec api python manage.py createsuperuser   # extra admin user
docker compose exec api python manage.py delete_user <email>
docker compose exec api python manage.py test              # backend tests
​```

### 10. Quality and CI

- **Backend:** Ruff (lint and format), Docker build with `django check`, test suite against a PostgreSQL service, commit message lint.
- **Frontend:** build, ESLint, Prettier, Vitest, commit message lint.
- **Process:** Gitflow (`main`, `develop`, `<type>/<card>-description`), Conventional Commits with the card id, pull requests reviewed by a teammate and merged only with a green pipeline.

### 11. Security and LGPD checklist

- Never commit `.env`; credentials are generated by `scripts/setup_env.py`.
- Databases and API are bound to `127.0.0.1` only. PostgreSQL uses `scram-sha-256` and MongoDB requires authentication.
- Errors never expose connection details, hosts or stack traces.
- Never log or seed real personal data. Collect only the data the application needs.
- Frontend watermarks and copy protection are deterrents, not a security boundary: authorization is always enforced by the backend.

</details>

<h2>Architecture</h2>

<details>
<summary>Click here</summary>

Índice is a single-page application that talks to a JSON API. In the reference environment everything runs on the developer's machine: the API, PostgreSQL, MongoDB and Ollama are Docker Compose containers, and the frontend runs on the Vite dev server. There is no published environment yet; when there is one, a reverse proxy will replace the Vite proxy in front of the API and the built SPA.

### System overview

```mermaid
flowchart LR
    subgraph Client["Client"]
        Browser["Vue 3 SPA<br/>Vite · Pinia · Vue Router<br/>localhost:5173"]
    end

    subgraph Edge["Entry point"]
        Proxy["Vite dev proxy<br/>/api/* → strips /api"]
    end

    subgraph Backend["Backend · Django 5.2 API · :8000"]
        Views["Views<br/>plain JsonResponse endpoints"]
        Services["Services<br/>business rules"]
        Models["Models · ORM"]
        Classifier["Local text classifier<br/>TF-IDF + PyTorch"]
        Admin["Django admin<br/>(role ADMIN only)"]
        Views --> Services --> Models
        Services --> Classifier
        Admin --> Models
    end

    subgraph Data["Data layer"]
        PG[("PostgreSQL 17<br/>relational data, audit trail,<br/>full-text search index")]
        Mongo[("MongoDB 8.2<br/>temp_uploads · document_vectors")]
        Files[/"File storage (volumes)<br/>tmp_uploads/ · media/"/]
    end

    subgraph External["LLM"]
        Ollama["Ollama · llama3.2:1b<br/>search summaries on request"]
    end

    Browser -- "HTTP · JSON · session cookie" --> Proxy
    Proxy --> Views
    Models --> PG
    Services -- "pymongo" --> Mongo
    Services -- "read / write files" --> Files
    Services --> Ollama
```

### Architectural decisions

| Decision | Reason |
|---|---|
| **Layered backend** (views → services → models) | Keeps HTTP, business rules and persistence apart, so each can be tested and changed independently. |
| **Hybrid storage** (PostgreSQL + MongoDB) | PostgreSQL holds relational data, the audit trail and the search index. MongoDB holds transient and schema-flexible data (uploads awaiting registration, vectors). |
| **PostgreSQL full-text search** | Avoids an extra search service. Portuguese stemming and GIN indexes are enough for the current volume. |
| **Local classifier and local LLM** | Document content never leaves the infrastructure, which supports RNF3 (AI privacy and data isolation) and LGPD. |
| **Session + CSRF instead of tokens** | `HttpOnly` cookies keep credentials out of JavaScript. The proxy gives the browser a single origin. |
| **Audit in the same transaction** | A sensitive action cannot succeed without its audit entry (RNF5). |
| **Append-only audit table enforced by trigger** | Immutability does not depend on application code. |
| **Files outside the database** | Bytes live in volumes, with SHA-256 and path stored in `file`. |

### Registration flow (ingestion pipeline)

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser (Vue SPA)
    participant A as Django API
    participant FS as File storage
    participant M as MongoDB
    participant C as Local classifier
    participant DB as PostgreSQL

    B->>A: POST /documents/upload (multipart)
    A->>A: validate type and size, SHA-256, duplicate check
    A->>FS: write tmp_uploads/<temp_file_id>.<ext>
    A->>A: extract and normalize text
    A->>M: temp_uploads.insert (metadata, extracted text)
    A->>DB: audit_log DOC_UPLOAD_SUCCESS
    A-->>B: 201 temp_file_id
    B->>A: POST /documents/<temp_file_id>/suggestions
    A->>M: read extracted text
    A->>C: TF-IDF of the text + prediction
    C-->>A: discipline, document type, area (label + confidence)
    A->>M: save suggestion · audit_log AI_CLASSIFICATION
    A-->>B: 200 suggestion (form pre-filled)
    B->>A: POST /documents (metadata + temp_file_id)
    A->>DB: document + revision v1 (PENDING) + file rows (one transaction)
    A->>FS: move file to media/<code>/v1/
    A->>M: temp_uploads.delete
    A->>DB: document_content (text, tags, tsvector) · audit_log
    A-->>B: 201 document
```

### Sign-in flow

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser (Vue SPA)
    participant P as Vite proxy
    participant A as Django API
    participant DB as PostgreSQL

    B->>P: GET /api/auth/csrf
    P->>A: GET /auth/csrf
    A-->>B: 204 · Set-Cookie csrftoken
    B->>P: POST /api/auth/login (X-CSRFToken)
    P->>A: POST /auth/login
    A->>DB: load user, check PBKDF2 hash and active flag
    alt invalid, inactive or anonymized
        A-->>B: 401 InvalidCredentials
    else valid
        A->>DB: create session + audit_log LOGIN
        A-->>B: 200 user · Set-Cookie sessionid (HttpOnly)
    end
    B->>B: store profile in Pinia, apply route guards
```

### Backend module map

```mermaid
flowchart TB
    subgraph Routes["api6/urls.py"]
        R1["/auth/* · /users/me/*"]
        R2["/documents/* · /files/*"]
        R3["/manager/*"]
        R4["/legal-documents/* · /projects/ · /areas/ · /disciplines/"]
    end
    subgraph ViewsLayer["core/views"]
        V1["user_view · auth_view"]
        V2["documents_view · upload_view · file_view · document_ai_view"]
        V3["revision_review_view · access_request_view · manager_activity_view"]
        V4["legal_consent_view · catalog_view"]
    end
    subgraph ServicesLayer["core/services"]
        S1["auth · user_anonymization · legal_consent"]
        S2["document_text · document_ai · document_creation · file"]
        S3["documents · document_search · document_index · document_archive"]
        S4["revision_review · access_request · manager_activity · audit"]
    end
    subgraph ModelsLayer["core/models · core/mongo"]
        M1["PostgreSQL: organization · catalog · document · revision · access"]
        M2["PostgreSQL: legal · audit · search<br/>MongoDB: temp_uploads · document_vectors"]
        ML["classifier/ + classifier_artifacts/"]
    end
    R1 --> V1 --> S1
    R2 --> V2 --> S2
    R3 --> V3 --> S4
    R4 --> V4 --> S1
    V2 --> S3
    S1 --> M2
    S2 --> M1
    S2 --> ML
    S3 --> M1
    S3 --> M2
    S4 --> M1
    S4 --> M2
```

### How the architecture meets the non-functional requirements

| Requirement | How it is addressed |
|---|---|
| RNF1 – Search performance | GIN index on `search_vector`, trigram indexes on title and code, connection pool. |
| RNF2 – Asynchronous ingestion | **Partially met.** Every step runs synchronously today. The activity feed already reserves a `PROCESSING` state for a future asynchronous pipeline. |
| RNF3 – AI privacy | Classifier and LLM run locally; no document content is sent to third parties. |
| RNF4 – Intranet security and need-to-know | Session auth, RBAC, confidentiality levels, access requests, access groups, localhost-only ports. |
| RNF5 – Immutable audit and compliance | Append-only `audit_log` enforced by trigger, written in the same transaction, LGPD consent and anonymization. |
| RNF6 – Integrity and revision feedback | SHA-256 per file, duplicate check, revision status (`PENDING`, `APPROVED`, `REJECTED`, `OBSOLETE`) shown to the user. |

Further reading: the repository folder `docs/architecture/` holds the Mermaid sources and SVG exports of these diagrams.

</details>
<h2>Installation and Execution Guide</h2>

<details>
<summary>Click here</summary>

The backend, PostgreSQL, MongoDB and Ollama run in Docker. The frontend runs directly with Node.js.

### Prerequisites

| Tool | Version | Notes |
|---|---|---|
| [Git](https://git-scm.com/downloads) | any recent | |
| [Docker Desktop](https://www.docker.com/products/docker-desktop/) | 4.30+ | On Windows, use the WSL2 backend. |
| [Node.js](https://nodejs.org/) | 20.19+ | Node 22 LTS recommended. npm 10+ is bundled. |

Minimum hardware: dual-core CPU and 2 GB of RAM for the frontend. The backend stack (two databases, the API and the Ollama model) needs more memory, so 8 GB or more is recommended. The first start downloads the Ollama model, which takes a few minutes.

### 1. Clone the repositories

```bash
git clone https://github.com/Pragma-Co/backend-indice.git
git clone https://github.com/Pragma-Co/frontend-indice.git
```

### 2. Backend

```bash
cd backend-indice
```

**Generate the `.env` file.** The script fills every `<...>` placeholder of `.env.example` with a random value and writes a `CREDENTIALS.txt` with the generated credentials:

```bash
# Linux/macOS
docker run --rm --user "$(id -u):$(id -g)" -v "$(pwd):/app" -w /app python:3.12-slim python scripts/setup_env.py

# Windows (PowerShell)
docker run --rm -v "${PWD}:/app" -w /app python:3.12-slim python scripts/setup_env.py
```

If a `.env` already exists the script refuses to overwrite it. Delete it first, or add `--force` to regenerate everything (see Troubleshooting).

**Point the API to the Ollama container.** The script does not set this value, so open `.env` and change it:

```
OLLAMA_BASE_URL=http://ollama:11434
```

**Start the stack:**

```bash
docker compose up --build
```

This starts `postgres`, `mongodb`, `ollama`, an `ollama-pull` job that downloads the model (`OLLAMA_MODEL`) on the first run, and `api`. The API container applies the migrations and creates the default admin user automatically.

**Verify:** open <http://localhost:8000/health/>. It should report both databases as connected.

**Load demo data (optional, recommended):**

```bash
docker compose exec api python manage.py seed
```

The seed creates a fictional aerostructures dataset with users, areas, projects, catalogs, documents and legal terms. It is idempotent, so it is safe to run again.

### 3. Frontend

In another terminal:

```bash
cd frontend-indice
```

**Create the `.env` file:**

```bash
# Linux/macOS
cp .env.example .env

# Windows (PowerShell)
Copy-Item .env.example .env
```

Make sure `VITE_API_PORT=8000` matches the backend port (`API_PORT`). This value is read only at startup.

**Install and run:**

```bash
npm install
npm run dev
```

### 4. Accessing Índice

| URL | What |
|---|---|
| <http://localhost:5173/> | Application |
| <http://localhost:5173/api/health/> | Backend health, through the Vite proxy |
| <http://localhost:8000/admin/> | Django admin, using `DJANGO_SUPERUSER_USERNAME` and `DJANGO_SUPERUSER_PASSWORD` from `.env` |

**Signing in to the application.** Use an email and the password defined by `SEED_PASSWORD` in `.env`. All seeded users share the same password. Some examples:

| Email | Role | Profile |
|---|---|---|
| `marina.duarte@akaer.local` | `ADMIN` | Technical manager |
| `thiago.serpa@akaer.local` | `AUDITOR` | Technical manager |
| `caio.bertoni@akaer.local` | `AUTHOR` | Collaborator |
| `samuel.rocha@akaer.local` | `VIEWER` | Collaborator |

### Default ports

| Service | Host port | Variable |
|---|---|---|
| Frontend (Vite) | 5173 | `--port` flag |
| API | 8000 | `API_PORT` |
| PostgreSQL | 5433 | `POSTGRES_PORT` |
| MongoDB | 27018 | `MONGO_PORT` |
| Ollama | 11434 | `OLLAMA_PORT` |

All ports are bound to `127.0.0.1` only. Inside the Docker network the databases use their standard ports.

### Useful commands

```bash
# Backend
docker compose up -d                                        # start in the background
docker compose down                                         # stop (data is kept in volumes)
docker compose down -v                                      # stop and delete all data
docker compose exec api python manage.py test               # backend tests
docker compose exec api python manage.py index_documents    # rebuild the search index

# Frontend
npm test            # Vitest, single run
npm run test:watch  # Vitest in watch mode
npm run lint        # ESLint
npm run format      # Prettier
npm run build       # production bundle into dist/
```

### Troubleshooting

| Problem | Fix |
|---|---|
| API requests fail from the frontend | The backend is not running, or `VITE_API_PORT` does not match `API_PORT`. Fix it and restart `npm run dev`. |
| `Port ... is already in use` | Change the port in `.env` (backend) or run `npm run dev -- --port 5174` (frontend). |
| `npm install` fails with engine errors | Node.js is too old. Use 20.19 or newer. |
| `.env already exists` when running the script | Delete the file, or re-run with `--force`. |
| Databases refuse the new password after regenerating `.env` | The volumes keep the old passwords. Run `docker compose down -v` (this **deletes all database data**) and start again. |
| MongoDB container does not start | Use the `mongo:8.2` image defined in `docker-compose.yml`; 8.0 fails on Linux kernel 6.19+. |
| Search summary returns a fallback text | Ollama is still downloading the model, or `OLLAMA_BASE_URL` is wrong. Check `docker compose logs ollama-pull`. |
| Changed `EXCLUDED_IDENTIFIER_HMAC_KEY` | Keep this key stable. Changing it makes existing blocked-identifier hashes unmatchable. |
| Reset everything | `docker compose down -v`, then `docker compose up --build`. |

> **LGPD:** never commit `.env` or `CREDENTIALS.txt`, and never load real personal data into the development environment. Save the generated credentials in a password manager and delete `CREDENTIALS.txt`.

</details>
<h2>Database Modeling</h2>

<details>
<summary>Click here</summary>

```mermaid
erDiagram
    area            ||--o{ app_user : "contains"
    app_user        |o--o| area : "manages"
    area            ||--o{ document_area : "classifies"
    document        ||--o{ document_area : "has"
    project         ||--o{ project_discipline : "has"
    discipline      ||--o{ project_discipline : "has"
    project         ||--o{ document : "groups"
    discipline      ||--o{ document : "classifies"
    document_type   ||--o{ document : "types"
    app_user        ||--o{ document : "is responsible for"
    document        ||--o{ document_tag : "has"
    tag             ||--o{ document_tag : "has"
    document        ||--|{ revision : "evolves through"
    app_user        ||--o{ revision : "authors"
    app_user        |o--o{ revision : "audits"
    revision        ||--|{ file : "stores"
    document        ||--o{ document_access : "is opened by"
    app_user        ||--o{ document_access : "holds"
    app_user        |o--o{ document_access : "approves"
    app_user        |o--o{ audit_log : "generates"
 
    area {
        bigint id PK
        varchar(10) acronym UK "NOT NULL"
        varchar(120) name UK "NOT NULL"
        bigint manager_id FK "NULL UK, ON DELETE SET NULL"
        boolean active "NOT NULL DEFAULT true"
        timestamptz created_at "NOT NULL DEFAULT now()"
    }
 
    app_user {
        bigint id PK
        varchar(254) email UK "NOT NULL - login"
        varchar(128) password_hash "NOT NULL"
        varchar(150) name "NOT NULL"
        varchar(20) role "NOT NULL, AUTHOR|VIEWER|AUDITOR|ADMIN"
        bigint area_id FK "NOT NULL, ON DELETE RESTRICT"
        timestamptz terms_accepted_at "NULL"
        boolean active "NOT NULL DEFAULT true"
        timestamptz created_at "NOT NULL DEFAULT now()"
    }
 
    project {
        bigint id PK
        varchar(20) code UK "NOT NULL"
        varchar(150) name "NOT NULL"
        boolean active "NOT NULL DEFAULT true"
        timestamptz created_at "NOT NULL DEFAULT now()"
    }
 
    discipline {
        bigint id PK
        varchar(10) code UK "NOT NULL"
        varchar(120) name UK "NOT NULL"
        boolean active "NOT NULL DEFAULT true"
    }
 
    document_type {
        bigint id PK
        varchar(10) code UK "NOT NULL"
        varchar(100) name UK "NOT NULL"
        boolean active "NOT NULL DEFAULT true"
    }
 
    project_discipline {
        bigint project_id PK "FK project, ON DELETE CASCADE"
        bigint discipline_id PK "FK discipline, ON DELETE RESTRICT"
    }
 
    document {
        bigint id PK
        varchar(60) code UK "NOT NULL"
        varchar(255) title "NOT NULL"
        varchar(500) description "NULL"
        bigint project_id FK "NOT NULL, ON DELETE RESTRICT"
        bigint discipline_id FK "NOT NULL, ON DELETE RESTRICT"
        varchar(12) confidentiality_level "NOT NULL, PUBLIC|CONFIDENTIAL|SECRET"
        bigint document_type_id FK "NOT NULL, ON DELETE RESTRICT"
        bigint responsible_id FK "NOT NULL, ON DELETE RESTRICT"
        timestamptz created_at "NOT NULL DEFAULT now()"
        timestamptz updated_at "NOT NULL DEFAULT now()"
    }
 
    document_area {
        bigint document_id PK "FK document, ON DELETE CASCADE"
        bigint area_id PK "FK area, ON DELETE RESTRICT"
    }
 
    tag {
        bigint id PK
        varchar(60) name UK "NOT NULL - unico normalizado"
        timestamptz created_at "NOT NULL DEFAULT now()"
    }
 
    document_tag {
        bigint document_id PK "FK document, ON DELETE CASCADE"
        bigint tag_id PK "FK tag, ON DELETE CASCADE"
    }
 
    revision {
        bigint id PK
        bigint document_id FK "NOT NULL, ON DELETE CASCADE"
        smallint version "NOT NULL, UK com document_id - sequencial de 1"
        varchar(10) status "NOT NULL, PENDING|APPROVED|REJECTED|OBSOLETE"
        date issue_date "NULL"
        varchar(255) change_description "NULL"
        bigint author_id FK "NOT NULL, ON DELETE RESTRICT"
        bigint auditor_id FK "NULL, ON DELETE RESTRICT"
        text auditor_comment "NULL"
        timestamptz audited_at "NULL"
        timestamptz created_at "NOT NULL DEFAULT now()"
    }
 
    file {
        bigint id PK
        bigint revision_id FK "NOT NULL, ON DELETE CASCADE"
        varchar(255) original_name "NOT NULL"
        varchar(5) extension "NOT NULL"
        varchar(127) mime_type "NOT NULL"
        bigint size_bytes "NOT NULL, CHECK 0 a 104857600"
        char(64) sha256 "NOT NULL, UK com revision_id"
        varchar(500) storage_path UK "NOT NULL"
        timestamptz uploaded_at "NOT NULL DEFAULT now()"
    }
 
    document_access {
        bigint id PK
        bigint document_id FK "NOT NULL, ON DELETE CASCADE"
        bigint user_id FK "NOT NULL UK com document_id, ON DELETE CASCADE"
        varchar(10) status "NOT NULL, PENDING|APPROVED|REJECTED"
        text justification "NULL"
        timestamptz requested_at "NULL - vazio na concessao direta"
        bigint approver_id FK "NULL, ON DELETE RESTRICT"
        timestamptz decided_at "NULL"
    }
 
    audit_log {
        bigint id PK
        timestamptz occurred_at "NOT NULL DEFAULT now()"
        bigint user_id FK "NULL, ON DELETE SET NULL"
        varchar(10) action "NOT NULL, CREATE|READ|UPDATE|DELETE|LOGIN"
        varchar(40) entity "NOT NULL - nome da tabela, sem FK"
        bigint entity_id "NULL"
        jsonb record "NULL - registro inteiro; vazio em READ"
        inet ip_address "NULL"
    }
```

</details>

</body></html>

<!--EndFragment-->
</body>
</html>