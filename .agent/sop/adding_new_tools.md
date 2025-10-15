# SOP: Adding New Tools to the Router Agent

## Overview

This document describes the standard operating procedure for adding new tools to the RouterOutputAgentWorkflow system.

---

## Prerequisites

- Understanding of LlamaIndex tool system
- Familiarity with `tools.py` and `workflow.py`
- Knowledge of async Python programming

---

## Tool Types

### 1. QueryEngineTool
**Use Case**: Wrapping existing query engines (SQL, vector search, etc.)

**Example**:
```python
from llama_index.core.tools import QueryEngineTool

tool = QueryEngineTool.from_defaults(
    query_engine=my_query_engine,
    name="my_tool",
    description="Description for LLM to understand when to use this tool"
)
```

### 2. FunctionTool
**Use Case**: Custom Python functions with complex logic

**Example**:
```python
from llama_index.core.tools import FunctionTool

def my_function(query: str) -> str:
    # Custom logic here
    return result

tool = FunctionTool.from_defaults(
    my_function,
    name="my_tool",
    description="Description for LLM"
)
```

---

## Step-by-Step Process

### Step 1: Define Tool Function (if using FunctionTool)

**Location**: `tools.py`

**Template**:
```python
def my_custom_tool(query: str) -> str:
    """
    Tool function docstring.
    
    Args:
        query: User query string
        
    Returns:
        Response string or dict with response and metadata
    """
    try:
        # 1. Process query
        processed_query = preprocess(query)
        
        # 2. Execute core logic
        result = execute_logic(processed_query)
        
        # 3. Format response
        formatted_result = format_response(result)
        
        return formatted_result
        
    except Exception as e:
        print(f"Error in my_custom_tool: {e}")
        return f"Error: {str(e)}"
```

**Best Practices**:
- Always include error handling
- Return string or dict (not complex objects)
- Log errors for debugging
- Keep function focused (single responsibility)

---

### Step 2: Create Tool Instance

**Location**: `tools.py` (in a setup function)

**Template**:
```python
def setup_my_tool(config_param1, config_param2):
    """Setup function for my custom tool."""
    
    # Initialize any required resources
    resource = initialize_resource(config_param1)
    
    # Define the tool function (can be nested)
    def my_tool_function(query: str):
        # Use resource in closure
        result = resource.process(query)
        return result
    
    # Create FunctionTool
    tool = FunctionTool.from_defaults(
        my_tool_function,
        name="my_tool",  # Must be unique, snake_case
        description=(
            "Clear description of what this tool does. "
            "Include when the LLM should use it. "
            "Be specific about input/output format."
        ),
    )
    
    return tool
```

**Naming Convention**:
- Function: `setup_<tool_name>_tool()`
- Tool name: `<tool_name>_tool` (snake_case)

---

### Step 3: Add Tool to Workflow

**Location**: `app.py` (or wherever workflow is initialized)

**Before**:
```python
# Initialize tools
sql_tool = setup_sql_tool()
docs_tool = setup_document_tool(file_dir, session_id)

# Initialize workflow
workflow = RouterOutputAgentWorkflow(
    tools=[sql_tool, docs_tool],
    verbose=False,
    timeout=120
)
```

**After**:
```python
# Initialize tools
sql_tool = setup_sql_tool()
docs_tool = setup_document_tool(file_dir, session_id)
my_tool = setup_my_tool(config_param1, config_param2)  # NEW

# Initialize workflow
workflow = RouterOutputAgentWorkflow(
    tools=[sql_tool, docs_tool, my_tool],  # Add to list
    verbose=False,
    timeout=120
)
```

---

### Step 4: Test Tool Independently

**Location**: Test file or notebook

**Template**:
```python
# Test tool function directly
result = my_tool_function("test query")
print(f"Result: {result}")

# Test tool via tool interface
tool = setup_my_tool(config_param1, config_param2)
result = tool.call(query="test query")
print(f"Tool result: {result}")
```

**Checklist**:
- ✅ Function returns expected format
- ✅ Error handling works
- ✅ Performance is acceptable
- ✅ No resource leaks

---

### Step 5: Test Tool in Workflow

**Location**: Test file or notebook

**Template**:
```python
# Initialize workflow with new tool
workflow = RouterOutputAgentWorkflow(
    tools=[sql_tool, docs_tool, my_tool],
    verbose=True,  # Enable logging
    timeout=120
)

# Test query that should trigger new tool
result = await workflow.run(message="Query that needs my_tool")
print(f"Workflow result: {result}")
```

**Verification**:
- Check verbose logs for tool selection
- Verify correct tool is called
- Confirm response quality
- Test edge cases

---

## Advanced Patterns

### Pattern 1: Tool with External API

```python
import httpx

def setup_api_tool(api_key: str, base_url: str):
    """Setup tool that calls external API."""
    
    async def api_tool_function(query: str):
        async with httpx.AsyncClient() as client:
            response = await client.post(
                f"{base_url}/query",
                headers={"Authorization": f"Bearer {api_key}"},
                json={"query": query}
            )
            return response.json()["result"]
    
    tool = FunctionTool.from_defaults(
        api_tool_function,
        name="api_tool",
        description="Queries external API for information"
    )
    
    return tool
```

**Note**: Use async functions for I/O operations

---

### Pattern 2: Tool with State

```python
def setup_stateful_tool():
    """Setup tool that maintains state."""
    
    # State stored in closure
    cache = {}
    
    def stateful_tool_function(query: str):
        # Check cache
        if query in cache:
            return cache[query]
        
        # Compute result
        result = expensive_computation(query)
        
        # Store in cache
        cache[query] = result
        
        return result
    
    tool = FunctionTool.from_defaults(
        stateful_tool_function,
        name="stateful_tool",
        description="Tool with caching"
    )
    
    return tool
```

**Use Case**: Caching, rate limiting, session management

---

### Pattern 3: Tool with Validation

```python
def setup_validated_tool(validator):
    """Setup tool with input/output validation."""
    
    def validated_tool_function(query: str):
        # Validate input
        if not validator.is_valid_input(query):
            return "Invalid input format"
        
        # Process
        result = process(query)
        
        # Validate output
        if not validator.is_valid_output(result):
            return "Error: Invalid result"
        
        return result
    
    tool = FunctionTool.from_defaults(
        validated_tool_function,
        name="validated_tool",
        description="Tool with validation"
    )
    
    return tool
```

**Use Case**: Input sanitization, output verification

---

### Pattern 4: Tool with Multiple Return Types

```python
def setup_multi_return_tool():
    """Setup tool that returns dict with metadata."""
    
    def multi_return_function(query: str):
        result = process(query)
        confidence = calculate_confidence(result)
        
        # Return dict for metadata
        return {
            "response": result,
            "confidence": confidence,
            "source": "my_tool"
        }
    
    tool = FunctionTool.from_defaults(
        multi_return_function,
        name="multi_return_tool",
        description="Tool with metadata"
    )
    
    return tool
```

**Note**: Workflow must handle dict returns (see `call_tool()` in `workflow.py`)

---

## Tool Description Best Practices

### Good Description
```python
description=(
    "Useful for querying weather information for any city worldwide. "
    "Provide the city name and optionally the country. "
    "Returns current temperature, conditions, and forecast. "
    "Use this tool when the user asks about weather, temperature, or climate."
)
```

**Elements**:
- What the tool does
- Input format
- Output format
- When to use it

### Bad Description
```python
description="Weather tool"  # Too vague
```

---

## Troubleshooting

### Issue: LLM Never Selects Tool

**Possible Causes**:
1. Description too vague
2. Description doesn't match query patterns
3. Other tools have overlapping descriptions

**Solution**:
- Make description more specific
- Add example use cases
- Test with explicit queries

---

### Issue: Tool Execution Fails

**Possible Causes**:
1. Missing error handling
2. Async/sync mismatch
3. Resource not initialized

**Solution**:
- Add try-except blocks
- Use `await` for async functions
- Initialize resources in setup function

---

### Issue: Tool Returns Wrong Format

**Possible Causes**:
1. Returning complex objects
2. Not converting to string

**Solution**:
- Return string or dict only
- Use `str()` for conversion
- Test return format independently

---

## Checklist

Before deploying new tool:

- [ ] Tool function implemented with error handling
- [ ] Setup function created
- [ ] Tool added to workflow initialization
- [ ] Tool description is clear and specific
- [ ] Tool tested independently
- [ ] Tool tested in workflow
- [ ] Edge cases handled
- [ ] Performance acceptable
- [ ] Documentation updated

---

## Example: Adding a Web Search Tool

### Step 1: Define Function
```python
# tools.py
import httpx

async def web_search_function(query: str):
    """Search the web for information."""
    try:
        async with httpx.AsyncClient() as client:
            response = await client.get(
                "https://api.search.com/search",
                params={"q": query, "api_key": os.getenv("SEARCH_API_KEY")}
            )
            results = response.json()["results"]
            return "\n".join([r["snippet"] for r in results[:3]])
    except Exception as e:
        return f"Search failed: {str(e)}"
```

### Step 2: Create Tool
```python
# tools.py
def setup_web_search_tool():
    """Setup web search tool."""
    tool = FunctionTool.from_defaults(
        web_search_function,
        name="web_search_tool",
        description=(
            "Searches the web for current information. "
            "Use when the query requires up-to-date information "
            "not available in documents or database. "
            "Returns top 3 search results."
        ),
    )
    return tool
```

### Step 3: Add to Workflow
```python
# app.py
web_search_tool = setup_web_search_tool()
workflow = RouterOutputAgentWorkflow(
    tools=[sql_tool, docs_tool, web_search_tool],
    verbose=False,
    timeout=120
)
```

### Step 4: Test
```python
result = await workflow.run(message="What's the latest news about AI?")
# Should trigger web_search_tool
```

---

## Related Documentation
- [Agent Architecture](../system/agent_architecture.md) - Workflow details
- [Project Architecture](../system/project_architecture.md) - System overview

---

**Last Updated**: 2025-10-16
