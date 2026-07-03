# ArdurAI Almanac — The AI Tool Encyclopedia

> A living, structured encyclopedia of 566+ AI tools across 10 categories. Independently surveyed, benchmark-ready, continuously updated.

**Authored by Team Ardur · CC BY 4.0**

[![Tools](https://img.shields.io/badge/Tools-566-blue)](https://github.com/ArdurAI/almanac)
[![Categories](https://img.shields.io/badge/Categories-10-green)](https://github.com/ArdurAI/almanac)
[![Updated](https://img.shields.io/badge/Updated-Daily_at_3am_UTC-orange)](https://github.com/ArdurAI/almanac)
[![License](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey)](https://creativecommons.org/licenses/by/4.0/)

---

## What Is This?

The ArdurAI Almanac is the most comprehensive open-source catalog of AI tools on the internet. Every tool gets a standardized 10-section deep analysis covering:

1. How the tool is useful
2. Gotchas and pitfalls
3. Limitations
4. Security assessment
5. Non-technical accessibility (1-10)
6. Unique value vs alternatives
7. Competitive ranking
8. Development activity
9. Maintainer contacts
10. Usage guidance

---

## Categories

| Category | Repo | Tools | Description |
|----------|------|-------|-------------|
| Agent Memory | [repos/agent-memory-almanac](repos/agent-memory-almanac) | 15 | Memory systems for AI agents |
| AI Code Editors | [repos/ai-code-editor-almanac](repos/ai-code-editor-almanac) | 30 | AI-powered code editors and IDE assistants |
| Vector Databases | [repos/ai-vector-database-almanac](repos/ai-vector-database-almanac) | 16 | Vector databases and RAG infrastructure |
| Model Serving | [repos/ai-model-serving-almanac](repos/ai-model-serving-almanac) | 47 | LLM inference engines and model serving |
| AI Security | [repos/ai-security-almanac](repos/ai-security-almanac) | 35 | AI security, guardrails, and safety tools |
| AI Protocols | [repos/ai-protocol-almanac](repos/ai-protocol-almanac) | 50 | Agent communication protocols and standards |
| LLMOps | [repos/ai-llmops-almanac](repos/ai-llmops-almanac) | 53 | LLMOps platforms and workflow automation |
| AI Infrastructure | [repos/ai-infrastructure-almanac](repos/ai-infrastructure-almanac) | 142 | Umbrella almanac — all AI infrastructure tools |
| AI Observability | [repos/ai-observability-almanac](repos/ai-observability-almanac) | 96 | Observability, logging, and monitoring for AI |
| Agent Frameworks | [repos/ai-agent-framework-almanac](repos/ai-agent-framework-almanac) | 82 | Agent orchestration and multi-agent frameworks |

**Total: 566 tools across 10 categories**

---

## Quick Start

### Clone with submodules

```bash
git clone --recurse-submodules https://github.com/ArdurAI/almanac.git
cd almanac
```

This gives you all 10 almanac repos in one directory.

### Browse tools

Each repo's `tools/` directory contains markdown files with full deep analysis. Each repo also has a machine-readable `tools/INDEX.yaml`.

### Search across all repos

```bash
# Search for a tool across all repos
grep -r "Qdrant" repos/*/tools/

# Use the CLI tool
almanac search "vector database"
almanac compare qdrant pinecone
```

### CLI Tool

```bash
pip install ardur-almanac
almanac search "agent memory"
almanac info mem0
almanac top vector-databases
almanac categories
```

### MCP Server (for AI agents)

```bash
python3 mcp_server.py
```

AI agents (Hermes, Codex, Cursor, Claude) can query the almanac via the Model Context Protocol with tools: `almanac_search`, `almanac_info`, `almanac_compare`, `almanac_top`, `almanac_categories`, `almanac_recommend`.

---

## Structured Data

All tools are available as structured YAML in the `data/tools/` directory of the automation suite, following a standardized JSON Schema. Each tool entry includes:

- GitHub metadata (stars, issues, activity)
- Deep analysis (all 10 sections)
- Composite scores (multi-factor ranking)
- Cross-references to other almanac repos

---

## Daily Updates

The almanac is monitored daily at 3am UTC for:

- New releases and version changes
- Security advisories
- Star count changes
- Repository archival
- License changes
- Issue count trends

Changes are automatically pushed to the affected repos.

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) in any individual repo. To add or update a tool:

1. Fork the relevant repo
2. Create/edit the tool file in `tools/`
3. Fill in all 10 deep analysis sections
4. Submit a PR with "Authored by Team Ardur" attribution

---

## License

All content: CC BY 4.0 — Authored by Team Ardur
