# RAG with SQL Router

We are developing a system that will guide you in creating a custom agent. This agent can query either your Vector DB index for RAG-based retrieval or a separate SQL query engine. 

## 🔍 **The Critical Component: Response Validation**

**While everyone is trying to build agents, no one tells you how to ensure their outputs are reliable.**

**[Cleanlab Codex](https://help.cleanlab.ai/codex/)**, developed by researchers from MIT, offers a platform to evaluate and monitor any RAG or agentic app you're building. This system integrates Cleanlab Codex for automatic response validation, ensuring your AI outputs are trustworthy and continuously improving.

### **Why Cleanlab Codex is Essential:**

- **🔍 Automatic Detection**: Detects inaccurate/unhelpful responses from your AI automatically
- **📈 Continuous Improvement**: Allows Subject Matter Experts to directly improve responses without engineering intervention  
- **🎯 Trust Scoring**: Provides reliability metrics for every response
- **🔄 Real-time Validation**: Validates queries and responses in real-time
- **📊 Analytics**: Track improvement rates and response quality over time

### **How It Works in This System:**

1. **Query Processing**: Your queries are automatically validated by Cleanlab Codex
2. **Response Validation**: AI responses are scored for reliability and accuracy
3. **SME Intervention**: Subject Matter Experts can improve responses through the Codex interface
4. **Continuous Learning**: The system learns from validated responses for future queries

We use:

- [Llama_Index](https://docs.llamaindex.ai/en/stable/) for orchestration
- [Docling](https://docling-project.github.io/docling) for simplifying document processing
- [Milvus](https://milvus.io/) to self-host a VectorDB
- **[Cleanlab Codex](https://help.cleanlab.ai/codex/)** for **response validation and reliability assurance** ⭐
- [OpenRouterAI](https://openrouter.ai/docs/quick-start) to access Alibaba's Qwen model

> **💡 Key Insight**: While most tutorials focus on building agents, **[Cleanlab Codex](https://help.cleanlab.ai/codex/)** addresses the critical gap of ensuring those agents produce reliable, trustworthy outputs.

## 🚀 Quick Start

### Prerequisites
- Python 3.12+
- Docker
- Cleanlab Codex API Key ([Get it here](https://cleanlab.ai/codex/))

### Installation

**1. Install dependencies:**
```bash
# Install uv package manager
curl -LsSf https://astral.sh/uv/install.sh | sh

# Install project dependencies
uv sync
```

**2. Setup Milvus VectorDB:**
```bash
curl -sfL https://raw.githubusercontent.com/milvus-io/milvus/master/scripts/standalone_embed.sh -o standalone_embed.sh
bash standalone_embed.sh start
```

**3. Configure API Keys:**
```bash
# Create .env file with your API key
echo "CODEX_API_KEY=your_cleanlab_codex_api_key_here" > .env
```

**4. Run the Application:**
```bash
streamlit run app.py
```

Open your browser and navigate to `http://localhost:8501` to access the app.

### Test It Works
Try this query: **"What is the population of Houston, Texas?"**  
Expected response: "2,303,000" using `sql_tool`

---

## 📚 Complete Documentation

**New to this project?** Start here: [**Getting Started Guide**](.agent/GETTING_STARTED.md) ⭐

### 🚀 Quick Start Documents
| Document | Purpose | Time |
|----------|---------|------|
| [**Getting Started**](.agent/GETTING_STARTED.md) | 5-minute quick setup | 10 min |
| [**System Overview**](.agent/OVERVIEW.md) | What this system does | 15 min |
| [**Requirements**](.agent/REQUIREMENTS.md) | What you need to run this | 5 min |
| [**Setup Guide**](.agent/sop/setup_guide.md) | Detailed installation | 30 min |

### 📖 Reference Documents
| Document | Purpose |
|----------|---------|
| [**Documentation Index**](.agent/README.md) | Main documentation hub |
| [**Complete Index**](.agent/INDEX.md) | Alphabetical list of all docs |
| [**Documentation Map**](.agent/DOCUMENTATION_MAP.md) | Visual navigation guide |
| [**Documentation Summary**](.agent/SUMMARY.md) | Overview of all docs |
| [**Quick Reference**](.agent/QUICK_REFERENCE.md) | One-page cheat sheet |

### 📚 System Documentation
| Document | Purpose | Time |
|----------|---------|------|
| [**Project Architecture**](.agent/system/project_architecture.md) | System design & tech stack | 30 min |
| [**Agent Architecture**](.agent/system/agent_architecture.md) | Workflow & event system | 45 min |
| [**Codex Integration**](.agent/system/codex_integration.md) | Validation & trust scores | 30 min |
| [**Database Schema**](.agent/system/database_schema.md) | Data structure & queries | 20 min |

### 🔧 How-To Guides (SOPs)
| Document | Purpose | Time |
|----------|---------|------|
| [**Adding New Tools**](.agent/sop/adding_new_tools.md) | Extend the system | 45 min |
| [**Running and Testing**](.agent/sop/running_and_testing.md) | Testing & debugging | 30 min |

### 🗺️ Navigation Help
**Not sure where to start?**
- 🆕 New user? → [Getting Started](.agent/GETTING_STARTED.md)
- 🤔 Want overview? → [System Overview](.agent/OVERVIEW.md)
- 🔍 Looking for something? → [Documentation Map](.agent/DOCUMENTATION_MAP.md)
- 📊 See all docs? → [Documentation Summary](.agent/SUMMARY.md)

---

## 🎓 Usage Examples

### Run the Notebook
You can run the `notebook.ipynb` file to test the functionality interactively:
```bash
jupyter notebook notebook.ipynb
```

This notebook demonstrates:
- Routing between SQL and document queries
- Tool calling mechanisms
- Response validation with Cleanlab Codex
- Trust score interpretation

### Example Queries

**SQL Queries** (city statistics):
- "What is the population of Houston, Texas?"
- "Show me the top 5 most populous cities"
- "Which cities are in California?"

**Document Queries** (after uploading documents):
- "What is the main topic of this document?"
- "Summarize the key findings"
- "What does it say about [specific topic]?"

## 📬 Stay Updated with Our Newsletter!

**Get a FREE Data Science eBook** 📖 with 150+ essential lessons in Data Science when you subscribe to our newsletter! Stay in the loop with the latest tutorials, insights, and exclusive resources. [Subscribe now!](https://join.dailydoseofds.com)

[![Daily Dose of Data Science Newsletter](https://github.com/patchy631/ai-engineering/blob/main/resources/join_ddods.png)](https://join.dailydoseofds.com)

## Contribution

Contributions are welcome! Feel free to fork this repository and submit pull requests with your improvements.
