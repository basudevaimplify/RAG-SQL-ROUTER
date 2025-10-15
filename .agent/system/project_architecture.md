# Project Architecture

## Project Overview

**Project Name:** RAG with SQL Router  
**Goal:** A hybrid agentic system that intelligently routes queries to either a Vector DB (RAG) or SQL database, with automatic response validation using Cleanlab Codex.

### Key Innovation
While most AI agent tutorials focus on building agents, this project addresses the critical gap of **ensuring agent outputs are reliable and trustworthy** through automated validation and continuous improvement.

---

## Tech Stack

### Core Framework
- **LlamaIndex** (v0.12.52+): Orchestration framework for RAG and agent workflows
- **Python** (≥3.12): Primary programming language

### LLM & Embeddings
- **OpenRouter**: LLM API gateway (using Alibaba's Qwen model: `qwen/qwen-turbo`)
- **HuggingFace Embeddings**: `BAAI/bge-small-en-v1.5` (384 dimensions)

### Vector Database
- **Milvus** (v2.5.14+): Self-hosted vector database for semantic search
- **URI**: `http://localhost:19530`
- **Dimension**: 384 (matching embedding model)

### SQL Database
- **SQLite**: Local database (`city_database.sqlite`)
- **SQLAlchemy** (v2.0.42+): Database ORM and query engine

### Document Processing
- **Docling**: Simplifies document processing (PDF, DOCX, PPTX, TXT)
- **MarkdownNodeParser**: Parses documents into structured nodes

### Response Validation
- **Cleanlab Codex** (v1.0.26+): Automatic response validation and reliability scoring
  - Detects inaccurate/unhelpful responses
  - Provides trust scores for every response
  - Enables SME (Subject Matter Expert) intervention
  - Real-time validation and analytics

### Frontend
- **Streamlit** (v1.47.1+): Interactive web application
- **Plotly** (v5.0.0+): Data visualizations
- **Pandas** (v2.0.0+): Data manipulation

### Additional Libraries
- **nest-asyncio** (v1.6.0+): Enables nested async operations
- **python-dotenv** (v1.1.1+): Environment variable management
- **torch** (v2.7.1+): PyTorch for embedding models

---

## Project Structure

```
rag-sql-router/
├── app.py                      # Main Streamlit application
├── workflow.py                 # Custom router agent workflow
├── tools.py                    # Tool definitions (SQL & Document query)
├── notebook.ipynb              # Jupyter notebook for testing
├── city_database.sqlite        # SQLite database with city statistics
├── pyproject.toml              # Project dependencies
├── uv.lock                     # Dependency lock file
├── .env                        # Environment variables (API keys)
├── .streamlit/
│   └── config.toml            # Streamlit configuration
├── workflow_all_flows.html    # Workflow visualization
└── README.md                   # Project documentation
```

---

## System Architecture

### High-Level Flow

```
User Query
    ↓
Streamlit UI (app.py)
    ↓
RouterOutputAgentWorkflow (workflow.py)
    ↓
LLM Router Decision
    ↓
    ├─→ SQL Tool (tools.py)
    │   └─→ SQLite Database
    │       └─→ city_stats table
    │
    └─→ Document Tool (tools.py)
        └─→ Vector Search (Milvus)
            └─→ Cleanlab Codex Validation
                └─→ Trust Score + Response
```

### Component Breakdown

#### 1. **Streamlit Application (app.py)**
- **Purpose**: User interface for query input and result display
- **Features**:
  - Chat interface with message history
  - File upload for document ingestion
  - Database visualization tab with interactive charts
  - Custom SQL query interface
  - API key configuration
  - Reset chat functionality

#### 2. **Router Agent Workflow (workflow.py)**
- **Purpose**: Orchestrates query routing and tool execution
- **Architecture**: Event-driven workflow system
- **Key Components**:
  - `InputEvent`: Prepares user message
  - `GatherToolsEvent`: Collects tool calls from LLM
  - `ToolCallEvent`: Executes individual tool
  - `ToolCallEventResult`: Returns tool execution result
  - `StopEvent`: Returns final response

**Workflow Steps**:
1. `prepare_chat()`: Adds user message to chat history
2. `chat()`: LLM decides which tool(s) to use
3. `dispatch_calls()`: Dispatches parallel tool calls
4. `call_tool()`: Executes tool and captures output
5. `gather()`: Collects all tool results and loops back to chat

#### 3. **Tools (tools.py)**

##### SQL Tool
- **Function**: `setup_sql_tool()`
- **Purpose**: Translates natural language to SQL queries
- **Engine**: `NLSQLTableQueryEngine`
- **Database**: SQLite with `city_stats` table
- **Use Case**: Queries about US city population and state data

##### Document Tool
- **Function**: `setup_document_tool()`
- **Purpose**: Semantic search over uploaded documents
- **Pipeline**:
  1. Document loading (PDF, DOCX, PPTX, TXT)
  2. Parsing with MarkdownNodeParser
  3. Embedding generation (BAAI/bge-small-en-v1.5)
  4. Vector storage in Milvus
  5. Query execution with custom prompt
  6. **Cleanlab Codex validation**

**Codex Integration**:
- Creates unique project per session
- Validates query, context, and response
- Returns trust score (0-1 scale)
- Provides expert answers if available
- Guardrails against hallucinations

---

## Database Schema

### city_stats Table (SQLite)

| Column Name | Type    | Description                    |
|-------------|---------|--------------------------------|
| city_name   | TEXT    | Name of the city               |
| state       | TEXT    | US state where city is located |
| population  | INTEGER | Population count               |

**Sample Data**:
- Houston, Texas: 2,303,000
- Multiple cities across various US states

---

## Integration Points

### 1. **OpenRouter API**
- **Endpoint**: OpenRouter API gateway
- **Model**: `qwen/qwen-turbo`
- **Configuration**: Via API key in environment or UI
- **Usage**: LLM reasoning and tool selection

### 2. **Milvus Vector Database**
- **Connection**: `http://localhost:19530`
- **Collection**: Dynamically created per session (`rag_with_sql_{uuid}`)
- **Dimension**: 384
- **Usage**: Vector similarity search for documents

### 3. **Cleanlab Codex**
- **API**: REST API via `cleanlab_codex` Python client
- **Project**: Created per session with unique ID
- **Access Key**: Generated for each project
- **Usage**: Response validation and trust scoring

### 4. **Streamlit**
- **Port**: 8501 (default)
- **Configuration**: `.streamlit/config.toml`
- **Session State**: Manages workflow, messages, and file uploads

---

## Core Functionalities

### 1. **Intelligent Query Routing**
The LLM analyzes user queries and routes them to the appropriate tool:
- **SQL Tool**: For structured data queries (city statistics)
- **Document Tool**: For unstructured document search

### 2. **Document Processing Pipeline**
1. Upload documents via Streamlit UI
2. Extract content using Docling
3. Parse into nodes with MarkdownNodeParser
4. Generate embeddings (384-dim vectors)
5. Store in Milvus vector database
6. Enable semantic search

### 3. **Response Validation (Cleanlab Codex)**
For document queries:
1. Initial RAG response generated
2. Context extracted from source nodes
3. Prompt + context + response sent to Codex
4. Codex validates against context
5. Trust score calculated (0-1)
6. Guardrails applied if score too low
7. Expert answer used if available

**Trust Score Interpretation**:
- 🟢 ≥70%: High confidence
- 🟡 50-69%: Medium confidence
- 🔴 <50%: Low confidence

### 4. **Database Visualization**
Interactive Streamlit tab with:
- Summary metrics (total cities, population, states)
- Top cities by population
- State distribution charts
- Searchable data table
- Custom SQL query interface
- Data export (CSV download)

### 5. **Chat History Management**
- Maintains conversation context
- Supports multi-turn conversations
- Reset functionality to clear context
- Prevents context pollution between queries

---

## Workflow Execution Model

### Async Event-Driven Architecture
- **Concurrency**: Supports parallel tool calls
- **Timeout**: 120 seconds default
- **Error Handling**: Graceful degradation on failures
- **Cancellation**: Handles async cancellation

### Chat History Persistence
- Stored in workflow instance
- Includes user messages, AI responses, and tool outputs
- Cleared on workflow reset
- Used for context in multi-turn conversations

---

## Environment Configuration

### Required Environment Variables
```bash
CODEX_API_KEY=<your_cleanlab_codex_api_key>
```

### Optional Configuration
- OpenRouter API key (can be set via UI)
- Milvus URI (defaults to localhost:19530)

---

## Deployment Requirements

### Prerequisites
1. **Python 3.12+**
2. **Milvus Docker Container**:
   ```bash
   curl -sfL https://raw.githubusercontent.com/milvus-io/milvus/master/scripts/standalone_embed.sh -o standalone_embed.sh
   bash standalone_embed.sh start
   ```
3. **Dependencies**: Install via `uv sync`

### Running the Application
```bash
streamlit run app.py
```
Access at: `http://localhost:8501`

### Running the Notebook
```bash
jupyter notebook notebook.ipynb
```

---

## Performance Considerations

### Vector Search
- **Similarity Top-K**: 3 (retrieves top 3 most relevant chunks)
- **Embedding Dimension**: 384 (balance between speed and accuracy)
- **Collection Management**: Unique collection per session

### LLM Calls
- **Model**: Qwen Turbo (fast inference)
- **Parallel Tool Calls**: Enabled for efficiency
- **Timeout**: 60 seconds per query

### Caching
- **Streamlit Cache**: Model initialization cached
- **Session State**: Workflow and file uploads persisted

---

## Security Considerations

1. **API Keys**: Stored in `.env` file (not committed to git)
2. **File Uploads**: Stored in temporary directory
3. **Database**: Local SQLite (no external exposure)
4. **Milvus**: Local deployment (no external access)

---

## Related Documentation
- [Database Schema](./database_schema.md) - Detailed database structure
- [Agent Architecture](./agent_architecture.md) - Deep dive into workflow system
- [Cleanlab Codex Integration](./codex_integration.md) - Validation system details

---

**Last Updated**: 2025-10-16
