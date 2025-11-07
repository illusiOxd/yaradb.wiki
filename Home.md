<html><head></head><body><h1>Welcome to YaraDB Wiki 📦</h1>
<p><strong>An intelligent, in-memory-first Document Database with WAL persistence</strong></p>
<p>Built with Python, FastAPI &amp; Pydantic</p>
<hr>
<h2>📚 Documentation</h2>
<h3>Getting Started</h3>
<ul>
<li><strong><a>Complete Guide</a></strong> - Full documentation (100+ sections)</li>
<li><strong><a>Quick Start</a></strong> - Get running in 5 minutes</li>
<li><strong><a>Installation</a></strong> - Setup options</li>
</ul>
<h3>Using YaraDB</h3>
<ul>
<li><strong><a>API Reference</a></strong> - All endpoints with examples</li>
<li><strong><a>Usage Examples</a></strong> - Python, JavaScript, cURL</li>
<li><strong><a>Architecture</a></strong> - How YaraDB works internally</li>
</ul>
<h3>Development</h3>
<ul>
<li><strong><a>Development Guide</a></strong> - Contributing &amp; testing</li>
<li><strong><a>Deployment</a></strong> - Docker, production tips</li>
<li><strong><a>FAQ</a></strong> - Common questions</li>
</ul>
<hr>
<h2>🚀 Quick Start</h2>
<h3>Docker (Recommended)</h3>
<pre><code class="language-bash">docker run -d -p 8000:8000 \
  -v $(pwd)/yaradb_data:/data \
  -e DATA_DIR=/data \
  --name yaradb_server \
  ashfromsky/yaradb:latest
</code></pre>
<h3>Verify Installation</h3>
<pre><code class="language-bash">curl http://localhost:8000/ping
# Response: {"status":"alive"}
</code></pre>
<h3>Create Your First Document</h3>
<pre><code class="language-bash">curl -X POST http://localhost:8000/document/create \
  -H "Content-Type: application/json" \
  -d '{
    "name": "user_account",
    "body": {"username": "alice", "email": "alice@example.com"}
  }'
</code></pre>
<hr>
<h2>⚡ Core Features</h2>

Feature | Description
-- | --
Optimistic Concurrency Control | Version-based updates prevent lost writes
WAL Persistence | Crash-safe durability with Write-Ahead Log
Soft Deletes | Archive documents without destroying data
Data Integrity | Automatic SHA-256 hashing of document bodies
Fast Reads | O(1) document retrieval by ID


<hr>
<h2>📖 Documentation Overview</h2>
<h3>For Users</h3>
<ul>
<li>Start with <strong><a>Quick Start</a></strong> to get YaraDB running</li>
<li>Read <strong><a>API Reference</a></strong> to understand all endpoints</li>
<li>Check <strong><a>Usage Examples</a></strong> for code samples</li>
</ul>
<h3>For Developers</h3>
<ul>
<li>Read <strong><a>Architecture</a></strong> to understand internals</li>
<li>Follow <strong><a>Development Guide</a></strong> to contribute</li>
<li>See <strong><a>Deployment</a></strong> for production tips</li>
</ul>
<h3>Need Help?</h3>
<ul>
<li>Check the <strong><a>FAQ</a></strong></li>
<li>Open an <a href="https://github.com/illusiOxd/yaradb/issues">Issue</a></li>
<li>Join <a href="https://github.com/illusiOxd/yaradb/discussions">Discussions</a></li>
</ul>
<hr>
<h2>🔗 Quick Links</h2>
<ul>
<li><strong>GitHub Repository:</strong> https://github.com/illusiOxd/yaradb</li>
<li><strong>Docker Hub:</strong> https://hub.docker.com/r/ashfromsky/yaradb</li>
<li><strong>Issues:</strong> https://github.com/illusiOxd/yaradb/issues</li>
<li><strong>Discussions:</strong> https://github.com/illusiOxd/yaradb/discussions</li>
</ul>
<hr>
<h2>📊 System Requirements</h2>
<ul>
<li><strong>Docker:</strong> 20.10+ (recommended)</li>
<li><strong>Python:</strong> 3.11+ (for local development)</li>
<li><strong>RAM:</strong> 100MB minimum, 2GB recommended</li>
<li><strong>Disk:</strong> 100MB for storage files</li>
</ul>
<hr>
<h2>📜 License</h2>
<p>MIT License - Copyright (c) 2025 Tymofii Shchur Viktorovych</p>
<hr>
<p><strong>Made with ❤️ for developers who need simple, reliable document storage</strong></p></body></html># Welcome to YaraDB Wiki 📦

**An intelligent, in-memory-first Document Database with WAL persistence**

Built with Python, FastAPI & Pydantic

---

## 📚 Documentation

### Getting Started
- **[Complete Guide](Complete-Guide)** - Full documentation (100+ sections)
- **[Quick Start](Quick-Start)** - Get running in 5 minutes
- **[Installation](Installation)** - Setup options

### Using YaraDB
- **[API Reference](API-Reference)** - All endpoints with examples
- **[Usage Examples](Usage-Examples)** - Python, JavaScript, cURL
- **[Architecture](Architecture)** - How YaraDB works internally

### Development
- **[Development Guide](Development)** - Contributing & testing
- **[Deployment](Deployment)** - Docker, production tips
- **[FAQ](FAQ)** - Common questions

---

## 🚀 Quick Start

### Docker (Recommended)

```bash
docker run -d -p 8000:8000 \
  -v $(pwd)/yaradb_data:/data \
  -e DATA_DIR=/data \
  --name yaradb_server \
  ashfromsky/yaradb:latest
```

### Verify Installation

```bash
curl http://localhost:8000/ping
# Response: {"status":"alive"}
```

### Create Your First Document

```bash
curl -X POST http://localhost:8000/document/create \
  -H "Content-Type: application/json" \
  -d '{
    "name": "user_account",
    "body": {"username": "alice", "email": "alice@example.com"}
  }'
```

---

## ⚡ Core Features

| Feature | Description |
|---------|-------------|
| **Optimistic Concurrency Control** | Version-based updates prevent lost writes |
| **WAL Persistence** | Crash-safe durability with Write-Ahead Log |
| **Soft Deletes** | Archive documents without destroying data |
| **Data Integrity** | Automatic SHA-256 hashing of document bodies |
| **Fast Reads** | O(1) document retrieval by ID |

---

## 📖 Documentation Overview

### For Users
- Start with **[Quick Start](Quick-Start)** to get YaraDB running
- Read **[API Reference](API-Reference)** to understand all endpoints
- Check **[Usage Examples](Usage-Examples)** for code samples

### For Developers
- Read **[Architecture](Architecture)** to understand internals
- Follow **[Development Guide](Development)** to contribute
- See **[Deployment](Deployment)** for production tips

### Need Help?
- Check the **[FAQ](FAQ)**
- Open an [[Issue](https://github.com/illusiOxd/yaradb/issues)](https://github.com/illusiOxd/yaradb/issues)
- Join [[Discussions](https://github.com/illusiOxd/yaradb/discussions)](https://github.com/illusiOxd/yaradb/discussions)

---

## 🔗 Quick Links

- **GitHub Repository:** https://github.com/illusiOxd/yaradb
- **Docker Hub:** https://hub.docker.com/r/ashfromsky/yaradb
- **Issues:** https://github.com/illusiOxd/yaradb/issues
- **Discussions:** https://github.com/illusiOxd/yaradb/discussions

---

## 📊 System Requirements

- **Docker:** 20.10+ (recommended)
- **Python:** 3.11+ (for local development)
- **RAM:** 100MB minimum, 2GB recommended
- **Disk:** 100MB for storage files

---

## 📜 License

SSPL License - Copyright (c) 2025 Tymofii Shchur Viktorovych

---

**Made with ❤️ for developers who need simple, reliable document storage**