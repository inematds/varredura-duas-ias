# Scanning with Two AIs

[![Scanning with Two AIs](guia/assets/banner.jpg)](https://inematds.github.io/varredura-duas-ias/guia/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

> **Defensive use:** run this only on YOUR repositories. The kit only reads: it does not fix anything, make commits, or send code anywhere except to the two AIs included with your subscriptions.

## What it is

You build with AI and don’t know whether the code added this week opened a door to an attack. This kit takes **only the new code** from each repository that changed in the last few days and sends it to **two AIs from different companies**, Codex and Claude. Each reviews it without seeing the other’s response. Anything **both** find in the same file, near the same line, rises to the top of the report as a high-confidence finding. Before the AIs run, a fixed, non-AI check looks for secrets in code, `shell=True`, services exposed to the network, and other dangerous patterns. It works through your subscriptions, requires no API key, and can run automatically every week.

## 📖 User guide

Complete guide (landing page + walkthrough): **https://inematds.github.io/varredura-duas-ias/guia/**

## Get started in three commands

```bash
git clone https://github.com/inematds/varredura-duas-ias ~/varredura-duas-ias
cd ~/varredura-duas-ias
python3 varredura.py --raiz ~/projetos --dias 7 --saida ~/varredura/$(date +%F)
```

Open `~/varredura/<data>/relatorio.md`. To scan just one repository: `--repo ~/meu-app`.

## What we actually measured

**Demo app with 6 planted vulnerabilities** (`bash exemplos/gerar-demo.sh`, [report](exemplos/demo/relatorio.md)): a secret in the code, SQL assembled with user input, a system command using user input, reading any file on the server, a network-exposed server with the debugger enabled, and a client comment rendered as HTML. **Codex and Claude found all 6**, each on its own, on the same lines. The fixed, non-AI check caught 4 signals.

**Five real repositories from one workweek** (the report isn’t published because real security findings are a map for anyone who wants to attack):
- 5 findings that both AIs agreed on, all medium severity. The main ones: a publishing workflow using versions that could change without warning, an externally supplied filename that could escape its directory, and a CSV that becomes a formula when opened in a spreadsheet.
- Codex found many more things on its own (up to 8 in one repository) and took 14 to 78 s per repository. Claude took 7 to 14 s and found fewer. That’s why cross-checking matters: anything found by only one AI deserves a closer look, and anything found by both deserves fixing.

## The process, from start to finish

| # | Step | Command | Who |
|---|---|---|---|
| 1 | Choose what to scan (a folder with several repositories or one repository) | `--raiz ~/projetos` or `--repo ~/app` | 🧠 you |
| 2 | Get the new code in the time window (code only, no `node_modules`, no `.min.js`, with a size limit) | automatic | ⚙️ script |
| 3 | Fixed, non-AI check | automatic | ⚙️ script |
| 4 | Both AIs review the same section in parallel | automatic | 🤖 `codex exec` + 🤖 `claude -p` |
| 5 | Cross-check: same file, within 6 lines = “both” | automatic | ⚙️ script |
| 6 | Read the report from top to bottom | `relatorio.md` | 🧠 you |
| 7 | Fix issues: back up, handle one at a time, test | in your project | 🧠 you |
| 8 | Run it every week (optional) | `systemd/` or cron, below | ⚙️ timer |

## Run automatically every week

With cron (Mondays at 7:30):

```bash
crontab -e
30 7 * * 1 cd ~/varredura-duas-ias && python3 varredura.py --raiz ~/projetos --dias 7 --saida ~/varredura/$(date +\%F) >/dev/null 2>&1
```

Or with the user’s systemd: copy `systemd/varredura-semanal.*` to `~/.config/systemd/user/`, adjust the paths, and run `systemctl --user enable --now varredura-semanal.timer`.

To receive an alert **only when there’s a serious finding**, use `--avisar "<command>"`: the command receives a summary sentence as an argument (for example, a script that sends you a message on Telegram).

## Options

| option | default | purpose |
|---|---|---|
| `--dias` | 7 | time window |
| `--max-repos` | 15 | maximum repositories per run (most recently changed first) |
| `--teto` | 60000 | diff characters per repository (the report notes when it was truncated) |
| `--ias` | `codex,claude` | use just one, if you want |
| `--avisar` | — | command run when there’s a serious finding |

Models: `VARREDURA_CLAUDE_MODELO` (default `sonnet`) and `VARREDURA_CODEX_MODELO` (your Codex default).

## What it doesn’t do

It doesn’t replace an expert when a system stores sensitive data or money. In those cases, a one- or two-hour consultation with a security professional is worth the cost. It also doesn’t check dependencies, your machine, or your server. For your machine, see [corrija-antes](https://inematds.github.io/corrija-antes/guia/).

## Requirements

Python 3.9+, git, and Codex CLI and Claude Code logged in through their subscriptions. Tests without AI: `python3 -m unittest discover testes`.

## License

MIT.