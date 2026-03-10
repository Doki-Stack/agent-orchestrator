# agent-orchestrator — High-Level Design

## Overview

The Orchestrator Agent is a LangGraph stateful graph that processes natural language infrastructure requests end-to-end. It uses PostgreSQL checkpointing for persistence and HITL interrupts for mandatory human approval.

## Architecture

```
agent-orchestrator/
├── src/
│   └── orchestrator/
│       ├── __init__.py
│       ├── main.py            # FastAPI entry point
│       ├── graph.py           # LangGraph graph definition
│       ├── nodes/
│       │   ├── receive.py     # Parse NL request
│       │   ├── gather.py      # Interactive parameter gathering
│       │   ├── context.py     # Call Scanner MCP (get-context)
│       │   ├── policy.py     # Call Policy MCP (evaluate-policy)
│       │   ├── plan.py        # Spawn automation agent, generate plan
│       │   ├── hitl.py        # HITL gate (interrupt_before)
│       │   ├── execute.py     # Call Execution MCP (apply)
│       │   └── audit.py       # Log outcome, emit events
│       ├── state.py           # Graph state schema
│       └── config.py          # Environment configuration
├── tests/
├── pyproject.toml
├── Dockerfile
└── openapi.yaml
```

## HITL Flow

```
Plan generated → interrupt_before on hitl_gate
  → State persisted to PostgreSQL
  → API server polls for pending approvals
  → User approves/rejects in UI
  → Graph resumes from checkpoint
  → If approved → execute → audit
  → If rejected → return to gather_params with feedback
```

## Dependencies

| Dependency | Type |
|-----------|------|
| `shared-python` | Python library |
| `db-schemas` | SQL migrations (checkpoint tables) |
| Scanner MCP | HTTP (get-context) |
| Policy MCP | HTTP (evaluate-policy) |
| Execution MCP | HTTP (terraform-plan, terraform-apply) |
| PostgreSQL | Checkpointing, task state |
| RabbitMQ | Event emission for SSE |
| Ollama/vLLM | LLM inference |
