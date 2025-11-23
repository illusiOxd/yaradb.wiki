<html><body>
<!--StartFragment--><html><head></head><body><h1>YaraDB Documentation</h1>
<h2>📦 Welcome to YaraDB</h2>
<p>YaraDB is an intelligent, in-memory-first document database with crash-safe Write-Ahead Logging (WAL) persistence. Built with Python and FastAPI, it delivers lightning-fast performance while ensuring data durability and consistency.</p>
<hr>
<h2>🎯 What is YaraDB?</h2>
<p>YaraDB is a lightweight, high-performance document database designed for modern applications that need:</p>
<ul>
<li><strong>Speed</strong>: In-memory operations with O(1) document retrieval</li>
<li><strong>Safety</strong>: WAL-based persistence ensures no data loss on crashes</li>
<li><strong>Simplicity</strong>: RESTful API with automatic OpenAPI documentation</li>
<li><strong>Flexibility</strong>: Schema-free or schema-enforced tables</li>
<li><strong>Reliability</strong>: Optimistic concurrency control prevents data races</li>
</ul>
<p>Perfect for rapid prototyping, microservices, real-time applications, and testing environments.</p>
<hr>
<h2>✨ Key Features</h2>
<h3>Core Capabilities</h3>

Feature | Description
-- | --
⚡ In-Memory Performance | Lightning-fast O(1) document retrieval by ID with hash-based indexing
💾 WAL Persistence | Crash-safe Write-Ahead Logging with automatic recovery and checkpointing
🔐 Optimistic Concurrency | Version-based conflict detection prevents lost updates
🗑️ Soft Deletes | Archive documents without permanent data loss - easily restore when needed
🔒 Data Integrity | SHA-256 body hashing validates document consistency on every operation
📊 Smart Tables | Create tables with strict schemas, unique constraints, or keep them schema-free
🌐 RESTful API | Clean HTTP interface with automatic OpenAPI/Swagger documentation
🐳 Docker Ready | Official Docker images with health checks and volume persistence


<p>Full API documentation with examples: <strong>http://localhost:8000/docs</strong></p>
<hr>
<h2>🚦 Use Cases</h2>
<h3>1. Rapid Prototyping</h3>
<p>Start building immediately without database setup:</p>
<pre><code class="language-python"># No schema, no migrations, just code
client.create(name="prototype", body={"any": "data"})
</code></pre>
<h3>2. Real-Time Applications</h3>
<p>In-memory speed for live dashboards and analytics:</p>
<pre><code class="language-python"># Sub-millisecond reads
doc = client.get(user_id)
</code></pre>
<h3>3. Microservices</h3>
<p>Lightweight database for service-local data:</p>
<pre><code class="language-yaml">services:
  api:
    image: my-api
  database:
    image: ashfromsky/yaradb:latest
</code></pre>
<h3>4. Testing</h3>
<p>Clean database state for each test:</p>
<pre><code class="language-python">@pytest.fixture
def db():
    # Fresh database per test
    client.self_destruct(...)
    yield client
</code></pre>
<h3>5. Session Storage</h3>
<p>Fast, persistent session management:</p>
<pre><code class="language-python">client.create(
    name="session",
    body={"user_id": 123, "expires": "2025-01-20"},
    table_name="sessions"
)
</code></pre>
<hr>
<h2>⚡ Performance Characteristics</h2>
<h3>Read Performance</h3>
<ul>
<li><strong>By ID</strong>: O(1) - direct hash lookup</li>
<li><strong>Find/Filter</strong>: O(n) - full table scan</li>
<li><strong>Combined Documents</strong>: O(1) per source document</li>
</ul>
<h3>Write Performance</h3>
<ul>
<li><strong>Create</strong>: ~1-2ms (in-memory + WAL write)</li>
<li><strong>Update</strong>: ~1-2ms (in-memory + WAL write)</li>
<li><strong>Archive</strong>: ~1ms (in-memory + WAL write)</li>
</ul>
<h3>Storage</h3>
<ul>
<li><strong>Memory</strong>: ~500 bytes per document (overhead)</li>
<li><strong>Disk</strong>: JSON format, ~1KB per document</li>
<li><strong>WAL</strong>: Append-only, grows until checkpoint</li>
</ul>
<h3>Scalability</h3>
<ul>
<li><strong>Documents</strong>: Tested with 100K+ documents</li>
<li><strong>Concurrent Users</strong>: Single-worker design (use reverse proxy for scaling)</li>
<li><strong>Rate Limits</strong>: 10 req/min per endpoint (configurable)</li>
</ul>
<hr>
<h2>🔄 Backup &amp; Recovery</h2>
<h3>Manual Backup</h3>
<pre><code class="language-bash"># Stop server
docker stop yaradb_server

# Backup data files
cp yaradb_data/yaradb_storage.json backup/
cp yaradb_data/yaradb_wal backup/

# Restart server
docker start yaradb_server
</code></pre>
<h3>Automatic Checkpoints</h3>
<p>YaraDB automatically checkpoints on shutdown:</p>
<ol>
<li>Saves all data to <code>yaradb_storage.json</code></li>
<li>Clears WAL file</li>
<li>Next startup loads snapshot directly</li>
</ol>
<h3>Disaster Recovery</h3>
<p>If both files are corrupted:</p>
<ol>
<li>Delete <code>yaradb_storage.json</code> and <code>yaradb_wal</code></li>
<li>Restart server (creates empty database)</li>
<li>Restore from your external backups</li>
</ol>
<hr>
<h2>🐛 Troubleshooting</h2>
<h3>Server won't start</h3>
<p><strong>Check Docker logs:</strong></p>
<pre><code class="language-bash">docker logs yaradb_server
</code></pre>
<p><strong>Common issues:</strong></p>
<ul>
<li>Port 8000 already in use: Change port mapping</li>
<li>Permission denied: Check volume mount permissions</li>
<li>Missing files: Ensure DATA_DIR is writable</li>
</ul>
<h3>Documents not persisting</h3>
<p><strong>Verify WAL writes:</strong></p>
<pre><code class="language-bash"># Check WAL file exists and grows
ls -lh yaradb_data/yaradb_wal
</code></pre>
<p><strong>Force checkpoint:</strong></p>
<pre><code class="language-bash"># Restart server to trigger checkpoint
docker restart yaradb_server
</code></pre>
<h3>Version conflicts (409 errors)</h3>
<p><strong>Cause:</strong> Multiple clients updating same document</p>
<p><strong>Solution:</strong> Re-read document to get latest version:</p>
<pre><code class="language-python">doc = client.get(doc_id)
client.update(doc_id, version=doc["version"], body=new_data)
</code></pre>
<h3>High memory usage</h3>
<p><strong>Monitor document count:</strong></p>
<pre><code class="language-bash">curl http://localhost:8000/table/list
</code></pre>
<p><strong>Solution:</strong> Archive old documents or implement data lifecycle policies</p>
<hr>
<h2>🤝 Contributing</h2>
<p>We welcome contributions! Please see:</p>
<ul>
<li><a>Contributing Guide</a></li>
<li><a>Code of Conduct</a></li>
<li><a>Security Policy</a></li>
</ul>
<p><strong>Quick Start:</strong></p>
<ol>
<li>Fork the repository</li>
<li>Create feature branch: <code>git checkout -b feature/amazing-feature</code></li>
<li>Make changes and add tests</li>
<li>Run tests: <code>pytest tests/ -v</code></li>
<li>Commit: <code>git commit -m 'Add amazing feature'</code></li>
<li>Push: <code>git push origin feature/amazing-feature</code></li>
<li>Open Pull Request</li>
</ol>
<hr>
<h2>📄 License</h2>
<p>This project is licensed under the <strong>Server Side Public License (SSPL)</strong>.</p>
<p>© 2025 Tymofii Shchur Viktorovych</p>
<p>See <a>LICENSE</a> for full terms.</p>
<hr>
<h2>🔗 Resources</h2>
<ul>
<li><strong>GitHub</strong>: <a href="https://github.com/illusiOxd/yaradb">github.com/illusiOxd/yaradb</a></li>
<li><strong>Docker Hub</strong>: <a href="https://hub.docker.com/r/ashfromsky/yaradb">hub.docker.com/r/ashfromsky/yaradb</a></li>
<li><strong>Python Client</strong>: <a href="https://github.com/illusiOxd/yaradb-client-py">github.com/illusiOxd/yaradb-client-py</a></li>
<li><strong>Issue Tracker</strong>: <a href="https://github.com/illusiOxd/yaradb/issues">github.com/illusiOxd/yaradb/issues</a></li>
<li><strong>Discussions</strong>: <a href="https://github.com/illusiOxd/yaradb/discussions">github.com/illusiOxd/yaradb/discussions</a></li>
<li><strong>Notion Docs</strong>: <a href="https://www.notion.so/YaraDB-Complete-Documentation-29ed5746db8c80fca39defa67e9d8ef4">YaraDB Documentation</a></li>
</ul>
<hr>
<h2>⭐ Support</h2>
<p>If you find YaraDB useful:</p>
<ul>
<li>Star the repository on GitHub</li>
<li>Share it with others</li>
<li>Report bugs and request features</li>
<li>Contribute code or documentation</li>
</ul>
<p><strong>Made with ❤️ by <a href="https://github.com/illusiOxd">illusiOxd</a></strong></p></body></html><!--EndFragment-->
</body>
</html># YaraDB Documentation

## 📦 Welcome to YaraDB

YaraDB is an intelligent, in-memory-first document database with crash-safe Write-Ahead Logging (WAL) persistence. Built with Python and FastAPI, it delivers lightning-fast performance while ensuring data durability and consistency.

---

## 🎯 What is YaraDB?

YaraDB is a lightweight, high-performance document database designed for modern applications that need:

- **Speed**: In-memory operations with O(1) document retrieval
- **Safety**: WAL-based persistence ensures no data loss on crashes
- **Simplicity**: RESTful API with automatic OpenAPI documentation
- **Flexibility**: Schema-free or schema-enforced tables
- **Reliability**: Optimistic concurrency control prevents data races

Perfect for rapid prototyping, microservices, real-time applications, and testing environments.

---

## ✨ Key Features

### Core Capabilities

| Feature | Description |
|---------|-------------|
| ⚡ **In-Memory Performance** | Lightning-fast O(1) document retrieval by ID with hash-based indexing |
| 💾 **WAL Persistence** | Crash-safe Write-Ahead Logging with automatic recovery and checkpointing |
| 🔐 **Optimistic Concurrency** | Version-based conflict detection prevents lost updates |
| 🗑️ **Soft Deletes** | Archive documents without permanent data loss - easily restore when needed |
| 🔒 **Data Integrity** | SHA-256 body hashing validates document consistency on every operation |
| 📊 **Smart Tables** | Create tables with strict schemas, unique constraints, or keep them schema-free |
| 🌐 **RESTful API** | Clean HTTP interface with automatic OpenAPI/Swagger documentation |
| 🐳 **Docker Ready** | Official Docker images with health checks and volume persistence |

### Advanced Features

- **Document Combining**: Merge multiple documents with configurable strategies (overwrite, append, namespace)
- **Read-Only Tables**: Create immutable historical data collections
- **Unique Constraints**: Enforce field uniqueness at the table level
- **Schema Validation**: Optional JSON Schema validation for strict data models
- **Batch Operations**: Create multiple documents in a single request
- **Rate Limiting**: Built-in request throttling with SlowAPI
- **Monitoring**: Prometheus metrics integration out of the box
- **CORS Support**: Cross-origin requests enabled by default

---

## 🚀 Quick Start

### Prerequisites

- **Docker** (recommended) OR
- **Python 3.8+**

### Option 1: Docker (Recommended)

**Using Docker Run:**

```bash
# Linux / macOS
docker run -d -p 8000:8000 \
  -v $(pwd)/yaradb_data:/data \
  -e DATA_DIR=/data \
  --name yaradb_server \
  ashfromsky/yaradb:latest

# Windows (PowerShell)
docker run -d -p 8000:8000 `
  -v ${PWD}/yaradb_data:/data `
  -e DATA_DIR=/data `
  --name yaradb_server `
  ashfromsky/yaradb:latest
```

**Using Docker Compose:**

Create `docker-compose.yml`:

```yaml
version: '3.8'

services:
  yaradb:
    image: ashfromsky/yaradb:latest
    container_name: yaradb_server
    ports:
      - "8000:8000"
    volumes:
      - ./yaradb_data:/data
    environment:
      - DATA_DIR=/data
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/ping"]
      interval: 30s
      timeout: 10s
      retries: 3
```

Start the service:

```bash
docker-compose up -d
```

### Option 2: Local Development

```bash
# Clone repository
git clone https://github.com/illusiOxd/yaradb.git
cd yaradb

# Create virtual environment
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Run server
python main.py
```

### Verify Installation

```bash
# Test the server
curl http://localhost:8000/ping
# Expected: {"status":"alive"}
```

Access interactive API documentation at: **http://localhost:8000/docs**

---

## 💡 Basic Usage

### Creating Documents

```bash
curl -X POST "http://localhost:8000/document/create" \
  -H "Content-Type: application/json" \
  -d '{
    "table_name": "users",
    "name": "user_alice",
    "body": {
      "username": "alice",
      "email": "alice@example.com",
      "role": "admin"
    }
  }'
```

Response:

```json
{
  "_id": "550e8400-e29b-41d4-a716-446655440000",
  "name": "user_alice",
  "table_data": {
    "id": "123e4567-e89b-12d3-a456-426614174000",
    "name": "users"
  },
  "body": {
    "username": "alice",
    "email": "alice@example.com",
    "role": "admin"
  },
  "body_hash": "a7f8d...",
  "created_at": "2025-01-15T10:30:00Z",
  "version": 1
}
```

### Reading Documents

```bash
curl "http://localhost:8000/document/get/550e8400-e29b-41d4-a716-446655440000"
```

### Updating Documents (with Optimistic Locking)

```bash
curl -X PUT "http://localhost:8000/document/update/550e8400-e29b-41d4-a716-446655440000" \
  -H "Content-Type: application/json" \
  -d '{
    "version": 1,
    "body": {
      "username": "alice",
      "email": "alice@example.com",
      "role": "superadmin"
    }
  }'
```

### Searching Documents

```bash
curl -X POST "http://localhost:8000/document/find" \
  -H "Content-Type: application/json" \
  -d '{"role": "admin"}'
```

### Archiving Documents (Soft Delete)

```bash
curl -X PUT "http://localhost:8000/document/archive/550e8400-e29b-41d4-a716-446655440000"
```

---

## 📊 Working with Tables

### Creating a Schema-Free Table

```bash
curl -X POST "http://localhost:8000/table/create" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "products",
    "mode": "free"
  }'
```

### Creating a Strict Table with Schema

```bash
curl -X POST "http://localhost:8000/table/create" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "customers",
    "mode": "strict",
    "schema_definition": {
      "type": "object",
      "required": ["email", "name"],
      "properties": {
        "email": {"type": "string"},
        "name": {"type": "string"},
        "age": {"type": "integer"}
      }
    }
  }'
```

### Creating a Read-Only Table

```bash
curl -X POST "http://localhost:8000/table/create" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "archive_2024",
    "mode": "free",
    "read_only": true
  }'
```

### Adding Unique Constraints

```bash
curl -X POST "http://localhost:8000/table/create" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "accounts",
    "mode": "free",
    "unique_fields": ["email", "username"]
  }'
```

### Listing All Tables

```bash
curl "http://localhost:8000/table/list"
```

### Getting Table Details

```bash
curl "http://localhost:8000/table/users"
```

### Getting Documents in a Table

```bash
curl "http://localhost:8000/table/users/documents"
```

### Deleting a Table

```bash
curl -X DELETE "http://localhost:8000/table/products"
```

---

## 🔗 Advanced Features

### Combining Documents

Merge multiple documents into one with different strategies:

**Overwrite Strategy** (last value wins):

```bash
curl -X POST "http://localhost:8000/document/combine" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "combined_profile",
    "document_ids": [
      "550e8400-e29b-41d4-a716-446655440000",
      "660e8400-e29b-41d4-a716-446655440001"
    ],
    "merge_strategy": "overwrite"
  }'
```

**Append Strategy** (merge lists):

```bash
curl -X POST "http://localhost:8000/document/combine" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "combined_logs",
    "document_ids": ["doc1-id", "doc2-id"],
    "merge_strategy": "append"
  }'
```

**Namespace Strategy** (keep documents separate):

```bash
curl -X POST "http://localhost:8000/document/combine" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "combined_configs",
    "document_ids": ["doc1-id", "doc2-id"],
    "merge_strategy": "namespace"
  }'
```

### Batch Document Creation

```bash
curl -X POST "http://localhost:8000/document/batch/create" \
  -H "Content-Type: application/json" \
  -d '[
    {
      "table_name": "users",
      "name": "user1",
      "body": {"username": "bob"}
    },
    {
      "table_name": "users",
      "name": "user2",
      "body": {"username": "charlie"}
    }
  ]'
```

---

## 🏗️ Architecture Overview

YaraDB uses a simple but powerful three-layer architecture:

```
┌──────────────────────────────────────┐
│         REST API Layer               │
│  (FastAPI with OpenAPI docs)         │
└──────────────┬───────────────────────┘
               │
┌──────────────▼───────────────────────┐
│     In-Memory Storage Layer          │
│  • db_storage (list of documents)    │
│  • db_index_by_id (UUID → Document)  │
│  • db_tables_by_name (Table config)  │
└──────────────┬───────────────────────┘
               │
┌──────────────▼───────────────────────┐
│      Persistence Layer (WAL)         │
│  • yaradb_wal (operation log)        │
│  • yaradb_storage.json (snapshot)    │
└──────────────────────────────────────┘
```

### Key Components

1. **Document Store** (`core/state.py`): In-memory collections with O(1) ID lookups
2. **Repository** (`core/repository.py`): Business logic and CRUD operations
3. **WAL Engine** (`core/wal.py`): Write-Ahead Logging with automatic recovery
4. **API Layer** (`main.py`): FastAPI endpoints with rate limiting and metrics

### Data Flow

1. **Write Path**:
   - Request → Repository → Log to WAL → Update memory → Return response
   
2. **Read Path**:
   - Request → Repository → Memory lookup → Return response

3. **Crash Recovery**:
   - Load snapshot from `yaradb_storage.json`
   - Replay all operations from `yaradb_wal`
   - Rebuild in-memory state

4. **Checkpoint** (on shutdown):
   - Save all tables and documents to snapshot file
   - Truncate WAL file

---

## 🔐 Data Safety

### Optimistic Concurrency Control (OCC)

Every document has a `version` field that increments on each update. To modify a document, you must provide the current version:

```python
# Read document (version = 1)
doc = client.get(doc_id)

# Update with version check
client.update(doc_id, version=1, body={"new": "data"})
# Success! Version is now 2

# Another client tries to update with old version
client.update(doc_id, version=1, body={"other": "data"})
# Error 409: Conflict - version mismatch
```

### Write-Ahead Logging (WAL)

All write operations are logged to disk **before** updating memory:

1. **Create**: Logs entire document
2. **Update**: Logs doc_id, new version, new body
3. **Archive**: Logs doc_id, archive timestamp
4. **Table Operations**: Logs table creation/deletion

Operations are flushed to disk with `fsync()` to ensure durability.

### Data Integrity

Every document has a SHA-256 hash of its body:

```json
{
  "body": {"username": "alice"},
  "body_hash": "a7f8d9c2b1e4..." 
}
```

Hash is automatically recalculated on every update to detect data corruption.

---

## 📈 Monitoring & Observability

### Prometheus Metrics

YaraDB exposes metrics at `/metrics`:

```bash
curl http://localhost:8000/metrics
```

Available metrics:
- Request count by endpoint
- Request duration histograms
- Response status codes
- Active requests

### Logging

Logs are written to both console and `yaradb.log`:

```
2025-01-15 10:30:45 - yaradb - INFO - Document created: 550e8400...
2025-01-15 10:31:12 - yaradb - INFO - Document updated: 550e8400...
2025-01-15 10:32:00 - yaradb - WARNING - ☢️ DATABASE WIPED VIA SELF-DESTRUCT
```

### Health Checks

```bash
# Liveness probe
curl http://localhost:8000/ping

# Docker health check (built-in)
docker inspect --format='{{.State.Health.Status}}' yaradb_server
```

---

## 🛡️ Security Features

### Rate Limiting

API endpoints are rate-limited to prevent abuse:

```python
@limiter.limit("10/minute")
async def create_document_endpoint(request: Request, ...):
    ...
```

### Self-Destruct Protection

The database wipe endpoint requires two-factor verification:

```bash
curl -X DELETE "http://localhost:8000/system/self-destruct" \
  -H "Content-Type: application/json" \
  -d '{
    "verification_phrase": "BDaray",
    "safety_pin": 2026,
    "confirm": true
  }'
```

- **verification_phrase**: "YaraDB" spelled backwards
- **safety_pin**: Current year + 1

---

## 🔧 Configuration

### Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `DATA_DIR` | `.` | Directory for data files |
| `PYTHONUNBUFFERED` | `1` | Disable Python output buffering |
| `PYTHONDONTWRITEBYTECODE` | `1` | Don't create .pyc files |

### Data Files

- `yaradb_storage.json`: Snapshot of all tables and documents
- `yaradb_wal`: Write-Ahead Log (operation journal)

---

## 🐍 Python Client Library

For production use, we recommend the official Python client:

```bash
pip install yaradb-client
```

**Example:**

```python
from yaradb_client import YaraClient

client = YaraClient("http://localhost:8000")

# Create document
doc = client.create(
    name="user",
    body={"username": "alice"},
    table_name="users"
)

# Read document
doc = client.get(doc["_id"])

# Update document
updated = client.update(
    doc_id=doc["_id"],
    version=doc["version"],
    body={"username": "alice_updated"}
)

# Search documents
results = client.find({"role": "admin"})

# Archive document
client.archive(doc["_id"])
```

See the [[client repository](https://github.com/illusiOxd/yaradb-client-py)](https://github.com/illusiOxd/yaradb-client-py) for full documentation.

---

## 📚 API Reference

### Document Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/document/create` | Create a new document |
| GET | `/document/get/{doc_id}` | Get document by ID |
| POST | `/document/find` | Search documents by filter |
| PUT | `/document/update/{doc_id}` | Update document with version check |
| PUT | `/document/archive/{doc_id}` | Archive (soft delete) document |
| POST | `/document/batch/create` | Create multiple documents |
| POST | `/document/combine` | Combine multiple documents |

### Table Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/table/create` | Create a new table |
| GET | `/table/list` | List all tables |
| GET | `/table/{name}` | Get table details |
| GET | `/table/{name}/documents` | Get all documents in table |
| DELETE | `/table/{name}` | Delete table |

### System Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/ping` | Health check |
| GET | `/docs` | OpenAPI documentation |
| GET | `/metrics` | Prometheus metrics |
| DELETE | `/system/self-destruct` | Wipe all data (protected) |

Full API documentation with examples: **http://localhost:8000/docs**

---

## 🚦 Use Cases

### 1. Rapid Prototyping

Start building immediately without database setup:

```python
# No schema, no migrations, just code
client.create(name="prototype", body={"any": "data"})
```

### 2. Real-Time Applications

In-memory speed for live dashboards and analytics:

```python
# Sub-millisecond reads
doc = client.get(user_id)
```

### 3. Microservices

Lightweight database for service-local data:

```yaml
services:
  api:
    image: my-api
  database:
    image: ashfromsky/yaradb:latest
```

### 4. Testing

Clean database state for each test:

```python
@pytest.fixture
def db():
    # Fresh database per test
    client.self_destruct(...)
    yield client
```

### 5. Session Storage

Fast, persistent session management:

```python
client.create(
    name="session",
    body={"user_id": 123, "expires": "2025-01-20"},
    table_name="sessions"
)
```

---

## ⚡ Performance Characteristics

### Read Performance

- **By ID**: O(1) - direct hash lookup
- **Find/Filter**: O(n) - full table scan
- **Combined Documents**: O(1) per source document

### Write Performance

- **Create**: ~1-2ms (in-memory + WAL write)
- **Update**: ~1-2ms (in-memory + WAL write)
- **Archive**: ~1ms (in-memory + WAL write)

### Storage

- **Memory**: ~500 bytes per document (overhead)
- **Disk**: JSON format, ~1KB per document
- **WAL**: Append-only, grows until checkpoint

### Scalability

- **Documents**: Tested with 100K+ documents
- **Concurrent Users**: Single-worker design (use reverse proxy for scaling)
- **Rate Limits**: 10 req/min per endpoint (configurable)

---

## 🔄 Backup & Recovery

### Manual Backup

```bash
# Stop server
docker stop yaradb_server

# Backup data files
cp yaradb_data/yaradb_storage.json backup/
cp yaradb_data/yaradb_wal backup/

# Restart server
docker start yaradb_server
```

### Automatic Checkpoints

YaraDB automatically checkpoints on shutdown:
1. Saves all data to `yaradb_storage.json`
2. Clears WAL file
3. Next startup loads snapshot directly

### Disaster Recovery

If both files are corrupted:
1. Delete `yaradb_storage.json` and `yaradb_wal`
2. Restart server (creates empty database)
3. Restore from your external backups

---

## 🐛 Troubleshooting

### Server won't start

**Check Docker logs:**
```bash
docker logs yaradb_server
```

**Common issues:**
- Port 8000 already in use: Change port mapping
- Permission denied: Check volume mount permissions
- Missing files: Ensure DATA_DIR is writable

### Documents not persisting

**Verify WAL writes:**
```bash
# Check WAL file exists and grows
ls -lh yaradb_data/yaradb_wal
```

**Force checkpoint:**
```bash
# Restart server to trigger checkpoint
docker restart yaradb_server
```

### Version conflicts (409 errors)

**Cause:** Multiple clients updating same document

**Solution:** Re-read document to get latest version:
```python
doc = client.get(doc_id)
client.update(doc_id, version=doc["version"], body=new_data)
```

### High memory usage

**Monitor document count:**
```bash
curl http://localhost:8000/table/list
```

**Solution:** Archive old documents or implement data lifecycle policies

---

## 🤝 Contributing

We welcome contributions! Please see:

- [Contributing Guide](.github/CONTRIBUTING.md)
- [Code of Conduct](.github/CODE_OF_CONDUCT.md)
- [Security Policy](.github/SECURITY.md)

**Quick Start:**

1. Fork the repository
2. Create feature branch: `git checkout -b feature/amazing-feature`
3. Make changes and add tests
4. Run tests: `pytest tests/ -v`
5. Commit: `git commit -m 'Add amazing feature'`
6. Push: `git push origin feature/amazing-feature`
7. Open Pull Request

---

## 📄 License

This project is licensed under the **Server Side Public License (SSPL)**.

© 2025 Tymofii Shchur Viktorovych

See [LICENSE](LICENSE) for full terms.

---

## 🔗 Resources

- **GitHub**: [[github.com/illusiOxd/yaradb](https://github.com/illusiOxd/yaradb)](https://github.com/illusiOxd/yaradb)
- **Docker Hub**: [[hub.docker.com/r/ashfromsky/yaradb](https://hub.docker.com/r/ashfromsky/yaradb)](https://hub.docker.com/r/ashfromsky/yaradb)
- **Python Client**: [[github.com/illusiOxd/yaradb-client-py](https://github.com/illusiOxd/yaradb-client-py)](https://github.com/illusiOxd/yaradb-client-py)
- **Issue Tracker**: [[github.com/illusiOxd/yaradb/issues](https://github.com/illusiOxd/yaradb/issues)](https://github.com/illusiOxd/yaradb/issues)
- **Discussions**: [[github.com/illusiOxd/yaradb/discussions](https://github.com/illusiOxd/yaradb/discussions)](https://github.com/illusiOxd/yaradb/discussions)
- **Notion Docs**: [[YaraDB Documentation](https://www.notion.so/YaraDB-Complete-Documentation-29ed5746db8c80fca39defa67e9d8ef4)](https://www.notion.so/YaraDB-Complete-Documentation-29ed5746db8c80fca39defa67e9d8ef4)

---

## ⭐ Support

If you find YaraDB useful:
- Star the repository on GitHub
- Share it with others
- Report bugs and request features
- Contribute code or documentation

**Made with ❤️ by [[illusiOxd](https://github.com/illusiOxd)](https://github.com/illusiOxd)**