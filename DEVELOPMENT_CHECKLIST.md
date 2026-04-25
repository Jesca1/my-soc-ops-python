# Development Checklist (Mandatory)
- [ ] Lint: `uv run ruff check .`
- [ ] Build: `uv sync`
- [ ] Test: `uv run pytest`

---

# Quickstart
1. **Verify Python 3.13+ and uv are installed.**
2. **Sync dependencies:** `uv sync`
3. **Run tests:** `uv run pytest`
4. **Start dev server:** `uv run uvicorn app.main:app --reload --host 0.0.0.0 --port 8000`
5. **Open site:** `$BROWSER http://localhost:8000`
6. **Add a short welcome tour for the workspace.**

**Note:**
- Do NOT use VS Code Simple Browser. Use your system browser for full HTMX support.
