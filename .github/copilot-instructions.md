---
applyTo: "**"
---

# Copilot Workspace Instructions

## Development Workflow

- **Lint:** `uv run ruff check .` (no errors)
- **Build:** `uv sync` (dependencies up to date)
- **Test:** `uv run pytest` (all tests pass)
- **No Simple Browser:** Never use VS Code Simple Browser; always use your system browser for full HTMX support.

## Project Overview

Soc Ops is a Social Bingo game for in-person mixers, built with Python (FastAPI + Jinja2 + HTMX). Players find people who match questions to mark squares and get 5 in a row.

## Architecture

- `app/` — FastAPI app, Jinja2 templates, static assets
- `app/models.py` — Pydantic models (GameState, BingoSquare)
- `app/game_logic.py` — Board generation, bingo detection
- `app/game_service.py` — Session management (GameSession)
- `app/data.py` — Question bank
- `app/main.py` — FastAPI routes, HTMX endpoints
- `app/static/css/app.css` — Custom CSS utilities (see css-utilities.instructions.md)
- `app/templates/` — Jinja2 HTML templates (base, home, components)
- `tests/` — API and game logic tests

## Styling & Frontend

- Uses custom CSS utility classes (see `.github/instructions/css-utilities.instructions.md`)
- Follow creative, distinctive frontend design principles (see `.github/instructions/frontend-design.instructions.md`)

## Documentation

- See `README.md` for lab guide and getting started
- See `CONTRIBUTING.md` for contribution guidelines
- See `DEVELOPMENT_CHECKLIST.md` for mandatory checklist

## Example Prompts

- "Add a new question to the bingo board."
- "Redesign the start screen with a dark theme."
- "Write a test for the bingo detection logic."

---

For advanced customization, consider creating agent-specific instructions for frontend, backend, or tests using `applyTo` patterns.
