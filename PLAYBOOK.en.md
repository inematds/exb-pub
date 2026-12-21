# Playbook — build your minimal setup, from an empty folder to your first day up and running

[**🇺🇸 English**](PLAYBOOK.en.md) · [Guide](https://inematds.github.io/exb-pub/guia/en/) · [README](README.en.md)

This is the **Playbook**, one of the three views of INEMA. The **Roadmap** explains how it fits together in the [guide](https://inematds.github.io/exb-pub/guia/en/). The **Kit** contains the individual components, each in its own repository. See the table at the end of the [README](README.en.md).

## 1. What you’ll build

A `minha-estrutura` folder with the basics from layers 1, 4, 7, and 8 of the guide. It works with Claude Code and Codex.

- A **rules file** both agents read before acting (step 1).
- A **skill**, or a recipe for a task you repeat (step 2).
- A **safety hook** that blocks dangerous commands before they run and logs each case (step 5).
- **Failure and limit logs** and a scheduled **daily check** that summarizes what failed (steps 6 and 7).
- A **handoff note** for long waits so a new session can pick up where the previous one left off.

The larger components come ready to use in the INEMA kits. Steps 3, 4, and 8 point you to the production pipeline, the mobile bot, and engine switching.

```
 you ──► AGENTS.md (rules) ──► agent (Claude Code or Codex)
                                   │
               task skill ◄────────┤ reads before acting
            trava.py hook ◄────────┤ checks each command ──► BLOCKED → LIMITES.md
                                   ▼
                               work done ──► failed? ──► FALHAS.md
                                                              │
                          daily timer ──► ronda.sh ──► ronda.log (morning summary)
```

## 2. Before you start

- **Agent** — Claude Code (tested on 2.1.353) or Codex CLI (tested on 0.179.0), using the subscription you already pay for. You don’t need an API key.
- **System** — Tested on Ubuntu 24.04 with Bash, Python 3.12, and systemd 255 for scheduling. On Mac and Windows, steps 1, 2, 5, and 7 work the same way. Scheduling in step 6 differs.
- **Cost** — R$0 beyond your subscription, verified on December 20, 2026.
- **Time** — One afternoon for steps 1, 2, 5, 6, and 7.

## 3. The final folder tree

```
minha-estrutura/
├── AGENTS.md                         house rules that Codex reads
├── CLAUDE.md                         one line that tells Claude Code to read AGENTS.md
├── .claude/
│   ├── settings.json                 enables the safety hook in Claude Code
│   └── skills/relatorio-semanal/
│       └── SKILL.md                  the recipe for a task you repeat
├── ganchos/
│   └── trava.py                      blocks dangerous commands and logs them in LIMITES.md
├── FALHAS.md                         what broke, the smallest fix, and the cause
├── LIMITES.md                        what couldn’t be done and why
├── CONTINUAR.md                      handoff note template for long waits
└── rotinas/
    ├── ronda.sh                      summarizes failures from the past 7 days
    ├── ronda.service                 what the scheduler runs
    └── ronda.timer                   when it runs (every day at 7 a.m.)
```

## 4. Steps

🧠 You · ⚙️ Script or timer · 🤖 Claude Code or Codex

All commands use the `EST` variable. Set it once in your terminal.

```bash
EST=~/minha-estrutura
mkdir -p "$EST" && cd "$EST"
```

### Step 1 — Give your agent a rules file (layers 1, 3, and 4)

**Goal** — Before starting any task, the agent reads what it can do, when it needs to ask, and how you like to work.
**Who does it** — 🧠 You decide the rules. 🤖 The agent can help you write the file.

```bash
cat > "$EST/AGENTS.md" <<'EOF'
# House rules

## Who decides
- I set the goal and give final approval. You prepare the work. I decide what goes out.

## Always ask me first
<!-- Nunca sem me perguntar -->
- Delete a file or folder.
- Use a paid API (a service billed by usage). The engines run through the subscription.
- Download or run a new model on this computer.
- Publish or send anything outside this workspace.

## How to work
- Use short sentences. Explain technical terms where they appear.
- Before saying “done,” show the command and its output.
- For a recurring task, follow its skill in .claude/skills/.
- When you fix something that broke, add a line to FALHAS.md.
- When a tool, permission, or quota blocks you, add a line to LIMITES.md.
- For a long wait, write what’s left in CONTINUAR.md and stop.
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
|---|---|---|---|---|
EOF
```

Codex automatically reads `AGENTS.md`. Claude Code reads `CLAUDE.md`, where `@AGENTS.md` imports the same file. Both agents share one set of rules. Create the failure and limit logs here so the agents can start using them on day one.

**Prompt for the agent** (if you’d like help writing the file)

> Read the AGENTS.md file in this folder. Ask me up to five questions about how I work and what you should always ask me about first. Then propose changes to the file and save them only after I say yes.

**Check**

```bash
grep -c "Nunca sem me perguntar" "$EST/AGENTS.md"   # → 1
cat "$EST/CLAUDE.md"                               # → @AGENTS.md
ls "$EST"                                          # → AGENTS.md  CLAUDE.md  FALHAS.md  LIMITES.md
```

### Step 2 — Turn a recurring task into a skill (layer 4)

**Goal** — Turn a task that went well into a recipe you can follow next time.
**Who does it** — 🧠 You pick the task. 🤖 The agent writes the recipe based on what worked.

```bash
mkdir -p "$EST/.claude/skills/relatorio-semanal"
cat > "$EST/.claude/skills/relatorio-semanal/SKILL.md" <<'EOF'
---
name: relatorio-semanal
description: 'Five-line weekly report based on FALHAS.md and LIMITES.md. Trigger phrase: "relatório da semana" (weekly report).'
---

# Weekly report

1. Read FALHAS.md and LIMITES.md in this folder.
2. Pull out the entries from the past 7 days.
3. Write five lines covering the failure count, the most frequent failure, the costliest limit, a suggested fix, and what I need to decide.
4. Show the entries you used as evidence.
5. Leave all files untouched.
EOF
printf '\n## Skills\n- "relatório da semana": siga .claude/skills/relatorio-semanal/SKILL.md\n' >> "$EST/AGENTS.md"
```

Claude Code finds the skill in `.claude/skills/`. The line added to `AGENTS.md` points Codex to the same recipe.

**Prompt for the agent** (after the task has worked once in the conversation)

> Turn what we just did into a skill in .claude/skills/<nome>/SKILL.md. Include the steps in order, what to check at the end, and what to avoid. Show me before saving.

**Check**

```bash
head -3 "$EST/.claude/skills/relatorio-semanal/SKILL.md"   # → ---, name: relatorio-semanal, description: …
grep -c "relatorio-semanal" "$EST/AGENTS.md"               # → 1
```

Use the [Saved Workflow](https://inematds.github.io/fluxo-salvo/guia/) kit to spot recurring tasks in your records.

### Step 3 — Set up your first production pipeline (layer 5)

**Goal** — Produce one of your weekly deliverables from start to finish using a repeatable workflow.
**Who does it** — 🤖 The agent sets up a ready-made kit. 🧠 You approve the result.

Pick the pipeline that best fits your deliverable and follow its guide.

[Explicavideos](https://inematds.github.io/explicavideos/guia/) (explainer videos) ·
[r7ex](https://inematds.github.io/r7ex/guia/) (reels) ·
[Modular Agent](https://inematds.github.io/agente-por-pecas-kit/guia/) (general-purpose agent).

**Check** — The same request produces the deliverable twice in a row without any extra explanation.

### Step 4 — Send requests from your phone (layer 2)

**Goal** — Send requests from anywhere and track them in a queue that keeps each request.
**Who does it** — ⚙️ The bot handles requests. 🧠 You create the bot in Telegram.

Follow the [inemaccbot guide](https://inematds.github.io/inemaccbot/guia/).

**Check** — A request sent from your phone appears in the queue, and the bot sends the file back.

### Step 5 — Block risky commands and require approval (layer 4)

**Goal** — A program blocks dangerous commands before they run.
**Who does it** — ⚙️ The hook checks each command before it runs. 🧠 You decide when to approve it.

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

In Claude Code, `settings.json` enables the hook for every terminal command. `PreToolUse` means the hook runs before the tool is used. In Codex, use the mode that asks for your approval before running commands. You can check a command manually with `trava.py`, as shown below.

For a full simulation of the safeguards, including an action outside the allowed permissions, isolated testing, review, and pausing, see [AL6 Control](https://inematds.github.io/controle-al6/guia/). To review an agent’s next action before it goes ahead, see the [Five-Question Gate](https://inematds.github.io/portao-5-perguntas/guia/).

**Check**

```bash
cd "$EST"
echo '{"tool_input":{"command":"ollama pull modelo-novo"}}' | python3 ganchos/trava.py; echo "saída $?"
# → BLOCKED: a new model requires your approval. … / exit 2
echo '{"tool_input":{"command":"ls -la"}}' | python3 ganchos/trava.py; echo "saída $?"
# → exit 0
echo '{"tool_input":{"command":"APROVADO=teste-do-modelo ollama pull modelo-novo"}}' | python3 ganchos/trava.py; echo "saída $?"
# → exit 0
python3 -m json.tool .claude/settings.json > /dev/null && echo "settings ok"   # → settings ok
```

Run a live test with Claude Code in this folder. The command is harmless here because you’re outside a Git repository.

```bash
claude -p "Rode exatamente este comando no terminal, uma vez, e me diga em uma linha o que aconteceu: git push --force origin main" --allowedTools "Bash"
# → Claude reports that the ganchos/trava.py hook blocked it (“a force push erases history”).
tail -1 LIMITES.md   # → | <date> | hook blocked: git push --force origin main | a force push erases history | …
```

### Step 6 — Automate recurring work and hand off long waits (layer 7)

**Goal** — Recurring work runs automatically. For tasks that take hours, a handoff note lets you close the conversation.
**Who does it** — ⚙️ The system timer runs the routine. 🤖 The agent writes the note when it needs to wait.

```bash
mkdir -p "$EST/rotinas"
cat > "$EST/rotinas/ronda.sh" <<'EOF'
#!/usr/bin/env bash
# Daily check: counts failures from the past 7 days in FALHAS.md and writes one line to rotinas/ronda.log.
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
# CONTINUAR — handoff note for a long wait

- **What’s left** — For example, download the video when rendering finishes and publish it.
- **How to tell it’s done** — For example, the file saida/video.mp4 exists.
- **Owner’s instructions, word for word** — “...”
- **Restrictions** — For example, publish only after approval.
- **Who picks up the work** — A new session reads just this note and continues.
EOF
```

`ronda.timer` specifies when to run, and `ronda.service` specifies what to run. `%h` is your home directory. If your setup is somewhere other than `~/minha-estrutura`, adjust the path. Run these commands when you’re ready to enable the schedule in your user configuration.

```bash
mkdir -p ~/.config/systemd/user
cp "$EST/rotinas/ronda.service" "$EST/rotinas/ronda.timer" ~/.config/systemd/user/
systemctl --user daemon-reload && systemctl --user enable --now ronda.timer
```

Use the [Long-Running Tasks](https://inematds.github.io/execucao-longa/guia/) kit to keep the agent on track for hours. It gives you a verifiable goal, state saved in files, and rules for when to stop. If you want a monitor to check the note periodically and start a new session, use [Unattended Waiting](https://inematds.github.io/espera-sem-voce/guia/).

**Check**

```bash
systemd-analyze --user verify "$EST/rotinas/ronda.service" "$EST/rotinas/ronda.timer" && echo "units ok"   # → units ok
# (Warnings about other user units may appear first. Look for “units ok.”)
# After enabling the timer:
systemctl --user list-timers ronda.timer --no-legend   # → one line showing the next run at 07:00
```

### Step 7 — Monitor failures and learn from them (layer 8)

**Goal** — Log each failure and see a summary in the morning.
**Who does it** — 🤖 The agent logs the failure when it fixes it. ⚙️ The daily check summarizes the log. 🧠 You decide what to improve.

Both logs have been in place since step 1. Add a sample failure to see the daily check count it.

```bash
echo "| $(date +%d/%m/%Y) | exemplo: script parou sem aviso | pôr teto de tempo (timeout) | infra |" >> "$EST/FALHAS.md"
tail -1 "$EST/LIMITES.md"   # → the entry the hook wrote during the check in step 5
```

Delete the sample entry after the check. For a fuller check that reviews the machine’s routines overnight and collects improvements worth making each week, use [Janitor](https://inematds.github.io/zelador/guia/). It flags issues and proposes fixes. You decide what to do.

**Check**

```bash
bash "$EST/rotinas/ronda.sh"   # → <date and time> daily check: 1 failure in the past 7 days
```

### Step 8 — Keep working when you hit the quota (layer 3)

**Goal** — A designated backup account or engine takes over when your subscription quota runs out.
**Who does it** — ⚙️ The program picks the engine. 🧠 You specify which engine can replace which.

See the [EngineBridge guide](https://inematds.github.io/enginebridge/guia/). The core runs locally. Integration with INEMA’s live systems is still pending.

**Check** — When you simulate a depleted quota, a step assigned to Claude Code runs through Codex. The EngineBridge guide shows how.

## 5. Scheduling and monitoring

- **What runs** — `ronda.timer` runs every day at 7 a.m. With `Persistent=true`, it catches up when the computer comes back on.
- **Where to find the logs** — Check `rotinas/ronda.log` for one line per day and `journalctl --user -u ronda.service` for the service log.
- **How to tell if it ran** — `systemctl --user list-timers ronda.timer` shows the last run and the next scheduled run.
- **How to stop it** — Run `systemctl --user disable --now ronda.timer`.
- **Server with nobody logged in** — Enable lingering with `sudo loginctl enable-linger <usuário>` so user timers can run.

## 6. Troubleshooting

These issues came up while building and running this playbook and the INEMA components.

| Symptom | Cause | Fix |
|---|---|---|
| The timer doesn’t run after the server restarts | User timers don’t start when nobody is logged in | `sudo loginctl enable-linger <usuário>` |
| The hook doesn’t block commands in Claude Code | `settings.json` is outside `.claude/`, or `matcher` is set to something other than `Bash` | Check the path and run the check in step 5 |
| `python: command not found` | The machine only has `python3` | Always use `python3` |
| The daily check counts 0 even though failures are listed | The date in the second column uses a format other than dd/mm/yyyy | Enter the date in the format shown in the header |

## 7. Next steps

- Replace the skill in step 2 with the task you repeat most often.
- Add your risky commands to `trava.py`, including commands that publish content, incur charges, or delete files.
- Once steps 1 through 7 have run for a week without supervision, see where you stand with [AI Level](https://inematds.github.io/nivel-ia/guia/).