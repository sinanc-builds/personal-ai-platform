# Personal AI Platform

> One orchestrator, specialised models with defined roles, a structured memory, local compute for confidential work, and automation that runs without me.

*Architecture and practice documentation of a setup I run every day. Configurations stay private; anonymised samples and example workflows will follow.*

![Status](https://img.shields.io/badge/platform-operational-2E7D32?style=flat-square)
![Orchestration](https://img.shields.io/badge/orchestration-Claude-15202B?style=flat-square)
![Local AI](https://img.shields.io/badge/local_AI-RTX_4090-15202B?style=flat-square)
![Access](https://img.shields.io/badge/inbound_port_forwarding-none-C8102E?style=flat-square)

<p align="center">
  <img src="docs/architecture.svg" alt="Six-layer architecture of the personal AI platform" width="100%">
</p>

## At a glance

| | |
| --- | --- |
| **6** layers | memory · local intelligence · orchestration · second models · automation · domain modules |
| **6** models and tools with fixed roles | each with a defined job and a defined data clearance |
| **3** data classes | red, yellow, green – they decide which model may see what |
| **2** memory vaults | one for daily work, one isolated for confidential material |
| **3** backup copies | encrypted, on two targets plus an offline disk |
| **0** inbound port forwards | remote access through a private mesh network only |
| **12** custom commands | repeatable thinking tools such as `/decide`, `/fact-check`, `/red-team` |
| **1** rule above all | nothing that matters changes without my approval |

## Why I built it

AI is only useful when it is reliable, governed and connected to real work. I wanted a setup that behaves like a well-run operation, not like a collection of chat windows: clear roles, a single source of truth, defined acceptance criteria, and data protection designed in from the start.

## Model routing

One orchestrator decides which model handles which task, collects the results and checks them before anything is written to memory or code.

<p align="center"><img src="docs/routing.svg" alt="Model routing matrix by data class" width="100%"></p>

| Model / tool | Role | Used for | Data clearance |
| --- | --- | --- | --- |
| Claude (Opus) | Orchestrator, main work | planning, code, writing, memory upkeep | green, yellow; red only after approval |
| Claude (Fable) | Heavy cases | architecture, difficult bugs, final reviews | as above |
| ChatGPT / Codex | Second reviewer | independent code review once work is done | non-confidential code only |
| Gemini | Media and breadth | image and video generation, deep research, very long documents | green; yellow without personal data |
| GitHub Copilot | Typing assistant | inline completion only – never a second agent on the same files | as the project |
| Local models (Ollama, ComfyUI, faster-whisper) | Private compute | search across both vaults, bulk processing, dictation, image and video for sensitive material | all classes |

Model choice follows three tiers: the cheapest model that does the job safely. Subagents run on fixed, smaller models for search and routine work; the large model plans and reviews.

## Data classification and access

| Class | Examples | Where it lives | Who may process it |
| --- | --- | --- | --- |
| 🔴 Red | confidential documents, finances, contracts | isolated vault, outside every working folder | local models; cloud orchestrator only after per-session approval |
| 🟡 Yellow | internal projects, home configuration, personal coaching data | working vault | orchestrator; second models without third-party names |
| 🟢 Green | public knowledge, templates, skills | working vault | all models |

Access to the confidential vault is controlled in layers: it lives outside every working folder, deny rules and a pre-tool hook block access by default, and it is opened only when I release it for one session. Rules like these can be bypassed by scripts, so they are not the only safeguard: confidential material is processed by local models by default, and the vault is never opened in an editor with AI completion. Training opt-outs are set for every cloud provider, and session transcripts are treated as confidential.

## Memory

Every area of my work has the same three registers – **decisions, tasks, log** – plus a knowledge base. Each note carries the same fields (`id`, `project`, `type`, `status`, `date`, `replaced_by`, `source`), so dashboards are built straight from the files.

- **Ranking:** active decisions beat older documents, which beat anything said in a chat.
- **Nothing is deleted:** notes are set to *done* or *replaced*, and replacements link to their successor.
- **Fresh reads:** analyses are always computed from memory, never from chat history.
- Office files and PDFs are imported locally (MarkItDown, Docling); the vaults are versioned with Git and synchronised without a cloud remote.

The method is documented in [project-memory](https://github.com/sinanc-builds/project-memory).

## How work gets done

<p align="center"><img src="docs/flow.svg" alt="Task flow from request to logged result" width="100%"></p>

Every recurring task has three parts:

1. **Playbook** – a skill or project instruction that describes the job.
2. **Toolbox** – all scripts, templates and outputs in one place, linked from the playbook so nothing is built twice.
3. **Acceptance list** – every skill ends with *"Done when …"*, and the result is checked against it before it comes back to me.

Errors are fixed in the playbook, not in the chat. A task asked for twice becomes a skill proposal; by the third time it is built. Before larger assignments the orchestrator answers four questions – what would a professional add, which raw material, which methods, and what proves the result is right – and then rewrites the brief.

**Custom commands:** `/deepen` · `/decide` · `/assumptions` · `/risks` · `/red-team` · `/root-cause` · `/fact-check` · `/project-check` · `/clean-up` · `/second-review` · `/interview` · `/realism`

## Security

- **No inbound port forwarding.** Remote access runs through a Tailscale mesh. The few public webhooks reach n8n through an outbound Cloudflare Tunnel, limited to those endpoints.
- **Key-only SSH** with a passphrase-protected key; no password logins.
- **Secrets never enter a repository:** credentials live only in local env files, `gitleaks` runs before every commit, GitHub push protection is on.
- **Third-party skills are vetted** before use: source read as text, scanned for prompt injection and data exfiltration, telemetry off, single skills adopted instead of whole collections, assessment recorded.
- **Agents have limits:** confirmation stays on for deleting, sending and paying, also when operated remotely.

## Operations

| What | When | Done when |
| --- | --- | --- |
| Restore test | monthly one file, twice a year a full vault, from both targets | data complete and readable |
| Backup alarm | daily, automatic | a failed backup reports itself via Telegram |
| Disk health and UPS alarms | continuous | alerts reach my phone; power-loss test passed with a clean shutdown |
| Updates | monthly, only after a successful backup | all services running afterwards |
| Secrets | every commit | gitleaks, `.env.example` only, push protection |
| Memory versioning | daily | automatic commit, conflict check weekly |

## Remote operation

- **"Claude" bot** – talks to the orchestrator on my workstation from my phone, restricted to my own account.
- **"Home" bot** – runs on the NAS around the clock for alerts and one-tap workflows.
- Two separate bots, because a bot token can only be polled by one system at a time.

## Decision log

| Decision | Why |
| --- | --- |
| One orchestrator, no second command centre | Two agents with full system access double the risk and split the source of truth. |
| Backup instead of RAID on the NAS | RAID protects uptime, not data. Encrypted 3-2-1 backups protect what matters. |
| A local model is admitted only after a test | It must answer at least 16 of 20 questions on my own German documents correctly, with the right source. |
| No new tool without a concrete workflow | Functionality beats complexity. Every tool has to earn its place. |
| Layered access control for confidential data | Permission rules are a hurdle, not a wall, so location, hooks, local processing and per-session release work together. |
| Fixed models per subagent | Without them, delegation silently runs on the most expensive model. |

## Domain modules

| Module | What it does |
| --- | --- |
| [Smart home](https://github.com/sinanc-builds/local-first-smart-home) | Local-first control with a 3D model of the house and live states; AI assists, automations stay local |
| [Fitness coach](https://github.com/sinanc-builds/masters-cut) | Offline-first training and nutrition planner |
| Video pipeline | Raw footage → transcript → cut → graphics → finished clip, fully local |
| Media and TV | Self-hosted media server and a multi-platform TV app |

## Stack

`Unraid` · `Docker` · `n8n` · `Ollama` · `ComfyUI` · `faster-whisper` · `Obsidian` · `Git` · `Syncthing` · `Kopia` · `Tailscale` · `Cloudflare Tunnel` · `Telegram` · `Home Assistant` · `TypeScript` · `Python`

---

*Private project, built in my own time. Specific addresses, hostnames and credentials are intentionally left out.*
