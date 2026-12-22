# Estrutura INEMA — o engenho que transforma ideia em projeto pronto

[![Estrutura INEMA: você dá a visão, o sistema constrói](guia/assets/banner.jpg)](https://inematds.github.io/exb-pub/guia/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## O que é

Esta é a arquitetura que o INEMA usa para produzir projetos: você dá a visão, e o sistema constrói, publica e divulga. As regras, as receitas e os projetos ficam em arquivos comuns, e a IA é uma peça que se troca: hoje o Claude Code e o Codex trabalham em cima do mesmo material. O guia mostra as nove camadas, o caminho de um projeto real da ideia à divulgação, o que já funciona com mais de uma IA e o que ainda não. Serve para quem já usa o Claude Code ou o Codex, ou quer começar, e quer montar a própria estrutura. Entrega a ordem em oito passos, com um guia aberto em cada um. É só ler; para montar, basta o agente da sua assinatura.

**Pedido para colar na sua IA (Claude Code ou Codex):**

> Leia o guia https://inematds.github.io/exb-pub/guia/ e o repositório https://github.com/inematds/exb-pub (README e PLAYBOOK). Me faça até cinco perguntas sobre como eu uso IA hoje. Depois me diga em qual degrau (AL1 a AL6) eu estou e por qual dos oito passos eu devo começar, e abra o guia desse passo. Não instale nem mude nada antes do meu sim.

## 📖 Guia de uso

Guia completo (landing + visão geral + a ordem de montar): **https://inematds.github.io/exb-pub/guia/**

## As três visões

| Visão | Onde | O que traz |
|---|---|---|
| **Roadmap** (entender) | [o guia](https://inematds.github.io/exb-pub/guia/) | camadas, caminho de um projeto, independência de IA, regras, degraus, os 8 passos |
| **Playbook** (construir do zero) | [PLAYBOOK.md](PLAYBOOK.md) | da pasta vazia à estrutura mínima: regras, skill, trava, registros, ronda agendada |
| **Kit** (as peças prontas) | a tabela abaixo | cada peça tem o seu repositório e o seu guia |

### As peças e o guia aberto de cada uma

| Passo | Peça | Camada | Guia |
|---|---|---|---|
| 1 | Agente por peças | Motores, Regras | https://inematds.github.io/agente-por-pecas-kit/guia/ |
| 2 | Fluxo salvo (skills) | Regras e saber | https://inematds.github.io/fluxo-salvo/guia/ |
| 3 | Dez soluções para montar (exb-kit) · Explicavideos · r7ex · rtex | Construção | https://inematds.github.io/exb-kit/guia/ · https://inematds.github.io/explicavideos/guia/ · https://inematds.github.io/r7ex/guia/ · https://inematds.github.io/rtex/guia/ |
| 4 | inemaccbot · Jarvis (openpcbotv3) | Canais | https://inematds.github.io/inemaccbot/guia/ · https://inematds.github.io/openpcbotv3/guia/ |
| 5 | Controle AL6 · Portão das 5 perguntas | Regras e saber | https://inematds.github.io/controle-al6/guia/ · https://inematds.github.io/portao-5-perguntas/guia/ |
| 6 | Execução longa · Espera sem você (Vigia) | Operação contínua | https://inematds.github.io/execucao-longa/guia/ · https://inematds.github.io/espera-sem-voce/guia/ |
| 7 | Zelador (aponta, conserta o que é simples numa cópia; o que é decisão vai para você) | Memória e aprendizado | https://inematds.github.io/zelador/guia/ |
| 8 | EngineBridge (núcleo pronto; ligação aos sistemas pendente) | Motores | https://inematds.github.io/enginebridge/guia/ |
| — | INEMA Design · yt-pubx | Regras · Entrega e divulgação | https://inematds.github.io/inema-design/guia/ · https://inematds.github.io/yt-pubx/guia/ |
| antes e depois | Nível de IA · Visão AL6 | medir o degrau | https://inematds.github.io/nivel-ia/guia/ · https://inematds.github.io/visao-al6/guia/ |

**Aplicado a negócios:** a mesma estrutura em sete negócios, com o Comércio testado de ponta a ponta: [Estrutura INEMA nos negócios](https://inematds.github.io/exb-negocios/guia/).

**Onde baixar?** Não há instalador: a estrutura é feita de peças, cada uma no seu repositório. Este repositório é https://github.com/inematds/exb-pub e traz o mapa (o guia) e o playbook.

---

## Instalação técnica

Não há nada para instalar neste repositório: o guia é uma página estática.

- **Ver o guia no seu computador:** abra `guia/index.html` no navegador (ou `python3 -m http.server` na raiz e acesse `http://localhost:8000/guia/`).
- **Montar a sua estrutura mínima:** siga o [PLAYBOOK.md](PLAYBOOK.md). Testado em Ubuntu 24.04, Python 3.12, systemd 255, Claude Code 2.1.353 e Codex CLI 0.179.0, em 20/12/2026. O gancho da trava foi conferido de verdade no Claude Code (barrou `git push --force` e anotou no `LIMITES.md`).

### Arquivos

| Arquivo | Para que serve |
|---|---|
| `index.html` | leva o endereço curto `inematds.github.io/exb-pub` para o guia |
| `guia/index.html`, `guia/en/`, `guia/es/` | o guia em PT, EN e ES (página única, sem build) |
| `guia/assets/` | banners (um por idioma), foto da hero, fotos dos perfis e das questões |
| `capa/capa.png` | capa do catálogo (portal) |
| `PLAYBOOK.md` | construção da estrutura mínima, da pasta vazia ao primeiro dia rodando |
| `README.md`, `README.en.md`, `README.es.md` | este texto nos três idiomas |

### Como os números do guia foram contados (20/11 a 20/12/2026)

Os números da seção "Medido" são da estrutura do INEMA, contados na máquina dela. Para recontar, na mesma máquina:

| Número | Comando |
|---|---|
| 195 repositórios em 30 dias, 191 públicos | `gh repo list inematds --limit 3000 --json createdAt,visibility,isFork`, sem forks, com `createdAt` de 20/11 a 20/12/2026 |
| 5.879 etapas em 30 dias (3.999 Codex, 1.225 Claude, 655 por API autorizada) | linhas dos arquivos `ia-execucoes*.jsonl` dos projetos com `data` no período, sem repetição, contadas por `motor` e `tipo`; conversas no terminal não entram |
| 7 das 41 etapas nos dois motores | nos mesmos arquivos, etapas com registro de `claude` e de `codex` no período |
| 1.385 projetos no índice | `sed -n 3p ~/projetos/wifi/projetos.md` (o cabeçalho do índice diário traz o total) |
| 515 com link de guia público | `grep -c 'github.io/.*/guia' ~/projetos/wifi/projetos.md` (conta linhas com link de guia, não guias conferidos no ar) |
| 119 rotinas agendadas | `systemctl --user list-timers --all --no-legend \| wc -l` |
| 208 vídeos em 30 dias | linhas de `~/.local/share/yt-pubx/historico.jsonl` com `data` de 20/11 a 20/12/2026 |
| 11% → 61% em 90 dias (trabalho do Nei) | exemplo de medição do kit [Nível de IA](https://inematds.github.io/nivel-ia/guia/) (novembro de 2026) |

## O processo, do início ao fim

Como este guia é feito e atualizado. Legenda: 🧠 sessão com o Nei · ⚙️ script · 🤖 agente (`claude -p` ou subagente).

| # | Passo | Comando | Quem |
|---|---|---|---|
| 1 | Gravar o foco (pedido, promessa, público, travas) | `~/projetos/output/exb-pub-guia/FOCO.md` | 🧠 |
| 2 | Recontar os números | os comandos da tabela acima | ⚙️ |
| 3 | Gerar capa, banners (PT/EN/ES) e fotos pelo Codex da assinatura | `gerar-capa.cjs --gerador auto`, `gerar-banner.sh`, `gerar-foto.sh` (skill `projetos-landing-guia`) | ⚙️ |
| 4 | Escrever o corpo em PT | `~/projetos/output/exb-pub-guia/corpo.pt.html` | 🤖 + 🧠 |
| 5 | Montar e traduzir | `python3 ~/.claude/skills/projetos-landing-guia/assets/novo-guia.py exb-pub --monta` e `--idiomas` (tradução pelo `inema-traduz`) | ⚙️ |
| 6 | Conferir o padrão | `python3 ~/projetos/wifi/scripts/pronto-para-revisar.py ~/projetos/exb-pub` até "PRONTO" + prints de 1366 e 420 px | ⚙️ |
| 7 | Revisão independente | agente novo, que não escreveu a página | 🤖 |
| 8 | Publicar | commit + push; GitHub Pages serve `https://inematds.github.io/exb-pub/guia/` | 🧠 |

## Licença

MIT.
