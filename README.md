# agent-orchestrator

LangGraph Orchestrator Agent for the Doki Stack platform. The brain of the system — receives natural language requests, gathers parameters, coordinates MCP servers and sub-agents, and manages the HITL approval flow.

## Purpose

The Orchestrator Agent is the entry point for all user requests. It receives natural language input, decomposes it into structured parameters through interactive follow-up questions, fetches context from Scanner MCP, evaluates policies via Policy MCP, spawns automation agents for code generation, and manages the mandatory HITL approval gate.

## Technology Stack

| Component | Technology |
|-----------|-----------|
| Language | Python 3.12+ |
| Agent Framework | LangGraph |
| API | FastAPI |
| LLM | Ollama/vLLM + Qwen 2.5 Coder |
| Checkpointing | langgraph-checkpoint-postgres |
| Message Queue | aio-pika (RabbitMQ) |
| Shared Library | doki-shared |

## Graph Nodes

```
receive_request → gather_params → fetch_context → evaluate_policy
  → create_plan → hitl_gate → execute → audit_and_learn
```

## Governance Limits

| Limit | Value |
|-------|-------|
| Token budget | 200K tokens per execution plan |
| Sub-agent invocations | Max 20 per plan |
| Wall-clock timeout | 2 hours per plan |
| Cycle detection | 2 identical checkpoint hashes |
| Orchestrator iterations | Max 10 |

## Implementation Phase

**Phase 2** (Weeks 15-20) — The MVP core. Built after MCP servers are operational.

## License

Apache License 2.0 — see [LICENSE](LICENSE)
