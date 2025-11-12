# 📚 YaraDB API Reference

**Version:** 3.0.0  
**Base URL:** `http://localhost:8000`  
**Protocol:** REST (JSON)  
**Authentication:** None (currently)

---

## 📋 Table of Contents

- [Overview](#overview)
- [Base URL & Endpoints](#base-url--endpoints)
- [Rate Limiting](#rate-limiting)
- [Response Format](#response-format)
- [Error Codes](#error-codes)
- [Data Models](#data-models)
- [Endpoints](#endpoints)
  - [Health Check](#health-check)
  - [Create Document](#create-document)
  - [Get Document](#get-document)
  - [Find Documents](#find-documents)
  - [Update Document](#update-document)
  - [Archive Document](#archive-document)
  - [Batch Create](#batch-create)
  - [Combine Documents](#combine-documents)
- [Advanced Usage](#advanced-usage)
- [Code Examples](#code-examples)

---

## 🌐 Overview

YaraDB provides a RESTful HTTP API for managing JSON documents. All endpoints accept and return JSON data. The API is built with FastAPI and includes automatic interactive documentation.

### 🔗 Quick Links

- **Interactive Docs (Swagger UI):** http://localhost:8000/docs
- **Alternative Docs (ReDoc):** http://localhost:8000/redoc
- **OpenAPI Schema:** http://localhost:8000/openapi.json
- **Prometheus Metrics:** http://localhost:8000/metrics

---

## 🔗 Base URL & Endpoints

```
Production:  https://your-domain.com
Development: http://localhost:8000
Docker:      http://localhost:8000
```

### Available Endpoints

| Method | Endpoint | Description | Rate Limit |
|--------|----------|-------------|------------|
| `GET` | `/ping` | Health check | Unlimited |
| `GET` | `/docs` | Interactive API documentation | Unlimited |
| `GET` | `/redoc` | Alternative API documentation | Unlimited |
| `GET` | `/metrics` | Prometheus metrics | Unlimited |
| `POST` | `/document/create` | Create a new document | 10/min |
| `GET` | `/document/get/{doc_id}` | Retrieve document by UUID | 10/min |
| `POST` | `/document/find` | Query documents with filters | 10/min |
| `PUT` | `/document/update/{doc_id}` | Update existing document | 10/min |
| `PUT` | `/document/archive/{doc_id}` | Soft-delete document | 10/min |
| `POST` | `/document/batch/create` | Create multiple documents | 10/min |
| `POST` | `/document/combine` | Merge multiple documents | 10/min |

---

## ⏱️ Rate Limiting

All document endpoints are rate-limited to **10 requests per minute** per IP address.

### Rate Limit Headers

```http
X-RateLimit-Limit: 10
X-RateLimit-Remaining: 9
X-RateLimit-Reset: 1699876543
```

### Rate Limit Error Response

```json
{
  "error": "Rate limit exceeded: 10 per 1 minute"
}
```

**HTTP Status:** `429 Too Many Requests`

---

## 📦 Response Format

### Success Response

```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "name": "users",
  "body": {
    "username": "alice",
    "email": "alice@example.com"
  },
  "version": 1,
  "created_at": "2025-11-12T18:22:47.123456Z",
  "updated_at": "2025-11-12T18:22:47.123456Z",
  "archived": false,
  "body_hash": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"
}
```

### Error Response

```json
{
  "detail": "Document not found"
}
```

---

## ❌ Error Codes

| Status Code | Description | Common Causes |
|-------------|-------------|---------------|
| `200 OK` | Request successful | - |
| `400 Bad Request` | Invalid request data | Missing fields, invalid JSON, validation errors |
| `404 Not Found` | Resource not found | Document ID doesn't exist |
| `409 Conflict` | Version conflict | Document was modified (optimistic locking) |
| `422 Unprocessable Entity` | Validation error | Invalid UUID format, schema mismatch |
| `429 Too Many Requests` | Rate limit exceeded | Too many requests from same IP |
| `500 Internal Server Error` | Server error | Database error, unexpected exception |

---

## 📊 Data Models

### StandardDocument

Primary document model for all CRUD operations.

```typescript
{
  id: UUID,              // Auto-generated unique identifier
  name: string,          // Document collection/type name
  body: object,          // Flexible JSON payload
  version: integer,      // Incremental version number (starts at 1)
  created_at: datetime,  // ISO 8601 timestamp (UTC)
  updated_at: datetime,  // ISO 8601 timestamp (UTC)
  archived: boolean,     // Soft-delete flag
  body_hash: string      // SHA-256 hash of body (for integrity)
}
```

**Example:**

```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "name": "products",
  "body": {
    "sku": "PROD-12345",
    "title": "Wireless Mouse",
    "price": 29.99,
    "stock": 150,
    "category": "electronics"
  },
  "version": 3,
  "created_at": "2025-11-12T10:00:00.000000Z",
  "updated_at": "2025-11-12T18:22:47.000000Z",
  "archived": false,
  "body_hash": "a7f3d5e8c1b2a9f6e4d3c2b1a0f9e8d7c6b5a4f3e2d1c0b9a8f7e6d5c4b3a2f1"
}
```

---

### CombinedDocument

Special document type created by merging multiple documents.

```typescript
{
  id: UUID,                      // Auto-generated unique identifier
  name: string,                  // Combined document name
  body: object,                  // Merged body from source documents
  version: integer,              // Version number (starts at 1)
  source_document_ids: UUID[],   // Array of source document IDs
  merge_strategy: string,        // "overwrite" | "append" | "namespace"
  created_at: datetime,          // ISO 8601 timestamp (UTC)
  updated_at: datetime           // ISO 8601 timestamp (UTC)
}
```

**Example:**

```json
{
  "id": "660f9500-f39c-52e5-b827-557766550111",
  "name": "user_profile_complete",
  "body": {
    "username": "alice",
    "email": "alice@example.com",
    "preferences": {
      "theme": "dark",
      "notifications": true
    },
    "_metadata": {
      "source_documents": [
        {
          "id": "550e8400-e29b-41d4-a716-446655440000",
          "name": "user_basic",
          "version": 2
        },
        {
          "id": "660e8400-e29b-41d4-a716-446655440001",
          "name": "user_prefs",
          "version": 1
        }
      ],
      "merge_strategy": "overwrite",
      "combined_at": "2025-11-12T18:22:47.000000Z"
    }
  },
  "version": 1,
  "source_document_ids": [
    "550e8400-e29b-41d4-a716-446655440000",
    "660e8400-e29b-41d4-a716-446655440001"
  ],
  "merge_strategy": "overwrite",
  "created_at": "2025-11-12T18:22:47.000000Z",
  "updated_at": "2025-11-12T18:22:47.000000Z"
}
```

---

### Request Models

#### CreateRequest

```typescript
{
  name: string,          // Required: Document collection name
  body: object           // Required: JSON document payload
}
```

#### UpdateRequest

```typescript
{
  version: integer,      // Required: Current version (for optimistic locking)
  body: object           // Required: New JSON document payload
}
```

#### CombineRequest

```typescript
{
  name: string,                  // Required: Name for combined document
  document_ids: UUID[],          // Required: Array of document IDs to merge (max 100)
  merge_strategy: string         // Optional: "overwrite" (default), "append", "namespace"
}
```

---

## 🔌 Endpoints

### Health Check

Check if the server is running and responsive.

#### `GET /ping`

**Description:** Simple health check endpoint.

**Rate Limit:** Unlimited

**Request:**
```bash
curl http://localhost:8000/ping
```

**Response:**
```json
{
  "status": "alive"
}
```

**Status Codes:**
- `200 OK` - Server is healthy

---

### Create Document

Create a new document in the database.

#### `POST /document/create`

**Rate Limit:** 10 requests/minute

**Request Body:**
```json
{
  "name": "users",
  "body": {
    "username": "alice",
    "email": "alice@example.com",
    "role": "admin",
    "active": true
  }
}
```

**cURL Example:**
```bash
curl -X POST http://localhost:8000/document/create \
  -H "Content-Type: application/json" \
  -d '{
    "name": "users",
    "body": {
      "username": "alice",
      "email": "alice@example.com"
    }
  }'
```

**Response:** `200 OK`
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "name": "users",
  "body": {
    "username": "alice",
    "email": "alice@example.com",
    "role": "admin",
    "active": true
  },
  "version": 1,
  "created_at": "2025-11-12T18:22:47.123456Z",
  "updated_at": "2025-11-12T18:22:47.123456Z",
  "archived": false,
  "body_hash": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"
}
```

**Status Codes:**
- `200 OK` - Document created successfully
- `400 Bad Request` - Invalid request data
- `422 Unprocessable Entity` - Validation error
- `500 Internal Server Error` - Server error

---

### Get Document

Retrieve a document by its UUID.

#### `GET /document/get/{doc_id}`

**Rate Limit:** 10 requests/minute

**Path Parameters:**
- `doc_id` (UUID, required) - Document identifier

**cURL Example:**
```bash
curl http://localhost:8000/document/get/550e8400-e29b-41d4-a716-446655440000
```

**Response:** `200 OK`
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "name": "users",
  "body": {
    "username": "alice",
    "email": "alice@example.com"
  },
  "version": 2,
  "created_at": "2025-11-12T18:00:00.000000Z",
  "updated_at": "2025-11-12T18:22:47.000000Z",
  "archived": false,
  "body_hash": "a7f3d5e8c1b2a9f6e4d3c2b1a0f9e8d7c6b5a4f3e2d1c0b9a8f7e6d5c4b3a2f1"
}
```

**Status Codes:**
- `200 OK` - Document found and returned
- `404 Not Found` - Document doesn't exist
- `422 Unprocessable Entity` - Invalid UUID format

---

### Find Documents

Query documents using filters.

#### `POST /document/find`

**Rate Limit:** 10 requests/minute

**Query Parameters:**
- `include_archived` (boolean, optional, default: `false`) - Include archived documents

**Request Body:**
```json
{
  "role": "admin",
  "active": true
}
```

**cURL Example:**
```bash
curl -X POST "http://localhost:8000/document/find?include_archived=false" \
  -H "Content-Type: application/json" \
  -d '{"role": "admin"}'
```

**Response:** `200 OK`
```json
[
  {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "name": "users",
    "body": {
      "username": "alice",
      "role": "admin",
      "active": true
    },
    "version": 1,
    "created_at": "2025-11-12T18:00:00Z",
    "updated_at": "2025-11-12T18:00:00Z",
    "archived": false,
    "body_hash": "abc123..."
  },
  {
    "id": "660e8400-e29b-41d4-a716-446655440001",
    "name": "users",
    "body": {
      "username": "bob",
      "role": "admin",
      "active": true
    },
    "version": 1,
    "created_at": "2025-11-12T18:10:00Z",
    "updated_at": "2025-11-12T18:10:00Z",
    "archived": false,
    "body_hash": "def456..."
  }
]
```

**Filter Matching Rules:**
- All key-value pairs in filter must match document body
- Matching is exact (case-sensitive)
- Nested object matching is supported
- Empty filter `{}` returns all documents

**Status Codes:**
- `200 OK` - Query successful (returns empty array if no matches)
- `400 Bad Request` - Invalid filter format

---

### Update Document

Update an existing document with optimistic locking.

#### `PUT /document/update/{doc_id}`

**Rate Limit:** 10 requests/minute

**Path Parameters:**
- `doc_id` (UUID, required) - Document identifier

**Request Body:**
```json
{
  "version": 2,
  "body": {
    "username": "alice",
    "email": "alice@newdomain.com",
    "role": "super_admin",
    "active": true
  }
}
```

**cURL Example:**
```bash
curl -X PUT http://localhost:8000/document/update/550e8400-e29b-41d4-a716-446655440000 \
  -H "Content-Type: application/json" \
  -d '{
    "version": 2,
    "body": {
      "username": "alice",
      "email": "alice@newdomain.com"
    }
  }'
```

**Response:** `200 OK`
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "name": "users",
  "body": {
    "username": "alice",
    "email": "alice@newdomain.com",
    "role": "super_admin",
    "active": true
  },
  "version": 3,
  "created_at": "2025-11-12T18:00:00.000000Z",
  "updated_at": "2025-11-12T18:25:30.000000Z",
  "archived": false,
  "body_hash": "f8e7d6c5b4a3f2e1d0c9b8a7f6e5d4c3b2a1f0e9d8c7b6a5f4e3d2c1b0a9f8e7"
}
```

**Optimistic Locking:**
The `version` field prevents concurrent modification conflicts. If the document was updated by another request, you'll receive a `409 Conflict` error.

**Status Codes:**
- `200 OK` - Document updated successfully
- `404 Not Found` - Document doesn't exist
- `409 Conflict` - Version mismatch (document was modified)
- `400 Bad Request` - Invalid request data
- `422 Unprocessable Entity` - Validation error

**Conflict Example:**
```json
{
  "detail": "Conflict: Document version mismatch. DB is at 3, you sent 2"
}
```

---

### Archive Document

Soft-delete a document (marks as archived but keeps data).

#### `PUT /document/archive/{doc_id}`

**Rate Limit:** 10 requests/minute

**Path Parameters:**
- `doc_id` (UUID, required) - Document identifier

**cURL Example:**
```bash
curl -X PUT http://localhost:8000/document/archive/550e8400-e29b-41d4-a716-446655440000
```

**Response:** `200 OK`
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "name": "users",
  "body": {
    "username": "alice",
    "email": "alice@example.com"
  },
  "version": 3,
  "created_at": "2025-11-12T18:00:00.000000Z",
  "updated_at": "2025-11-12T18:30:00.000000Z",
  "archived": true,
  "body_hash": "a7f3d5e8c1b2a9f6e4d3c2b1a0f9e8d7c6b5a4f3e2d1c0b9a8f7e6d5c4b3a2f1"
}
```

**Notes:**
- Archived documents are NOT returned by default in `/document/find`
- Use `include_archived=true` query parameter to include them
- Archived documents can still be retrieved by UUID with `/document/get/{doc_id}`
- Data is preserved and can be restored programmatically

**Status Codes:**
- `200 OK` - Document archived successfully
- `404 Not Found` - Document doesn't exist
- `400 Bad Request` - Document is already archived

---

### Batch Create

Create multiple documents in a single request.

#### `POST /document/batch/create`

**Rate Limit:** 10 requests/minute

**Request Body:**
```json
[
  {
    "name": "products",
    "body": {
      "sku": "PROD-001",
      "title": "Laptop",
      "price": 999.99
    }
  },
  {
    "name": "products",
    "body": {
      "sku": "PROD-002",
      "title": "Mouse",
      "price": 29.99
    }
  },
  {
    "name": "products",
    "body": {
      "sku": "PROD-003",
      "title": "Keyboard",
      "price": 79.99
    }
  }
]
```

**cURL Example:**
```bash
curl -X POST http://localhost:8000/document/batch/create \
  -H "Content-Type: application/json" \
  -d '[
    {"name": "products", "body": {"sku": "PROD-001", "price": 999.99}},
    {"name": "products", "body": {"sku": "PROD-002", "price": 29.99}}
  ]'
```

**Response:** `200 OK`
```json
[
  {
    "id": "770e8400-e29b-41d4-a716-446655440000",
    "name": "products",
    "body": {"sku": "PROD-001", "title": "Laptop", "price": 999.99},
    "version": 1,
    "created_at": "2025-11-12T18:35:00.000000Z",
    "updated_at": "2025-11-12T18:35:00.000000Z",
    "archived": false,
    "body_hash": "abc123..."
  },
  {
    "id": "880e8400-e29b-41d4-a716-446655440001",
    "name": "products",
    "body": {"sku": "PROD-002", "title": "Mouse", "price": 29.99},
    "version": 1,
    "created_at": "2025-11-12T18:35:00.100000Z",
    "updated_at": "2025-11-12T18:35:00.100000Z",
    "archived": false,
    "body_hash": "def456..."
  },
  {
    "id": "990e8400-e29b-41d4-a716-446655440002",
    "name": "products",
    "body": {"sku": "PROD-003", "title": "Keyboard", "price": 79.99},
    "version": 1,
    "created_at": "2025-11-12T18:35:00.200000Z",
    "updated_at": "2025-11-12T18:35:00.200000Z",
    "archived": false,
    "body_hash": "ghi789..."
  }
]
```

**Notes:**
- All documents are created atomically
- If one fails, all fail (transaction-like behavior)
- Preserves order in response array

**Status Codes:**
- `200 OK` - All documents created successfully
- `400 Bad Request` - Invalid request data
- `422 Unprocessable Entity` - Validation error

---

### Combine Documents

Merge multiple documents into a new combined document.

#### `POST /document/combine`

**Rate Limit:** 10 requests/minute

**Limitations:**
- Maximum 100 documents per combine operation
- Source documents must not be archived

**Request Body:**
```json
{
  "name": "user_complete_profile",
  "document_ids": [
    "550e8400-e29b-41d4-a716-446655440000",
    "660e8400-e29b-41d4-a716-446655440001"
  ],
  "merge_strategy": "overwrite"
}
```

---

## 📝 Merge Strategies

YaraDB supports **3 merge strategies** for combining documents:

### 1. **`overwrite`** (Default)
Last document wins - later documents completely overwrite overlapping keys.

**Example:**

**Document 1:**
```json
{
  "name": "Alice",
  "email": "alice@old.com",
  "role": "user"
}
```

**Document 2:**
```json
{
  "email": "alice@new.com",
  "age": 30
}
```

**Result (overwrite):**
```json
{
  "name": "Alice",
  "email": "alice@new.com",  // Overwritten by Doc 2
  "role": "user",
  "age": 30
}
```

---

### 2. **`append`**
Smart list merging - extends arrays, overwrites other types.

**Example:**

**Document 1:**
```json
{
  "tags": ["python", "fastapi"],
  "count": 10,
  "name": "Project A"
}
```

**Document 2:**
```json
{
  "tags": ["docker", "api"],
  "count": 20,
  "status": "active"
}
```

**Result (append):**
```json
{
  "tags": ["python", "fastapi", "docker", "api"],  // Arrays merged
  "count": 20,                                      // Overwritten
  "name": "Project A",
  "status": "active"
}
```

**Rules:**
- If both values are lists → **extend** (concatenate arrays)
- Otherwise → **overwrite** (use later value)

---

### 3. **`namespace`**
Isolates each document under a unique key - no conflicts.

**Example:**

**Document 1 (name: "user_basic", id position: 0):**
```json
{
  "username": "alice",
  "email": "alice@example.com"
}
```

**Document 2 (name: "user_prefs", id position: 1):**
```json
{
  "theme": "dark",
  "notifications": true
}
```

**Result (namespace):**
```json
{
  "doc_0_user_basic": {
    "username": "alice",
    "email": "alice@example.com"
  },
  "doc_1_user_prefs": {
    "theme": "dark",
    "notifications": true
  }
}
```

**Namespace Key Format:** `doc_{index}_{document_name}`

---

### Strategy Comparison Table

| Strategy | Use Case | Conflicts | Array Handling |
|----------|----------|-----------|----------------|
| **overwrite** | Simple merge, last value wins | Overwrites | Replaces entirely |
| **append** | Combining lists/collections | Overwrites non-arrays | Concatenates arrays |
| **namespace** | Preserving all data separately | No conflicts | Keeps in namespace |

---

### Complete Combine Example

**cURL Request:**
```bash
curl -X POST http://localhost:8000/document/combine \
  -H "Content-Type: application/json" \
  -d '{
    "name": "merged_data",
    "document_ids": [
      "550e8400-e29b-41d4-a716-446655440000",
      "660e8400-e29b-41d4-a716-446655440001"
    ],
    "merge_strategy": "append"
  }'
```

**Response:** `200 OK`
```json
{
  "id": "aa0e8400-e29b-41d4-a716-446655440003",
  "name": "merged_data",
  "body": {
    "tags": ["python", "fastapi", "docker", "api"],
    "count": 20,
    "name": "Project A",
    "status": "active",
    "_metadata": {
      "source_documents": [
        {
          "id": "550e8400-e29b-41d4-a716-446655440000",
          "name": "project_info",
          "version": 2
        },
        {
          "id": "660e8400-e29b-41d4-a716-446655440001",
          "name": "project_status",
          "version": 1
        }
      ],
      "merge_strategy": "append",
      "combined_at": "2025-11-12T18:40:00.000000Z"
    }
  },
  "version": 1,
  "source_document_ids": [
    "550e8400-e29b-41d4-a716-446655440000",
    "660e8400-e29b-41d4-a716-446655440001"
  ],
  "merge_strategy": "append",
  "created_at": "2025-11-12T18:40:00.000000Z",
  "updated_at": "2025-11-12T18:40:00.000000Z"
}
```

**Metadata Explanation:**

The combined document automatically includes a `_metadata` object in the body with:
- `source_documents` - Array of source document info (id, name, version)
- `merge_strategy` - Strategy used for merging
- `combined_at` - Timestamp of combination operation

**Status Codes:**
- `200 OK` - Documents combined successfully
- `404 Not Found` - One or more source documents don't exist
- `400 Bad Request` - Invalid merge strategy, >100 documents, or archived source
- `422 Unprocessable Entity` - Invalid UUID format

**Error Examples:**

```json
// Too many documents
{
  "detail": "Can't combine more than 100 documents at once :("
}

// Archived document
{
  "detail": "Can't combine archivated document: 550e8400-e29b-41d4-a716-446655440000"
}

// Unknown strategy
{
  "detail": "Unknown merge_strategy: deep"
}
```

---

## 🔥 Advanced Usage

### Optimistic Concurrency Control

YaraDB uses version numbers to prevent lost updates:

```python
# Thread 1: Read document
doc = requests.get(f"{BASE_URL}/document/get/{doc_id}").json()
# doc['version'] = 5

# Thread 2: Updates document (version becomes 6)

# Thread 1: Tries to update with old version
response = requests.put(
    f"{BASE_URL}/document/update/{doc_id}",
    json={"version": 5, "body": {...}}  # Old version!
)
# Returns 409 Conflict: "DB is at 6, you sent 5"
```

**Best Practice:**
Always fetch the latest document before updating to get the current version.

---

### Pagination Workaround

YaraDB doesn't have built-in pagination, but you can implement it client-side:

```python
# Fetch all documents
all_docs = requests.post(f"{BASE_URL}/document/find", json={}).json()

# Implement pagination
page_size = 10
page = 2
start = (page - 1) * page_size
end = start + page_size
page_docs = all_docs[start:end]
```

---

### Soft Delete Recovery

Retrieve archived documents:

```python
# Include archived documents in find
response = requests.post(
    f"{BASE_URL}/document/find?include_archived=true",
    json={"username": "alice"}
)

# Or get directly by ID
archived_doc = requests.get(
    f"{BASE_URL}/document/get/{doc_id}"
).json()

# Check if archived
if archived_doc['archived']:
    print("Document is archived but still accessible")
```

---

### Body Hash Verification

Verify document integrity:

```python
import hashlib
import json

doc = requests.get(f"{BASE_URL}/document/get/{doc_id}").json()

# Calculate hash
body_str = json.dumps(doc['body'], sort_keys=True, separators=(',', ':'))
calculated_hash = hashlib.sha256(body_str.encode()).hexdigest()

# Verify
if calculated_hash == doc['body_hash']:
    print("✅ Document integrity verified")
else:
    print("❌ Document may be corrupted")
```

---

## 💻 Code Examples

### Python with Requests

```python
import requests
import json

BASE_URL = "http://localhost:8000"

# Create
response = requests.post(
    f"{BASE_URL}/document/create",
    json={"name": "users", "body": {"username": "alice"}}
)
doc = response.json()
print(f"Created: {doc['id']}")

# Read
doc = requests.get(f"{BASE_URL}/document/get/{doc['id']}").json()

# Update
response = requests.put(
    f"{BASE_URL}/document/update/{doc['id']}",
    json={
        "version": doc['version'],
        "body": {"username": "alice", "verified": True}
    }
)
updated = response.json()

# Find
results = requests.post(
    f"{BASE_URL}/document/find",
    json={"verified": True}
).json()

# Batch create
batch_response = requests.post(
    f"{BASE_URL}/document/batch/create",
    json=[
        {"name": "products", "body": {"sku": "A1", "price": 10}},
        {"name": "products", "body": {"sku": "A2", "price": 20}}
    ]
)
products = batch_response.json()

# Combine with append strategy
combined = requests.post(
    f"{BASE_URL}/document/combine",
    json={
        "name": "combined_products",
        "document_ids": [products[0]['id'], products[1]['id']],
        "merge_strategy": "append"
    }
).json()
print(f"Combined: {combined['id']}")

# Archive
archived = requests.put(
    f"{BASE_URL}/document/archive/{doc['id']}"
).json()
```

---

### JavaScript/TypeScript (Fetch API)

```javascript
const BASE_URL = 'http://localhost:8000';

// Create
const createDoc = async () => {
  const response = await fetch(`${BASE_URL}/document/create`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      name: 'users',
      body: { username: 'alice', email: 'alice@example.com' }
    })
  });
  return await response.json();
};

// Read
const getDoc = async (docId) => {
  const response = await fetch(`${BASE_URL}/document/get/${docId}`);
  return await response.json();
};

// Update
const updateDoc = async (docId, version, body) => {
  const response = await fetch(`${BASE_URL}/document/update/${docId}`, {
    method: 'PUT',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ version, body })
  });
  return await response.json();
};

// Find
const findDocs = async (filter) => {
  const response = await fetch(`${BASE_URL}/document/find`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(filter)
  });
  return await response.json();
};

// Combine with namespace strategy
const combineDocs = async (name, docIds) => {
  const response = await fetch(`${BASE_URL}/document/combine`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      name: name,
      document_ids: docIds,
      merge_strategy: 'namespace'
    })
  });
  return await response.json();
};

// Usage
(async () => {
  const doc = await createDoc();
  console.log('Created:', doc.id);
  
  const fetched = await getDoc(doc.id);
  console.log('Fetched:', fetched);
  
  const updated = await updateDoc(doc.id, doc.version, {
    username: 'alice',
    verified: true
  });
  console.log('Updated to version:', updated.version);
  
  const results = await findDocs({ verified: true });
  console.log('Found:', results.length, 'documents');
  
  // Create two docs and combine them
  const doc1 = await createDoc();
  const doc2 = await createDoc();
  const combined = await combineDocs('merged', [doc1.id, doc2.id]);
  console.log('Combined:', combined.merge_strategy);
})();
```

---

### cURL Examples

```bash
# Create document
curl -X POST http://localhost:8000/document/create \
  -H "Content-Type: application/json" \
  -d '{"name":"users","body":{"username":"alice"}}'

# Get document
curl http://localhost:8000/document/get/550e8400-e29b-41d4-a716-446655440000

# Find documents
curl -X POST http://localhost:8000/document/find \
  -H "Content-Type: application/json" \
  -d '{"role":"admin"}'

# Update document
curl -X PUT http://localhost:8000/document/update/550e8400-e29b-41d4-a716-446655440000 \
  -H "Content-Type: application/json" \
  -d '{"version":2,"body":{"username":"alice","verified":true}}'

# Archive document
curl -X PUT http://localhost:8000/document/archive/550e8400-e29b-41d4-a716-446655440000

# Batch create
curl -X POST http://localhost:8000/document/batch/create \
  -H "Content-Type: application/json" \
  -d '[
    {"name":"products","body":{"sku":"A1","price":10}},
    {"name":"products","body":{"sku":"A2","price":20}}
  ]'

# Combine documents with overwrite strategy
curl -X POST http://localhost:8000/document/combine \
  -H "Content-Type: application/json" \
  -d '{
    "name":"combined",
    "document_ids":["550e8400-e29b-41d4-a716-446655440000","660e8400-e29b-41d4-a716-446655440001"],
    "merge_strategy":"overwrite"
  }'

# Combine with append strategy (for array merging)
curl -X POST http://localhost:8000/document/combine \
  -H "Content-Type: application/json" \
  -d '{
    "name":"lists_merged",
    "document_ids":["770e8400-e29b-41d4-a716-446655440000","880e8400-e29b-41d4-a716-446655440001"],
    "merge_strategy":"append"
  }'

# Combine with namespace strategy (no conflicts)
curl -X POST http://localhost:8000/document/combine \
  -H "Content-Type: application/json" \
  -d '{
    "name":"isolated_data",
    "document_ids":["990e8400-e29b-41d4-a716-446655440000","aa0e8400-e29b-41d4-a716-446655440001"],
    "merge_strategy":"namespace"
  }'
```

---

## 🔗 Related Resources

- [GitHub Repository](https://github.com/illusiOxd/yaradb)
- [Python Client Library](https://github.com/illusiOxd/yaradb-client-py)
- [Architecture Documentation](https://github.com/illusiOxd/yaradb/wiki/Architecture)
- [Docker Hub](https://hub.docker.com/r/ashfromsky/yaradb)

---

<div align="center">

**📝 Questions? [Open an Issue](https://github.com/illusiOxd/yaradb/issues) or [Start a Discussion](https://github.com/illusiOxd/yaradb/discussions)**

Made with ❤️ by [Tymofii Shchur (illusiOxd)](https://github.com/illusiOxd)

</div>