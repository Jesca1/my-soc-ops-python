<!-- l10n-sync: source-file="README.md" -->
🌐 [Português (BR)](README.pt_BR.md) | [Español](README.es.md)

<div align="center">

# 🎱 Soc Ops

### Bingo Social para Encontros Presenciais

[![Python](https://img.shields.io/badge/Python-3.13%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115%2B-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![HTMX](https://img.shields.io/badge/HTMX-powered-36C?logo=htmx&logoColor=white)](https://htmx.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

*Quebre o gelo. Encontre sua turma. Consiga cinco em linha!*

</div>

---

## ✨ O que é Soc Ops?

**Soc Ops** é um jogo de Bingo Social baseado na web, criado para animar encontros presenciais, eventos de equipe e conferências. Cada jogador recebe uma cartela única de 5×5 com perguntas divertidas como *"já morou em outro país"* ou *"sabe fazer malabarismo"*. Circule pelo grupo, encontre pessoas que se encaixem em cada quadrado e seja o primeiro a conseguir **5 em linha**!

```
┌─────────────┬─────────────┬─────────────┬─────────────┬─────────────┐
│  vai de     │  já morou   │   toca um   │  já correu  │    adora    │
│  bicicleta  │  em outro   │ instrumento │  uma mara-  │   cozinhar  │
│ pro trabalho│    país     │             │    tona     │             │
├─────────────┼─────────────┼─────────────┼─────────────┼─────────────┤
│  fala 2+    │  já encontrou│  já fez    │ é canhoto/a │ pratica yoga│
│   idiomas   │  um famoso  │  paraquedas │             │             │
├─────────────┼─────────────┼─────────────┼─────────────┼─────────────┤
│  tem animal │  tem gêmeo  │  ★ GRÁTIS ★ │  joga       │  já apareceu│
│ de estimação│             │             │  videogame  │   na TV     │
├─────────────┼─────────────┼─────────────┼─────────────┼─────────────┤
│  prefere    │  leu um     │  conhece    │  tem um     │  coleciona  │
│   chá ☕   │  livro/mês  │  Libras/LSB │  jardim 🌿  │    algo     │
├─────────────┼─────────────┼─────────────┼─────────────┼─────────────┤
│  nasceu em  │  tem um     │  adora      │  já viajou  │   talento   │
│ outro estado│   talento   │  comida     │  para a Ásia│   oculto    │
│             │   oculto    │  apimentada🌶️│             │             │
└─────────────┴─────────────┴─────────────┴─────────────┴─────────────┘
```

---

## 🚀 Funcionalidades

- 🎲 **Cartelas aleatórias** — cada jogador recebe uma cartela única
- ✅ **Marcação com um toque** — toque em um quadrado para marcá-lo
- 🏆 **Detecção de vitória instantânea** — linhas, colunas e diagonais contam
- 🔄 **Reinício rápido** — comece um novo jogo em segundos
- 📱 **Compatível com celular** — funciona perfeitamente em eventos ao vivo
- ⚡ **Sem instalação** — os jogadores só precisam abrir um link em qualquer navegador

---

## 🛠️ Tecnologias

| Camada | Tecnologia |
|--------|-----------|
| **Backend** | Python 3.13 · FastAPI |
| **Templates** | Jinja2 |
| **Frontend** | HTMX · CSS Personalizado |
| **Servidor** | Uvicorn |
| **Testes** | Pytest · Ruff |

---

## ⚡ Início Rápido

> **Pré-requisitos:** Python 3.13+, gerenciador de pacotes [`uv`](https://docs.astral.sh/uv/)

```bash
# 1. Clone o repositório
git clone https://github.com/Jesca1/my-soc-ops-python.git
cd my-soc-ops-python

# 2. Instale as dependências
uv sync

# 3. Execute a aplicação
uv run soc-ops
```

Abra **http://localhost:8000** no navegador e comece a jogar! 🎉

> 💡 **Container de desenvolvimento:** Abra o repositório no VS Code e escolha **Reopen in Container** para uma configuração sem complicações.

---

## 📚 Guia do Lab

Este projeto também serve como um workshop prático de **GitHub Copilot Agent Mode** (~1 hora, nível intermediário).

| Parte | Título | Tempo |
|-------|--------|-------|
| [**00**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=00-overview) | Visão Geral & Lista de Verificação | — |
| [**01**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=01-setup) | Configuração & Engenharia de Contexto | 15 min |
| [**02**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=02-design) | Frontend Design-First | 15 min |
| [**03**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=03-quiz-master) | Quiz Master Personalizado | 10 min |
| [**04**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=04-multi-agent) | Desenvolvimento Multi-Agente | 20 min |

> 📝 Os guias do lab também estão disponíveis na pasta [`workshop/`](workshop/) para leitura offline.

**Comece aqui →** [Parte 00: Visão Geral](https://copilot-dev-days.github.io/agent-lab-python/step.html?step=00-overview)

---

## 🤝 Contribuindo

Contribuições são bem-vindas! Leia o [CONTRIBUTING.md](CONTRIBUTING.md) e nosso [Código de Conduta](CODE_OF_CONDUCT.md) antes de enviar um pull request.

---

<div align="center">

Feito com ❤️ para eventos de equipe em todo o mundo &nbsp;·&nbsp; [Reportar um bug](https://github.com/Jesca1/my-soc-ops-python/issues) &nbsp;·&nbsp; [Solicitar uma funcionalidade](https://github.com/Jesca1/my-soc-ops-python/issues)

</div>
