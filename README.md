# Cleardex — Client Onboarding & File Collection Portal

> **Structured client document checklists, passwordless magic-link uploads, Finite State Machine (FSM) review approvals, freemium SaaS quota enforcement, and one-click organized ZIP exports.**

![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-16_App_Router-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-RLS-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-Auth_%26_Private_Storage-3ECF8E?style=flat-square&logo=supabase&logoColor=white)
![Lemon Squeezy](https://img.shields.io/badge/Billing-Lemon_Squeezy_HMAC-7047EB?style=flat-square)

---

## Overview

Agencies, accountants, and independent consultants lose hours chasing W-9s, bank statements, brand assets, and tax records across email threads and shared drives. **Cleardex** replaces ad-hoc file collection with an auditable checklist portal:

1. **Define a structured dossier** — mix file uploads (with strict allowed-extension rules and `15 MB` limits) and text responses.
2. **Share a high-entropy magic link** — clients upload via drag-and-drop and auto-saving forms at `/p/[access_token]` without creating an account.
3. **Review with deterministic state transitions** — approve files or reject with mandatory feedback notes; once `100%` of items are approved, the portal completes automatically.
4. **Export archive-ready deliverables** — Pro workspaces stream an in-memory ZIP where approved files are normalized (`01_{ClientName}_{ItemLabel}.{ext}`) alongside `responses.txt`.

> **Note:** This public repository showcases Cleardex's system architecture, database design, security controls, and live UI captures. Proprietary application source code is maintained privately in `yassersyc/cleardex-private`.

---

## Product Tour

### Landing & Pricing

| Hero & Workflow | Free vs Pro Pricing & Legal Footer |
| :---: | :---: |
| ![Landing](docs/screenshots/01-landing.png) | ![Pricing and Legal](docs/screenshots/02-pricing-and-legal.png) |

### Owner Dashboard & Checklist Review

Live workspace showing server-enforced Free plan quotas (`2 / 2` non-archived portals, `3.3 MB / 100 MB` private storage), progress tracking, signed preview downloads, Approve/Reject actions, and Pro ZIP gating:

![Owner Dashboard](docs/screenshots/03-dashboard.png)

![Portal Review](docs/screenshots/04-portal-review.png)

### Client Magic-Link Portal (`/p/[access_token]`)

Unauthenticated client experience strictly scoped to a single portal token, surfacing global & per-item red rejection banners, validated drag-and-drop uploads, and debounced auto-saving text fields:

![Client Portal](docs/screenshots/05-client-portal.png)

---

## System Architecture

Cleardex is engineered as a **Layered Modular Monolith** with strict separation between HTTP routing/serialization, FastAPI dependency guards, and domain services.

```mermaid
flowchart TB
    Owner["Workspace Owner Browser (Next.js App Router)"]
    Client["Client Browser (/p/access_token)"]

    subgraph API["FastAPI Layered Modular Monolith"]
        Routers["Routers (Pydantic v2 DTOs & HTTP endpoints)"]
        Deps["Dependencies (auth.py JWT + quotas.py Free/Pro)"]
        Services["Services (portal, review FSM, storage, zip, billing, notify)"]
        Routers --> Deps --> Services
    end

    subgraph Infra["Supabase & External Services"]
        PG["Supabase PostgreSQL (SQLAlchemy Async + RLS)"]
        Auth["Supabase Auth (ES256 JWKS / HS256)"]
        Bucket["Private Storage Bucket (client-uploads)"]
        Resend["Resend Email API (with console dev fallback)"]
        Billing["Lemon Squeezy Webhooks (HMAC SHA-256)"]
    end

    Owner -->|Bearer JWT| Routers
    Client -->|Scoped Magic Token| Routers
    Client -->|Direct PUT to Presigned Upload URL| Bucket

    Deps -->|Verify JWT| Auth
    Services -->|Async Queries| PG
    Services -->|Sign Upload/Preview URLs & HEAD Verify| Bucket
    Services -->|Send Reminders| Resend
    Billing -->|POST /api/webhooks/billing| Routers
```

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for a detailed walkthrough of the presigned upload lifecycle, storage accounting, and streaming ZIP assembly.

---

## Checklist Finite State Machine (FSM)

All state transitions are enforced centrally in `review_service.py` inside database transactions rather than trusting client-side flags:

```mermaid
stateDiagram-v2
    [*] --> missing: Portal item created
    missing --> pending_review: Client upload confirmed or text saved
    pending_review --> approved: Owner approves
    pending_review --> rejected: Owner rejects (requires non-empty rejection_note)
    rejected --> pending_review: Client re-uploads or updates text (clears rejection_note)
    approved --> [*]: Locked (portal becomes completed when 100% items approved)
```

- **Rejection Guard**: Owner rejections without a non-empty `rejection_note` fail with `422 EMPTY_REJECTION_NOTE`.
- **Approval Lock**: Once an item reaches `approved`, subsequent client upload requests are rejected with `409 INVALID_STATE_TRANSITION`.
- **Portal Auto-Completion**: `portals.status` transitions to `completed` **only** when every checklist item in the portal reaches `approved`.

---

## Relational Database Schema & RLS

Four normalized PostgreSQL tables enforced with **Row-Level Security (RLS)** policies so authenticated owners can access only resources rooted in their `auth.uid()`:

| Table | Key Columns | Integrity & Security Role |
| --- | --- | --- |
| `profiles` | `id` (PK -> `auth.users`), `email`, `business_name`, `plan`, `subscription_id`, `storage_used_bytes` | Auto-provisioned on signup via Postgres trigger; protects `plan` & quota columns from client tampering |
| `portals` | `id`, `owner_id` (FK -> `profiles`), `client_name`, `client_email`, `title`, `access_token` (unique), `status`, `due_date`, `last_reminded_at` | Scopes client access via indexed `access_token`; tracks `active` / `completed` / `archived` |
| `checklist_items` | `id`, `portal_id` (FK cascade), `position`, `label`, `instructions`, `item_type`, `allowed_extensions` (`text[]`), `status`, `rejection_note` | Stores ordered requirements and enforces `missing` / `pending_review` / `approved` / `rejected` |
| `submissions` | `id`, `item_id` (FK cascade), `storage_path`, `original_filename`, `file_size_bytes`, `text_value`, `submitted_at` | Internal `storage_path` is never serialized in API responses; cascades cleanly on portal deletion |

---

## Security & SaaS Engineering Highlights

- **Capability-Based Magic Links**: Portals issue `secrets.token_urlsafe(32)` tokens (256 bits of entropy) strictly scoped to a single portal's checklist items—clients never require accounts, and cross-portal queries are impossible.
- **Zero Public Bucket Exposure**: Uploads reside in a private Supabase Storage bucket (`client-uploads`). Clients upload via single-use presigned `PUT` URLs after extension + `15 MB` size checks, the backend verifies stored object existence/byte size via `HEAD`, and owners view files exclusively via short-lived (`300s`) signed URLs.
- **Dependency-Injected Freemium Quotas (`quotas.py`)**:
  - **Free Plan**: Max **2** non-archived portals (`403 {"code": "PLAN_LIMIT_PORTALS"}`), **100 MB** storage (`403 {"code": "PLAN_LIMIT_STORAGE"}`), ZIP export locked (`403 {"code": "PRO_REQUIRED"}`).
  - **Pro Plan**: Unlimited portals, **10 GB** storage, and streaming `io.BytesIO` ZIP export (`01_{ClientName}_{ItemLabel}.{ext}` + `responses.txt`).
- **Constant-Time Webhook Verification**: Lemon Squeezy billing events verify raw request bytes against `X-Signature` using `hmac.compare_digest` with HMAC SHA-256 before mutating `profiles.plan`.
