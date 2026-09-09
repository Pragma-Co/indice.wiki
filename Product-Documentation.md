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

<p>TODO.</p>

</details>


<h2>User Guide</h2>

<details>
<summary>Click here</summary>

<p>TODO</p>

</details>

<h2>Technical Manual</h2>

<details>
<summary>Click here</summary>

<p>TODO</p>

</details>

<h2>Architecture</h2>

<details>
<summary>Click here</summary>

<p>TODO</p>

</details>

<h2>Installation and Execution Guide</h2>

<details>
<summary>Click here</summary>

<p>TODO.</p>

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