# Feature: Class Management

## 1. Overview

A **Class** represents a program or course offered by Komunitas Terang Jakarta (e.g., "Leadership Development Program 2025", "Bible Study A"). Classes are the top-level containers — they hold one or more Sessions.

Classes are managed exclusively by admins. Users can browse them publicly.

---

## 2. Data Model

| Column | Type | Notes |
|--------|------|-------|
| `id` | BIGSERIAL | Primary key |
| `title` | VARCHAR(200) | Required |
| `description` | TEXT | Optional |
| `category` | VARCHAR(100) | Optional free-text tag |
| `cover_image_id` | BIGINT | FK → images.id; optional; resolved to signed/public URL at request time |
| `cover_image_url` | TEXT | Fallback URL when `cover_image_id` is not set; optional |
| `payment_tnc` | TEXT | Kalimat syarat & ketentuan pembayaran; optional; ditampilkan di frontend sebelum user checkout |
| `status` | ENUM | `DRAFT`, `PUBLISHED`, `ARCHIVED` |
| `created_at` | TIMESTAMPTZ | Auto-set |
| `created_by` | VARCHAR(100) | User ID of creator (from JWT context) |
| `updated_at` | TIMESTAMPTZ | Auto-updated |
| `updated_by` | VARCHAR(100) | User ID of last updater |
| `deleted_at` | TIMESTAMPTZ | NULL = active; soft delete |

> **Cover image resolution:** When `cover_image_id` is set, the `cover_image_url` in the response is resolved at request time via the image service (presigned URL for private images, permanent public URL for public images). If `cover_image_id` is NULL, `cover_image_url` falls back to the stored raw URL. This means the URL in GET responses is always fresh.

---

## 3. Status Machine

```
DRAFT ──────→ PUBLISHED ──────→ ARCHIVED
  └──────────────────────────→ ARCHIVED
```

- Classes are created as `DRAFT` by default
- Only admins can transition status
- A `PUBLISHED` class **cannot be deleted** if it has active (non-soft-deleted) sessions
- `ARCHIVED` classes are read-only

---

## 4. Endpoints

### Create Class
**`POST /api/v1/classes`** — Auth: Bearer (ADMIN)

```json
// Request
{
  "title": "Leadership Development Program 2025",
  "description": "Program pengembangan kepemimpinan...",
  "category": "Leadership",
  "cover_image_id": 1,
  "cover_image_url": "https://example.com/cover.jpg",
  "payment_tnc": "Pembayaran bersifat final dan tidak dapat dikembalikan. Harap transfer sesuai nominal yang tertera."
}

// Response 201
{
  "message": "Class created",
  "data": { "id": 1, "title": "...", "status": "DRAFT", ... }
}
```

### List Classes
**`GET /api/v1/classes`** — Auth: None (public)

Query params:
- `status` — filter by status (e.g., `?status=PUBLISHED`)
- `category` — filter by category (case-insensitive LIKE)
- `page`, `limit` — pagination (default: page=1, limit=20)

```json
// Response 200
{
  "message": "OK",
  "data": {
    "items": [ { "id": 1, "title": "...", "status": "PUBLISHED", ... } ],
    "total": 10,
    "page": 1,
    "limit": 20
  }
}
```

### Get Class
**`GET /api/v1/classes/:id`** — Auth: None (public)

Returns class detail. `DRAFT` classes are visible to admins only (middleware checks role if token provided).

### Update Class
**`PUT /api/v1/classes/:id`** — Auth: Bearer (ADMIN)

All fields are optional in the request body; only provided fields are updated.

```json
{
  "title": "Updated Title",
  "status": "PUBLISHED"
}
```

Returns 404 if class not found or soft-deleted. Returns 422 if status transition is invalid.

### Delete Class
**`DELETE /api/v1/classes/:id`** — Auth: Bearer (ADMIN)

Soft deletes by setting `deleted_at = NOW()`. Returns 409 if the class is `PUBLISHED` and has active sessions.

---

## 5. Validation Rules

| Field | Rule |
|-------|------|
| `title` | Required on create; max 200 chars |
| `description` | Optional; max 5000 chars |
| `category` | Optional; max 100 chars |
| `cover_image_id` | Optional; must be a valid image ID owned by an uploaded image |
| `cover_image_url` | Optional; fallback URL when `cover_image_id` is not set |
| `payment_tnc` | Optional; plain text; no length limit enforced in DB |
| `status` | Must be valid enum value; transitions validated by usecase |

---

## 6. Error Cases

| Status | Error | Trigger |
|--------|-------|---------|
| 400 | `validation_error` | Missing title or invalid fields |
| 403 | `forbidden` | Non-admin attempts to create/update/delete |
| 404 | `not_found` | Class ID does not exist or is deleted |
| 409 | `has_active_sessions` | Delete attempted on PUBLISHED class with active sessions |
| 422 | `invalid_status_transition` | Invalid status change (e.g., ARCHIVED → DRAFT) |

---

## 7. Acceptance Criteria

- [ ] Admin can create a class; default status is `DRAFT`
- [ ] Public list only shows `PUBLISHED` classes by default (when no auth token provided)
- [ ] Admin list shows all statuses including `DRAFT`
- [ ] Admin can update class title, description, category, cover image, payment_tnc, and status
- [ ] Status transition `PUBLISHED → DRAFT` is rejected (422)
- [ ] Deleting a `PUBLISHED` class with active sessions returns 409
- [ ] Soft-deleted classes do not appear in list or GET by ID
- [ ] `created_by` and `updated_by` are set from JWT user_id
