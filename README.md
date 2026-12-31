# Alumnx AI Labs agent

WhatsApp-style assistant: knowledge-base chat, resume-based job matching, token and cost tracking, feedback dashboard.

## Run
1. `pip install -r requirements.txt`
2. Copy `.env.example` to `.env` and fill it in.
3. Paste the knowledge base into `kb.md`.
4. `uvicorn app:app --reload`, then open http://localhost:8000 (dashboard: /dashboard).

## Design
- FastAPI, SQLite and plain HTML: one service, no build step.
- Retrieval: heading-based chunks, `gemini-embedding-001`, top 4 by cosine similarity, kept in memory.
- One model call returns answer, question type and sentiment, to save cost.
- Jobs: model extracts search terms, MCP keyword search, model reranks. Links not in the portal output are dropped.
- Secrets are in environment variables. Resume files are not stored; a short skills list and the job reply are.

## Limits
- A random browser ID identifies users; there is no login.
- SQLite needs a persistent disk when deployed, or history is lost on restart.
- Embedding token counts are estimates.
