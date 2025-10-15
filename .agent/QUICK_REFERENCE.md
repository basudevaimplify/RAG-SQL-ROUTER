# Quick Reference Card

## 🚀 Essential Commands

### Start Services
```bash
# Start Milvus vector database
bash standalone_embed.sh start

# Run Streamlit application
streamlit run app.py

# Run Jupyter notebook
jupyter notebook notebook.ipynb
```

### Stop Services
```bash
# Stop Streamlit (in terminal)
Ctrl+C

# Stop Milvus
bash standalone_embed.sh stop

# Stop Jupyter (in terminal)
Ctrl+C
```

---

## 📋 Installation Checklist

- [ ] Python 3.12+ installed
- [ ] Docker installed and running
- [ ] uv package manager installed
- [ ] Dependencies installed (`uv sync`)
- [ ] Milvus started
- [ ] `.env` file created with API keys
- [ ] Application runs successfully

---

## 🔑 Required API Keys

### Cleanlab Codex (Required)
```bash
# In .env file
CODEX_API_KEY=your_cleanlab_codex_api_key_here
```
Get it: https://cleanlab.ai/codex/

### OpenRouter (Optional)
```bash
# In .env file or set in UI
OPENROUTER_API_KEY=your_openrouter_api_key_here
```
Get it: https://openrouter.ai/

---

## 🌐 Important URLs

| Service | URL | Purpose |
|---------|-----|---------|
| Streamlit App | http://localhost:8501 | Main UI |
| Milvus Health | http://localhost:19530/healthz | Check Milvus |
| Jupyter | http://localhost:8888 | Notebook |

---

## 🧪 Test Queries

### SQL Query (City Statistics)
```
What is the population of Houston, Texas?
```
Expected: "2,303,000" using `sql_tool`

### Document Query (After Upload)
```
What is the main topic of this document?
```
Expected: Answer with trust score 🟢

---

## 🎯 Trust Score Guide

| Score | Color | Meaning | Action |
|-------|-------|---------|--------|
| 70-100% | 🟢 | High confidence | Use answer |
| 50-69% | 🟡 | Medium confidence | Verify if critical |
| 0-49% | 🔴 | Low confidence | Guardrail triggered |

---

## 📁 Key Files

| File | Purpose |
|------|---------|
| `app.py` | Streamlit UI |
| `workflow.py` | Agent workflow |
| `tools.py` | Tool definitions |
| `city_database.sqlite` | SQL database |
| `.env` | API keys |
| `notebook.ipynb` | Interactive testing |

---

## 🔧 Common Commands

### Check Status
```bash
# Check Python version
python --version

# Check Docker
docker ps | grep milvus

# Check dependencies
uv pip list

# Check .env file
cat .env
```

### Troubleshooting
```bash
# Reinstall dependencies
uv sync --reinstall

# Restart Milvus
bash standalone_embed.sh stop
bash standalone_embed.sh start

# Clear Streamlit cache
rm -rf ~/.streamlit/cache
```

---

## 🆘 Quick Troubleshooting

### "Milvus connection refused"
```bash
docker ps | grep milvus
bash standalone_embed.sh start
```

### "CODEX_API_KEY not found"
```bash
echo "CODEX_API_KEY=your_key_here" > .env
```

### "Module not found"
```bash
uv sync --reinstall
```

### "Port 8501 in use"
```bash
streamlit run app.py --server.port 8502
```

---

## 📚 Documentation Quick Links

### Getting Started
- [Getting Started](.agent/GETTING_STARTED.md) - Quick setup
- [Requirements](.agent/REQUIREMENTS.md) - Prerequisites
- [Setup Guide](.agent/sop/setup_guide.md) - Detailed installation

### Understanding
- [Overview](.agent/OVERVIEW.md) - System overview
- [Project Architecture](.agent/system/project_architecture.md) - Architecture
- [Agent Architecture](.agent/system/agent_architecture.md) - Workflow

### Development
- [Adding Tools](.agent/sop/adding_new_tools.md) - Extend system
- [Testing](.agent/sop/running_and_testing.md) - Testing guide

### Navigation
- [Documentation Map](.agent/DOCUMENTATION_MAP.md) - Find what you need
- [Summary](.agent/SUMMARY.md) - All docs overview

---

## 🎓 Learning Path

### Day 1: Setup
1. Check requirements
2. Install dependencies
3. Start services
4. Test queries

### Week 1: Understanding
1. Read overview
2. Explore UI
3. Upload documents
4. Monitor trust scores

### Month 1: Mastery
1. Read all docs
2. Add custom tool
3. Run tests
4. Customize system

---

## 💡 Pro Tips

### Performance
- Use 4+ CPU cores for faster embeddings
- Allocate 8+ GB RAM for large documents
- Pre-download embedding model to save time

### Development
- Enable verbose mode for debugging
- Use Jupyter for interactive testing
- Check logs for detailed errors

### Production
- Monitor trust scores regularly
- Review low-confidence responses
- Enable SME feedback loop

---

## 📊 System Metrics

### Resource Usage
- RAM: 4-8 GB
- Disk: 5-10 GB
- CPU: 2-4 cores

### Performance
- SQL query: 1-3 seconds
- Document query: 3-6 seconds
- Parallel execution: 2-3x faster

### Quality
- Trust score >70%: High confidence
- Guardrail rate <10%: Good context
- SME escalation <5%: Good validation

---

## 🔗 External Resources

- [LlamaIndex Docs](https://docs.llamaindex.ai/)
- [Cleanlab Codex Docs](https://help.cleanlab.ai/codex/)
- [Milvus Docs](https://milvus.io/docs)
- [Streamlit Docs](https://docs.streamlit.io/)
- [OpenRouter Docs](https://openrouter.ai/docs)

---

## 📞 Getting Help

1. Check [Setup Guide](.agent/sop/setup_guide.md) - Common Issues
2. Review [Documentation Map](.agent/DOCUMENTATION_MAP.md)
3. Search [Documentation Summary](.agent/SUMMARY.md)
4. Check external documentation

---

**Print this page for quick reference! 📄**

---

**Last Updated**: 2025-10-16
