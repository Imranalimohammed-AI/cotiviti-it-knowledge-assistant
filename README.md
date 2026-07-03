<div align="center">

# Cotiviti IT Knowledge Assistant

**AI-powered knowledge assistant for the Cotiviti IT team**

[![Python](https://img.shields.io/badge/Python-3.14-3776ab?style=flat-square&logo=python&logoColor=white)](https://python.org)
[![Claude](https://img.shields.io/badge/Claude-Powered-cc785c?style=flat-square)](https://anthropic.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-22c55e?style=flat-square)](LICENSE)
[![Branch](https://img.shields.io/badge/branch-main-3b82f6?style=flat-square&logo=git&logoColor=white)](https://github.com/Imranalimohammed-AI/cotiviti-it-knowledge-assistant)

*Cotiviti IT Engineering · Internal Support Tool*

</div>

---

## Overview

An AI-powered knowledge assistant for the Cotiviti IT team. Uses a RAG pipeline to surface relevant internal knowledge base content for IT queries — powered by Claude and a local FAISS vector store.

---

## Features

- Retrieval-Augmented Generation (RAG) over internal KB documents
- Local FAISS vector store — KB data stays on-premises
- Claude-powered natural language responses
- Input sanitisation and prompt injection protection
- Corporate SSL trust via Windows Certificate Store

---

## Branch Strategy

```
main          ← production, protected (PR-only)
  └── develop ← integration, all PRs target here
        ├── feature/<name>
        ├── fix/<name>
        └── hotfix/<name>
```

---

## Quick Start

```powershell
# Clone
git clone git@github.com:Imranalimohammed-AI/cotiviti-it-knowledge-assistant.git
cd cotiviti-it-knowledge-assistant

# Create virtual environment
uv venv .venv
.\.venv\Scripts\Activate.ps1

# Install dependencies
uv pip install -r requirements.txt

# Set API key
[Environment]::SetEnvironmentVariable("ANTHROPIC_API_KEY", "sk-ant-...", "User")

# Run
python main.py
```

---

## Security

| Control | Implementation |
|---------|---------------|
| API key | `ANTHROPIC_API_KEY` env var only |
| Prompt injection | Input sanitised before sending to Claude |
| KB data | `kb_data/` excluded from version control |
| SSL | Verification always enabled |

See [SECURITY.md](SECURITY.md) for the full policy.

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for branching strategy and PR guidelines.

## License

MIT © 2026 Imranali Mohammed — see [LICENSE](LICENSE)
