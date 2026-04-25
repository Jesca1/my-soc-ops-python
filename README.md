🌐 [Português (BR)](README.pt_BR.md) | [Español](README.es.md)

<div align="center">

# 🎱 Soc Ops

### Social Bingo for In-Person Mixers

[![Python](https://img.shields.io/badge/Python-3.13%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115%2B-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![HTMX](https://img.shields.io/badge/HTMX-powered-36C?logo=htmx&logoColor=white)](https://htmx.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

*Break the ice. Find your people. Get five in a row.*

</div>

---

## ✨ What is Soc Ops?

**Soc Ops** is a web-based Social Bingo game designed to liven up in-person meetups, team events, and conferences. Each player gets a unique 5×5 bingo card filled with fun prompts like *"has lived in another country"* or *"can juggle"*. Mingle with the crowd, find people who match each square, and race to get **5 in a row**!

```
┌─────────────┬─────────────┬─────────────┬─────────────┬─────────────┐
│  bikes to   │  has lived  │  plays an   │  has run a  │    loves    │
│    work     │  in another │ instrument  │  marathon   │   cooking   │
│             │   country   │             │             │             │
├─────────────┼─────────────┼─────────────┼─────────────┼─────────────┤
│   speaks    │   has met   │  has been   │  is left-   │  does yoga  │
│  2+ langs   │ a celebrity │  skydiving  │   handed    │             │
├─────────────┼─────────────┼─────────────┼─────────────┼─────────────┤
│  has a pet  │  has a twin │  ★ FREE ★   │  plays vid  │  has been   │
│             │             │             │    games    │    on TV    │
├─────────────┼─────────────┼─────────────┼─────────────┼─────────────┤
│  prefers    │  has read a │  knows sign │  has a      │  collects   │
│    tea ☕   │ book/month  │  language   │  garden 🌿  │  something  │
├─────────────┼─────────────┼─────────────┼─────────────┼─────────────┤
│was born in  │  has a      │  loves      │  has        │   hidden    │
│  diff state │  hidden     │  spicy food │ traveled to │   talent    │
│             │   talent    │  🌶️          │    Asia     │             │
└─────────────┴─────────────┴─────────────┴─────────────┴─────────────┘
```

---

## 🚀 Features

- 🎲 **Randomised boards** — every player gets a unique card each game
- ✅ **One-tap marking** — tap a square to mark it when you find a match
- 🏆 **Instant win detection** — rows, columns, and diagonals all count
- 🔄 **Quick reset** — start a fresh game in seconds
- 📱 **Mobile-friendly** — works great on phones at live events
- ⚡ **No install needed** — players just open a link in any browser

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| **Backend** | Python 3.13 · FastAPI |
| **Templating** | Jinja2 |
| **Frontend** | HTMX · Custom CSS |
| **Server** | Uvicorn |
| **Testing** | Pytest · Ruff |

---

## ⚡ Quick Start

> **Prerequisites:** Python 3.13+, [`uv`](https://docs.astral.sh/uv/) package manager

```bash
# 1. Clone the repo
git clone https://github.com/Jesca1/my-soc-ops-python.git
cd my-soc-ops-python

# 2. Install dependencies
uv sync

# 3. Run the app
uv run soc-ops
```

Open **http://localhost:8000** in your browser and start playing! 🎉

> 💡 **Dev container:** Open the repo in VS Code and choose **Reopen in Container** for a zero-config setup.

---

## 📚 Workshop Lab Guide

This project doubles as a hands-on **GitHub Copilot Agent Mode** workshop (~1 hour, intermediate level). Work through the parts below to build real features using AI-assisted development.

| Part | Title | Time |
|------|-------|------|
| [**00**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=00-overview) | Overview & Checklist | — |
| [**01**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=01-setup) | Setup & Context Engineering | 15 min |
| [**02**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=02-design) | Design-First Frontend | 15 min |
| [**03**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=03-quiz-master) | Custom Quiz Master | 10 min |
| [**04**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=04-multi-agent) | Multi-Agent Development | 20 min |

> 📝 Lab guides are also available in the [`workshop/`](workshop/) folder for offline reading.

**Start here →** [Part 00: Overview & Checklist](https://copilot-dev-days.github.io/agent-lab-python/step.html?step=00-overview)

---

## 🤝 Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) and our [Code of Conduct](CODE_OF_CONDUCT.md) before submitting a pull request.

---

<div align="center">

Made with ❤️ for team mixers everywhere &nbsp;·&nbsp; [Report a bug](https://github.com/Jesca1/my-soc-ops-python/issues) &nbsp;·&nbsp; [Request a feature](https://github.com/Jesca1/my-soc-ops-python/issues)

</div>
