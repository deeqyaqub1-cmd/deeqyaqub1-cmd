# Hey, I'm Deeq 👋

Building **HyperStack** — the Agent Provenance Graph for AI agents.

## What I'm Building

**HyperStack is the only memory layer where agents can prove what they knew, trace why they knew it, and coordinate without an LLM in the loop. $0 per operation at any scale.**

*Timestamped facts. Auditable decisions. Deterministic trust. Build agents you can trust at $0/operation.*

Most agent memory tools use LLMs to extract relationships. That means hallucinated links, fuzzy retrieval, and zero auditability.

**HyperStack is different.** Agents explicitly define typed relationships in a knowledge graph they can branch, diff, merge, and time-travel through — like Git, but for memory.

- 🔗 **Exact typed relations** — `blocks→deploy` returns only what blocks deploy. Deterministic. No hallucination.
- 🌿 **Git-style branching** — fork memory, experiment, merge or discard
- 🕐 **Time-travel** — reconstruct the full graph at any past timestamp
- 🔍 **Provenance** — every card tracks confidence, truthStratum, verifiedBy, sourceAgent
- 🤝 **Cross-framework** — works with Cursor, Claude, LangGraph, or any agent stack
- 🏠 **Self-hostable** — one Docker command, point at your own Postgres

## Packages

| Package | Description |
|---|---|
| [hyperstack-mcp](https://npmjs.com/package/hyperstack-mcp) | 10-tool MCP server for Cursor + Claude |
| [hyperstack-py](https://pypi.org/project/hyperstack-py/) | Python SDK (v1.5.3) |
| [hyperstack-langgraph](https://pypi.org/project/hyperstack-langgraph/) | LangGraph integration (v1.5.3) |
| [hyperstack-core](https://npmjs.com/package/hyperstack-core) | Node.js SDK (v1.5.2) |

## Quick Start

```bash
# MCP (Cursor / Claude Desktop)
npm install -g hyperstack-mcp

# Python
pip install hyperstack-py

# Self-host
docker run -d -p 3000:3000 \
  -e DATABASE_URL=postgresql://... \
  -e JWT_SECRET=your-secret \
  ghcr.io/deeqyaqub1-cmd/hyperstack:latest
```

## Links

🌐 [cascadeai.dev/hyperstack](https://cascadeai.dev/hyperstack) · 📧 deeq.yaqub1@gmail.com
