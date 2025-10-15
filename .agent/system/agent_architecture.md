# Agent Architecture

## Overview

The RouterOutputAgentWorkflow is a sophisticated event-driven agent system that intelligently routes user queries to specialized tools (SQL or Document search) and orchestrates their execution.

---

## Architecture Pattern

**Type**: Event-Driven Workflow  
**Framework**: LlamaIndex Workflow System  
**Concurrency**: Async/Await with parallel tool execution  
**State Management**: Context-based with chat history

---

## Workflow Components

### Event Types

#### 1. **StartEvent**
- **Trigger**: User submits a query
- **Payload**: `message` (user query string)
- **Purpose**: Initiates the workflow

#### 2. **InputEvent**
- **Trigger**: After message preparation or tool gathering
- **Payload**: None (uses workflow state)
- **Purpose**: Signals ready for LLM processing

#### 3. **GatherToolsEvent**
- **Trigger**: LLM determines tool calls needed
- **Payload**: `tool_calls` (list of ToolSelection objects)
- **Purpose**: Collects all tool calls for dispatch

#### 4. **ToolCallEvent**
- **Trigger**: Individual tool needs execution
- **Payload**: `tool_call` (single ToolSelection)
- **Purpose**: Executes one specific tool

#### 5. **ToolCallEventResult**
- **Trigger**: Tool execution completes
- **Payload**: `msg` (ChatMessage with tool output)
- **Purpose**: Returns tool result to workflow

#### 6. **StopEvent**
- **Trigger**: Final answer ready or error occurs
- **Payload**: `result` (final response string)
- **Purpose**: Terminates workflow and returns result

---

## Workflow Steps

### Step 1: `prepare_chat()`
**Input**: StartEvent  
**Output**: InputEvent

**Logic**:
1. Extract user message from StartEvent
2. Validate message exists
3. Create ChatMessage with role="user"
4. Append to chat_history
5. Emit InputEvent to proceed

**Error Handling**: Raises ValueError if message missing

---

### Step 2: `chat()`
**Input**: InputEvent  
**Output**: GatherToolsEvent | StopEvent

**Logic**:
1. Call LLM with tools and chat history
2. Allow parallel tool calls
3. Extract tool calls from LLM response
4. Append AI message to chat history
5. If no tool calls → return StopEvent with answer
6. If tool calls exist → return GatherToolsEvent

**Error Handling**:
- Catches asyncio.CancelledError
- Catches general exceptions
- Returns user-friendly error message in StopEvent

**Key Features**:
- Verbose logging of AI messages
- Parallel tool call support
- Graceful degradation on errors

---

### Step 3: `dispatch_calls()`
**Input**: GatherToolsEvent  
**Output**: ToolCallEvent (multiple)

**Logic**:
1. Extract tool_calls from event
2. Store count in context: `num_tool_calls`
3. For each tool call:
   - Create ToolCallEvent
   - Send event to workflow (non-blocking)
4. Return None (events dispatched asynchronously)

**Concurrency**: Enables parallel tool execution

---

### Step 4: `call_tool()`
**Input**: ToolCallEvent  
**Output**: ToolCallEventResult

**Logic**:
1. Extract tool_call from event
2. Get tool_id for tracking
3. Retrieve tool from tools_dict by name
4. Execute tool with kwargs: `await tool.acall(**kwargs)`
5. Handle response format:
   - If dict with "response" key → extract response and trust_score
   - Otherwise → convert to string
6. Create ChatMessage with:
   - role="tool"
   - content=response
   - additional_kwargs={tool_call_id, name, trust_score, tool_used}
7. Return ToolCallEventResult

**Error Handling**:
- Catches asyncio.CancelledError → returns "cancelled" message
- Catches general exceptions → returns error message
- Never fails workflow, always returns result

**Special Handling**:
- Document tool returns dict: `{"response": str, "trust_score": float}`
- SQL tool returns string directly
- Trust score only present for document tool

---

### Step 5: `gather()`
**Input**: ToolCallEventResult  
**Output**: InputEvent | None

**Logic**:
1. Collect all ToolCallEventResult events
2. Wait for count to match `num_tool_calls` from context
3. If not all collected → return None (wait)
4. If all collected:
   - Append each tool message to chat_history
   - Return InputEvent to restart loop

**Loop Behavior**: Returns to Step 2 (chat) with updated history

**Error Handling**:
- Catches exceptions
- Returns StopEvent with error message instead of looping

---

## Workflow Execution Flow

```
User Query
    ↓
[StartEvent]
    ↓
prepare_chat() → [InputEvent]
    ↓
chat() → LLM Decision
    ↓
    ├─→ No Tools → [StopEvent] → Return Answer
    │
    └─→ Tools Needed → [GatherToolsEvent]
            ↓
        dispatch_calls() → [ToolCallEvent] × N (parallel)
            ↓
        call_tool() × N (concurrent execution)
            ↓
        [ToolCallEventResult] × N
            ↓
        gather() → [InputEvent]
            ↓
        chat() → LLM Synthesizes Results
            ↓
        [StopEvent] → Return Final Answer
```

---

## State Management

### Chat History
**Type**: `List[ChatMessage]`  
**Scope**: Workflow instance  
**Lifecycle**: Persists across turns, cleared on reset

**Contents**:
- User messages (role="user")
- AI messages (role="assistant")
- Tool messages (role="tool")

**Purpose**:
- Provides context for multi-turn conversations
- Enables LLM to reference previous interactions
- Tracks tool usage and results

### Context Store
**Type**: Workflow Context object  
**Scope**: Single workflow run  
**Lifecycle**: Created per run, destroyed after

**Contents**:
- `num_tool_calls`: Count of tools to execute
- Event collection state

---

## Tool Integration

### Tool Dictionary
**Structure**: `Dict[str, BaseTool]`  
**Key**: Tool name (e.g., "sql_tool", "document_tool")  
**Value**: Tool instance

### Tool Execution
**Method**: `await tool.acall(**kwargs)`  
**Async**: Yes (non-blocking)  
**Parallel**: Yes (multiple tools can run simultaneously)

### Tool Response Formats

#### SQL Tool
```python
# Returns string directly
"The population of Houston, Texas is 2,303,000."
```

#### Document Tool
```python
# Returns dictionary
{
    "response": "Based on the context...",
    "trust_score": 0.85
}
```

---

## LLM Integration

### Model Configuration
**Source**: `Settings.llm` or provided LLM instance  
**Default**: OpenRouter with Qwen Turbo  
**Method**: `achat_with_tools()`

### Tool Selection
**Method**: `get_tool_calls_from_response()`  
**Error Handling**: `error_on_no_tool_call=False`  
**Parallel Calls**: `allow_parallel_tool_calls=True`

### Tool Call Structure
```python
ToolSelection(
    tool_id="call_abc123",
    tool_name="sql_tool",
    tool_kwargs={"input": "What is the population of Houston?"}
)
```

---

## Concurrency Model

### Async Execution
- All steps are async (`async def`)
- Uses `await` for I/O operations
- Non-blocking tool execution

### Parallel Tool Calls
1. LLM can request multiple tools simultaneously
2. `dispatch_calls()` sends all ToolCallEvents at once
3. `call_tool()` executes concurrently
4. `gather()` waits for all to complete

**Example**:
```
Query: "Compare Houston and Dallas populations"
→ LLM calls sql_tool twice in parallel
→ Both execute simultaneously
→ Results gathered and synthesized
```

---

## Error Handling Strategy

### Graceful Degradation
- Tool failures don't crash workflow
- Errors returned as tool messages
- LLM can handle error messages

### Timeout Protection
**Default**: 120 seconds  
**Behavior**: Workflow terminates if exceeded  
**Per-Query**: 60 seconds in app.py

### Cancellation Handling
- Detects `asyncio.CancelledError`
- Returns user-friendly message
- Prevents workflow breakdown

### Exception Catching
**Locations**:
- `chat()`: LLM call failures
- `call_tool()`: Tool execution failures
- `gather()`: Collection failures

**Response**: Always returns valid event (never raises)

---

## Verbose Mode

### Logging Output
When `verbose=True`:
- Chat messages logged
- Tool calls logged with function name and kwargs
- Tool responses logged (including trust scores)

### Debug Information
```
Calling function document_tool with msg {'query': '...'}
Tool document_tool returned dict: response='...', trust_score=0.85
```

---

## Workflow Reset

### Method: `reset()`
**Purpose**: Clear chat history between sessions  
**Effect**: `self.chat_history = []`  
**Use Case**: Starting fresh conversation

---

## Performance Characteristics

### Latency Components
1. **LLM Call**: ~1-3 seconds (depends on model)
2. **Tool Execution**:
   - SQL: ~100-500ms
   - Document: ~2-5 seconds (includes Codex validation)
3. **Synthesis**: ~1-2 seconds (LLM combines results)

**Total**: ~3-10 seconds per query

### Optimization Strategies
- Parallel tool execution (reduces latency)
- Cached embeddings (faster vector search)
- Timeout limits (prevents hanging)

---

## Comparison with Traditional Agents

### Traditional Agent
```
Query → LLM → Tool 1 → LLM → Tool 2 → LLM → Answer
(Sequential, slow)
```

### RouterOutputAgentWorkflow
```
Query → LLM → [Tool 1 + Tool 2] → LLM → Answer
(Parallel, fast)
```

**Advantage**: 2-3x faster for multi-tool queries

---

## Extension Points

### Adding New Tools
1. Create tool instance (QueryEngineTool or FunctionTool)
2. Add to tools list in workflow initialization
3. LLM automatically learns to use it

### Custom Events
1. Define new Event class
2. Add step to handle event
3. Emit from existing steps

### Custom Steps
1. Decorate with `@step()`
2. Define input/output event types
3. Implement logic

---

## Related Documentation
- [Project Architecture](./project_architecture.md) - Overall system design
- [Cleanlab Codex Integration](./codex_integration.md) - Validation details
- [Database Schema](./database_schema.md) - Data structure

---

**Last Updated**: 2025-10-16
