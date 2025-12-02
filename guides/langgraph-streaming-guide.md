# LangGraph Live State Streaming Guide

## Overview
LangGraph provides multiple streaming modes to get real-time state updates during graph execution, perfect for tracking progress and displaying live updates in frontends.

## Streaming Modes

### 1. `values` - Full State (Best for Frontend Tracking)
Returns the complete state JSON after each node execution.

```python
for chunk in graph.stream(
    {"topic": "ice cream"},
    stream_mode="values"
):
    print(chunk)  # Full state JSON after each step
```

### 2. `updates` - State Deltas
Returns only the changes to state after each node.

```python
for chunk in graph.stream(input_data, stream_mode="updates"):
    print(chunk)  # Only changed fields
```

### 3. Other Modes
- `messages` - LLM tokens with metadata
- `custom` - Custom streamed data from nodes
- `debug` - Detailed execution traces

### 4. Multiple Modes Simultaneously
```python
for chunk in graph.stream(
    input_data,
    stream_mode=["values", "updates", "messages"]
):
    # chunk contains all requested streaming data
    pass
```

## Frontend Integration with FastAPI + SSE

### Backend (Server-Sent Events)
```python
from fastapi import FastAPI
from fastapi.responses import StreamingResponse
import json

app = FastAPI()

@app.post("/run-agent")
async def run_agent(input_data: dict):
    async def event_stream():
        async for chunk in graph.astream(
            input_data,
            stream_mode="values"
        ):
            # Send state as SSE
            yield f"data: {json.dumps(chunk)}\n\n"

    return StreamingResponse(
        event_stream(),
        media_type="text/event-stream"
    )
```

### Frontend (JavaScript/React)
```javascript
const eventSource = new EventSource('/run-agent');

eventSource.onmessage = (event) => {
    const state = JSON.parse(event.data);
    console.log('Current state:', state);
    // Update UI with state
    setGraphState(state);
};

eventSource.onerror = (error) => {
    console.error('SSE error:', error);
    eventSource.close();
};
```

## Getting State Outside Nodes

```python
# Access current state outside of node execution
current_state = app.get_state(thread_id)
print(current_state)
```

## LangGraph API Streaming (Cloud/Deployed)

### REST Endpoint
```
GET /threads/{thread_id}/runs/{run_id}/stream
```

### SDK Method
```python
from langgraph_sdk import get_client

client = get_client()
async for chunk in client.runs.join_stream(thread_id, run_id):
    print(chunk)
```

## Advanced: AG-UI Protocol
For rich frontend integration with event-driven architecture:

```python
from copilotkit import CopilotKitCheckpointer

# Custom checkpointer emits AG-UI events on state changes
checkpointer = CopilotKitCheckpointer(base_checkpointer)

graph = StateGraph(State).compile(checkpointer=checkpointer)
```

Benefits:
- Automatic event emission on state changes
- Built-in frontend components
- Tool usage tracking
- Real-time agent-UI synchronization

## Example: Complete FastAPI Integration

```python
from fastapi import FastAPI, WebSocket
from langgraph.graph import StateGraph, START, END
from typing import TypedDict
import json

class State(TypedDict):
    topic: str
    joke: str
    progress: str

def refine_topic(state: State):
    return {
        "topic": state["topic"] + " and cats",
        "progress": "Topic refined"
    }

def generate_joke(state: State):
    return {
        "joke": f"Joke about {state['topic']}",
        "progress": "Joke generated"
    }

graph = (
    StateGraph(State)
    .add_node(refine_topic)
    .add_node(generate_joke)
    .add_edge(START, "refine_topic")
    .add_edge("refine_topic", "generate_joke")
    .add_edge("generate_job", END)
    .compile()
)

app = FastAPI()

@app.post("/stream-agent")
async def stream_agent(input_data: dict):
    async def event_stream():
        async for chunk in graph.astream(
            input_data,
            stream_mode="values"
        ):
            yield f"data: {json.dumps(chunk)}\n\n"
        yield "data: [DONE]\n\n"

    return StreamingResponse(
        event_stream(),
        media_type="text/event-stream"
    )
```

## Key Takeaways

1. **Use `stream_mode="values"`** for complete state tracking
2. **Server-Sent Events (SSE)** is the simplest frontend integration
3. **Multiple streaming modes** can be combined for richer data
4. **`get_state()`** allows state access outside execution flow
5. **AG-UI Protocol** provides advanced frontend integration

## Resources
- [LangGraph Streaming Concepts](https://langchain-ai.github.io/langgraph/concepts/streaming/)
- [Streaming How-To](https://langchain-ai.github.io/langgraph/how-tos/streaming/)
- [AG-UI Protocol](https://www.copilotkit.ai/blog/how-to-add-a-frontend-to-any-langgraph-agent-using-ag-ui-protocol)

---
*Note: LangGraph v1.0 releasing October 2025 may include streaming API updates*
