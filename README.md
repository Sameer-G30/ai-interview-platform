# 🎙️ AI Interview Intelligence Platform

Candidates upload a resume, see how it matches open roles, and complete a spoken interview. Recruiters rank those sessions, compare scores, and download a PDF report. An admin view is available to recruiter accounts that have been granted the admin flag.

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Redis-FF4438?style=for-the-badge&logo=redis&logoColor=white" alt="Redis" />
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" alt="Tailwind CSS" />
</p>

![Candidate dashboard](./assets/Dashboard.png)

## Table of Contents

- [Architecture](#architecture)
- [Features](#features)
- [Technologies Used](#technologies-used)
- [Prerequisites](#prerequisites)
- [Installation and Setup](#installation-and-setup)
- [How to Run](#how-to-run)
- [Visual Overview](#visual-overview)
- [Future Enhancements](#future-enhancements)
- [Contributing](#contributing)

## Architecture

Request handlers validate input, write Postgres, enqueue a Redis job, and return. The ARQ worker is the process that calls `ml/`. The SPA polls `GET /jobs/{id}` and then reads the stored row.

* **React SPA:** Login, route guards, resume upload, matches, the spoken interview, dashboards, and admin screens.
* **FastAPI:** Auth, resumes, postings, matches, interviews, scores, PDF reports, job status, and admin routes.
* **ARQ worker:** `resume_parse`, `posting_embed`, `interview_generate`, `interview_evaluate`, and `transcribe`.
* **ml/:** Resume parsing, MiniLM matching, the LLM judge, the interview engine, speech, and scoring.
* **Postgres + pgvector:** Accounts, sessions, scores, and 384-dimension embeddings.
* **Local blobs:** Resume PDFs and interview audio under `STORAGE_ROOT`.

```mermaid
flowchart TB
  spa["React SPA"]
  api["FastAPI"]
  redis[("Redis")]
  worker["ARQ worker"]
  mlbox["ml"]
  db[("Postgres + pgvector")]
  blobs[("Local blobs")]

  spa -->|"JSON and multipart"| api
  api -->|"enqueue after commit"| redis
  redis --> worker
  worker --> mlbox
  api --> db
  worker --> db
  api --> blobs
  worker --> blobs
```

## Features

- **Accounts and roles:** Argon2id passwords, short-lived access tokens, and refresh tokens that rotate on every use. Replaying an already-rotated refresh token revokes that account's refresh tokens. Roles are candidate and recruiter. Admin access is an `is_admin` flag on a recruiter, set in the database.
- **Resume pipeline:** PDF upload (10 MiB). Text extraction uses PyMuPDF, with pypdfium2 as the fallback. Skills are matched against an ESCO-style list, and an explainable checklist produces the ATS score.
- **Job matching:** Recruiters publish postings. `all-MiniLM-L6-v2` embeddings live in pgvector. Candidates see a ranked list with matched skills and a skill gap.
- **Spoken interview:** The worker generates technical and behavioral questions through Ollama, or through any OpenAI-compatible endpoint. The browser records WebM/Opus. faster-whisper writes the transcript, Silero marks pauses, and Praat measures pitch and intensity. A score of 2 or lower on an original question appends one follow-up. The text-answer route responds with HTTP 410.
- **Four-signal score:** A finished session stores resume, technical, communication, and behavioral. Default weights are 20, 30, 25, and 15, scaled so the four shares sum to 1. Change them with `SCORE_WEIGHT_*`.
- **Dashboards and reports:** Candidates see score, history, and skill gap. Recruiters rank a posting, compare sessions, and chart the result. WeasyPrint renders the PDF from the stored score.
- **Admin:** Soft-disable users, list every posting, and read sessions and stored scores. Practice sessions are included in the admin lists.

## Technologies Used

- **Frontend:** React, Vite, TypeScript, Tailwind CSS, shadcn/ui, Recharts
- **Backend:** FastAPI, ARQ, Redis, PostgreSQL, pgvector, Alembic, PyJWT, Argon2id
- **Models:** all-MiniLM-L6-v2, spaCy, faster-whisper, Silero VAD, Praat, Ollama
- **Reports:** WeasyPrint
- **Development:** uv, Docker Compose, Ruff, pytest, Vitest

## Prerequisites

- Python 3.11
- [uv](https://docs.astral.sh/uv/)
- Docker, with Compose
- Node.js and npm
- [Ollama](https://ollama.com/) for question generation and answer judging
- ffmpeg on `PATH` for speech
- Cairo and Pango if you want PDF reports

## Installation and Setup

```bash
git clone https://github.com/Sameer-G30/ai-interview-platform.git
cd ai-interview-platform
cp .env.example .env
uv sync
docker compose up -d
uv run alembic upgrade head
```

In `.env`, replace the placeholder database password and `JWT_SECRET_KEY`. If you change `POSTGRES_PASSWORD`, keep the same password inside `DATABASE_URL`.

Set the browser origin to the Vite port this app actually binds:

```env
FRONTEND_ORIGIN=http://localhost:5174
```

Leave `VITE_API_BASE_URL` unset in `frontend/.env`. The dev server proxies API calls to `http://127.0.0.1:8001`.

Pull a local judge model (or point `OLLAMA_MODEL` at a tag you already have):

```bash
ollama pull llama3.1:8b-instruct-q4_K_M
```

## How to Run

Open three terminals from the repository root.

Terminal 1, API:

```bash
uv run uvicorn app.main:app --reload --app-dir backend --host 127.0.0.1 --port 8001
```

Uvicorn does not read `API_PORT` from `.env`. Pass `--port 8001` so it matches the Vite proxy. Interactive docs are at [http://127.0.0.1:8001/docs](http://127.0.0.1:8001/docs).

Terminal 2, worker:

```bash
uv run arq app.workers.settings.WorkerSettings
```

Jobs stay `queued` until this process is running. The first speech or matching job downloads its model weights.

Terminal 3, frontend:

```bash
cd frontend
npm install
npm run dev
```

Open [http://localhost:5174](http://localhost:5174).

Optional demo accounts, after migrations:

```bash
uv run python scripts/seed_demo.py
```

That creates `demo-candidate@example.com`, `demo-recruiter@example.com`, and `demo-admin@example.com` when those emails are missing. The password is `SEED_DEMO_PASSWORD` from `.env`. Running it again does not wipe the database.

To grant admin on an existing recruiter, the Postgres enum label is `RECRUITER`:

```sql
UPDATE users SET is_admin = true WHERE email = 'you@example.com' AND role = 'RECRUITER';
```

Optional container API and worker (Postgres and Redis stay as they are). The API is published on port 8002:

```bash
docker compose --profile deploy up -d --build
```

### Tests

Point pytest at a separate database. The suite deletes domain rows and flushes Redis.

```bash
docker compose exec db psql -U aiip_user -d aiip_db -c "CREATE DATABASE aiip_test"
DATABASE_URL=postgresql+asyncpg://aiip_user:<password>@localhost:5432/aiip_test uv run alembic upgrade head
DATABASE_URL=postgresql+asyncpg://aiip_user:<password>@localhost:5432/aiip_test \
REDIS_URL=redis://localhost:6379/1 uv run pytest -q
```

Frontend, from `frontend/`:

```bash
npm run lint
npm test
npm run build
```

## Visual Overview

### Login
![Login](./assets/Login.png)

### Candidate dashboard
![Candidate dashboard](./assets/Dashboard.png)

### Resume results
![Resume results](./assets/Resume.png)

### Matches
![Matches](./assets/Matches.png)

### Interview session
![Interview session](./assets/Interview.png)

### Recruiter ranking
![Recruiter ranking](./assets/Rankings.png)

## Future Enhancements

- **Hosted deployment:** A public host in front of the local Compose `deploy` profile, with TLS and managed Postgres and Redis.
- **Live job updates:** Push job status over a WebSocket instead of polling `GET /jobs/{id}`.
- **Object storage:** Keep resume PDFs, audio, and rendered reports in object storage.
- **More browsers for recording:** Capture spoken answers outside Chromium.

## Contributing

Contributions are welcome! Please fork the repository and submit a pull request.
