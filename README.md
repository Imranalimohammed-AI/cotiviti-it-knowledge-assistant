# Cotiviti IT Knowledge Assistant

Cotiviti IT Engineering | Employee-Facing IT Support Bot

An AI-powered IT support assistant built on Claude and RAG (Retrieval-Augmented Generation). Serves 3 distinct AI agents tailored to different Cotiviti audiences — TechOps Engineers, Command Center / Service Desk Analysts, and End Users.

---

## 3 AI Agents

| Agent | Audience | Style |
|-------|----------|-------|
| **Agent 1 — TechOps** | L3/L4 Engineers | Technical, command-ready, no preamble. CLI commands, log paths, config files |
| **Agent 2 — ICC / Service Desk** | Analysts & SD Agents | ITIL-aligned, numbered steps, escalation triggers, SLA context |
| **Agent 3 — End User** | All Cotiviti Employees | Plain language, step-by-step, warm and jargon-free |

The active agent is selected via the **Role** dropdown in the top-right of the UI.

---

## Setup

**1. Create and activate the virtual environment:**

```powershell
cd AI-Vibecoding
.\.venv\Scripts\Activate.ps1
```

**2. Install dependencies:**

```powershell
uv pip install -r requirements.txt
```

**3. Set your API key in `.env`:**

```
ANTHROPIC_API_KEY=sk-ant-...
```

Or set it directly in PowerShell:

```powershell
$env:ANTHROPIC_API_KEY = "sk-ant-..."
```

**4. Run:**

```powershell
python main.py
```

---

## Run Modes

| Command | Description |
|---------|-------------|
| `python main.py` | **Tkinter UI** — multi-audience Knowledge Assistant (default) |
| `python main.py --chat` | Plain CLI chat (End User mode) |
| `python main.py --chat --role techops` | CLI chat — TechOps Engineer agent |
| `python main.py --chat --role icc` | CLI chat — ICC Analyst agent |
| `python main.py --chat --role sd` | CLI chat — Service Desk agent |
| `python main.py --admin` | Admin CLI — ingest documents into the knowledge base |
| `python main.py --admin-chat` | Admin chat — KB review, analytics, alert triage |

---

## Knowledge Base Management

Load documents into the KB via the **Admin menu** in the UI or the `--admin` CLI:

- Supported formats: `.pdf`, `.docx`, `.txt`, `.md`
- Web scraping: paste any `https://` Confluence or KB article URL
- Documents are chunked (400 words, 60-word overlap), embedded with `all-MiniLM-L6-v2`, and stored in a local FAISS index

KB data is stored in `kb_data/`:

| File | Contents |
|------|----------|
| `kb_data/faiss.index` | FAISS vector index |
| `kb_data/metadata.json` | Chunk text + source + ingestion timestamp |
| `kb_data/draft_kb_queue.jsonl` | Auto-generated draft KB articles (Low confidence answers) |
| `kb_data/update_flags.jsonl` | Articles flagged as outdated by users |
| `kb_data/admin_auth.json` | Hashed admin portal password |

---

## Features

| Feature | Detail |
|---------|--------|
| RAG pipeline | Top-5 KB chunks retrieved and injected into every prompt |
| Prompt caching | System prompt cached with `cache_control: ephemeral` — lower latency |
| Draft KB auto-trigger | Low-confidence answers auto-generate a draft KB article for review |
| KB update flagging | User mentions "outdated / wrong" → flagged for KB Manager |
| Confidence scoring | High / Medium / Low shown on every answer |
| Prompt injection guard | Input sanitized before every Claude call |
| Corporate SSL trust | `truststore` uses Windows Certificate Store — no SSL errors on corp network |

---

## Security

- API key loaded from environment variable only — never hardcoded
- All user input sanitized for prompt injection before Claude calls
- PII/PHI guardrails enforced in system prompt
- Admin portal password hashed with PBKDF2-HMAC-SHA256 (200,000 iterations)
