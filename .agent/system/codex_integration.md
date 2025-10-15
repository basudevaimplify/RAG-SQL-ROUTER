# Cleanlab Codex Integration

## Overview

Cleanlab Codex is the **critical differentiator** of this system, providing automatic response validation and reliability scoring for RAG outputs. While most AI systems focus on generating responses, Codex ensures those responses are trustworthy.

---

## Why Cleanlab Codex?

### The Problem
Traditional RAG systems suffer from:
- **Hallucinations**: LLMs generate plausible but incorrect information
- **Context Misalignment**: Responses not grounded in provided documents
- **No Reliability Metrics**: Users can't assess answer quality
- **Manual Validation**: Requires human review of every response

### The Solution
Cleanlab Codex provides:
- 🔍 **Automatic Detection**: Identifies inaccurate/unhelpful responses
- 📈 **Continuous Improvement**: SMEs can improve responses without code changes
- 🎯 **Trust Scoring**: Quantifies reliability (0-1 scale)
- 🔄 **Real-time Validation**: Validates every query-response pair
- 📊 **Analytics**: Tracks improvement rates and quality metrics

---

## Architecture

### Integration Point
Codex is integrated **only in the Document Tool** (`tools.py`), not the SQL tool.

**Reason**: SQL queries are deterministic and verifiable, while RAG responses need validation against unstructured context.

### Flow Diagram
```
User Query
    ↓
Vector Search (Milvus)
    ↓
Retrieve Top-K Chunks (k=3)
    ↓
Generate Initial Response (LLM)
    ↓
Extract Context from Source Nodes
    ↓
Cleanlab Codex Validation
    ↓
    ├─→ Trust Score Calculated
    ├─→ Guardrails Applied (if needed)
    ├─→ Expert Answer Used (if available)
    └─→ Final Response Returned
```

---

## Implementation Details

### Project Management

#### Session-Based Projects
**Function**: `get_or_create_codex_project(session_id)`

**Logic**:
1. Check if project exists for current session
2. If yes → reuse existing project
3. If no → create new project with unique ID
4. Store project globally for session

**Benefits**:
- Avoids creating duplicate projects
- Maintains validation history per session
- Reduces API overhead

#### Project Creation
**Function**: `create_codex_project()`

**Steps**:
1. Check for `CODEX_API_KEY` in environment
2. Create Codex client: `Client()`
3. Create project: `client.create_project(name=f"RAG + SQL Router {uuid}")`
4. Generate access key: `project.create_access_key("default key")`
5. Initialize project: `Project.from_access_key(access_key)`
6. Return project instance and ID

**Error Handling**:
- Returns `(None, None)` if API key missing
- Logs error and continues without validation
- System degrades gracefully to basic RAG

---

## Validation Pipeline

### Step 1: Initial RAG Response
```python
response_obj = docs_query_engine.query(query)
initial_response = str(response_obj)
```

**Purpose**: Generate baseline response using traditional RAG

---

### Step 2: Context Extraction
```python
context = response_obj.source_nodes
context_str = "\n".join([n.node.text for n in context])
```

**Purpose**: Extract source chunks used for response generation

**Details**:
- Top-K chunks (k=3)
- Concatenated with newlines
- Preserves original text

---

### Step 3: Prompt Construction
```python
prompt_template = (
    "You are a meticulous and accurate document analyst. "
    "Your task is to answer the user's question based exclusively on the provided context. "
    "Follow these rules strictly:\n"
    "1. Your entire response must be grounded in the facts provided in the 'Context' section. "
    "   Do not use any prior knowledge.\n"
    "2. If multiple parts of the context are relevant, synthesize them into a single, coherent answer.\n"
    "3. If the context does not contain the information needed to answer the question, "
    "   you must state only: 'The provided context does not contain enough information to answer this question.'\n"
    "-----------------------------------------\n"
    "Context: {context}\n"
    "-----------------------------------------\n"
    "Question: {query}\n\n"
    "Answer:"
)
user_prompt = prompt_template.format(context=context_str, query=query)
messages = [{"role": "user", "content": user_prompt}]
```

**Purpose**: Create structured prompt for validation

**Key Elements**:
- Strict grounding instructions
- Context separation
- Fallback for insufficient information

---

### Step 4: Codex Validation
```python
result = codex_project.validate(
    messages=messages,
    query=query,
    context=context_str,
    response=initial_response,
)
```

**Inputs**:
- `messages`: Prompt with instructions
- `query`: Original user question
- `context`: Retrieved document chunks
- `response`: Initial RAG response

**Outputs** (in `result` object):
- `eval_scores`: Dictionary with trustworthiness score
- `should_guardrail`: Boolean flag for low-quality responses
- `escalated_to_sme`: Boolean flag for SME intervention
- `expert_answer`: Human-validated answer (if available)

---

### Step 5: Response Selection
```python
fallback_response = "I'm sorry, I couldn't find an answer — can I help with something else?"

final_response = (
    result.expert_answer
    if result.expert_answer and result.escalated_to_sme
    else (
        fallback_response
        if result.should_guardrail
        else initial_response
    )
)

trust_score = result.model_dump()["eval_scores"]["trustworthiness"]["score"]
```

**Decision Logic**:
1. **Expert Answer Available** → Use expert_answer (highest priority)
2. **Guardrail Triggered** → Use fallback_response (safety)
3. **Otherwise** → Use initial_response (validated)

**Return Format**:
```python
{
    "response": str(final_response),
    "trust_score": float(trust_score)  # 0.0 to 1.0
}
```

---

## Trust Score Interpretation

### Score Ranges

| Score Range | Emoji | Interpretation | Action |
|-------------|-------|----------------|--------|
| 0.70 - 1.00 | 🟢 | High confidence | Display response |
| 0.50 - 0.69 | 🟡 | Medium confidence | Display with caution |
| 0.00 - 0.49 | 🔴 | Low confidence | Trigger guardrail |

### Display in UI
```python
trust_percentage = round(trust_score * 100, 1)
trust_emoji = "🟢" if trust_percentage >= 70 else "🟡" if trust_percentage >= 50 else "🔴"
formatted_response += f"**{trust_emoji} Trust Score:** {trust_percentage}%\n\n"
```

**Note**: Trust score only shown for document tool, not SQL tool

---

## Guardrails

### When Triggered
- `result.should_guardrail == True`
- Trust score below threshold (typically <0.5)
- Response not grounded in context

### Behavior
- Replace response with fallback message
- Prevent hallucinated information from reaching user
- Maintain user trust in system

### Fallback Message
```
"I'm sorry, I couldn't find an answer — can I help with something else?"
```

**Design**: Honest, helpful, non-technical

---

## SME Intervention

### Escalation
When Codex detects problematic responses:
1. Flags response for SME review
2. Sets `escalated_to_sme = True`
3. Waits for expert validation

### Expert Answer
- Human-validated response
- Highest priority in selection logic
- Used for future similar queries
- Improves system over time

### Continuous Learning
- SME corrections stored in Codex
- System learns from validated responses
- Quality improves without code changes

---

## Error Handling

### API Key Missing
```python
if not os.environ.get("CODEX_API_KEY"):
    print("Warning: CODEX_API_KEY not found. Codex validation will be disabled.")
    return None, None
```

**Behavior**: System continues with basic RAG (no validation)

### Validation Failure
```python
except Exception as e:
    print(f"Codex validation failed: {e}")
    return {
        "response": str(initial_response),
        "trust_score": None
    }
```

**Behavior**: Falls back to initial response, no trust score

### Graceful Degradation
- Never crashes on Codex errors
- Always returns a response
- Logs errors for debugging

---

## Performance Impact

### Latency
- **Additional Time**: ~1-2 seconds per query
- **Total Document Query**: ~3-5 seconds
- **Trade-off**: Accuracy vs. speed

### API Calls
- **Per Query**: 1 validation call
- **Cost**: Depends on Codex pricing
- **Optimization**: Session-based project reuse

---

## Analytics & Monitoring

### Available Metrics
- Trust score distribution
- Guardrail trigger rate
- SME escalation rate
- Response improvement over time

### Access
- Cleanlab Codex dashboard
- Project-specific analytics
- Real-time monitoring

---

## Configuration

### Environment Variables
```bash
CODEX_API_KEY=<your_api_key>
```

### Project Naming
```python
f"RAG + SQL Router {project_id}"
```
- Unique ID per session
- Easy identification in dashboard

---

## Best Practices

### 1. Context Quality
- Retrieve sufficient chunks (k=3)
- Use high-quality embeddings
- Ensure document preprocessing

### 2. Prompt Engineering
- Clear grounding instructions
- Explicit fallback behavior
- Structured format

### 3. Trust Score Thresholds
- Adjust based on use case
- Higher threshold for critical applications
- Lower threshold for exploratory queries

### 4. SME Workflow
- Regular review of escalated queries
- Timely expert answers
- Feedback loop with engineering

---

## Comparison: With vs. Without Codex

### Without Codex (Traditional RAG)
```
Query: "What is the capital of Mars?"
Response: "The capital of Mars is Olympus City."
Trust Score: N/A
User: ❌ Receives hallucinated answer
```

### With Codex
```
Query: "What is the capital of Mars?"
Initial Response: "The capital of Mars is Olympus City."
Codex Validation: should_guardrail=True, trust_score=0.12
Final Response: "I'm sorry, I couldn't find an answer — can I help with something else?"
User: ✅ Protected from hallucination
```

---

## Future Enhancements

### Potential Improvements
1. **Adaptive Thresholds**: Adjust based on query type
2. **Multi-Model Validation**: Compare responses from different LLMs
3. **Confidence Calibration**: Fine-tune trust score ranges
4. **Batch Validation**: Validate multiple responses simultaneously
5. **Custom Metrics**: Domain-specific evaluation criteria

---

## Related Documentation
- [Project Architecture](./project_architecture.md) - Overall system design
- [Agent Architecture](./agent_architecture.md) - Workflow details
- [Database Schema](./database_schema.md) - Data structure

---

## External Resources
- [Cleanlab Codex Documentation](https://help.cleanlab.ai/codex/)
- [Cleanlab Codex Python SDK](https://github.com/cleanlab/cleanlab-codex-python)

---

**Last Updated**: 2025-10-16
