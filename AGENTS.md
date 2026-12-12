# AGENTS.md

Opal Labs is a Notion-style notes app. Each half has its own `AGENTS.md` and `context/`; read the one you are changing.

- `frontend/`: Next.js website, deployed on Vercel (Root Directory `frontend`).
- `backend/`: Go REST API, deployed on Render (Root Directory `backend`, Go runtime). Added as a git subtree with its full history.
- `.github/workflows/`: `ci.yml` and `playwright.yml` check the website, `backend.yml` checks the API; each runs only when its folder changes.

- Verify: cd frontend && npx tsc --noEmit && npx next lint
- Commits use gitmoji + conventional type, with `frontend` or `backend` as the scope when only one changes.
- The repo is public: never commit secrets. The old database and Redis values in `backend/.env.example` are outdated and unused (owner confirmed 2026-12-12), so leave them and don't flag them again.
