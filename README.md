# Applied AI Engineering Lab

> My build-first path from senior Android engineering into applied AI engineering, one working feature at a time.

Each lab ships a small, useful feature and introduces a concept only when that feature needs it: build, test, learn what was missing, then write up the decisions. Progress is logged in [docs/PROGRESS.md](docs/PROGRESS.md).

## Labs

| Lab | What it covers | Status |
|---|---|---|
| [01 Workshop order CLI](01-workshop-order-cli/) | Python foundations, testing with pytest | 🟡 In progress |
| [02 Order API](02-order-api/) | FastAPI, Pydantic, async I/O, persistence | ⚪ Planned |
| [03 Structured AI extraction](03-structured-ai-extraction/) | LLM structured output and evaluation | ⚪ Planned |
| [04 Semantic search](04-semantic-search/) | Embeddings and retrieval | ⚪ Planned |
| [05 RAG assistant](05-rag-assistant/) | Grounded answers, citations, RAG evals | ⚪ Planned |
| [06 Tool-calling workflow](06-tool-calling-workflow/) | Tools, state, human approval, recovery | ⚪ Planned |
| [07 MCP server](07-mcp-server/) | MCP tools and resources, auth and permissions | ⚪ Planned |
| [08 Production AI](08-production-ai/) | Docker, CI, tracing, security, deployment | ⚪ Planned |
| [09 Mobile AI](09-mobile-ai/) | Android/KMP integration, on-device benchmarks | ⚪ Planned |

Each lab unlocks only after the previous one passes its checkpoint ([learning contract](docs/LEARNING_CONTRACT.md)).

## Run it

Requires Python 3.12+ and [uv](https://docs.astral.sh/uv/).

```bash
uv sync
uv run pytest
```

Setup details: [docs/SETUP.md](docs/SETUP.md). Roadmap and resources: [docs/ROADMAP.md](docs/ROADMAP.md), [docs/RESOURCES.md](docs/RESOURCES.md).

## Related

- [upgrade-briefing](https://github.com/Ayodeji97/upgrade-briefing): a full RAG + evals project built alongside these labs.

Built by [Daniel Ogunleye](https://www.linkedin.com/in/daniel-ayodeji/).
