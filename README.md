# r-desk

<div align="center">

![r-desk Interface](frontend/public/r-desk-interface.jpg)

**Document intelligence workspace for searching, organizing, and chatting with cited answers across PDF, DOCX, and TXT libraries.**

</div>

---

## Features

- **Projects & Conversations**: Group documents and chat sessions by project, with search, rename, archive/restore, and export.
- **Cited Answers & PDF Viewer**: Inline `[1]`, `[2]` citations linked directly to the highlighted passage inside an interactive PDF viewer.
- **Hybrid Retrieval & Reranking**: Semantic search (Qdrant Cloud + `@cf/baai/bge-small-en-v1.5` embeddings) combined with BM25, reranking, and Groq LLM generation.
- **Document Processing**: PDF, DOCX, and TXT ingestion with sentence-aware overlapping chunking, SHA-256 deduplication, and multi-file/folder upload.
- **Auth & Isolation**: Firebase Authentication (Google OAuth / email) with PostgreSQL user-scoped data isolation and rate limiting.

## Tech Stack

| Layer | Technology |
|---|---|
| **Frontend** | Next.js 15, React 19, TypeScript, Tailwind CSS v4, `@astryxdesign/core` |
| **Backend** | FastAPI, Uvicorn, Python 3.11+, SQLAlchemy 2.0, SlowAPI |
| **Database & Vectors** | PostgreSQL (Neon/Supabase), Qdrant Cloud (384-dim HNSW) |
| **AI & Auth** | Groq (`openai/gpt-oss-120b`), Cloudflare Workers AI (`@cf/baai/bge-small-en-v1.5`), Firebase Auth |

## Verified Evaluation Results

Measured on the frozen evaluation sets in `backend/evaluation/runs/`:

- **24-Question Baseline & Replay** (`openai/gpt-oss-120b`, `top_k=5`): `77.8%` rank-1 / `100%` top-5 passage hit rate (`MRR@5 = 0.875`), `18/18` (`100%`) fact accuracy and source-citation delivery after fixes, `6/6` (`100%`) appropriate abstention.
- **RAGAS 0.4.4 (IRS Real-World, `n=13`, v5)**: Faithfulness `0.777` (`0.795` in v4), Answer Relevancy `0.802`, Context Precision `0.682`, Context Recall `0.846`.
- **End-to-End API Latency** (`irs_realworld_after_v6`, `16/16` HTTP 200): `1.25 s` avg retrieval, `4.41 s` avg generation.

## Quick Start

### 1. Backend

```bash
cd backend
python -m venv .venv
.venv\Scripts\activate          # macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
cp .env.production.example .env # Fill in DB, Qdrant, Cloudflare, Groq, and Firebase keys
uvicorn app:app --reload --host 0.0.0.0 --port 8000
```

### 2. Frontend

```bash
cd frontend
npm install
cp .env.local.example .env.local # Set NEXT_PUBLIC_API_URL and NEXT_PUBLIC_FIREBASE_*
npm run dev
```

Open `http://localhost:3000`.

For Render / Vercel cloud setup, see [DEPLOYMENT.md](DEPLOYMENT.md).

## Verification

```bash
# Backend unit tests
cd backend && pytest tests/ -v

# Frontend type-check, lint, and production build
cd frontend && npm run type-check && npm run lint && npm run build
```
