# Cleardex — Technical Architecture Walkthrough

Cleardex is structured as a **Layered Modular Monolith** on FastAPI paired with a Next.js App Router client and Supabase infrastructure (PostgreSQL with Row-Level Security, Supabase Auth asymmetric JWTs, and a private object storage bucket).

---

## 1. Backend Layer Boundaries (`backend/app/`)

```
HTTP Request
   │
   ▼
Routers (routers/*.py)          ── HTTP verbs, status codes, Pydantic v2 DTOs only
   │
   ▼
Dependencies (dependencies/)    ── Auth JWT verification + Free/Pro quota gates
   │
   ▼
Services (services/*.py)        ── FSM invariants, storage signing, ZIP, billing, email
   │
   ▼
ORM / Database (models/, core/) ── SQLAlchemy 2.0 asyncpg -> Supabase PostgreSQL
```

| Layer | Responsibility | Strict Boundary |
| --- | --- | --- |
| `routers/` | Request parsing, Pydantic v2 validation, response serialization | Zero SQL queries, zero FSM conditionals |
| `dependencies/auth.py` | Verifies Supabase Auth JWTs (`ES256`/`RS256` JWKS or `HS256`), lazy-provisions `profiles` | Rejects missing/invalid tokens with `401` |
| `dependencies/quotas.py` | Enforces Free plan limits (`2` non-archived portals, `100 MB` storage, ZIP lock) | Emits `403` with machine-readable codes (`PLAN_LIMIT_PORTALS`, `PRO_REQUIRED`) |
| `services/` | Pure business logic across 6 single-responsibility modules | Owns transactions, FSM state transitions, external SDK/REST integrations |

---

## 2. Presigned Storage & Security Flow

Raw Supabase Storage bucket paths (`{owner_id}/{portal_id}/{item_id}/{uuid}_{filename}`) are stored strictly server-side and are never returned to client or owner APIs:

1. **Client Upload Authorization (`POST /api/public/portal/{token}/items/{id}/upload-url`)**:
   - Verifies the portal `access_token` (`secrets.token_urlsafe(32)`, 256 bits of entropy) and rejects archived portals or already `approved` items.
   - Sanitizes filename (strips traversal segments), validates normalized extension against `checklist_items.allowed_extensions`, enforces the `15 MB` single-file cap (`413 FILE_TOO_LARGE`), and checks the owner's remaining storage quota (`100 MB` Free / `10 GB` Pro).
   - Requests a single-use presigned upload URL from Supabase Storage (`POST /storage/v1/object/upload/sign/client-uploads/{path}`).
2. **Direct-to-Bucket Binary Transfer**:
   - Browser uploads the file directly via `HTTP PUT` to the signed Supabase Storage URL without proxying large binary payloads through the FastAPI server.
3. **Server-Side Confirmation (`POST .../confirm`)**:
   - Confirms the `storage_path` belongs to the scoped `{owner_id}/{portal_id}/{item_id}/` prefix.
   - Executes a `HEAD` verification against Supabase Storage to check object existence and actual stored byte size before incrementing `profiles.storage_used_bytes` and transitioning the item into `pending_review`.
   - Reclaims storage from any superseded rejected/unreviewed submissions for that item.
4. **Owner Previews (`GET /api/portals/{id}`)**:
   - Generates short-lived (`300s`) signed download/preview URLs per active file submission via `POST /storage/v1/object/sign/client-uploads/{path}`.

---

## 3. Checklist Finite State Machine (`review_service.py`)

Every checklist item is governed by explicit allowed transitions:

| Action | Allowed Source States | Target State | Side Effects |
| --- | --- | --- | --- |
| Client file confirm / text save | `missing`, `rejected`, `pending_review` | `pending_review` | Clears `rejection_note`; rejects `approved` items with `409 Conflict` |
| Owner Approve | `pending_review` | `approved` | Auto-transitions `portals.status` to `completed` only when 100% of items are `approved` |
| Owner Reject | `pending_review` | `rejected` | Requires non-empty `rejection_note` (`422 EMPTY_REJECTION_NOTE` otherwise) |

---

## 4. In-Memory Streaming ZIP Export (`zip_service.py`)

When a Pro owner triggers `GET /api/portals/{id}/export-zip`:

1. `require_pro_for_zip` verifies `profile.plan == 'pro'` (returning `403 PRO_REQUIRED` on Free).
2. `zip_service.build_approved_zip` filters exclusively to `approved` checklist items ordered by `position`.
3. Each approved file is downloaded from the private bucket and written into an in-memory `io.BytesIO` `ZipFile` using deterministic naming:
   ```
   {position:02d}_{SanitizedClientName}_{SanitizedItemLabel}.{ext}
   ```
4. Approved `text` items are compiled into `responses.txt` inside the archive.
5. FastAPI streams the buffer in 64 KB chunks via `StreamingResponse(..., media_type="application/zip")` with `Content-Disposition: attachment` and `Cache-Control: no-store`.

---

## 5. Billing Webhooks & Transactional Email

- **Lemon Squeezy (`POST /api/webhooks/billing`)**: Verifies the raw request body against `X-Signature` using `hmac.compare_digest` + HMAC SHA-256 (`LEMON_SQUEEZY_WEBHOOK_SECRET`), then maps `subscription_created` / `subscription_updated` / `subscription_expired` / `subscription_cancelled` lifecycle events to `profiles.plan` (`free` vs `pro`).
- **NotificationService (`notification_service.py`)**: Wraps Resend's `/emails` REST API with structured console logging fallback when `RESEND_API_KEY` is unset in local development.
