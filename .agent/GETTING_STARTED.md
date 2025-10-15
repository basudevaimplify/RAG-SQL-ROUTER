# Getting Started - Quick Reference

## 🎯 What You Need

### Required
- ✅ Python 3.12 or higher
- ✅ Docker (for Milvus database)
- ✅ Cleanlab Codex API Key ([Get it here](https://cleanlab.ai/codex/))

### Optional
- OpenRouter API Key (can be set in UI)
- Git (for cloning repository)

---

## ⚡ 5-Minute Setup

### 1. Install Dependencies
```bash
# Install uv package manager
curl -LsSf https://astral.sh/uv/install.sh | sh

# Install project dependencies
uv sync
```

### 2. Start Milvus Database
```bash
# Download and start Milvus
curl -sfL https://raw.githubusercontent.com/milvus-io/milvus/master/scripts/standalone_embed.sh -o standalone_embed.sh
bash standalone_embed.sh start
```

### 3. Configure API Keys
```bash
# Create .env file
echo "CODEX_API_KEY=your_cleanlab_codex_api_key_here" > .env
```

### 4. Run the Application
```bash
streamlit run app.py
```

### 5. Open Browser
Navigate to: **http://localhost:8501**

---

## 🧪 Test It Works

### Try These Queries

**SQL Query** (tests database connection):
```
What is the population of Houston, Texas?
```
Expected: "2,303,000" using `sql_tool`

**Document Query** (after uploading a document):
```
What is the main topic of this document?
```
Expected: Answer with trust score 🟢

---

## 📁 Project Structure

```
rag-sql-router/
├── app.py              # 🖥️  Main Streamlit app
├── workflow.py         # 🤖 Agent workflow logic
├── tools.py            # 🔧 SQL & Document tools
├── notebook.ipynb      # 📓 Interactive testing
├── city_database.sqlite # 🗄️  Sample database
├── .env                # 🔑 API keys (you create this)
└── .agent/             # 📚 Documentation
    ├── README.md       # Documentation index
    ├── GETTING_STARTED.md  # This file
    ├── system/         # Architecture docs
    └── sop/            # How-to guides
```

---

## 🎓 Learning Path

### Beginner (Day 1)
1. ✅ Complete setup above
2. 📖 Read [Complete Setup Guide](.agent/sop/setup_guide.md)
3. 🧪 Test SQL and document queries
4. 📊 Explore Database visualization tab

### Intermediate (Week 1)
1. 📖 Read [Project Architecture](.agent/system/project_architecture.md)
2. 📖 Read [Cleanlab Codex Integration](.agent/system/codex_integration.md)
3. 🧪 Upload your own documents
4. 🔍 Understand trust scores

### Advanced (Month 1)
1. 📖 Read [Agent Architecture](.agent/system/agent_architecture.md)
2. 🔧 Add a new tool ([Guide](.agent/sop/adding_new_tools.md))
3. 🧪 Run tests ([Guide](.agent/sop/running_and_testing.md))
4. 🚀 Customize the system

---

## 🆘 Common Issues

### "Milvus connection refused"
```bash
# Check if Milvus is running
docker ps | grep milvus

# If not, start it
bash standalone_embed.sh start
```

### "CODEX_API_KEY not found"
```bash
# Check .env file exists
cat .env

# If missing, create it
echo "CODEX_API_KEY=your_key_here" > .env
```

### "Module not found"
```bash
# Reinstall dependencies
uv sync --reinstall
```

### Port 8501 already in use
```bash
# Use different port
streamlit run app.py --server.port 8502
```

**More help**: See [Complete Setup Guide](.agent/sop/setup_guide.md) - Common Issues section

---

## 🔗 Quick Links

### Documentation
- 📚 [Full Documentation Index](.agent/README.md)
- 🚀 [Complete Setup Guide](.agent/sop/setup_guide.md)
- 🏗️ [Project Architecture](.agent/system/project_architecture.md)
- 🤖 [Agent Architecture](.agent/system/agent_architecture.md)

### External Resources
- [LlamaIndex Docs](https://docs.llamaindex.ai/)
- [Cleanlab Codex Docs](https://help.cleanlab.ai/codex/)
- [Milvus Docs](https://milvus.io/docs)
- [Streamlit Docs](https://docs.streamlit.io/)

---

## 💡 What Makes This Special?

### The Problem
Most AI agents generate responses, but **how do you know they're reliable?**

### The Solution
This system uses **Cleanlab Codex** to:
- 🔍 Automatically detect inaccurate responses
- 🎯 Provide trust scores (0-100%)
- 🛡️ Apply guardrails to prevent hallucinations
- 📈 Enable continuous improvement via SME feedback

### The Result
**Trustworthy AI outputs** you can rely on for production use.

---

## 🎯 Next Steps

After setup:

1. **Explore the UI**
   - Try different queries
   - Upload documents
   - View database visualizations
   - Monitor trust scores

2. **Read Documentation**
   - Start with [README](.agent/README.md)
   - Follow learning path above
   - Explore specific topics as needed

3. **Customize**
   - Add new data sources
   - Modify prompts
   - Adjust trust thresholds
   - Add new tools

---

## 📞 Need Help?

1. Check [Complete Setup Guide](.agent/sop/setup_guide.md)
2. Review [Running and Testing](.agent/sop/running_and_testing.md)
3. Search documentation in `.agent/` folder
4. Check external documentation links above

---

**Ready to build trustworthy AI agents? Let's go! 🚀**

---

**Last Updated**: 2025-10-16
