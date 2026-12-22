# INEMA Setup — the system that turns ideas into finished projects

[![INEMA Setup: you set the vision, the system builds](guia/assets/banner-en.jpg)](https://inematds.github.io/exb-pub/guia/en/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## What it is

This is the architecture INEMA uses to produce projects. You set the vision, and the system builds, publishes, and promotes what you make. The rules, recipes, and projects live in regular files. The AI is interchangeable. Today, Claude Code and Codex work with the same materials. The guide covers nine layers and follows a real project from idea to promotion. It shows which parts already work with more than one AI and which still depend on a specific one. It’s for anyone who uses Claude Code or Codex, or wants to get started and build their own agent setup. It gives you eight steps in order, each with a public guide. You can read it on its own. To build the setup, all you need is the agent included in your subscription.

**Prompt to paste into your AI (Claude Code or Codex)**

> Read the guide at https://inematds.github.io/exb-pub/guia/en/ and the repository at https://github.com/inematds/exb-pub (README.en.md and PLAYBOOK.en.md). Ask me up to five questions about how I use AI today. Then tell me which level I’m at (AL1 to AL6), recommend one of the eight steps to start with, and open the guide for that step. Wait for my approval before installing or changing anything.

## 📖 User guide

Full guide (landing page, overview, and build steps) **https://inematds.github.io/exb-pub/guia/en/**

## The three views

| View | Where | What it covers |
|---|---|---|
| **Roadmap** (understand the setup) | [the guide](https://inematds.github.io/exb-pub/guia/en/) | layers, the path of a project, independence from any one AI, rules, autonomy levels, and the 8 steps |
| **Playbook** (build from scratch) | [PLAYBOOK.en.md](PLAYBOOK.en.md) | from an empty folder to a minimal setup with rules, a skill, a safeguard, logs, and a scheduled check |
| **Kit** (ready-to-use components) | the table below | each component has its own repository and guide |

### The components and their public guides

| Step | Component | Layer | Guide |
|---|---|---|---|
| 1 | Modular Agent | Engines, Rules | https://inematds.github.io/agente-por-pecas-kit/guia/en/ |
| 2 | Saved Workflow (skills) | Rules and knowledge | https://inematds.github.io/fluxo-salvo/guia/en/ |
| 3 | Ten solutions to build (exb-kit) · Explicavideos · r7ex · rtex | Building | https://inematds.github.io/exb-kit/guia/en/ · https://inematds.github.io/explicavideos/guia/en/ · https://inematds.github.io/r7ex/guia/en/ · https://inematds.github.io/rtex/guia/en/ |
| 4 | inemaccbot · Jarvis (openpcbotv3) | Channels | https://inematds.github.io/inemaccbot/guia/en/ · https://inematds.github.io/openpcbotv3/guia/en/ |
| 5 | AL6 Controls · Five-Question Gate | Rules and knowledge | https://inematds.github.io/controle-al6/guia/en/ · https://inematds.github.io/portao-5-perguntas/guia/en/ |
| 6 | Long-Running Tasks · Unattended Waiting (Vigia) | Ongoing operations | https://inematds.github.io/execucao-longa/guia/en/ · https://inematds.github.io/espera-sem-voce/guia/en/ |
| 7 | Zelador (flags issues, fixes simple ones in a copy, and leaves decisions to you) | Memory and learning | https://inematds.github.io/zelador/guia/en/ |
| 8 | EngineBridge (core ready, system integrations pending) | Engines | https://inematds.github.io/enginebridge/guia/en/ |
| — | INEMA Design · yt-pubx | Rules · Delivery and promotion | https://inematds.github.io/inema-design/guia/en/ · https://inematds.github.io/yt-pubx/guia/en/ |
| before and after | AI Level · AL6 Overview | measure your autonomy level | https://inematds.github.io/nivel-ia/guia/en/ · https://inematds.github.io/visao-al6/guia/en/ |

**Applied to business:** the same setup in seven businesses, with retail tested end to end: [INEMA Setup for business](https://inematds.github.io/exb-negocios/guia/en/).

**Where can I download it?** The setup has no installer. Each component lives in its own repository. This repository, https://github.com/inematds/exb-pub, contains the guide and the playbook.

---

## Technical setup

There’s nothing to install in this repository. The guide is a static page.

- **View the guide on your computer.** Open `guia/en/index.html` in your browser, or run `python3 -m http.server` from the repository root and go to `http://localhost:8000/guia/en/`.
- **Build your own minimal setup.** Follow the [PLAYBOOK.en.md](PLAYBOOK.en.md). Tested on December 20, 2026, with Ubuntu 24.04, Python 3.12, systemd 255, Claude Code 2.1.353, and Codex CLI 0.179.0. In Claude Code, the safeguard hook blocked `git push --force` and logged the attempt in `LIMITES.md`.

### Files

| File | Purpose |
|---|---|
| `index.html` | redirects the short address `inematds.github.io/exb-pub` to the guide |
| `guia/index.html`, `guia/en/`, `guia/es/` | the guide in Portuguese, English, and Spanish (one page per language, no build step) |
| `guia/assets/` | banners (one per language), the hero photo, and photos for the profiles and questions |
| `capa/capa.png` | cover image for the portal catalog |
| `PLAYBOOK.md` | how to build the minimal setup, from an empty folder to the first day of operation |
| `README.md`, `README.en.md`, `README.es.md` | this document in all three languages |

### How the guide’s numbers were counted (November 20 to December 20, 2026)

The figures in the “Measured” section come from INEMA’s own setup. To reproduce the counts, use the same machine.

| Figure | Command |
|---|---|
| 195 repositories in 30 days, 191 public | `gh repo list inematds --limit 3000 --json createdAt,visibility,isFork`, excluding forks and filtering `createdAt` from November 20 to December 20, 2026 |
| 5,879 steps in 30 days (3,999 Codex, 1,225 Claude, 655 through an authorized API) | filter lines in the projects’ `ia-execucoes*.jsonl` files by `data` within the period, remove duplicates, and count by `motor` and `tipo`. Terminal conversations are excluded |
| 7 of the 41 steps ran on both engines | in the same files, count steps with entries for both `claude` and `codex` during the period |
| 1,385 projects in the index | `sed -n 3p ~/projetos/wifi/projetos.md` (the daily index header shows the total) |
| 515 with public guide links | `grep -c 'github.io/.*/guia' ~/projetos/wifi/projetos.md` (counts lines with guide links without checking whether the guides are live) |
| 119 scheduled routines | `systemctl --user list-timers --all --no-legend \| wc -l` |
| 208 videos in 30 days | count lines in `~/.local/share/yt-pubx/historico.jsonl` with `data` from November 20 to December 20, 2026 |
| 11% → 61% in 90 days (Nei’s work) | sample measurement from the [AI Level](https://inematds.github.io/nivel-ia/guia/en/) kit (November 2026) |

## The process from start to finish

Here’s how the guide is made and updated. 🧠 Session with Nei · ⚙️ Script · 🤖 Agent (`claude -p` or a subagent).

| # | Step | Command | Who |
|---|---|---|---|
| 1 | Write down the request, promise, audience, and constraints | `~/projetos/output/exb-pub-guia/FOCO.md` | 🧠 |
| 2 | Recount the numbers | the commands in the table above | ⚙️ |
| 3 | Generate the cover, banners (PT/EN/ES), and photos using the Codex subscription | `gerar-capa.cjs --gerador auto`, `gerar-banner.sh`, `gerar-foto.sh` (`projetos-landing-guia` skill) | ⚙️ |
| 4 | Write the main text in Portuguese | `~/projetos/output/exb-pub-guia/corpo.pt.html` | 🤖 + 🧠 |
| 5 | Assemble and translate | `python3 ~/.claude/skills/projetos-landing-guia/assets/novo-guia.py exb-pub --monta` and `--idiomas` (translation by `inema-traduz`) | ⚙️ |
| 6 | Check against the standard | run `python3 ~/projetos/wifi/scripts/pronto-para-revisar.py ~/projetos/exb-pub` until it reports “PRONTO” and take screenshots at 1366 and 420 px | ⚙️ |
| 7 | Review independently | use a fresh agent that had no part in writing the page | 🤖 |
| 8 | Publish | commit + push, then GitHub Pages serves `https://inematds.github.io/exb-pub/guia/en/` | 🧠 |

## License

MIT.