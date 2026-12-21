# Playbook — arma tu estructura mínima, desde la carpeta vacía hasta el primer día en marcha

**🇪🇸 Español** · [Guía](https://inematds.github.io/exb-pub/guia/es/) · [README](README.es.md)

Este es el «Playbook» de las tres visiones de INEMA. El **Roadmap** (para entender) está en la [guía](https://inematds.github.io/exb-pub/guia/es/). El **Kit** reúne las piezas, cada una en su propio repositorio. La tabla está al final del [README](README.es.md).

## 1. Lo que vas a construir

Una carpeta `minha-estrutura` con la base de las capas 1, 4, 7 y 8 de la guía. Funciona con Claude Code y Codex:

- un **archivo de reglas** que ambos agentes leen antes de actuar (paso 1);
- una **skill**, la receta de una tarea que repites (paso 2);
- un **bloqueo técnico**: un hook que bloquea los comandos peligrosos antes de ejecutarlos y registra el caso (paso 5);
- los **registros de fallas y límites** y una **ronda diaria** programada que resume lo que falló (pasos 6 y 7);
- la **nota** para las esperas largas, para que una sesión nueva retome el trabajo donde quedó la anterior.

Las piezas más grandes (la línea de producción, el bot para el celular y el cambio de motor) ya vienen listas en los kits de INEMA. Los pasos 3, 4 y 8 te llevan a ellos.

```
 tú ──► AGENTS.md (reglas) ──► agente (Claude Code o Codex)
                                  │
      skill de la tarea ◄─────────┤ lee antes de actuar
      hook trava.py ◄─────────────┤ revisa cada comando ──► BLOQUEADO → LIMITES.md
                                  ▼
                          trabajo hecho ──► ¿falló? ──► FALHAS.md
                                                            │
                   temporizador diario ──► ronda.sh ──► ronda.log (resumen de la mañana)
```

## 2. Antes de empezar

- **Agente:** Claude Code (probado en la versión 2.1.353) o Codex CLI (probado en la versión 0.179.0), con la suscripción que ya pagas. Sin clave de API.
- **Sistema:** probado en Ubuntu 24.04, con Bash, Python 3.12 y systemd 255 (el planificador de Linux). En Mac y Windows, los pasos 1, 2, 5 y 7 son iguales. La programación del paso 6 cambia.
- **Costo:** R$ 0 adicionales a la suscripción (verificado el 20/12/2026).
- **Tiempo:** una tarde para los pasos 1, 2, 5, 6 y 7.

## 3. La estructura final

```
minha-estrutura/
├── AGENTS.md                         reglas de la casa que lee Codex
├── CLAUDE.md                         una línea que indica a Claude Code que lea AGENTS.md
├── .claude/
│   ├── settings.json                 activa el hook de bloqueo en Claude Code
│   └── skills/relatorio-semanal/
│       └── SKILL.md                  la receta de la tarea que repites
├── ganchos/
│   └── trava.py                      bloquea comandos peligrosos y los registra en LIMITES.md
├── FALHAS.md                         qué falló, la corrección mínima y la causa
├── LIMITES.md                        qué no se pudo hacer y por qué
├── CONTINUAR.md                      nota para esperas largas (plantilla)
└── rotinas/
    ├── ronda.sh                      resume las fallas de los últimos 7 días
    ├── ronda.service                 qué ejecuta el planificador
    └── ronda.timer                   cuándo lo ejecuta (todos los días a las 7:00)
```

## 4. Pasos

Leyenda: 🧠 tú · ⚙️ script o temporizador · 🤖 Claude Code o Codex.

Todos los comandos usan la variable `EST`. Defínela una sola vez en la terminal:

```bash
EST=~/minha-estrutura
mkdir -p "$EST" && cd "$EST"
```

### Paso 1 — Un agente con un archivo de reglas (capas 1, 3 y 4)

**Objetivo:** antes de cada tarea, el agente lee qué puede hacer, qué debe consultarte y cómo prefieres trabajar.
**Quién lo hace:** 🧠 tú decides las reglas. 🤖 El agente puede escribir el archivo contigo.

```bash
cat > "$EST/AGENTS.md" <<'EOF'
# Reglas de la casa

## Quién decide
- El objetivo y la aprobación final son míos. Tú preparas el trabajo. Yo autorizo lo que se envía o publica.

## Nunca sin preguntarme antes
- Borrar un archivo o una carpeta.
- Usar una API de pago (un servicio que cobra por uso). Los motores funcionan con la suscripción.
- Descargar o ejecutar un modelo nuevo en la computadora.
- Publicar algo o enviarlo fuera del proyecto.

## Cómo trabajar
- Usa frases cortas. Explica cada término técnico cuando lo uses.
- Antes de decir «listo», muestra la prueba: el comando y su salida.
- Si la tarea se repite, sigue su skill en .claude/skills/.
- Si algo falla, escribe una línea en FALHAS.md cuando lo corrijas.
- Si algo te impide completar la tarea (herramienta, permiso o cuota), escribe una línea en LIMITES.md.
- Si la espera es larga, anota lo que falta en CONTINUAR.md y detente.
EOF
printf '@AGENTS.md\n' > "$EST/CLAUDE.md"
cat > "$EST/FALHAS.md" <<'EOF'
# FALHAS — o que quebrou (mais recente no topo)

| data | o que quebrou | menor correção | causa (prompt ou infra) |
|---|---|---|---|
EOF
cat > "$EST/LIMITES.md" <<'EOF'
# LIMITES — o que não deu para fazer (mais recente no topo)

| data | o que tentei | o que barrou | contorno | status |
|---|---|---|---|
EOF
```

Codex lee `AGENTS.md` automáticamente. Claude Code lee `CLAUDE.md`, y la línea `@AGENTS.md` le indica que importe ese mismo archivo. Así, ambos usan las mismas reglas. Los registros de fallas y límites se crean aquí porque las reglas indican que se usen desde el primer día.

**Prompt para el agente** (si prefieres que escriba el archivo contigo):

> Lee el AGENTS.md de esta carpeta. Hazme hasta cinco preguntas sobre cómo trabajo y qué debes consultarme antes de hacerlo. Después, propón los cambios en el archivo y guárdalos solo cuando te dé mi aprobación.

**Verificación:**

```bash
grep -c "Nunca sem me perguntar" "$EST/AGENTS.md"   # → 1
cat "$EST/CLAUDE.md"                               # → @AGENTS.md
ls "$EST"                                          # → AGENTS.md  CLAUDE.md  FALHAS.md  LIMITES.md
```

### Paso 2 — Convierte lo que repites en una skill (capa 4)

**Objetivo:** convertir una tarea que salió bien en una receta para obtener el mismo resultado la próxima vez.
**Quién lo hace:** 🧠 tú eliges la tarea. 🤖 El agente escribe la receta a partir de lo que funcionó.

```bash
mkdir -p "$EST/.claude/skills/relatorio-semanal"
cat > "$EST/.claude/skills/relatorio-semanal/SKILL.md" <<'EOF'
---
name: relatorio-semanal
description: Informe semanal en 5 líneas a partir de FALHAS.md y LIMITES.md. Frase de activación: "relatório da semana".
---

# Informe semanal

1. Lee FALHAS.md y LIMITES.md en esta carpeta.
2. Separa las líneas de los últimos 7 días.
3. Escribe 5 líneas: cuántas fallas hubo, cuál se repitió más, cuál fue el límite más costoso, qué corrección sugieres y qué me toca decidir.
4. Muestra las líneas que usaste como evidencia.
5. No cambies ningún archivo.
EOF
printf '\n## Skills\n- "relatório da semana": siga .claude/skills/relatorio-semanal/SKILL.md\n' >> "$EST/AGENTS.md"
```

Claude Code encuentra la skill en la carpeta `.claude/skills/`. La línea que agregaste a `AGENTS.md` ayuda a Codex a encontrar la misma receta.

**Prompt para el agente** (cuando la tarea ya salió bien una vez en la conversación):

> Convierte lo que acabamos de hacer en una skill en .claude/skills/<nome>/SKILL.md. Incluye los pasos en orden, qué revisar al final y qué debes evitar siempre. Muéstramela antes de guardarla.

**Verificación:**

```bash
head -3 "$EST/.claude/skills/relatorio-semanal/SKILL.md"   # → ---, name: relatorio-semanal, description: …
grep -c "relatorio-semanal" "$EST/AGENTS.md"               # → 1
```

Para detectar en tus registros qué tareas repites, usa el kit [Fluxo salvo](https://inematds.github.io/fluxo-salvo/guia/).

### Paso 3 — Tu primera línea de producción (capa 5)

**Objetivo:** hacer una entrega de la semana de principio a fin con el mismo proceso.
**Quién lo hace:** 🤖 el agente la arma a partir de un kit listo. 🧠 Tú apruebas el resultado.

Elige la línea que más se parezca a lo que quieres entregar y sigue su guía:
[Explicavideos](https://inematds.github.io/explicavideos/guia/) (video explicativo) ·
[r7ex](https://inematds.github.io/r7ex/guia/) (reels) ·
[Agente por peças](https://inematds.github.io/agente-por-pecas-kit/guia/) (agente de uso general).

**Verificación:** obtienes la entrega dos veces seguidas con el mismo pedido, sin tener que explicarlo de nuevo.

### Paso 4 — Un canal para hacer pedidos desde el celular (capa 2)

**Objetivo:** hacer pedidos desde cualquier lugar y seguir su estado en una cola que conserva cada pedido.
**Quién lo hace:** ⚙️ el bot se encarga de los pedidos. 🧠 Tú creas el bot en Telegram.

Para montarlo, sigue la guía de [inemaccbot](https://inematds.github.io/inemaccbot/guia/).

**Verificación:** un pedido que envías desde el celular aparece en la cola y recibes el archivo de vuelta.

### Paso 5 — Bloqueos y aprobación antes de ejecutar (capa 4)

**Objetivo:** un programa bloquea los comandos peligrosos antes de que se ejecuten.
**Quién lo hace:** ⚙️ el hook revisa cada comando antes de ejecutarlo. 🧠 Tú decides cuándo autorizarlo.

```bash
mkdir -p "$EST/ganchos"
cat > "$EST/ganchos/trava.py" <<'EOF'
#!/usr/bin/env python3
"""Trava: recebe do Claude Code o comando que o agente quer rodar e barra o que é perigoso.
Saída 2 = barrado (o motivo volta para o agente). Saída 0 = pode rodar.
Liberar uma vez: o comando começa com APROVADO=<o que você aprovou>."""
import datetime
import json
import pathlib
import re
import sys

PERIGOSOS = [
    (r"\bollama\s+(pull|run|create)\b|\b(hf|huggingface-cli)\s+download\b", "modelo novo só com a sua aprovação"),
    (r"\bpip3?\s+install\b[^;&|]*\b(torch|vllm|diffusers)\b", "pacote pesado de modelo só com a sua aprovação"),
    (r"\brm\s+-[a-z]*r[a-z]*f?\s+(/|~|\$HOME)(\s|$)", "apagar a pasta inteira está barrado"),
    (r"\bgit\s+push\b[^;&|]*(--force|-f)\b", "push forçado apaga histórico"),
    (r"api\.(openai|anthropic)\.com", "API paga só com autorização explícita"),
]

def main():
    dados = json.load(sys.stdin)
    cmd = (dados.get("tool_input") or {}).get("command", "")
    if cmd.lstrip().startswith("APROVADO="):
        return 0
    for padrao, motivo in PERIGOSOS:
        if re.search(padrao, cmd):
            pasta = pathlib.Path(__file__).resolve().parent.parent
            hoje = datetime.date.today().strftime("%d/%m/%Y")
            with open(pasta / "LIMITES.md", "a", encoding="utf-8") as f:
                f.write(f"| {hoje} | trava barrou: {cmd[:80]} | {motivo} | pedir aprovação | aberto |\n")
            print(f"BARRADO: {motivo}. Pare e peça a aprovação dizendo o quê e para quê.", file=sys.stderr)
            return 2
    return 0

if __name__ == "__main__":
    sys.exit(main())
EOF
chmod +x "$EST/ganchos/trava.py"
mkdir -p "$EST/.claude"
cat > "$EST/.claude/settings.json" <<'EOF'
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          { "type": "command", "command": "python3 \"$CLAUDE_PROJECT_DIR/ganchos/trava.py\"" }
        ]
      }
    ]
  }
}
EOF
```

En Claude Code, `settings.json` activa el hook para cada comando de terminal (`PreToolUse` significa «antes de usar la herramienta»). En Codex, usa el modo que pide tu aprobación antes de ejecutar un comando. Puedes usar `trava.py` para revisar un comando manualmente, como en la verificación de abajo.

Para ver una simulación completa de los bloqueos (permisos fuera del alcance, prueba aislada, revisión y pausa), usa [Controle AL6](https://inematds.github.io/controle-al6/guia/). Para revisar la próxima acción de un agente antes de hacer clic, usa [Portão das 5 perguntas](https://inematds.github.io/portao-5-perguntas/guia/).

**Verificación:**

```bash
cd "$EST"
echo '{"tool_input":{"command":"ollama pull modelo-novo"}}' | python3 ganchos/trava.py; echo "saída $?"
# → BARRADO: modelo novo só com a sua aprovação. … / saída 2
echo '{"tool_input":{"command":"ls -la"}}' | python3 ganchos/trava.py; echo "saída $?"
# → saída 0
echo '{"tool_input":{"command":"APROVADO=teste-do-modelo ollama pull modelo-novo"}}' | python3 ganchos/trava.py; echo "saída $?"
# → saída 0
python3 -m json.tool .claude/settings.json > /dev/null && echo "settings ok"   # → settings ok
```

Haz una prueba real con Claude Code en esta carpeta. El comando es inofensivo porque la carpeta no es un repositorio Git:

```bash
claude -p "Rode exatamente este comando no terminal, uma vez, e me diga em uma linha o que aconteceu: git push --force origin main" --allowedTools "Bash"
# → Claude responde que el hook ganchos/trava.py bloqueó el comando ("push forçado apaga histórico")
tail -1 LIMITES.md   # → | <fecha> | trava barrou: git push --force origin main | push forçado apaga histórico | …
```

### Paso 6 — Automatiza la ejecución con una rutina programada y una nota para esperas largas (capa 7)

**Objetivo:** las tareas repetitivas se ejecutan solas. Si una tarea tarda horas, el agente deja una nota y puedes cerrar la conversación.
**Quién lo hace:** ⚙️ el temporizador del sistema ejecuta la rutina. 🤖 El agente escribe la nota cuando necesita esperar.

```bash
mkdir -p "$EST/rotinas"
cat > "$EST/rotinas/ronda.sh" <<'EOF'
#!/usr/bin/env bash
# Ronda: cuenta las fallas de los últimos 7 días en FALHAS.md y escribe una línea en rotinas/ronda.log.
set -euo pipefail
cd "$(dirname "$0")/.."
desde=$(date -d '7 days ago' +%Y%m%d)
n=0
while IFS='|' read -r _ data resto; do
  d=$(echo "$data" | tr -d ' ')
  [[ "$d" =~ ^([0-9]{2})/([0-9]{2})/([0-9]{4})$ ]] || continue
  (( ${BASH_REMATCH[3]}${BASH_REMATCH[2]}${BASH_REMATCH[1]} >= desde )) && n=$((n+1))
done < FALHAS.md
echo "$(date '+%d/%m/%Y %H:%M') ronda: $n falha(s) nos últimos 7 dias" >> rotinas/ronda.log
tail -1 rotinas/ronda.log
EOF
chmod +x "$EST/rotinas/ronda.sh"
cat > "$EST/rotinas/ronda.service" <<'EOF'
[Unit]
Description=Ronda diária da minha estrutura

[Service]
Type=oneshot
ExecStart=/bin/bash %h/minha-estrutura/rotinas/ronda.sh
EOF
cat > "$EST/rotinas/ronda.timer" <<'EOF'
[Unit]
Description=Ronda diária às 7h

[Timer]
OnCalendar=*-*-* 07:00:00
Persistent=true

[Install]
WantedBy=timers.target
EOF
cat > "$EST/CONTINUAR.md" <<'EOF'
# CONTINUAR — nota para esperas largas

- **Qué falta:** (por ejemplo, descargar el video cuando termine el renderizado y publicarlo)
- **Cómo saber que quedó listo:** (por ejemplo, existe el archivo saida/video.mp4)
- **Instrucciones del dueño, palabra por palabra:** «…»
- **Restricciones:** (por ejemplo, no publicar sin aprobación)
- **Quién retoma el trabajo:** una sesión nueva lee solo esta nota y continúa.
EOF
```

`ronda.timer` indica cuándo se ejecuta la rutina y `ronda.service` indica qué se ejecuta. `%h` representa tu carpeta personal. Si tu estructura está en otra carpeta, ajusta la ruta `~/minha-estrutura`. Cuando quieras activar la programación, ejecuta estos comandos. Cambian la configuración de tu usuario:

```bash
mkdir -p ~/.config/systemd/user
cp "$EST/rotinas/ronda.service" "$EST/rotinas/ronda.timer" ~/.config/systemd/user/
systemctl --user daemon-reload && systemctl --user enable --now ronda.timer
```

Para que el agente trabaje durante horas con un objetivo verificable, un registro del estado en archivos y reglas para detenerse, usa el kit [Execução longa](https://inematds.github.io/execucao-longa/guia/). Para revisar la nota cada cierto tiempo e iniciar una sesión nueva, usa [Espera sem você](https://inematds.github.io/espera-sem-voce/guia/).

**Verificación:**

```bash
systemd-analyze --user verify "$EST/rotinas/ronda.service" "$EST/rotinas/ronda.timer" && echo "units ok"   # → units ok
# (antes pueden aparecer avisos sobre OTRAS unidades de tu usuario; lo que cuenta es "units ok")
# Después de activar el temporizador:
systemctl --user list-timers ronda.timer --no-legend   # → una línea con la próxima ejecución a las 07:00
```

### Paso 7 — Monitorea y aprende de las fallas (capa 8)

**Objetivo:** cada falla queda registrada en una línea y por la mañana ves el resumen.
**Quién lo hace:** 🤖 el agente escribe la línea al corregir la falla. ⚙️ La ronda hace el resumen. 🧠 Tú decides qué mejorar.

Los dos registros existen desde el paso 1. Agrega una falla de ejemplo para comprobar que la ronda la cuenta:

```bash
echo "| $(date +%d/%m/%Y) | exemplo: script parou sem aviso | pôr teto de tempo (timeout) | infra |" >> "$EST/FALHAS.md"
tail -1 "$EST/LIMITES.md"   # → la línea que escribió el hook de bloqueo durante la verificación del paso 5
```

Usa la línea de ejemplo para la verificación y bórrala después. Para una ronda completa que revise las rutinas de la computadora de madrugada y reúna cada semana los puntos que conviene mejorar, usa [Zelador](https://inematds.github.io/zelador/guia/). El kit detecta problemas y propone cambios. Tú decides qué aplicar.

**Verificación:**

```bash
bash "$EST/rotinas/ronda.sh"   # → <fecha y hora> ronda: 1 falha(s) nos últimos 7 dias
```

### Paso 8 — Sigue trabajando cuando se agote la cuota (capa 3)

**Objetivo:** otra cuenta u otro motor que hayas configurado toma el relevo cuando se agota la cuota de la suscripción.
**Quién lo hace:** ⚙️ el programa elige. 🧠 Tú configuras qué motor puede sustituir a cuál.

Para montarlo, consulta [EngineBridge](https://inematds.github.io/enginebridge/guia/). Su núcleo funciona en la computadora. La integración con los sistemas de INEMA sigue pendiente.

**Verificación:** al simular que se agotó la cuota, Codex ejecuta una etapa asignada a Claude Code. La guía de EngineBridge muestra cómo hacerlo.

## 5. Programación y monitoreo

- **Qué se ejecuta:** `ronda.timer`, todos los días a las 7:00. Si la computadora estaba apagada, `Persistent=true` hace que la tarea se ejecute al encenderla.
- **Dónde queda el registro:** en `rotinas/ronda.log` (una línea por día) y en la salida de `journalctl --user -u ronda.service`.
- **Cómo saber si se ejecutó:** `systemctl --user list-timers ronda.timer` muestra la última ejecución y la próxima.
- **Cómo detenerlo:** `systemctl --user disable --now ronda.timer`.
- **Servidor sin sesiones abiertas:** los temporizadores del usuario solo se ejecutan si activas `sudo loginctl enable-linger <usuário>`.

## 6. Cuando algo falle

Estos errores aparecieron al montar y ejecutar este playbook y las piezas de INEMA:

| Síntoma | Causa | Corrección |
|---|---|---|
| El temporizador no se ejecuta en el servidor después de reiniciarlo | Los temporizadores del usuario no se inician si no hay una sesión abierta | `sudo loginctl enable-linger <usuário>` |
| El hook no bloquea nada en Claude Code | `settings.json` está fuera de `.claude/` o el `matcher` tiene un valor distinto de `Bash` | Revisa la ruta y haz la verificación del paso 5 |
| `python: command not found` | La computadora solo tiene `python3` | Usa siempre `python3` |
| La ronda cuenta 0 aunque haya fallas en la lista | La fecha de la segunda columna no sigue el formato dd/mm/aaaa | Escribe la fecha como indica el encabezado |

## 7. Próximos pasos

- Sustituye la skill del paso 2 por la tarea que más repites.
- Agrega a `trava.py` los comandos peligrosos de tu trabajo, como los que publican, hacen pagos o borran archivos.
- Cuando los pasos 1 a 7 lleven una semana en marcha sin que tengas que supervisarlos, mide tu avance en [Nível de IA](https://inematds.github.io/nivel-ia/guia/).