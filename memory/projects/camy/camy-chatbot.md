---
type: memory
category: project
created: 2026-11-26
updated: 2026-11-26
agent: claude-code
tags: [work, python, rag, llm, camy]
---
# Camy chatbot (Camy Assistant)

Python RAG chatbot and training recommendation API for the CAMY.ID platform: an AI learning mentor.

- Path: `~/Herd/camy-chatbot`
- Remote: GitLab `hrcentro/camy-chatbot`
- Stack: Python 3.13, FastAPI + Uvicorn (port 8010), LangChain + `langchain-postgres`,
  Google Gemini (chat `gemini-3.6-flash`, embeddings `gemini-embedding-001`, 3072 dims),
  PostgreSQL 16 + pgvector (port 5433 in Docker), scikit-learn, Docker Compose.

## What it does
- **RAG answers** grounded in CAMY learning materials and user-uploaded files
  (.pdf, .txt, .docx, .html, .md, .csv, YouTube transcripts). System prompt is in Indonesian.
- **Sessions:** chat history per session in PostgreSQL; uploaded files are isolated per `session_id`.
- **Training recommendations:** batch (pre-trained `recommender_model2.pkl`) and text-based
  (TF-IDF + cosine similarity, for example from a CV).

## Two databases
| Database | Env var | Role |
|---|---|---|
| PostgreSQL + pgvector | `DB_URI` | Chatbot data (`users`, `chat_sessions`, `messages`) and vectors. Read/write |
| MySQL (main CAMY.ID DB) | `DATA_DB_URI` | `materials`, `trainings`, `material_files`, … **Read-only** source |

Sync MySQL → pgvector with `POST /admin/sync-data` (or `sync_pipeline.py`).
The frontend (`camy-fe-v2`) calls it through Next.js rewrites to `:8010`.

## History
- Started 2025-10-20; 22 commits.
- 2026-01: SQL-to-vector sync pipeline and recommendation engine.
- 2026-08-17: **vector DB moved from Qdrant to pgvector.**
- 2026-09-15 (latest): replaced an unsupported Gemini model.

## State (2026-11-26)
- Branch `main`, `README.md` modified (not committed).
- Remote branches: `Vercel-Dev`, `feature/update-chatbot`, `feature/update-context`, `feature/update-model`.
- `docs/CHATBOT_GUIDE.md` (Indonesian) still names `gemini-2.5-flash`; the README names
  `gemini-3.6-flash`. Check `config.py` for the model actually used.

## Related
[[camy]] (hub) · [[camy-backend]] (this service reads its MySQL database) · [[camy-frontend]] (chatbot page on branch `feature/dev-chatbot`)

**Why:** Separate service from the Laravel app, with its own database and LLM dependency.
**How to apply:** Never write to the CAMY.ID MySQL database from here. Check the Gemini model name
in code before changing prompts or models.
