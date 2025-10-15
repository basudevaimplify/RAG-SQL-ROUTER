# RAG + SQL Router Documentation

Welcome to the comprehensive documentation for the RAG + SQL Router project. This documentation provides full context for engineers to understand, develop, and maintain the system.

---

## 🎯 Quick Navigation

**New to this project?** → [Getting Started](./GETTING_STARTED.md) ⭐  
**Want an overview?** → [System Overview](./OVERVIEW.md)  
**Need to check requirements?** → [Requirements](./REQUIREMENTS.md)  
**Looking for something specific?** → [Documentation Summary](./SUMMARY.md)  
**Lost in the docs?** → [Documentation Map](./DOCUMENTATION_MAP.md)

---

## 📚 Documentation Index

### Quick Start Documents

#### [Getting Started](.agent/GETTING_STARTED.md) ⭐ NEW USERS START HERE
**What it covers:**
- 5-minute quick setup
- Essential commands
- First test queries
- Learning path (beginner → advanced)
- Quick troubleshooting
- What makes this system special

**When to read:** Your first stop when starting with this project.

---

#### [System Requirements](.agent/REQUIREMENTS.md)
**What it covers:**
- Hardware requirements (CPU, RAM, disk)
- Software requirements (Python, Docker, etc.)
- API keys needed
- Python dependencies
- Network and storage requirements
- Compatibility matrix
- Quick checklist

**When to read:** Before installation to ensure your system meets requirements.

---

### System Documentation

#### [Project Architecture](./system/project_architecture.md)
**What it covers:**
- Project overview and goals
- Complete tech stack breakdown
- System architecture and component interactions
- Database schema overview
- Integration points (OpenRouter, Milvus, Cleanlab Codex)
- Core functionalities
- Deployment requirements
- Performance and security considerations

**When to read:** Start here for a high-level understanding of the entire system.

---

#### [Agent Architecture](./system/agent_architecture.md)
**What it covers:**
- Event-driven workflow system
- Detailed workflow steps and execution flow
- State management (chat history, context)
- Tool integration patterns
- LLM integration details
- Concurrency model and parallel execution
- Error handling strategies
- Performance characteristics

**When to read:** When you need to understand how the router agent works internally or want to modify the workflow.

---

#### [Cleanlab Codex Integration](./system/codex_integration.md)
**What it covers:**
- Why Codex is critical for this system
- Validation pipeline (5-step process)
- Trust score interpretation
- Guardrails and SME intervention
- Error handling and graceful degradation
- Performance impact
- Configuration and best practices
- Comparison with/without Codex

**When to read:** When working with document queries, response validation, or trust scoring features.

---

#### [Database Schema](./system/database_schema.md)
**What it covers:**
- SQLite database structure (city_stats table)
- Milvus vector database configuration
- SQL query patterns and examples
- Natural language to SQL translation
- Data ingestion pipeline
- Query process for vector search
- Performance considerations
- Backup and recovery procedures

**When to read:** When working with data storage, queries, or database-related features.

---

### Standard Operating Procedures (SOPs)

#### [Complete Setup Guide](./sop/setup_guide.md) ⭐ START HERE
**What it covers:**
- System requirements and prerequisites
- Step-by-step installation (Python, Docker, dependencies)
- Setting up Milvus vector database
- Configuring API keys
- Running the application (Streamlit and Jupyter)
- First-time usage guide with example queries
- Common issues and solutions
- Quick reference commands

**When to read:** When setting up the project for the first time or helping someone get started.

---

#### [Running and Testing](./sop/running_and_testing.md)
**What it covers:**
- Initial setup (Milvus, dependencies, environment)
- Running the application (Streamlit, Jupyter)
- Testing procedures (unit, integration, end-to-end)
- Debugging techniques
- Common issues and solutions
- Performance testing
- Monitoring and cleanup

**When to read:** When running tests, debugging issues, or doing development work.

---

#### [Adding New Tools](./sop/adding_new_tools.md)
**What it covers:**
- Tool types (QueryEngineTool vs FunctionTool)
- Step-by-step process for adding tools
- Advanced patterns (API tools, stateful tools, validation)
- Tool description best practices
- Troubleshooting common issues
- Complete example (web search tool)

**When to read:** When you need to add a new capability to the router agent.

---

## 🚀 Quick Start Guide

### For New Engineers (First Time Setup)

**⭐ START HERE**: Follow the [Complete Setup Guide](./sop/setup_guide.md) for detailed step-by-step instructions.

**Quick version**:

1. **Install Prerequisites**
   - Python 3.12+
   - Docker
   - uv package manager

2. **Set Up the Project**
   ```bash
   # Install dependencies
   uv sync
   
   # Start Milvus
   curl -sfL https://raw.githubusercontent.com/milvus-io/milvus/master/scripts/standalone_embed.sh -o standalone_embed.sh
   bash standalone_embed.sh start
   
   # Configure API keys
   echo "CODEX_API_KEY=your_key_here" > .env
   ```

3. **Run the Application**
   ```bash
   streamlit run app.py
   ```
   Open browser to `http://localhost:8501`

4. **Test It Works**
   - Try query: "What is the population of Houston, Texas?"
   - Expected response: "2,303,000" using `sql_tool`

5. **Explore the Code**
   - `app.py`: Streamlit UI and user interactions
   - `workflow.py`: Router agent workflow logic
   - `tools.py`: Tool definitions (SQL and Document)
   - `notebook.ipynb`: Interactive testing environment

**Need help?** See [Complete Setup Guide](./sop/setup_guide.md) for troubleshooting and detailed instructions.

---

### For Feature Development

1. **Understand the Feature Area**
   - If adding tools → Read [Adding New Tools](./sop/adding_new_tools.md)
   - If modifying validation → Read [Codex Integration](./system/codex_integration.md)
   - If working with data → Read [Database Schema](./system/database_schema.md)

2. **Follow the SOP**
   - Use the relevant SOP as a checklist
   - Test at each step
   - Update documentation if needed

3. **Test Thoroughly**
   - Unit tests for individual components
   - Integration tests for workflow
   - End-to-end tests via UI
   - Follow [Running and Testing](./sop/running_and_testing.md)

---

## 🗂️ Project Structure

```
rag-sql-router/
├── .agent/                     # 📚 Documentation (you are here)
│   ├── README.md              # This file - documentation index
│   ├── system/                # System architecture docs
│   │   ├── project_architecture.md
│   │   ├── agent_architecture.md
│   │   ├── codex_integration.md
│   │   └── database_schema.md
│   └── sop/                   # Standard operating procedures
│       ├── adding_new_tools.md
│       └── running_and_testing.md
│
├── app.py                     # 🖥️ Streamlit application
├── workflow.py                # 🤖 Router agent workflow
├── tools.py                   # 🔧 Tool definitions
├── notebook.ipynb             # 📓 Jupyter notebook for testing
├── city_database.sqlite       # 🗄️ SQLite database
├── pyproject.toml             # 📦 Project dependencies
├── .env                       # 🔑 Environment variables (API keys)
└── README.md                  # 📖 Project README
```

---

## 🔑 Key Concepts

### Router Agent
An intelligent agent that analyzes user queries and routes them to the appropriate tool (SQL or Document search). Uses LLM reasoning to make routing decisions.

### Tools
Specialized functions that the agent can call:
- **SQL Tool**: Translates natural language to SQL queries
- **Document Tool**: Performs semantic search over uploaded documents

### Cleanlab Codex
Response validation system that ensures RAG outputs are trustworthy. Provides trust scores and guardrails against hallucinations.

### Event-Driven Workflow
Async architecture where workflow steps communicate via events. Enables parallel tool execution and graceful error handling.

### Trust Score
A 0-1 metric indicating response reliability:
- 🟢 0.70-1.00: High confidence
- 🟡 0.50-0.69: Medium confidence
- 🔴 0.00-0.49: Low confidence (guardrail triggered)

---

## 🎯 Common Tasks

### Task: Add a New Data Source
1. Read [Adding New Tools](./sop/adding_new_tools.md)
2. Create tool function in `tools.py`
3. Add tool to workflow in `app.py`
4. Test using [Running and Testing](./sop/running_and_testing.md)

### Task: Modify Response Validation
1. Read [Codex Integration](./system/codex_integration.md)
2. Modify `document_query_tool()` in `tools.py`
3. Adjust trust score thresholds if needed
4. Test validation behavior

### Task: Debug Query Issues
1. Enable verbose mode in workflow
2. Check logs for tool selection
3. Test tool independently
4. Follow [Running and Testing](./sop/running_and_testing.md) - Debugging section

### Task: Optimize Performance
1. Review [Agent Architecture](./system/agent_architecture.md) - Performance section
2. Measure latency using performance testing scripts
3. Optimize bottlenecks (embedding generation, LLM calls)
4. Consider caching strategies

---

## 📊 System Metrics

### Performance Targets
- SQL query: <3 seconds
- Document query (with Codex): <6 seconds
- Workflow timeout: 120 seconds
- Trust score calculation: <2 seconds

### Quality Metrics
- Trust score >0.7: High confidence responses
- Guardrail trigger rate: <10% (indicates good context)
- SME escalation rate: <5% (indicates good validation)

---

## 🔧 Troubleshooting

### Quick Diagnostics

**Issue: Application won't start**
→ Check [Running and Testing](./sop/running_and_testing.md) - Common Issues

**Issue: Queries failing**
→ Enable verbose mode, check [Agent Architecture](./system/agent_architecture.md) - Error Handling

**Issue: Low trust scores**
→ Review [Codex Integration](./system/codex_integration.md) - Trust Score Interpretation

**Issue: Slow performance**
→ Check [Project Architecture](./system/project_architecture.md) - Performance Considerations

---

## 🤝 Contributing

### Before Making Changes
1. Read relevant documentation
2. Understand the affected components
3. Follow the appropriate SOP
4. Test thoroughly

### After Making Changes
1. Update relevant documentation
2. Add tests for new functionality
3. Verify all tests pass
4. Update this README if needed

---

## 📝 Documentation Maintenance

### When to Update Documentation

**Update [Project Architecture](./system/project_architecture.md) when:**
- Adding new dependencies
- Changing system architecture
- Modifying integration points
- Updating deployment requirements

**Update [Agent Architecture](./system/agent_architecture.md) when:**
- Modifying workflow steps
- Changing event types
- Updating error handling
- Altering concurrency model

**Update [Codex Integration](./system/codex_integration.md) when:**
- Changing validation logic
- Modifying trust score thresholds
- Updating guardrail behavior
- Altering SME workflow

**Update [Database Schema](./system/database_schema.md) when:**
- Adding/removing tables
- Changing schema
- Modifying query patterns
- Updating vector database config

**Update SOPs when:**
- Process changes
- New best practices discovered
- Common issues identified
- Tools or procedures added

---

## 🔗 External Resources

### Official Documentation
- [LlamaIndex Docs](https://docs.llamaindex.ai/)
- [Cleanlab Codex Docs](https://help.cleanlab.ai/codex/)
- [Milvus Docs](https://milvus.io/docs)
- [Streamlit Docs](https://docs.streamlit.io/)

### Related Projects
- [Docling](https://docling-project.github.io/docling)
- [OpenRouter](https://openrouter.ai/docs)
- [HuggingFace Embeddings](https://huggingface.co/BAAI/bge-small-en-v1.5)

---

## 📞 Support

### Getting Help
1. Check this documentation first
2. Review relevant SOP
3. Check logs and error messages
4. Test components independently
5. Consult external documentation

### Reporting Issues
When reporting issues, include:
- Error messages and logs
- Steps to reproduce
- Expected vs actual behavior
- System information (Python version, OS, etc.)
- Relevant configuration (API keys redacted)

---

## 📅 Version History

**Current Version**: 1.0  
**Last Updated**: 2025-10-16

### Recent Changes
- Initial documentation created
- All system components documented
- SOPs established for common tasks
- Troubleshooting guides added

---

## 🎓 Learning Path

### Beginner
1. Read [Project Architecture](./system/project_architecture.md)
2. Follow [Running and Testing](./sop/running_and_testing.md) - Quick Start
3. Explore `notebook.ipynb` interactively
4. Test basic queries in Streamlit UI

### Intermediate
1. Read [Agent Architecture](./system/agent_architecture.md)
2. Read [Codex Integration](./system/codex_integration.md)
3. Modify existing tools
4. Add simple new tool following [Adding New Tools](./sop/adding_new_tools.md)

### Advanced
1. Read [Database Schema](./system/database_schema.md)
2. Modify workflow logic
3. Implement complex tools with validation
4. Optimize performance
5. Contribute to documentation

---

**Welcome to the team! This documentation is your guide to understanding and working with the RAG + SQL Router system. Start with the Quick Start Guide above, and refer to specific documents as needed.**

---

**Last Updated**: 2025-10-16
