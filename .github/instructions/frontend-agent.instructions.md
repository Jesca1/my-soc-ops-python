---
applyTo: "app/templates/**"
---

# Frontend Agent Instructions

## Scope
- Applies to all Jinja2 templates and frontend components in `app/templates/`

## Principles
- Follow creative, distinctive frontend design (see `.github/instructions/frontend-design.instructions.md`)
- Use only custom CSS utilities from `app/static/css/app.css` (see `.github/instructions/css-utilities.instructions.md`)
- Avoid generic AI-generated layouts, fonts, and color schemes
- Use semantic HTML and accessible markup
- Animate with CSS only (no JS for animation)

## Example Prompts
- "Redesign the bingo board with a retro arcade theme."
- "Add a dark mode toggle to the start screen."
- "Make the modal animate in with a bounce effect."

---

For backend or test agent instructions, create similar files with `applyTo` targeting the relevant code areas.
