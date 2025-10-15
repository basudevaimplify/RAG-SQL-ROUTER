# SOP: Running and Testing the Application

## Overview

This document provides standard operating procedures for running, testing, and debugging the RAG + SQL Router application.

---

## Prerequisites

### System Requirements
- Python 3.12 or higher
- Docker (for Milvus)
- 4GB+ RAM
- 2GB+ disk space

### Required Services
- Milvus vector database (running on port 19530)

---

## Initial Setup

### Step 1: Install Milvus

**Using Docker**:
```bash
# Download installation script
curl -sfL https://raw.githubusercontent.com/milvus-io/milvus/master/scripts/standalone_embed.sh -o standalone_embed.sh

# Start Milvus
bash standalone_embed.sh start
```

**Verify Installation**:
```bash
# Check if Milvus is running
docker ps | grep milvus

# Expected output: Container running on port 19530
```

**Troubleshooting**:
- If port 19530 is in use: Stop conflicting service or change port in code
- If Docker not installed: Install Docker Desktop or Docker Engine

---

### Step 2: Install Dependencies

**Using uv (recommended)**:
```bash
# Install uv if not already installed
curl -LsSf https://astral.sh/uv/install.sh | sh

# Install project dependencies
uv sync
```

**Using pip (alternative)**:
```bash
# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt  # If requirements.txt exists
# OR
pip install -e .
```

**Verify Installation**:
```bash
# Check Python version
python --version  # Should be 3.12+

# Check installed packages
uv pip list  # or: pip list
```

---

### Step 3: Configure Environment Variables

**Create .env file**:
```bash
# Copy example or create new
touch .env
```

**Add API keys**:
```bash
# .env file
CODEX_API_KEY=your_cleanlab_codex_api_key_here
```

**Optional** (can also be set via UI):
```bash
OPENROUTER_API_KEY=your_openrouter_api_key_here
```

**Security Note**: Never commit `.env` file to git

---

## Running the Application

### Method 1: Streamlit App (Recommended)

**Start the app**:
```bash
streamlit run app.py
```

**Expected output**:
```
You can now view your Streamlit app in your browser.

Local URL: http://localhost:8501
Network URL: http://192.168.1.x:8501
```

**Access the app**:
- Open browser to `http://localhost:8501`
- Configure API keys in sidebar (if not in .env)
- Upload documents or query database

**Stop the app**:
- Press `Ctrl+C` in terminal

---

### Method 2: Jupyter Notebook

**Start Jupyter**:
```bash
jupyter notebook notebook.ipynb
```

**Run cells sequentially**:
1. Setup and configuration
2. LLM and embedding configuration
3. SQL database setup
4. Document query engine setup
5. Cleanlab Codex integration
6. Workflow initialization
7. Test queries

**Benefits**:
- Interactive testing
- Step-by-step debugging
- Easy experimentation

---

## Testing Procedures

### Unit Testing

#### Test SQL Tool
```python
# test_sql_tool.py
from tools import setup_sql_tool

def test_sql_tool():
    tool = setup_sql_tool()
    result = tool.call(input="What is the population of Houston, Texas?")
    assert "2,303,000" in str(result)
    print("✅ SQL tool test passed")

test_sql_tool()
```

#### Test Document Tool
```python
# test_document_tool.py
from tools import setup_document_tool
import tempfile
import os

def test_document_tool():
    # Create test document
    with tempfile.TemporaryDirectory() as tmpdir:
        test_file = os.path.join(tmpdir, "test.txt")
        with open(test_file, "w") as f:
            f.write("The capital of France is Paris.")
        
        # Setup tool
        tool = setup_document_tool(tmpdir, session_id="test")
        
        # Test query
        result = tool.call(query="What is the capital of France?")
        assert "Paris" in str(result["response"])
        print("✅ Document tool test passed")

test_document_tool()
```

---

### Integration Testing

#### Test Workflow
```python
# test_workflow.py
import asyncio
from workflow import RouterOutputAgentWorkflow
from tools import setup_sql_tool, setup_document_tool

async def test_workflow():
    # Initialize tools
    sql_tool = setup_sql_tool()
    docs_tool = setup_document_tool("data", session_id="test")
    
    # Initialize workflow
    workflow = RouterOutputAgentWorkflow(
        tools=[sql_tool, docs_tool],
        verbose=True,
        timeout=120
    )
    
    # Test SQL query
    result = await workflow.run(message="What is the population of Houston?")
    assert "2,303,000" in result
    print("✅ SQL workflow test passed")
    
    # Test document query
    result = await workflow.run(message="What is in the uploaded documents?")
    assert len(result) > 0
    print("✅ Document workflow test passed")

asyncio.run(test_workflow())
```

---

### End-to-End Testing

#### Test via Streamlit UI

**Test Case 1: SQL Query**
1. Start app: `streamlit run app.py`
2. Navigate to "Chat" tab
3. Enter query: "What is the population of Houston, Texas?"
4. Verify response contains "2,303,000"
5. Check tool used: Should be `sql_tool`

**Test Case 2: Document Query**
1. Upload a PDF document
2. Wait for processing to complete
3. Enter query: "What is the main topic of the document?"
4. Verify response is relevant
5. Check tool used: Should be `document_tool`
6. Verify trust score is displayed

**Test Case 3: Database Visualization**
1. Navigate to "Database" tab
2. Verify metrics are displayed
3. Test search functionality
4. Test sorting
5. Test custom SQL query
6. Download CSV and verify

---

## Debugging

### Enable Verbose Mode

**In workflow**:
```python
workflow = RouterOutputAgentWorkflow(
    tools=[sql_tool, docs_tool],
    verbose=True,  # Enable detailed logging
    timeout=120
)
```

**Expected output**:
```
Running step prepare_chat
Step prepare_chat produced event InputEvent
Running step chat
Chat message: None
Calling function sql_tool with msg {'input': 'What is the population of Houston?'}
Tool sql_tool returned: 'The population of Houston, Texas is 2,303,000.'
```

---

### Check Logs

**Streamlit logs**:
```bash
# Logs appear in terminal where streamlit is running
# Look for errors, warnings, or debug messages
```

**Python logging**:
```python
import logging
logging.basicConfig(level=logging.DEBUG)
```

---

### Common Issues

#### Issue 1: Milvus Connection Error
**Error**: `Connection refused on localhost:19530`

**Solution**:
```bash
# Check if Milvus is running
docker ps | grep milvus

# If not running, start it
bash standalone_embed.sh start

# Verify connection
curl http://localhost:19530/healthz
```

---

#### Issue 2: API Key Error
**Error**: `CODEX_API_KEY not found`

**Solution**:
```bash
# Check .env file exists
ls -la .env

# Verify key is set
cat .env | grep CODEX_API_KEY

# If missing, add it
echo "CODEX_API_KEY=your_key_here" >> .env

# Restart app
```

---

#### Issue 3: Model Download Slow
**Error**: Embedding model download takes too long

**Solution**:
```bash
# Pre-download model
python -c "from llama_index.embeddings.huggingface import HuggingFaceEmbedding; HuggingFaceEmbedding(model_name='BAAI/bge-small-en-v1.5')"

# Model cached in ~/.cache/huggingface/
```

---

#### Issue 4: Out of Memory
**Error**: `RuntimeError: CUDA out of memory` or system slowdown

**Solution**:
```python
# Use CPU for embeddings
import torch
torch.set_num_threads(2)  # Limit CPU threads

# Or reduce batch size in embedding generation
```

---

#### Issue 5: Workflow Timeout
**Error**: `Workflow timed out after 120 seconds`

**Solution**:
```python
# Increase timeout
workflow = RouterOutputAgentWorkflow(
    tools=[sql_tool, docs_tool],
    timeout=300,  # 5 minutes
)

# Or optimize query
# - Reduce similarity_top_k
# - Use faster LLM model
```

---

## Performance Testing

### Measure Query Latency

```python
import time
import asyncio

async def measure_latency():
    start = time.time()
    result = await workflow.run(message="Test query")
    end = time.time()
    print(f"Latency: {end - start:.2f} seconds")

asyncio.run(measure_latency())
```

**Expected latencies**:
- SQL query: 1-3 seconds
- Document query (without Codex): 2-4 seconds
- Document query (with Codex): 3-6 seconds

---

### Load Testing

```python
import asyncio
import time

async def load_test(num_queries=10):
    queries = ["What is the population of Houston?"] * num_queries
    
    start = time.time()
    tasks = [workflow.run(message=q) for q in queries]
    results = await asyncio.gather(*tasks)
    end = time.time()
    
    print(f"Total time: {end - start:.2f} seconds")
    print(f"Avg time per query: {(end - start) / num_queries:.2f} seconds")
    print(f"Queries per second: {num_queries / (end - start):.2f}")

asyncio.run(load_test())
```

---

## Monitoring

### Check System Resources

**CPU usage**:
```bash
top -p $(pgrep -f streamlit)
```

**Memory usage**:
```bash
ps aux | grep streamlit
```

**Milvus status**:
```bash
docker stats $(docker ps -q --filter ancestor=milvusdb/milvus)
```

---

### Application Metrics

**In Streamlit**:
- Session state size: `st.session_state`
- Message count: `len(st.session_state.messages)`
- Workflow status: `st.session_state.workflow`

**In Codex Dashboard**:
- Trust score distribution
- Guardrail trigger rate
- Query volume

---

## Cleanup

### Stop Services

**Stop Streamlit**:
```bash
# Press Ctrl+C in terminal
```

**Stop Milvus**:
```bash
bash standalone_embed.sh stop
```

**Stop Jupyter**:
```bash
# Press Ctrl+C in terminal
```

---

### Clear Data

**Clear Milvus collections**:
```python
from pymilvus import connections, utility

connections.connect(host="localhost", port="19530")
collections = utility.list_collections()
for collection in collections:
    utility.drop_collection(collection)
```

**Clear Streamlit cache**:
```bash
rm -rf ~/.streamlit/cache
```

**Clear temporary files**:
```bash
# Streamlit creates temp directories
# They're auto-cleaned on restart
```

---

## Best Practices

### Development Workflow
1. Start Milvus first
2. Test tools independently
3. Test workflow in notebook
4. Test in Streamlit UI
5. Monitor logs for errors

### Testing Workflow
1. Write unit tests for new tools
2. Test edge cases
3. Measure performance
4. Verify error handling
5. Test with real documents

### Debugging Workflow
1. Enable verbose mode
2. Check logs
3. Test components independently
4. Use breakpoints in IDE
5. Verify API keys and connections

---

## Related Documentation
- [Project Architecture](../system/project_architecture.md) - System overview
- [Adding New Tools](./adding_new_tools.md) - Tool development
- [Agent Architecture](../system/agent_architecture.md) - Workflow details

---

**Last Updated**: 2025-10-16
