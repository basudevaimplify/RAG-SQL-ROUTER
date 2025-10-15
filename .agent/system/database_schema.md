# Database Schema

## Overview

This document describes the database structure used in the RAG + SQL Router system. The system uses two types of databases: a relational SQLite database for structured data and a vector database (Milvus) for semantic search.

---

## SQLite Database

### Database File
**Location**: `city_database.sqlite` (root directory)  
**Engine**: SQLite 3  
**Connection**: `sqlite:///city_database.sqlite`

---

### Table: city_stats

#### Purpose
Stores population statistics for cities across the United States.

#### Schema

| Column Name | Data Type | Constraints | Description |
|-------------|-----------|-------------|-------------|
| city_name   | TEXT      | NOT NULL    | Name of the city |
| state       | TEXT      | NOT NULL    | US state where the city is located |
| population  | INTEGER   | NOT NULL    | Population count of the city |

#### Sample Data

| city_name | state | population |
|-----------|-------|------------|
| Houston   | Texas | 2,303,000  |
| Phoenix   | Arizona | 1,680,000 |
| Philadelphia | Pennsylvania | 1,584,000 |
| San Antonio | Texas | 1,547,000 |
| San Diego | California | 1,423,000 |

#### Indexes
- No explicit indexes defined (SQLite auto-indexes primary key if defined)
- Query performance adequate for dataset size

#### Statistics
- **Total Cities**: Varies (multiple cities across US states)
- **States Covered**: Multiple US states
- **Population Range**: Varies from smaller cities to major metropolitan areas

---

### SQL Query Patterns

#### Common Queries

**1. Get Population of Specific City**
```sql
SELECT population 
FROM city_stats 
WHERE city_name = 'Houston' AND state = 'Texas';
```

**2. Top N Cities by Population**
```sql
SELECT city_name, state, population 
FROM city_stats 
ORDER BY population DESC 
LIMIT 10;
```

**3. Cities in Specific State**
```sql
SELECT city_name, population 
FROM city_stats 
WHERE state = 'California'
ORDER BY population DESC;
```

**4. Cities with Population Above Threshold**
```sql
SELECT city_name, state, population 
FROM city_stats 
WHERE population > 1000000
ORDER BY population DESC;
```

**5. State Statistics**
```sql
SELECT state, COUNT(*) as city_count, SUM(population) as total_population
FROM city_stats 
GROUP BY state 
ORDER BY total_population DESC;
```

**6. Average Population by State**
```sql
SELECT state, AVG(population) as avg_population 
FROM city_stats 
GROUP BY state 
ORDER BY avg_population DESC;
```

---

### Natural Language to SQL Examples

The NLSQLTableQueryEngine translates natural language queries to SQL:

| Natural Language Query | Generated SQL |
|------------------------|---------------|
| "What is the population of Houston, Texas?" | `SELECT population FROM city_stats WHERE city_name = 'Houston' AND state = 'Texas'` |
| "Which cities have more than 1 million people?" | `SELECT city_name, state FROM city_stats WHERE population > 1000000` |
| "Show me the top 5 most populous cities" | `SELECT city_name, state, population FROM city_stats ORDER BY population DESC LIMIT 5` |
| "How many cities are in California?" | `SELECT COUNT(*) FROM city_stats WHERE state = 'California'` |
| "What's the average population of cities in Texas?" | `SELECT AVG(population) FROM city_stats WHERE state = 'Texas'` |

---

## Milvus Vector Database

### Connection
**URI**: `http://localhost:19530`  
**Type**: Self-hosted Milvus instance  
**Deployment**: Docker container

---

### Collection Structure

#### Dynamic Collections
Collections are created dynamically per session with unique names:
```python
collection_name = f"rag_with_sql_{uuid.uuid4().hex}"
```

**Example**: `rag_with_sql_a3f7b2c1d4e5f6a7b8c9d0e1f2a3b4c5`

#### Schema

| Field Name | Data Type | Dimension | Description |
|------------|-----------|-----------|-------------|
| id         | INT64     | -         | Auto-generated unique identifier |
| embedding  | FLOAT_VECTOR | 384   | Document chunk embedding |
| text       | VARCHAR   | -         | Original text content |
| metadata   | JSON      | -         | Document metadata (filename, page, etc.) |

#### Vector Dimension
**Size**: 384  
**Reason**: Matches HuggingFace embedding model `BAAI/bge-small-en-v1.5`

---

### Index Configuration

**Type**: IVF_FLAT (default)  
**Metric**: Cosine Similarity  
**Purpose**: Fast approximate nearest neighbor search

---

### Data Ingestion Pipeline

#### 1. Document Loading
```python
loader = SimpleDirectoryReader(
    input_dir=file_dir,
    file_extractor={
        ".pdf": reader,
        ".docx": reader,
        ".pptx": reader,
        ".txt": reader,
    },
)
docs = loader.load_data()
```

#### 2. Document Parsing
```python
node_parser = MarkdownNodeParser()
```
- Splits documents into chunks
- Preserves structure (headings, lists, etc.)
- Optimizes chunk size for retrieval

#### 3. Embedding Generation
```python
embed_model = HuggingFaceEmbedding(model_name="BAAI/bge-small-en-v1.5")
```
- Generates 384-dimensional vectors
- Captures semantic meaning
- Enables similarity search

#### 4. Vector Storage
```python
vector_store = MilvusVectorStore(
    uri="http://localhost:19530",
    dim=384,
    overwrite=True,
    collection_name=collection_name
)
```
- Stores embeddings in Milvus
- Links to original text
- Enables fast retrieval

---

### Query Process

#### 1. Query Embedding
User query → Embedding model → 384-dim vector

#### 2. Similarity Search
```python
similarity_top_k=3
```
- Finds 3 most similar chunks
- Uses cosine similarity
- Returns source nodes

#### 3. Context Extraction
```python
context_str = "\n".join([n.node.text for n in context])
```
- Concatenates retrieved chunks
- Preserves order
- Provides context for LLM

---

### Collection Management

#### Creation
- **Trigger**: First document upload in session
- **Naming**: UUID-based unique name
- **Overwrite**: True (replaces existing collection)

#### Lifecycle
- **Duration**: Session-based
- **Cleanup**: Manual (not auto-deleted)
- **Persistence**: Survives Milvus restarts

#### Storage
- **Location**: Milvus data directory
- **Format**: Optimized binary format
- **Size**: Depends on document count and chunk size

---

## Database Interactions

### SQLAlchemy Integration

#### Engine Creation
```python
engine = create_engine(f"sqlite:///{db_path}")
```

#### Query Execution
```python
sql_database = SQLDatabase(engine)
sql_query_engine = NLSQLTableQueryEngine(
    sql_database=sql_database,
    tables=["city_stats"]
)
```

#### Connection Pooling
- SQLite: Single connection (no pooling needed)
- Milvus: HTTP connection pool

---

### LlamaIndex Integration

#### SQL Database
```python
from llama_index.core import SQLDatabase
sql_database = SQLDatabase(engine)
```

#### Vector Store
```python
from llama_index.vector_stores.milvus import MilvusVectorStore
vector_store = MilvusVectorStore(uri=milvus_uri, dim=384)
```

#### Storage Context
```python
storage_context = StorageContext.from_defaults(vector_store=vector_store)
```

---

## Data Visualization

### Streamlit Database Tab

#### Metrics Displayed
- Total Cities
- Total Population
- Number of States
- Average Population

#### Charts
1. **Bar Chart**: Top 10 cities by population
2. **Pie Chart**: Top 10 states by city count
3. **Scatter Plot**: City population distribution

#### Interactive Features
- Search by city name or state
- Sort by any column
- Filter data
- Export to CSV

---

## Performance Considerations

### SQLite
- **Query Speed**: <100ms for simple queries
- **Optimization**: Adequate for dataset size
- **Bottleneck**: None (small dataset)

### Milvus
- **Index Build**: ~1-2 seconds for 100 chunks
- **Query Speed**: ~50-200ms for top-k search
- **Optimization**: IVF index for large collections
- **Bottleneck**: Embedding generation (CPU-bound)

---

## Backup & Recovery

### SQLite
**Backup**: Copy `city_database.sqlite` file  
**Recovery**: Replace file and restart app

### Milvus
**Backup**: Milvus data directory  
**Recovery**: Restore directory and restart Milvus

---

## Security

### SQLite
- **Access**: Local file system only
- **Injection**: Protected by SQLAlchemy parameterization
- **Encryption**: None (local development)

### Milvus
- **Access**: Localhost only (no external exposure)
- **Authentication**: None (default configuration)
- **Encryption**: None (local development)

---

## Scaling Considerations

### SQLite
- **Current**: Single file, adequate for demo
- **Scaling**: Migrate to PostgreSQL/MySQL for production
- **Limit**: ~1M rows before performance degrades

### Milvus
- **Current**: Standalone mode
- **Scaling**: Cluster mode for production
- **Limit**: Billions of vectors supported

---

## Related Documentation
- [Project Architecture](./project_architecture.md) - Overall system design
- [Agent Architecture](./agent_architecture.md) - Workflow details
- [Cleanlab Codex Integration](./codex_integration.md) - Validation system

---

**Last Updated**: 2025-10-16
