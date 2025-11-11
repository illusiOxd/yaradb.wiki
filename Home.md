# Welcome to YaraDB Wiki 📦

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