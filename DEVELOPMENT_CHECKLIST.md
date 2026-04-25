# Mandatory Development Checklist
- [ ] Lint: `uv run ruff check .`
- [ ] Build: `uv sync`
- [ ] Test: `uv run pytest`

---

# Quickstart (Compressed)
1. **Install Python 3.13+ & uv**
2. **Sync deps:** `uv sync`
3. **Test:** `uv run pytest`
4. **Dev server:** `uv run uvicorn app.main:app --reload --host 0.0.0.0 --port 8000`
5. **Open:** `$BROWSER http://localhost:8000`
6. **Add workspace welcome tour**

**Note:**
- Never use VS Code Simple Browser—use your system browser for HTMX features.
