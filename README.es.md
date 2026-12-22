# Estructura INEMA — el sistema que convierte una idea en un proyecto listo

[![Estructura INEMA: tú das la visión, el sistema construye](guia/assets/banner-es.jpg)](https://inematds.github.io/exb-pub/guia/es/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## Qué es

Esta es la arquitectura que INEMA usa para producir proyectos. Tú das la visión y el sistema construye, publica y difunde. Las reglas, las recetas y los proyectos quedan en archivos comunes. La IA es una pieza que puedes cambiar. Hoy Claude Code y Codex trabajan con el mismo material. La guía muestra las nueve capas, el recorrido de un proyecto real desde la idea hasta la difusión y qué funciona ya con más de una IA y qué sigue pendiente. Es para ti si ya usas Claude Code o Codex, o si quieres empezar y montar tu propia estructura. Te muestra cómo armarla en ocho pasos, con una guía abierta para cada uno. Puedes leerla directamente. Para montar tu estructura, basta con el agente de tu suscripción.

**Instrucción para pegar en tu IA (Claude Code o Codex):**

> Lee la guía https://inematds.github.io/exb-pub/guia/es/ y el repositorio https://github.com/inematds/exb-pub (README.es.md y PLAYBOOK.es.md). Hazme hasta cinco preguntas sobre cómo uso la IA hoy. Luego dime en qué nivel estoy (AL1 a AL6), por cuál de los ocho pasos debo empezar y abre la guía de ese paso. No instales ni cambies nada hasta que te dé el visto bueno.

## 📖 Guía de uso

Guía completa (página de inicio, visión general y orden de montaje): **https://inematds.github.io/exb-pub/guia/es/**

## Las tres visiones

| Visión | Dónde | Qué incluye |
|---|---|---|
| **Roadmap** (entender) | [la guía](https://inematds.github.io/exb-pub/guia/es/) | capas, recorrido de un proyecto, independencia de la IA, reglas, niveles y los 8 pasos |
| **Playbook** (construir desde cero) | [PLAYBOOK.es.md](PLAYBOOK.es.md) | de una carpeta vacía a la estructura mínima: reglas, skill, bloqueo, registros y ronda programada |
| **Kit** (las piezas listas para usar) | la tabla de abajo | cada pieza tiene su propio repositorio y su guía |

### Las piezas y la guía abierta de cada una

| Paso | Pieza | Capa | Guía |
|---|---|---|---|
| 1 | Agente por piezas | Motores, Reglas | https://inematds.github.io/agente-por-pecas-kit/guia/es/ |
| 2 | Flujo guardado (skills) | Reglas y conocimiento | https://inematds.github.io/fluxo-salvo/guia/es/ |
| 3 | Diez soluciones para armar (exb-kit) · Explicavideos · r7ex · rtex | Construcción | https://inematds.github.io/exb-kit/guia/es/ · https://inematds.github.io/explicavideos/guia/es/ · https://inematds.github.io/r7ex/guia/es/ · https://inematds.github.io/rtex/guia/es/ |
| 4 | inemaccbot · Jarvis (openpcbotv3) | Canales | https://inematds.github.io/inemaccbot/guia/es/ · https://inematds.github.io/openpcbotv3/guia/es/ |
| 5 | Control AL6 · Filtro de las 5 preguntas | Reglas y conocimiento | https://inematds.github.io/controle-al6/guia/es/ · https://inematds.github.io/portao-5-perguntas/guia/es/ |
| 6 | Ejecución prolongada · Espera sin ti (Vigia) | Operación continua | https://inematds.github.io/execucao-longa/guia/es/ · https://inematds.github.io/espera-sem-voce/guia/es/ |
| 7 | Zelador (señala los problemas, arregla los más simples en una copia y te consulta cuando hace falta tomar una decisión) | Memoria y aprendizaje | https://inematds.github.io/zelador/guia/es/ |
| 8 | EngineBridge (núcleo listo, conexión con los sistemas pendiente) | Motores | https://inematds.github.io/enginebridge/guia/es/ |
| — | INEMA Design · yt-pubx | Reglas · Entrega y difusión | https://inematds.github.io/inema-design/guia/es/ · https://inematds.github.io/yt-pubx/guia/es/ |
| antes y después | Nivel de IA · Visión AL6 | medir el nivel | https://inematds.github.io/nivel-ia/guia/es/ · https://inematds.github.io/visao-al6/guia/es/ |

**Aplicado a los negocios:** la misma estructura en siete negocios, con el comercio probado de principio a fin: [Estructura INEMA en los negocios](https://inematds.github.io/exb-negocios/guia/es/).

**¿Dónde se descarga?** No hay instalador. La estructura viene por piezas, cada una en su propio repositorio. Este repositorio es https://github.com/inematds/exb-pub y contiene el mapa (la guía) y el playbook.

---

## Instalación técnica

No hay nada que instalar en este repositorio. La guía es una página estática.

- **Ver la guía en tu computadora:** abre `guia/es/index.html` en el navegador (o ejecuta `python3 -m http.server` en la raíz y entra a `http://localhost:8000/guia/es/`).
- **Montar tu estructura mínima:** sigue el [PLAYBOOK.es.md](PLAYBOOK.es.md). Se probó en Ubuntu 24.04, Python 3.12, systemd 255, Claude Code 2.1.353 y Codex CLI 0.179.0 el 20/12/2026. La prueba del hook de bloqueo en Claude Code impidió ejecutar `git push --force` y lo registró en `LIMITES.md`.

### Archivos

| Archivo | Para qué sirve |
|---|---|
| `index.html` | lleva de la dirección corta `inematds.github.io/exb-pub` a la guía |
| `guia/index.html`, `guia/en/`, `guia/es/` | la guía en PT, EN y ES (una sola página, sin compilación) |
| `guia/assets/` | banners (uno por idioma), foto principal, fotos de los perfiles y de las preguntas |
| `capa/capa.png` | portada del catálogo (portal) |
| `PLAYBOOK.md` | cómo construir la estructura mínima, desde una carpeta vacía hasta el primer día en funcionamiento |
| `README.md`, `README.en.md`, `README.es.md` | este texto en los tres idiomas |

### Cómo se contaron las cifras de la guía (20/11 al 20/12/2026)

Las cifras de la sección «Medido» se obtuvieron en la máquina donde funciona la estructura de INEMA. Para repetir el conteo en esa misma máquina:

| Cifra | Comando |
|---|---|
| 195 repositorios en 30 días, 191 públicos | `gh repo list inematds --limit 3000 --json createdAt,visibility,isFork`, sin forks, con `createdAt` del 20/11 al 20/12/2026 |
| 5.879 etapas en 30 días (3.999 con Codex, 1.225 con Claude, 655 por API autorizada) | líneas de los archivos `ia-execucoes*.jsonl` de los proyectos con `data` dentro del período. Se cuentan por `motor` y `tipo`, sin duplicados. Las conversaciones en la terminal quedan fuera del conteo |
| 7 de las 41 etapas en los dos motores | en los mismos archivos, etapas con registros de `claude` y de `codex` durante el período |
| 1.385 proyectos en el índice | `sed -n 3p ~/projetos/wifi/projetos.md` (el encabezado del índice diario muestra el total) |
| 515 con enlace a una guía pública | `grep -c 'github.io/.*/guia' ~/projetos/wifi/projetos.md` (cuenta las líneas con enlaces a guías, sin comprobar si están en línea) |
| 119 rutinas programadas | `systemctl --user list-timers --all --no-legend \| wc -l` |
| 208 videos en 30 días | líneas de `~/.local/share/yt-pubx/historico.jsonl` con `data` del 20/11 al 20/12/2026 |
| 11% → 61% en 90 días (trabajo de Nei) | ejemplo de medición del kit [Nivel de IA](https://inematds.github.io/nivel-ia/guia/es/) (noviembre de 2026) |

## El proceso, de principio a fin

Así se crea y actualiza esta guía. 🧠 sesión con Nei · ⚙️ script · 🤖 agente (`claude -p` o subagente).

| # | Paso | Comando | Quién |
|---|---|---|---|
| 1 | Registrar el enfoque (pedido, promesa, público y límites) | `~/projetos/output/exb-pub-guia/FOCO.md` | 🧠 |
| 2 | Volver a contar las cifras | los comandos de la tabla anterior | ⚙️ |
| 3 | Generar la portada, los banners (PT/EN/ES) y las fotos con Codex de la suscripción | `gerar-capa.cjs --gerador auto`, `gerar-banner.sh`, `gerar-foto.sh` (skill `projetos-landing-guia`) | ⚙️ |
| 4 | Escribir el contenido en PT | `~/projetos/output/exb-pub-guia/corpo.pt.html` | 🤖 + 🧠 |
| 5 | Montar y traducir | `python3 ~/.claude/skills/projetos-landing-guia/assets/novo-guia.py exb-pub --monta` y `--idiomas` (traducción con `inema-traduz`) | ⚙️ |
| 6 | Verificar que cumpla el estándar | `python3 ~/projetos/wifi/scripts/pronto-para-revisar.py ~/projetos/exb-pub` hasta que aparezca «PRONTO» + capturas de 1366 y 420 px | ⚙️ |
| 7 | Revisión independiente | un agente nuevo que no participó en la redacción de la página | 🤖 |
| 8 | Publicar | commit + push. GitHub Pages sirve `https://inematds.github.io/exb-pub/guia/es/` | 🧠 |

## Licencia

MIT.