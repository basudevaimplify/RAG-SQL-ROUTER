# System Requirements

## Overview

This document outlines all requirements needed to run the RAG + SQL Router application.

---

## Hardware Requirements

### Minimum Specifications
| Component | Requirement | Notes |
|-----------|-------------|-------|
| CPU | 2 cores | 4+ cores recommended for better performance |
| RAM | 4 GB | 8 GB recommended, especially for large documents |
| Disk Space | 5 GB | Includes Docker, dependencies, and models |
| Internet | Required | For initial setup and API calls |

### Recommended Specifications
| Component | Requirement | Benefits |
|-----------|-------------|----------|
| CPU | 4+ cores | Faster embedding generation |
| RAM | 8+ GB | Handle larger documents and multiple queries |
| Disk Space | 10+ GB | Room for multiple document collections |
| SSD | Preferred | Faster database operations |

---

## Software Requirements

### Operating System

**Supported Platforms:**
- ✅ **Linux**: Ubuntu 20.04+, Debian 10+, CentOS 8+, or similar
- ✅ **macOS**: 10.15 (Catalina) or later
- ✅ **Windows**: Windows 10/11 with WSL2

**Notes:**
- Windows users must install WSL2 for Docker support
- Linux is recommended for production deployments
- macOS works well for development

---

### Core Dependencies

#### 1. Python
**Version**: 3.12 or higher  
**Why**: Project uses modern Python features and type hints  
**Check**: `python --version`

**Installation:**
- **Ubuntu/Debian**: `sudo apt install python3.12`
- **macOS**: `brew install python@3.12`
- **Windows**: Download from [python.org](https://www.python.org/downloads/)

---

#### 2. Docker
**Version**: 20.10 or higher  
**Why**: Required to run Milvus vector database  
**Check**: `docker --version`

**Installation:**
- **Ubuntu/Debian**: `curl -fsSL https://get.docker.com | sh`
- **macOS**: [Docker Desktop for Mac](https://www.docker.com/products/docker-desktop)
- **Windows**: [Docker Desktop for Windows](https://www.docker.com/products/docker-desktop) + WSL2

**Docker Compose**: Included with Docker Desktop, or install separately on Linux

---

#### 3. uv (Python Package Manager)
**Version**: Latest  
**Why**: Fast, reliable dependency management  
**Check**: `uv --version`

**Installation:**
- **Linux/macOS**: `curl -LsSf https://astral.sh/uv/install.sh | sh`
- **Windows**: `powershell -c "irm https://astral.sh/uv/install.ps1 | iex"`

**Alternative**: Can use standard `pip` instead

---

### Optional Dependencies

#### Git
**Why**: For cloning repository and version control  
**Check**: `git --version`

**Installation:**
- **Ubuntu/Debian**: `sudo apt install git`
- **macOS**: `brew install git`
- **Windows**: [git-scm.com](https://git-scm.com/download/win)

---

## API Keys

### Required

#### Cleanlab Codex API Key
**Purpose**: Response validation and trust scoring  
**Get it**: [cleanlab.ai/codex](https://cleanlab.ai/codex/)  
**Cost**: Check Cleanlab pricing page  
**Configuration**: Add to `.env` file as `CODEX_API_KEY`

**Why Required**: Core feature of the system - validates RAG responses

---

### Optional

#### OpenRouter API Key
**Purpose**: Access to LLM (Qwen model)  
**Get it**: [openrouter.ai](https://openrouter.ai/)  
**Cost**: Pay-per-use, typically $0.001-0.01 per query  
**Configuration**: Add to `.env` file or enter in UI

**Why Optional**: Can be configured via Streamlit UI instead of `.env` file

---

## Python Dependencies

### Core Libraries

All dependencies are managed via `pyproject.toml` and installed with `uv sync`.

**Key Dependencies:**

| Package | Version | Purpose |
|---------|---------|---------|
| cleanlab-codex | ≥1.0.26 | Response validation |
| llama-index | ≥0.12.52 | RAG orchestration |
| llama-index-llms-openrouter | ≥0.3.2 | LLM integration |
| llama-index-embeddings-huggingface | ≥0.5.5 | Text embeddings |
| llama-index-vector-stores-milvus | ≥0.8.7 | Vector database |
| streamlit | ≥1.47.1 | Web UI |
| sqlalchemy | ≥2.0.42 | SQL database |
| pymilvus | ≥2.5.14 | Milvus client |
| torch | ≥2.7.1 | PyTorch for embeddings |
| pandas | ≥2.0.0 | Data manipulation |
| plotly | ≥5.0.0 | Visualizations |

**Total Size**: ~2-3 GB (includes PyTorch and models)

---

## External Services

### Milvus Vector Database

**Deployment**: Docker container (self-hosted)  
**Port**: 19530  
**Memory**: ~500 MB - 2 GB depending on data  
**Storage**: Varies by document count

**Installation**:
```bash
curl -sfL https://raw.githubusercontent.com/milvus-io/milvus/master/scripts/standalone_embed.sh -o standalone_embed.sh
bash standalone_embed.sh start
```

**Why Required**: Stores document embeddings for semantic search

---

### Embedding Model

**Model**: BAAI/bge-small-en-v1.5  
**Size**: ~500 MB  
**Download**: Automatic on first run  
**Cache Location**: `~/.cache/huggingface/`

**Why Required**: Converts text to vectors for similarity search

---

## Network Requirements

### Ports

| Port | Service | Purpose | Access |
|------|---------|---------|--------|
| 8501 | Streamlit | Web UI | localhost |
| 19530 | Milvus | Vector DB | localhost |
| 8888 | Jupyter | Notebook (optional) | localhost |

**Firewall**: No external ports need to be opened (all services run locally)

---

### Internet Access

**Required For:**
- Initial setup (downloading dependencies)
- API calls (Cleanlab Codex, OpenRouter)
- Model downloads (embedding model)

**Bandwidth:**
- Initial setup: ~3-4 GB download
- Runtime: Minimal (API calls only)

**Offline Mode**: Not supported (requires API access)

---

## Storage Requirements

### Disk Space Breakdown

| Component | Size | Notes |
|-----------|------|-------|
| Python dependencies | 2-3 GB | Includes PyTorch |
| Docker images (Milvus) | 1-2 GB | Vector database |
| Embedding model | 500 MB | Cached locally |
| SQLite database | <10 MB | Sample city data |
| Document storage | Varies | Depends on uploads |
| Milvus data | Varies | Grows with documents |

**Total Minimum**: ~5 GB  
**Recommended**: 10+ GB for comfortable usage

---

## Performance Considerations

### CPU

**Embedding Generation**: CPU-intensive  
- 2 cores: ~5-10 seconds per document page
- 4 cores: ~2-5 seconds per document page
- 8+ cores: <2 seconds per document page

**Recommendation**: 4+ cores for better experience

---

### RAM

**Memory Usage:**
- Base application: ~500 MB
- Milvus: ~500 MB - 2 GB
- Embedding model: ~1 GB
- Document processing: ~500 MB per large document

**Minimum**: 4 GB (may struggle with large documents)  
**Recommended**: 8 GB (comfortable for most use cases)  
**Optimal**: 16+ GB (handle large documents easily)

---

### GPU

**Not Required**: System runs on CPU  
**Optional**: Can use GPU for faster embeddings if available  
**Configuration**: Automatic detection by PyTorch

---

## Browser Requirements

### Supported Browsers

**For Streamlit UI:**
- ✅ Chrome 90+
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Edge 90+

**Features Used:**
- JavaScript (required)
- WebSockets (for real-time updates)
- Local storage (for session state)

---

## Development Requirements

### Additional Tools (Optional)

**For Development:**
- Code editor (VS Code, PyCharm, etc.)
- Jupyter Notebook/Lab
- Git for version control

**For Testing:**
- pytest (included in dev dependencies)
- Coverage tools

---

## Environment Variables

### Required

```bash
CODEX_API_KEY=your_cleanlab_codex_api_key
```

### Optional

```bash
OPENROUTER_API_KEY=your_openrouter_api_key  # Can be set in UI
```

### Configuration File

**Location**: `.env` in project root  
**Format**: KEY=value (one per line)  
**Security**: Never commit to version control

---

## Compatibility Matrix

### Python Versions

| Version | Status | Notes |
|---------|--------|-------|
| 3.12+ | ✅ Supported | Recommended |
| 3.11 | ⚠️ May work | Not tested |
| 3.10 | ❌ Not supported | Missing features |
| <3.10 | ❌ Not supported | Too old |

---

### Operating Systems

| OS | Status | Notes |
|---------|--------|-------|
| Ubuntu 20.04+ | ✅ Fully supported | Recommended for production |
| Debian 10+ | ✅ Fully supported | Similar to Ubuntu |
| macOS 10.15+ | ✅ Fully supported | Great for development |
| Windows 10/11 + WSL2 | ✅ Supported | Requires WSL2 for Docker |
| Windows (native) | ⚠️ Limited | Docker Desktop required |

---

## Quick Checklist

Before starting, ensure you have:

- [ ] Python 3.12 or higher installed
- [ ] Docker installed and running
- [ ] At least 5 GB free disk space
- [ ] At least 4 GB RAM available
- [ ] Internet connection
- [ ] Cleanlab Codex API key
- [ ] OpenRouter API key (optional)

**Ready?** Proceed to [Setup Guide](.agent/sop/setup_guide.md)

---

## Troubleshooting Requirements

### Check Python Version
```bash
python --version
# Should show 3.12.x or higher
```

### Check Docker
```bash
docker --version
docker ps
# Should show version and running containers
```

### Check Disk Space
```bash
df -h .  # Linux/macOS
# Should show at least 5 GB free
```

### Check RAM
```bash
free -h  # Linux
# Should show at least 4 GB available
```

---

## Related Documentation

- [Setup Guide](.agent/sop/setup_guide.md) - Installation instructions
- [Getting Started](.agent/GETTING_STARTED.md) - Quick start
- [Running and Testing](.agent/sop/running_and_testing.md) - Testing procedures

---

**Last Updated**: 2025-10-16
