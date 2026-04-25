<!-- l10n-sync: source-file="README.md" -->
🌐 [Português (BR)](README.pt_BR.md) | [Español](README.es.md)

<div align="center">

# 🎱 Soc Ops

### Bingo Social para Encuentros Presenciales

[![Python](https://img.shields.io/badge/Python-3.13%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115%2B-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![HTMX](https://img.shields.io/badge/HTMX-powered-36C?logo=htmx&logoColor=white)](https://htmx.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

*Rompe el hielo. Encuentra a tu gente. Consigue cinco en fila.*

</div>

---

## ✨ ¿Qué es Soc Ops?

**Soc Ops** es un juego de Bingo Social basado en web, diseñado para animar reuniones presenciales, eventos de equipo y conferencias. Cada jugador recibe una tarjeta bingo única de 5×5 con preguntas divertidas como *"ha vivido en otro país"* o *"sabe hacer malabares"*. ¡Mézclate con la multitud, encuentra personas que coincidan con cada casilla y compite para conseguir **5 en fila**!

```
┌─────────────┬─────────────┬─────────────┬─────────────┬─────────────┐
│   va en     │  ha vivido  │   toca un   │  ha corrido │    adora    │
│  bici al    │  en otro    │ instrumento │  un maratón │   cocinar   │
│  trabajo    │    país     │             │             │             │
├─────────────┼─────────────┼─────────────┼─────────────┼─────────────┤
│   habla     │  ha conocido│  ha hecho   │  es zurdo/a │ hace yoga   │
│  2+ idiomas │  a famosos  │  paracaídas │             │             │
├─────────────┼─────────────┼─────────────┼─────────────┼─────────────┤
│  tiene      │  tiene      │  ★ GRATIS ★ │  juega a    │  ha salido  │
│  mascota    │   gemelo    │             │  videojuegos│  en la TV   │
├─────────────┼─────────────┼─────────────┼─────────────┼─────────────┤
│  prefiere   │  ha leído un│  conoce el  │  tiene un   │  colecciona │
│   té ☕     │  libro/mes  │ lenguaje de │  jardín 🌿  │    algo     │
│             │             │    señas    │             │             │
├─────────────┼─────────────┼─────────────┼─────────────┼─────────────┤
│  nació en   │  tiene un   │  le encanta │  ha viajado │   talento   │
│  otro estado│   talento   │  la comida  │    a Asia   │   oculto    │
│             │   oculto    │  picante 🌶️ │             │             │
└─────────────┴─────────────┴─────────────┴─────────────┴─────────────┘
```

---

## 🚀 Características

- 🎲 **Tableros aleatorios** — cada jugador recibe una tarjeta única
- ✅ **Marcar con un toque** — toca una casilla para marcarla
- 🏆 **Detección de victoria instantánea** — filas, columnas y diagonales cuentan
- 🔄 **Reinicio rápido** — comienza una nueva partida en segundos
- 📱 **Compatible con móviles** — funciona perfectamente en eventos en vivo
- ⚡ **Sin instalación** — los jugadores solo abren un enlace en cualquier navegador

---

## 🛠️ Stack Tecnológico

| Capa | Tecnología |
|------|-----------|
| **Backend** | Python 3.13 · FastAPI |
| **Plantillas** | Jinja2 |
| **Frontend** | HTMX · CSS Personalizado |
| **Servidor** | Uvicorn |
| **Testing** | Pytest · Ruff |

---

## ⚡ Inicio Rápido

> **Requisitos previos:** Python 3.13+, gestor de paquetes [`uv`](https://docs.astral.sh/uv/)

```bash
# 1. Clona el repositorio
git clone https://github.com/Jesca1/my-soc-ops-python.git
cd my-soc-ops-python

# 2. Instala las dependencias
uv sync

# 3. Ejecuta la aplicación
uv run soc-ops
```

Abre **http://localhost:8000** en tu navegador y ¡empieza a jugar! 🎉

> 💡 **Contenedor de desarrollo:** Abre el repositorio en VS Code y elige **Reopen in Container** para una configuración sin esfuerzo.

---

## 📚 Guía del Laboratorio

Este proyecto también funciona como un taller práctico de **GitHub Copilot Agent Mode** (~1 hora, nivel intermedio).

| Parte | Título | Tiempo |
|-------|--------|--------|
| [**00**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=00-overview) | Visión General y Lista de Verificación | — |
| [**01**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=01-setup) | Configuración y Context Engineering | 15 min |
| [**02**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=02-design) | Desarrollo Frontend Orientado al Diseño | 15 min |
| [**03**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=03-quiz-master) | Quiz Master Personalizado | 10 min |
| [**04**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=04-multi-agent) | Desarrollo Multi-Agente | 20 min |

> 📝 Las guías del laboratorio también están disponibles en la carpeta [`workshop/`](workshop/) para lectura sin conexión.

**Empieza aquí →** [Parte 00: Visión General](https://copilot-dev-days.github.io/agent-lab-python/step.html?step=00-overview)

---

## 🤝 Contribuir

¡Las contribuciones son bienvenidas! Lee [CONTRIBUTING.md](CONTRIBUTING.md) y nuestro [Código de Conducta](CODE_OF_CONDUCT.md) antes de enviar un pull request.

---

<div align="center">

Hecho con ❤️ para eventos de equipo en todo el mundo &nbsp;·&nbsp; [Reportar un error](https://github.com/Jesca1/my-soc-ops-python/issues) &nbsp;·&nbsp; [Solicitar una función](https://github.com/Jesca1/my-soc-ops-python/issues)

</div>
