# OpenPoke

Read the architecture map before changing code. Keep it current: when you add, move or repurpose a folder or important file, update ARCHITECTURE.md in the same change.

@ARCHITECTURE.md

## Commands

- Backend: `python -m server.server --reload` (port 8001), run from the repo root inside `.venv`
- Frontend: `npm run dev --prefix web` (http://localhost:3000)
- Tests: `python -m pytest`, from the repo root; offline, with no API keys needed
- Eval headline numbers: `python -m routing_eval.headlines`; offline
