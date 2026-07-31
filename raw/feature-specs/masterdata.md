# Feature: Master Data

## 1. Overview

Read-only reference data stored in a separate `master_data` database. Covers Indonesian administrative regions (sourced from BPS) and occupation types.

Hierarchy:
```
Province → Regency → District → Village
```

---

## 2. Database

Separate PostgreSQL database (`master_data`) with 5 tables:

| Table | Rows | Description |
|-------|------|-------------|
| `occupations` | — | Occupation types |
| `provinsi` | 38 | Indonesian provinces |
| `kabupaten` | 515 | Regencies (`type=1`) and cities (`type=2`) |
| `kecamatan` | 7,290 | Districts |
| `kelurahan` | 84,309 | Villages (`type=1`) and rural villages (`type=2`) |

Schema: `internal/db/masterdata/schema/schema.sql`  
Data is imported manually by ops — not via golang-migrate.

Connection is configured via `master_data_db` in `config.json`. If `host` is empty, the feature is inactive and no routes are registered.

---

## 3. Endpoints

All endpoints are **public** and require the `X-Api-Key` header.

### GET /api/v1/master-data/occupations

List all occupations ordered by name.

**Response:**
```json
{
  "message": "ok",
  "data": [
    { "id": 1, "name": "Software Engineer" }
  ]
}
```

---

### GET /api/v1/master-data/provinces

List all provinces ordered by name.

**Response:**
```json
{
  "message": "ok",
  "data": [
    { "id": 11, "code": "31", "name": "DKI JAKARTA" }
  ]
}
```

---

### GET /api/v1/master-data/regencies

List regencies/cities. Both optional filters can be combined.

**Query params:**

| Param | Type | Description |
|-------|------|-------------|
| `province_id` | integer | Filter by province |
| `type` | integer | `1` = kabupaten, `2` = kota |

**Response:**
```json
{
  "message": "ok",
  "data": [
    { "id": 153, "province_id": 11, "code": "3171", "name": "KOTA JAKARTA SELATAN", "type": 2 }
  ]
}
```

---

### GET /api/v1/master-data/districts

List districts by regency. `regency_id` is required.

**Query params:**

| Param | Type | Description |
|-------|------|-------------|
| `regency_id` | integer | **Required** |

**Response:**
```json
{
  "message": "ok",
  "data": [
    { "id": 2100, "regency_id": 153, "code": "3171010", "name": "TEBET" }
  ]
}
```

---

### GET /api/v1/master-data/villages

List villages/rural villages by district. `district_id` is required.

**Query params:**

| Param | Type | Description |
|-------|------|-------------|
| `district_id` | integer | **Required** |

**Response:**
```json
{
  "message": "ok",
  "data": [
    { "id": 30100, "district_id": 2100, "code": "3171010001", "name": "TEBET BARAT", "type": 1 }
  ]
}
```

---

## 4. Configuration

Add to `config.json` (see `config.json.example`):
```json
{
  "master_data_db": {
    "host": "localhost",
    "port": "5432",
    "user": "postgres",
    "password": "postgres",
    "name": "master_data",
    "ssl_mode": "disable"
  }
}
```

---

## 5. Database Setup

```bash
# Create database
createdb master_data

# Apply schema
psql master_data < internal/db/masterdata/schema/schema.sql

# Import BPS region data (convert MySQL dump to PostgreSQL first, or use pgloader)
```

---

## 6. Architecture

```
internal/domain/masterdata/entity.go                  Province, Regency, District, Village, Occupation
internal/usecase/masterdata/usecase.go                 UseCase struct, repository interface, Builder
internal/usecase/masterdata/list_*.go                  One file per method
internal/repository/masterdata/repository.go           Implements repository interface, maps sqlc rows → domain
internal/repository/masterdata/builder.go              NewBuilder(masterPool)
internal/delivery/http/masterdata/usecase.go           HTTP consumer interface
internal/delivery/http/masterdata/handler.go           5 handler methods
internal/db/masterdata/schema/schema.sql               PostgreSQL DDL
internal/db/masterdata/queries/masterdata.sql          sqlc source queries
internal/db/masterdata/                                sqlc-generated Go (do not edit)
```

The `master_data_db.host` config key gates activation — if empty, `ConnectMasterDatabase` is skipped and the route group is not registered (graceful degradation).
