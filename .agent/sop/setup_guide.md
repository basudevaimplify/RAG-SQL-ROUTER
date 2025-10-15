# Complete Setup Guide

## Overview

This guide provides step-by-step instructions to set up and run the RAG + SQL Router application from scratch.

---

## System Requirements

### Hardware Requirements
- **CPU**: 2+ cores recommended
- **RAM**: 4GB minimum, 8GB recommended
- **Disk Space**: 5GB minimum (for dependencies and Docker)
- **Internet**: Required for initial setup and API calls

### Operating System
- **Linux**: Ubuntu 20.04+, Debian 10+, or similar
- **macOS**: 10.15 (Catalina) or later
- **Windows**: Windows 10/11 with WSL2 (for Docker)

---

## Prerequisites

### 1. Python 3.12+

**Check if installed**:
```bash
python --version
# or
python3 --version
```

**Install Python 3.12+**:

**Ubuntu/Debian**:
```bash
sudo apt update
sudo apt install python3.12 python3.12-venv python3-pip
```

**macOS** (using Homebrew):
```bash
brew install python@3.12
```

**Windows**:
- Download from [python.org](https://www.python.org/downloads/)
- During installation, check "Add Python to PATH"

---

### 2. Docker

Docker is required to run Milvus vector database.

**Check if installed**:
```bash
docker --version
```

**Install Docker**:

**Ubuntu/Debian**:
```bash
# Install Docker
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh

# Add your user to docker group (to run without sudo)
sudo usermod -aG docker $USER

# Log out and back in for group changes to take effect
```

**macOS**:
- Download and install [Docker Desktop for Mac](https://www.docker.com/products/docker-desktop)

**Windows**:
- Install [WSL2](https://docs.microsoft.com/en-us/windows/wsl/install)
- Download and install [Docker Desktop for Windows](https://www.docker.com/products/docker-desktop)

**Verify installation**:
```bash
docker run hello-world
```

---

### 3. Git (Optional but Recommended)

**Check if installed**:
```bash
git --version
```

**Install Git**:

**Ubuntu/Debian**:
```bash
sudo apt install git
```

**macOS**:
```bash
brew install git
```

**Windows**:
- Download from [git-scm.com](https://git-scm.com/download/win)

---

## Step-by-Step Setup

### Step 1: Get the Code

**Option A: Clone the repository** (if using Git):
```bash
git clone <repository-url>
cd rag-sql-router
```

**Option B: Download and extract**:
- Download the project as a ZIP file
- Extract to a folder
- Open terminal/command prompt in that folder

---

### Step 2: Install uv (Python Package Manager)

`uv` is a fast Python package manager used by this project.

**Install uv**:

**Linux/macOS**:
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

**Windows** (PowerShell):
```powershell
powershell -c "irm https://astral.sh/uv/install.ps1 | iex"
```

**Verify installation**:
```bash
uv --version
```

**Alternative: Use pip instead**:
If you prefer not to use `uv`, you can use standard `pip`:
```bash
# Create virtual environment
python -m venv venv

# Activate virtual environment
# Linux/macOS:
source venv/bin/activate
# Windows:
venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt  # You'll need to create this from pyproject.toml
```

---

### Step 3: Install Project Dependencies

**Using uv** (recommended):
```bash
uv sync
```

This command will:
- Create a virtual environment
- Install all required packages from `pyproject.toml`
- Lock dependencies in `uv.lock`

**Expected output**:
```
Resolved XX packages in X.XXs
Installed XX packages in X.XXs
```

**If you encounter errors**:
- Ensure Python 3.12+ is installed
- Check internet connection
- Try: `uv sync --reinstall`

---

### Step 4: Set Up Milvus Vector Database

Milvus is the vector database used for document search.

**Download installation script**:
```bash
curl -sfL https://raw.githubusercontent.com/milvus-io/milvus/master/scripts/standalone_embed.sh -o standalone_embed.sh
```

**Make script executable** (Linux/macOS):
```bash
chmod +x standalone_embed.sh
```

**Start Milvus**:
```bash
bash standalone_embed.sh start
```

**Expected output**:
```
Starting Milvus...
Milvus started successfully on port 19530
```

**Verify Milvus is running**:
```bash
docker ps | grep milvus
```

You should see a container running.

**Check Milvus health**:
```bash
curl http://localhost:19530/healthz
```

Expected response: `OK` or similar

**Troubleshooting**:
- **Port 19530 already in use**: Stop the conflicting service or change port in code
- **Docker not running**: Start Docker Desktop or Docker daemon
- **Permission denied**: Run with `sudo` or add user to docker group

---

### Step 5: Configure API Keys

The application requires API keys for external services.

**Create `.env` file**:
```bash
# Linux/macOS:
touch .env

# Windows:
type nul > .env
```

**Edit `.env` file** and add:
```bash
# Required: Cleanlab Codex API Key
CODEX_API_KEY=your_cleanlab_codex_api_key_here

# Optional: OpenRouter API Key (can also be set via UI)
OPENROUTER_API_KEY=your_openrouter_api_key_here
```

**Get API Keys**:

1. **Cleanlab Codex API Key**:
   - Sign up at [Cleanlab Codex](https://cleanlab.ai/codex/)
   - Navigate to API settings
   - Generate a new API key
   - Copy and paste into `.env` file

2. **OpenRouter API Key** (optional):
   - Sign up at [OpenRouter](https://openrouter.ai/)
   - Go to API Keys section
   - Create a new key
   - Copy and paste into `.env` file
   - **Note**: You can also enter this key in the Streamlit UI sidebar

**Security Note**: 
- Never commit `.env` file to version control
- Keep your API keys private
- The `.env` file is already in `.gitignore`

---

### Step 6: Verify Setup

**Check all components**:

1. **Python version**:
```bash
python --version  # Should be 3.12+
```

2. **Dependencies installed**:
```bash
uv pip list  # Should show all packages
```

3. **Milvus running**:
```bash
docker ps | grep milvus  # Should show running container
```

4. **Environment variables**:
```bash
cat .env  # Should show your API keys
```

---

## Running the Application

### Method 1: Streamlit Web Application (Recommended)

**Start the application**:
```bash
streamlit run app.py
```

**Expected output**:
```
You can now view your Streamlit app in your browser.

  Local URL: http://localhost:8501
  Network URL: http://192.168.1.x:8501
```

**Access the application**:
1. Open your web browser
2. Navigate to `http://localhost:8501`
3. You should see the RAG + SQL Router interface

**Using the application**:

1. **Configure API Keys** (if not in `.env`):
   - Look at the sidebar on the left
   - Enter your Codex API Key
   - Enter your OpenRouter API Key
   - Click outside the input fields to save

2. **Explore Database Tab**:
   - Click "Database" tab at the top
   - View city statistics
   - Explore interactive charts
   - Try custom SQL queries

3. **Chat with the Agent**:
   - Click "Chat" tab
   - Enter a query like: "What is the population of Houston, Texas?"
   - Wait for response
   - View which tool was used (SQL or Document)

4. **Upload Documents** (optional):
   - Click "Upload Documents" in sidebar
   - Select PDF, DOCX, PPTX, or TXT files
   - Wait for processing
   - Ask questions about the documents

**Stop the application**:
- Press `Ctrl+C` in the terminal

---

### Method 2: Jupyter Notebook (For Testing)

**Start Jupyter**:
```bash
jupyter notebook notebook.ipynb
```

**Or use JupyterLab**:
```bash
jupyter lab notebook.ipynb
```

**Expected output**:
```
[I 2024-01-01 12:00:00.000 ServerApp] Jupyter Server is running at:
[I 2024-01-01 12:00:00.000 ServerApp] http://localhost:8888/
```

**Using the notebook**:
1. Browser will open automatically
2. Navigate to `notebook.ipynb`
3. Run cells sequentially (Shift+Enter)
4. Follow the instructions in each cell
5. Test queries interactively

**Benefits of notebook**:
- Step-by-step execution
- Easy debugging
- Interactive experimentation
- See intermediate results

---

## First-Time Usage Guide

### Test SQL Queries

**Try these queries in the Chat tab**:

1. **Simple population query**:
   ```
   What is the population of Houston, Texas?
   ```
   Expected: Response with "2,303,000" and tool used: `sql_tool`

2. **Top cities query**:
   ```
   Show me the top 5 most populous cities
   ```
   Expected: List of cities with populations

3. **State-specific query**:
   ```
   How many cities are in California?
   ```
   Expected: Count of California cities

4. **Comparison query**:
   ```
   Which city has a larger population: Houston or Phoenix?
   ```
   Expected: Comparison with population numbers

---

### Test Document Queries

**First, upload a document**:
1. Click "Upload Documents" in sidebar
2. Select a PDF or text file
3. Wait for "Documents processed successfully" message

**Then try these queries**:

1. **General question**:
   ```
   What is the main topic of the document?
   ```
   Expected: Summary with trust score

2. **Specific information**:
   ```
   What does the document say about [specific topic]?
   ```
   Expected: Relevant excerpt with trust score

3. **Out-of-context question**:
   ```
   What is the capital of Mars?
   ```
   Expected: "The provided context does not contain enough information..."

---

### Understanding the Response

**For SQL queries**:
```
🔧 Tool Used: sql_tool

📝 Response:
The population of Houston, Texas is 2,303,000.
```

**For Document queries**:
```
🔧 Tool Used: document_tool

📝 Response:
[Answer based on document content]

🟢 Trust Score: 85.3%
```

**Trust Score Colors**:
- 🟢 Green (70-100%): High confidence, reliable answer
- 🟡 Yellow (50-69%): Medium confidence, use with caution
- 🔴 Red (<50%): Low confidence, answer may be unreliable

---

## Common Issues and Solutions

### Issue 1: "Milvus connection refused"

**Error message**:
```
Connection refused on localhost:19530
```

**Solution**:
```bash
# Check if Milvus is running
docker ps | grep milvus

# If not running, start it
bash standalone_embed.sh start

# Verify it's accessible
curl http://localhost:19530/healthz
```

---

### Issue 2: "CODEX_API_KEY not found"

**Error message**:
```
Warning: CODEX_API_KEY not found. Codex validation will be disabled.
```

**Solution**:
1. Check if `.env` file exists: `ls -la .env`
2. Verify key is in file: `cat .env | grep CODEX_API_KEY`
3. If missing, add it: `echo "CODEX_API_KEY=your_key_here" >> .env`
4. Restart the application

---

### Issue 3: "Module not found" errors

**Error message**:
```
ModuleNotFoundError: No module named 'streamlit'
```

**Solution**:
```bash
# Reinstall dependencies
uv sync --reinstall

# Or if using pip:
pip install -r requirements.txt
```

---

### Issue 4: Port 8501 already in use

**Error message**:
```
OSError: [Errno 48] Address already in use
```

**Solution**:
```bash
# Find process using port 8501
lsof -i :8501  # Linux/macOS
netstat -ano | findstr :8501  # Windows

# Kill the process
kill -9 <PID>  # Linux/macOS
taskkill /PID <PID> /F  # Windows

# Or use a different port
streamlit run app.py --server.port 8502
```

---

### Issue 5: Slow embedding model download

**Symptom**: First run takes a long time

**Explanation**: The embedding model (BAAI/bge-small-en-v1.5) is downloaded on first use (~500MB)

**Solution**:
- Be patient, this only happens once
- Model is cached in `~/.cache/huggingface/`
- Subsequent runs will be fast

**Pre-download the model**:
```bash
python -c "from llama_index.embeddings.huggingface import HuggingFaceEmbedding; HuggingFaceEmbedding(model_name='BAAI/bge-small-en-v1.5')"
```

---

### Issue 6: Docker permission denied (Linux)

**Error message**:
```
permission denied while trying to connect to the Docker daemon socket
```

**Solution**:
```bash
# Add user to docker group
sudo usermod -aG docker $USER

# Log out and back in, or run:
newgrp docker

# Verify
docker ps
```

---

## Stopping the Application

### Stop Streamlit
```bash
# Press Ctrl+C in the terminal where streamlit is running
```

### Stop Milvus
```bash
bash standalone_embed.sh stop
```

### Stop Jupyter
```bash
# Press Ctrl+C in the terminal where jupyter is running
# Then press 'y' to confirm
```

---

## Cleanup and Maintenance

### Clear Milvus Collections
```bash
# Connect to Milvus and drop collections
python -c "
from pymilvus import connections, utility
connections.connect(host='localhost', port='19530')
for collection in utility.list_collections():
    utility.drop_collection(collection)
"
```

### Clear Streamlit Cache
```bash
rm -rf ~/.streamlit/cache
```

### Remove Virtual Environment
```bash
# If using uv
rm -rf .venv

# If using venv
rm -rf venv
```

### Uninstall Milvus
```bash
bash standalone_embed.sh delete
```

---

## Next Steps

After successful setup:

1. **Explore the Documentation**:
   - Read [`.agent/README.md`](.agent/README.md) for full documentation index
   - Review [Project Architecture](.agent/system/project_architecture.md)

2. **Try Advanced Features**:
   - Upload multiple documents
   - Test complex queries
   - Explore database visualizations
   - Monitor trust scores

3. **Customize the System**:
   - Add new tools (see [Adding New Tools](.agent/sop/adding_new_tools.md))
   - Modify prompts
   - Adjust trust score thresholds

4. **Development**:
   - Read [Agent Architecture](.agent/system/agent_architecture.md)
   - Explore the codebase
   - Run tests (see [Running and Testing](.agent/sop/running_and_testing.md))

---

## Quick Reference

### Essential Commands

```bash
# Start Milvus
bash standalone_embed.sh start

# Run Streamlit app
streamlit run app.py

# Run Jupyter notebook
jupyter notebook notebook.ipynb

# Stop Milvus
bash standalone_embed.sh stop

# Install dependencies
uv sync

# Check Milvus status
docker ps | grep milvus
```

### Important Files

- `.env` - API keys (create this)
- `app.py` - Main Streamlit application
- `workflow.py` - Agent workflow logic
- `tools.py` - Tool definitions
- `city_database.sqlite` - SQL database
- `notebook.ipynb` - Interactive testing

### Important URLs

- **Streamlit App**: http://localhost:8501
- **Milvus Health**: http://localhost:19530/healthz
- **Jupyter**: http://localhost:8888

---

## Getting Help

If you encounter issues not covered here:

1. Check the [Troubleshooting section](#common-issues-and-solutions)
2. Review [Running and Testing](.agent/sop/running_and_testing.md)
3. Check logs in the terminal
4. Enable verbose mode for detailed debugging
5. Consult external documentation:
   - [LlamaIndex Docs](https://docs.llamaindex.ai/)
   - [Milvus Docs](https://milvus.io/docs)
   - [Streamlit Docs](https://docs.streamlit.io/)

---

**Congratulations! You're now ready to use the RAG + SQL Router system. Happy querying! 🚀**

---

**Last Updated**: 2025-10-16
