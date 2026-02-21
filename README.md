# Hey, I'm Deeq 👋

Solo founder building **HyperStack** — typed graph memory for AI agents.

## What I'm Building

Most agent memory tools use LLMs to extract relationships. That means hallucinated links, fuzzy retrieval, and zero auditability.

**HyperStack is different.** Agents explicitly define typed relationships in a knowledge graph they can branch, diff, merge, and time-travel through — like Git, but for memory.

- 🔗 **Exact typed relations** — `blocks→deploy` returns only what blocks deploy. Deterministic. No hallucination.
- 🌿 **Git-style branching** — fork memory, experiment, merge or discard
- 🕐 **Time-travel** — reconstruct the full graph at any past timestamp
- 🔍 **Provenance** — every card tracks confidence, truthStratum, verifiedBy, sourceAgent
- 🤝 **Cross-framework** — works with Cursor, Claude, LangGraph, or any agent stack
- 🏠 **Self-hostable** — one Docker command, point at your own Postgres + optional Ollama for fully local embeddings

## Packages

| Package | Description |
|---|---|
| [hyperstack-mcp](https://npmjs.com/package/hyperstack-mcp) | 14-tool MCP server for Cursor + Claude |
| [hyperstack-py](https://pypi.org/project/hyperstack-py/) | Python SDK |
| [hyperstack-langgraph](https://pypi.org/project/hyperstack-langgraph/) | LangGraph integration |
| [hyperstack-core](https://github.com/deeqyaqub1-cmd/hyperstack-core) | Open SDK + self-hosting docs |

## Quick Start

```bash
# MCP (Cursor / Claude Desktop)
npm install -g hyperstack-mcp

# Python
pip install hyperstack-py

# Self-host (OpenAI for embeddings)
docker run -d -p 3000:3000 \
  -e DATABASE_URL=postgresql://... \
  -e JWT_SECRET=your-secret \
  -e OPENAI_API_KEY=sk-... \
  ghcr.io/deeqyaqub1-cmd/hyperstack:latest

# Self-host (fully local — Ollama for embeddings)
docker run -d -p 3000:3000 \
  -e DATABASE_URL=postgresql://... \
  -e JWT_SECRET=your-secret \
  -e EMBEDDING_BASE_URL=http://host.docker.internal:11434 \
  -e EMBEDDING_MODEL=nomic-embed-text \
  ghcr.io/deeqyaqub1-cmd/hyperstack:latest
```

## Links

🌐 [cascadeai.dev](https://cascadeai.dev) · 📦 [Self-hosting guide](https://github.com/deeqyaqub1-cmd/hyperstack-core/blob/main/SELF_HOSTING.md) · 📧 deeq.yaqub1@gmail.com

---

*$0 MRR → building in public. Product: 9/10. Distribution: 4/10 and climbing.*
