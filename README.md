# ForgeFlow AI

![Intro](demo.gif)

[![CI](https://github.com/HoosseinRahimi/ForgeFlow-AI/actions/workflows/community-ci.yml/badge.svg)](https://github.com/HoosseinRahimi/ForgeFlow-AI/actions/workflows/community-ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Release](https://img.shields.io/github/v/release/HoosseinRahimi/ForgeFlow-AI)](https://github.com/HoosseinRahimi/ForgeFlow-AI/releases)
[![Live showcase](https://img.shields.io/badge/Live-Showcase-0e8a78.svg)](https://hoosseinrahimi.github.io/ForgeFlow-AI/)

**AI-native project operations for teams that build software.**

🌐 **Live showcase:** https://hoosseinrahimi.github.io/ForgeFlow-AI/

ForgeFlow AI Community Edition is a runnable, privacy-safe public subset derived from a private production platform for team collaboration, multi-tenant workspaces, repository intelligence, AI-assisted engineering, governed automation, progress tracking, and code review workflows.

The private upstream remains the active production platform. This public edition demonstrates the architecture, control plane, and core concepts while deliberately excluding private team databases, runtime credentials, submissions, grading records, and production GitHub write automation.

## What is runnable in v0.15.0

- React community cockpit
- FastAPI backend
- project health demo endpoint
- bounded lexical retrieval over **public repository documentation only**
- deterministic local debugging assistant
- governed action demo using `propose -> approve/reject`
- multi-agent review demo exposing the seven documented specialist lenses as demo data
- single-service production Docker image
- Docker Compose one-command startup
- Backend API tests, frontend build validation, and GitHub Actions CI

## Architecture

```mermaid
flowchart TD
  UI[React community cockpit] --> API[FastAPI backend]
  API --> Health[Project health demo]
  API --> Search[Bounded public-docs retrieval]
  API --> Gov[Governed action gate]
  Gov --> Approve{propose → approve/reject}
  Approve --> Demo[Demo execution only]
  API --> Review[Multi-agent review demo]
```

The community edition keeps all write automation behind the propose → approve/reject gate and reads only public repository documentation. No private team data, runtime credentials, or production write actions are included.

## Run locally

Requirements: Docker + Docker Compose.

```bash
git clone https://github.com/HoosseinRahimi/ForgeFlow-AI.git
cd ForgeFlow-AI
docker compose up --build
```

Open:

```text
http://localhost:8000
```

Health check:

```text
http://localhost:8000/health
```

Interactive API documentation:

```text
http://localhost:8000/docs
```

## Development mode

Backend:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r backend/requirements-dev.txt
uvicorn backend.app:app --reload
```

Frontend:

```bash
cd frontend
npm install
npm run dev
```

Vite proxies `/api` and `/health` to the local FastAPI server.

## Public vs private boundary

The Community Edition contains demo data and public-only logic. It does **not** contain real team/user data, runtime SQLite databases or sessions, environment secrets or tokens, private submissions or grading records, production credentials, private GitHub automation configuration, or internal deployment state.

Repository retrieval is intentionally limited to `README.md`, `FEATURES.md`, `ARCHITECTURE.md`, and `SECURITY.md` in this public repository.

## Documentation

- [Feature matrix](FEATURES.md)
- [Architecture](ARCHITECTURE.md)
- [Security policy](SECURITY.md)
- [Release notes](RELEASE_NOTES.md)
- [Contributing guide](CONTRIBUTING.md)

## Community & Discussions

Have questions, ideas, or feedback? Join our [GitHub Discussions](https://github.com/HoosseinRahimi/ForgeFlow-AI/discussions) to connect with the community and share project updates.

## Version

Current runnable Community Edition: **[v0.15.0](https://github.com/HoosseinRahimi/ForgeFlow-AI/releases/tag/v0.15.0)** — see [RELEASE_NOTES.md](RELEASE_NOTES.md) for the full history.

## Deployment

The marketing/showcase landing page is deployed to GitHub Pages from `main` ([hoosseinrahimi.github.io/ForgeFlow-AI](https://hoosseinrahimi.github.io/ForgeFlow-AI/)). The runnable application is packaged for local Docker execution, Vercel Serverless, or Railway container deployment.

## License

MIT. See [LICENSE](LICENSE).

