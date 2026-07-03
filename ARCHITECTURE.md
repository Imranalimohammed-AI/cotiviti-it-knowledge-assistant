# Cotiviti IT Knowledge Assistant — Architecture

## Overview

```
Tkinter UI (KnowledgeBotUI)
        │
        │  Role dropdown selects active agent
        ▼
MultiAudienceBot
        ├── Agent 1: TechOps Engineer    (_TECHOPS_SYSTEM_PROMPT)
        ├── Agent 2: ICC / Service Desk  (_ICC_SYSTEM_PROMPT / _SD_SYSTEM_PROMPT)
        └── Agent 3: End User            (_ENDUSER_SYSTEM_PROMPT)
        │
        ▼
KnowledgeBase (RAG)
        ├── SentenceTransformer — all-MiniLM-L6-v2
        ├── FAISS IndexFlatL2
        └── Chunk metadata (source, type, space, ingested_at)
        │
        ▼
Anthropic Claude (claude-sonnet-4-6)
        └── System prompt cached (cache_control: ephemeral)
```

---

## 3 Agent System Prompts

Each agent has its own system prompt that controls tone, format, and depth:

### Agent 1 — TechOps Engineer
- Lead with exact command, no preamble
- Code blocks for CLI, PowerShell, config, registry keys
- Reference RFC numbers, CVE IDs, vendor KB IDs
- Format: `DIAGNOSIS → STEPS → VERIFICATION → ESCALATION`

### Agent 2 — ICC / Service Desk
- Lead with priority (P1–P4) and impact statement
- ITIL-aligned: numbered steps, escalation triggers, handoff notes
- Bridge invite templates and stakeholder update drafts
- Format: `PRIORITY → IMPACT → IMMEDIATE ACTIONS → ESCALATION`

### Agent 3 — End User
- Plain language, no jargon
- Progress framing: "Step 1 of N: ..."
- Warm, patient, encouraging
- Always ends with what to do if steps don't work

---

## Query Flow

```
User types question
        │
        ▼
_sanitize()                  ← prompt injection regex check
        │
        ▼
KnowledgeBase.search()       ← encode query → FAISS top-5 search
        │
        ▼
_rerank()                    ← sort by: source trust → Confluence space → recency
        │
        ▼
_score_confidence()          ← High (≥0.85) / Medium (≥0.65) / Low (<0.65)
        │
        ▼
_build_user_content()        ← inject: session context + RAG chunks + role + query
        │
        ▼
claude-sonnet-4-6            ← role-specific system prompt (cached)
        │
        ├── Confidence suffix appended
        ├── OMEP quip appended (morale booster)
        ├── Feedback prompt appended
        ├── Low confidence → Draft KB article queued (background thread)
        └── Update flag → logged to kb_data/update_flags.jsonl
```

---

## Document Ingestion Flow

```
Admin loads file / scrapes URL
        │
        ▼
load_file() / scrape_url()   ← PDF / DOCX / TXT / MD / web
        │
        ▼
_chunk()                     ← 400-word chunks, 60-word overlap
        │
        ▼
SentenceTransformer.encode() ← 384-dim float32 vectors
        │
        ▼
FAISS.add()                  ← stored in IndexFlatL2
        │
        ▼
metadata list                ← source, type, confluence_space, ingested_at
        │
        ▼
Saved to kb_data/faiss.index + kb_data/metadata.json
```

---

## Confidence & Source Ranking

### Confidence Scoring
| Level | Condition |
|-------|-----------|
| High | Best similarity ≥ 0.85 AND ≥ 2 hits |
| Medium | Best similarity ≥ 0.65 |
| Low | Below 0.65 → auto-triggers Draft KB article |

### Source Priority (Reranking)
| Rank | Source Type |
|------|------------|
| 1 | manual (uploaded documents) |
| 2 | confluence (by space: TechOps > ICC > SD > Self-Service) |
| 3 | web (scraped — TechOps agent only) |
| 4 | session |
| 5 | draft |

---

## File Structure

```
Cotiviti-IT-Knowledge-Assistant/
├── main.py                  — Full application (all 3 agents)
├── requirements.txt         — Pinned dependencies
├── requirements.in          — Source dependency list
├── .env                     — ANTHROPIC_API_KEY
├── README.md
├── ARCHITECTURE.md
└── kb_data/
    ├── faiss.index          — FAISS vector index (created after first doc ingestion)
    ├── metadata.json        — Chunk metadata
    ├── admin_auth.json      — Hashed admin password (PBKDF2-SHA256)
    ├── draft_kb_queue.jsonl — Auto-generated draft KB articles
    └── update_flags.jsonl   — User-flagged outdated articles
```

---

## Model & Embedding

| Component | Value |
|-----------|-------|
| LLM | claude-sonnet-4-6 |
| Embedding model | all-MiniLM-L6-v2 |
| Vector dimensions | 384 |
| Max history | 10 turns (rolling window) |
| Max tokens | 1024 per response |
| Chunk size | 400 words, 60-word overlap |
| Top-K retrieval | 5 chunks |
