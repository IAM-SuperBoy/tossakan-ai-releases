<div align="center">
  <img src="assets/logo.png" alt="Tossakan logo" width="200" height="200" />

  <h1>Tossakan AI — Releases</h1>

  <p><strong>Same idea. Same room. Same tool.</strong></p>
  <p><strong>The world's most advanced AI harness.</strong></p>

  <p>
    <a href="https://github.com/IAM-SuperBoy/tossakan-ai-releases/releases/tag/v2.19.0"><img alt="Version" src="assets/badge-version.svg" /></a>
    <img alt="Platform" src="assets/badge-platform.svg" />
    <img alt="Release" src="assets/badge-release.svg" />
    <img alt="License" src="assets/badge-license.svg" />
    <img alt="Author" src="assets/badge-author.svg" />
  </p>
  <p><strong>Latest Release:</strong> <a href="https://github.com/IAM-SuperBoy/tossakan-ai-releases/releases/tag/v2.19.0">v2.19.0</a> ({{RELEASE_DATE}}) &middot; <a href="https://github.com/IAM-SuperBoy/tossakan-ai-releases/releases">All Releases</a></p>
  <p>Created by <strong>Nattawut Ngampatipatpong</strong> (<a href="https://github.com/IAM-SuperBoy">IAM-SuperBoy</a>) &middot; <a href="https://iam-superboy.github.io/tossakan-ai-releases/">Project Website</a></p>
</div>

> **This release is `single_user`.** The public download is a full solo agent harness (web UI,
> plans, tasks, tools, A2A owner controls). It does **not** include multi-account SSO or inviting
> separate teammates. Team / `multi_users` is a separate licensed mode — see
> [What is Tossakan?](#what-is-tossakan).

**Quick Navigation:** [Why Tossakan?](#why-tossakan) · [Install](#install) · [Run in Browser](#run) · [Project → Channel → Idea](#project--channel--idea) · [Web Interface](#web-interface) · [Living Artifacts](#living-artifacts-decks-docs-sheets--dashboards) · [Enterprise Connectors](#enterprise-connectors) · [Process & Debug](#process-monitor--multi-stack-debugger-process) · [Automation & Flow](#advanced-execution-automation--resilience) · [Useful Commands](#useful-commands) · [Support](#support)

<p align="center">
  <a href="assets/full-workspace-chat.png"><img src="assets/full-workspace-chat.png" alt="Tossakan AI multi-pane web workspace" width="900" /></a>
</p>

<p align="center">
  <a href="assets/tossakan-walkthrough.gif"><img src="assets/tossakan-walkthrough.gif" alt="Interactive walkthrough: Process Picker, Breakpoints, Telemetry, Research Feed & A2A (Light & Dark)" width="900" /></a>
</p>

---

## Why Tossakan?

**An AI workforce that works while you work on something else.**

### Core Features

- 🤖 **Parallel agents & A2A** — run a main conversation, specialist sub-agents, and background
  task agents in one workspace. Any idea can also be exposed as an A2A agent that other agents call.
- 🌲 **Conflict-free task orchestration** — declare dependencies once, run independent tasks in
  parallel inside isolated Git worktrees, and cleanly 3-way merge finished work back.
- 💾 **Durable memory & crash recovery** — every message, file change, and decision is persisted
  and searchable forever; `--resume` picks up in-flight tasks right where they left off.
- 💰 **Per-level cost & model control** — track spend at idea, channel, project, task, and agent
  level, and swap between Claude, Gemini, GPT, Bedrock, Ollama, and more with zero rewrites.
- ⚡ **Web-first multi-pane workspace** — Chat, FileView, Terminal, Browser, Plan, Task, SubAgent,
  and Process & Debug side-by-side (plus a maintained terminal UI).
- 🛡️ **Granular safety modes** — switch between `/readonly`, `/nonet` (air-gapped), and `/god`
  (autonomous overnight) per session.

### Optional & Power-User Features

- 🐞 **Process Monitor & Multi-Stack Debugger (`/process`)** — discover, monitor, and debug running
  processes and devices across C/C++, Rust, Swift/Xcode, Go, Python, Node.js, Java, and Android
  using platform-native debuggers (`lldb-dap`, `gdb`, `jdb`, CDP, `dlv`, `debugpy`) with shared
  User/Tossakan breakpoints, live telemetry, and ANSI-colored logs.
- 🎨 **Living Artifacts** — create, edit, and export interactive Slide Decks, rich Documents,
  formula-driven Spreadsheets, and KPI Dashboards with bidirectional Office (Word, Excel,
  PowerPoint) and CSV import/export.
- 🔌 **Enterprise Connectors** — integrate with GitHub, GitLab, Jira, Linear, Postgres, Snowflake,
  Datadog, Slack, and custom REST/GraphQL APIs with environment-aware scoping (`dev`/`staging`/`prod`).
- ⚡ **Declarative Flow DAGs** — run multi-agent workflows from `.toml` files with the standalone
  `flow` CLI, or export interactive task plans directly into CI/CD pipelines.
- ⏰ **Automated schedules & cron** — configure one-shot timers or recurring cron triggers (`/schedule`)
  for unattended digests, health audits, and maintenance pipelines.
- 🎙️ **Offline native voice dictation** — hands-free, zero-latency speech recognition on macOS
  (`SFSpeechRecognizer`) and Windows (`System.Speech`), completely offline.
- 💬 **Instant asides (`/btw`)** — ask quick side questions mid-task without pausing execution or
  polluting the main context.
- 🧠 **Isolated task memory & full audit trail** — every task gets its own context (never bloats
  main chat), with timestamped decision trails and team-ready shared workspaces.

> **TL;DR:** Agents that run in parallel, remember everything, show you exactly what they cost,
> and never lose your work — even across a crash.

---

## Architecture: Headless Harness, Live Collaboration

Tossakan runs as a **headless agent harness** that stays alive independently of any
open window. One or more people can **attach to the same running session from their web browser**
at any time — closing a tab or disconnecting never stops the work.

```text
  Web Browser (User A) ──┐
  Web Browser (User B) ──┼──►  Headless Agent Harness  ──►  Parallel Agents & Tasks
  Web Browser (User C) ──┘     (persistent rooms, state,     (isolated Git worktrees,
                                logs & live streaming)        tools, terminal, browser)
```

- **Always-on execution:** long-running tasks, plans, and background agents continue even when
  every browser disconnects.
- **Reattach anytime:** open a browser from any device and pick up the exact live stream, file
  changes, and conversation history.
- **True human + agent collaboration:** people and AI agents share the same room (`Project →
  Channel → Idea`), see the same state, and steer work together in real time.
- **Controlled environment & fixed permissions:** deploy the headless harness inside a locked-down
  host or container with an explicit, fixed set of permissions (scoped directories, allowed tools,
  `/readonly` / `/nonet` safety modes, egress rules, and a full audit trail) — so teams collaborate
  safely without handing agents unrestricted access.
- **Share powerful compute across the team:** run the headless harness on one powerful workstation
  or server while developers connect from any lightweight laptop using only a web browser — no need
  to duplicate heavy local toolchains, GPUs, or build environments on every machine.

> *Note: This public release is `single_user`. Team / `multi_users` accounts with separate logins
> are available in the licensed edition.*

---

## Install

### macOS / Linux

**Option A — GitHub CLI:**
```bash
gh release download latest --repo IAM-SuperBoy/tossakan-ai-releases -p 'install.sh' --output - | sh -s -- gh
```

**Option B — curl:**
```bash
curl -fsSL https://github.com/IAM-SuperBoy/tossakan-ai-releases/releases/latest/download/install.sh | sh
```

### Windows PowerShell

**Option A — GitHub CLI:**
```powershell
gh release download latest --repo IAM-SuperBoy/tossakan-ai-releases -p 'install.ps1' --output install.ps1; .\install.ps1 -Tool gh
```

**Option B — irm:**
```powershell
irm https://github.com/IAM-SuperBoy/tossakan-ai-releases/releases/latest/download/install.ps1 | iex
```

<details>
<summary><strong>Verify downloads (SHA-256)</strong></summary>

Every release includes `SHA256SUMS.txt` so you can verify downloaded archives and binaries before running them:

**macOS / Linux:**
```bash
curl -fsSL https://github.com/IAM-SuperBoy/tossakan-ai-releases/releases/latest/download/SHA256SUMS.txt -o SHA256SUMS.txt
# Verify downloaded file(s) present in the current directory:
sha256sum -c --ignore-missing SHA256SUMS.txt   # Linux
shasum -a 256 -c SHA256SUMS.txt                 # macOS
```

**Windows PowerShell:**
```powershell
Get-FileHash .\tossakan-windows-x86_64.exe -Algorithm SHA256
# Compare with the matching entry in SHA256SUMS.txt
```

</details>

## Run

Once installed, start the whole stack (agent + web UI + browser-worker) with a single
command — the lifecycle script installed alongside the binaries:

### macOS / Linux

```bash
~/.local/share/tossakan-releases/tossakan.sh start
```

By default `start` blocks your terminal (Ctrl+C to stop) — pass `-d`/`--daemon` to run it in
the background and get your terminal back immediately:

```bash
~/.local/share/tossakan-releases/tossakan.sh start -d
```

**To connect to the headless Tossakan harness, open any regular web browser** (Chrome, Edge, Safari, Firefox, Arc, etc.) and navigate to the URL printed on start (for example `http://localhost:3000`):

```text
Web UI listening on http://localhost:3000
→ Open http://localhost:3000/projects/<project>/channels/main
```

Once opened in your browser, you can switch Projects, Channels, and Ideas from the left sidebar, chat with the agent in the center pane, and open Files, Editor, Terminal, Browser, or Artifacts side-by-side.

Manage the running stack with:

```bash
~/.local/share/tossakan-releases/tossakan.sh status    # check what's running
~/.local/share/tossakan-releases/tossakan.sh stop      # stop everything
~/.local/share/tossakan-releases/tossakan.sh resume    # stop then start (blocks; add -d to not block)
```

### Windows PowerShell

```powershell
& "$env:USERPROFILE\.local\share\tossakan-releases\tossakan.ps1" start
```

By default `start` blocks your console (Ctrl+C to stop) — pass `-Daemon` (or `-d`) to run it
in the background and get your console back immediately:

```powershell
& "$env:USERPROFILE\.local\share\tossakan-releases\tossakan.ps1" start -Daemon
```

```powershell
& "$env:USERPROFILE\.local\share\tossakan-releases\tossakan.ps1" status
& "$env:USERPROFILE\.local\share\tossakan-releases\tossakan.ps1" stop
& "$env:USERPROFILE\.local\share\tossakan-releases\tossakan.ps1" resume
```

> **Note:** the web UI (Next.js + browser-worker) requires Node.js on your machine. If you
> installed mux only (option 1 during install), there is no web stack to run — use the
> terminal binary directly instead.

## Update

To update to the latest release, run `update` using the lifecycle script already on disk:

### macOS / Linux

```bash
~/.local/share/tossakan-releases/tossakan.sh update
```

Pass `-y`/`--yes` to skip the confirmation prompt. `tossakan.sh update` remembers whether you
originally installed with `curl` or `gh` and downloads from the matching release repository. You
can override that choice if needed (e.g. `tossakan.sh update gh`).

### Windows PowerShell

```powershell
& "$env:USERPROFILE\.local\share\tossakan-releases\tossakan.ps1" update
```

Alternatively, re-run the original [install](#install) command to update.

## Uninstall

`tossakan.sh` (or `tossakan.ps1` on Windows) is already on disk under
`~/.local/share/tossakan-releases/` — no download needed:

```bash
~/.local/share/tossakan-releases/tossakan.sh uninstall
```

```powershell
& "$env:USERPROFILE\.local\share\tossakan-releases\tossakan.ps1" uninstall
```

Both stop the running stack first, then remove the release install and the PATH/completion
entries the installer added. Pass `-y`/`-Yes` to skip the confirmation prompt (e.g. in CI).

### If `tossakan.sh`/`tossakan.ps1` is missing or damaged

Fall back to downloading the standalone uninstaller:

### macOS / Linux

**Option A — GitHub CLI:**
```bash
gh release download latest --repo IAM-SuperBoy/tossakan-ai-releases -p 'uninstall.sh' --output - | sh
```

**Option B — curl:**
```bash
curl -fsSL https://github.com/IAM-SuperBoy/tossakan-ai-releases/releases/latest/download/uninstall.sh | sh
```

### Windows PowerShell

**Option A — GitHub CLI:**
```powershell
gh release download latest --repo IAM-SuperBoy/tossakan-ai-releases -p 'uninstall.ps1' --output uninstall.ps1; .\uninstall.ps1
```

**Option B — irm:**
```powershell
irm https://github.com/IAM-SuperBoy/tossakan-ai-releases/releases/latest/download/uninstall.ps1 | iex
```

## Supported platforms

| OS | Architecture |
|---|---|
| macOS | Apple Silicon (arm64), Intel (x86_64) |
| Linux | x86_64, arm64 |
| Windows | x86_64, arm64 |

---

## What is Tossakan?

Tossakan is a character in the **Ramayana** and the **Ramakien** epic. He has **ten faces**, and
each face can think and act independently, with its own personality and characteristics. We use
this as an analogy for an **Agent Harness** in the AI world: each “face” is an independent agent
with a specific role or capability, while **Tossakan as a whole** coordinates them as a single
system.

In product terms, Tossakan is that harness: many specialized agents and views, one coordinated
system. Today it shines on software work — plans, tasks, tools, memory, and a web workspace
([Chat, FileView, Terminal, Browser, Plan, Task, SubAgent](#web-interface)) against a real
project. The same model is not limited to codebases; over time it can grow into a broader
personal assistant as well — different “faces” for different jobs, still one Tossakan.

### Public download (`single_user`)

The **public download** is **`single_user` only**: one person on their machine, or a private
server install still under a single-user license. You get the full agent capabilities — models,
tools, ideas, A2A owner controls, code graph — **without** multi-account SSO or inviting separate
teammates.

### Team mode (`multi_users`) — licensed separately

**Team / `multi_users`** is **not** what this download installs. It is licensed separately and
turns the same product into a **shared team resource**: a central service holds credentials and
project context; engineers, PMs, and other stakeholders open the **same** web app, see the
**same** conversation and work in progress, and steer from one browser tab without needing to
read the code. Sections below mark team-only behavior with *(multi_users/team only)*.

> 🚧 **Actively in development.** Team mode is where we're focusing real energy right now — the
> goal is to turn Tossakan into the everyday, shared coding assistant a whole engineering org
> relies on, not just a solo tool. We're looking for **developers** who want to help build it and
> **investors** who want to back it. If that's you, reach out — we'd love to collaborate and get
> this into daily use for real teams doing real work.

> **Scope at a glance**
>
> | | **Public download (`single_user`)** | **Team (`multi_users`)** |
> |---|---|---|
> | Who uses it | You | You + invited teammates (SSO) |
> | What you get | Full agent harness + web UI | Same harness + shared rooms + per-person audit/cost |
> | Biggest upside | Powerful solo coding agent in the browser | One shared source of truth for the whole team |
> | In this release? | **Yes — this download** | **No — separate license** |

## How a request flows

The **agent loop is the same** in single-user and team mode. What changes is *who is watching*.

### Always (single-user and team)

1. You send a request from the **web UI** (or terminal client) on a **channel** / **idea**.
2. The agent service picks it up and runs the turn.
3. Complex work becomes a **plan** of steps with explicit dependencies.
4. Independent steps (or long research) can run as **isolated tasks / sub-agents** so they never
   block or crowd the main conversation.
5. The AI uses real tools — files, tickets, git, messages, browsing — against your chosen models.
6. Output lands back on that idea and becomes part of the **durable record**.

### Additionally in team mode *(multi_users only — not this download)*

- Everyone invited to the **channel** sees the same live conversation and plan/task progress.
- Stakeholders can follow decisions from **Chat / Plan / Task** without a separate hand-off.
- Org admins can attribute usage and cost per signed-in person (SSO).

## Project → Channel → Idea

Work is organized in three nested levels:

```
Project                    ← the overall codebase/workspace
└── Channel                ← a room (e.g. #general, #payments)
    └── Idea               ← a focused side-thread inside a channel
```

- A **Project** is the outermost scope — everything below belongs to one project.
- A **Channel** is a room within a project. In **`single_user`** it is your working room; in
  **`multi_users` / team** everyone invited to it sees the same live conversation and work in
  progress.
- An **Idea** is a focused side-thread *inside* a channel — branch off exploratory work
  (e.g. "try approach B") without derailing the channel's main conversation. Ideas are also the
  unit you can expose as A2A agents.

Create or switch ideas from the client (see [Useful commands](#useful-commands)). Shared memory
follows the same hierarchy, narrowest to broadest: idea → channel → project → global.

<p align="center">
  <a href="assets/project-channel-idea.png"><img src="assets/project-channel-idea.png" alt="Project, Channel, and Idea switcher" width="760" /></a>
</p>

## Agent-to-Agent (A2A)

Any idea can optionally become a standalone agent — a thing anyone can call, not just you. The
owner sets visibility to **public** and anyone/any agent that can reach it may discover and call
it; set to **private** (the default) and only the owner can. Owner also controls the published
goal, which skills are allowed, and concurrency — closed by default until opted in. It's one
feature among many; see [Useful commands](#useful-commands) for how to open its settings from
the client.

<p align="center">
  <a href="assets/a2a-conversations.png"><img src="assets/a2a-conversations.png" alt="A2A Conversations panel (Light & Dark themes)" width="840" /></a>
</p>

## Where to run it

Hosting is separate from license mode. You can run **`single_user`** on your laptop **or** on a
private server. Inviting teammates still requires a **`multi_users` / team** license — a server
alone does not unlock SSO or invites on the public download.

| | **Local** (your machine) | **Server** (deployed centrally) |
|---|---|---|
| Feels like | A regular coding agent on your desk | Same agent, reachable from other devices |
| Who sees the conversation (`single_user`) | Only you | Only you (still one license identity) |
| Who sees the conversation (`multi_users`) | N/A for typical solo laptop use | You + people you invite into the channel (SSO) |
| Access | Web browser on this machine | Web browser from anywhere that can reach the host |
| Process keeps running after you leave | Only while this machine stays on | Yes — the host keeps the process and durable record |
| Best for | Solo try-out and day-to-day personal workflow | Always-on agent; team collaboration when licensed |

**Local** is the fastest way to try Tossakan like any other coding agent. **Server** keeps the
process (and [durable record](#durable-record)) running when your laptop sleeps. Shared rooms and
invites are a **team-license** capability — see [What is Tossakan?](#what-is-tossakan).

## Web interface

You connect to the headless Tossakan harness from **any regular web browser** — after
`start`, open the URL printed in the terminal in Chrome, Edge, Safari, Firefox, or Arc to
communicate with Tossakan according to your permissions on each **channel or idea**
(no separate desktop app is required).

In **`single_user`**, that browser session is yours alone. In **`multi_users` / team**, everyone
invited to the channel sees the same idea, channel, and agent session.

<p align="center">
  <a href="assets/full-workspace-chat.png"><img src="assets/full-workspace-chat.png" alt="Full Tossakan workspace showing Projects, Channels, Ideas, Tasks, Chat in the middle, and Editor" width="900" /></a>
</p>

### Why web-first

Tossakan also ships a terminal UI (TUI), and we keep it fully up-to-date — but **this release
focuses on the web interface**, and that's a deliberate choice, not a gap:

- 🖼️ **Richer, multi-pane UX** — Chat, FileView, Terminal, Browser, Plan, Task, and SubAgent
  views side-by-side in one workspace. A terminal can't lay out that much structured, visual
  information at once without becoming cramped.
- 🖱️ **Direct manipulation** — click, drag, resize panes, scroll rich diffs, preview files and
  embedded browser pages in place. The web UI supports interactions a text terminal fundamentally
  can't (inline images, rendered markdown, live file trees, an actual embedded browser).
- 👥 **Built for sharing** — in team mode, multiple people opening the *same* live session only
  makes sense with a shareable browser URL; a terminal session isn't something you hand a
  teammate.
- 🚀 **Faster iteration on quality** — investing one high-fidelity surface lets the team polish UX
  details (loading states, live status, inline previews) much faster than maintaining equivalent
  polish across two very different UI toolkits.

**The TUI isn't abandoned** — it's maintained and functional for anyone who prefers the terminal
or is on a mux-only install — but it intentionally has a **more limited UX** than the web client,
and is not bundled with this release. If you want the terminal client, see the note under
[Run](#run).

The web UI is a multi-pane workspace. Core views:

| View | What it is for |
|---|---|
| **Chat** | Live conversation with the agent — messages, tool activity, and replies in one thread. |
| **FileView** | Browse and open project files in the browser without leaving the session. |
| **Terminal** | In-browser terminal attached to the workspace — run commands beside the agent. |
| **Browser** | Embedded browser the agent (and you) can drive — open pages and verify UI changes in place. |
| **Process & Debug** | Discover, monitor, and debug running apps & devices (`/process`) with platform-native debuggers, live telemetry, ANSI logs, and shared User/Tossakan breakpoints. |
| **Artifacts** | Multi-format visual workspace for Slide Decks, Documents, Spreadsheets, and Dashboards with Office (Word, Excel, PowerPoint) and CSV import/export, live sidecar chat, and precision block targeting. |
| **Connectors** | Manage enterprise service integrations across Git, SDLC, Databases, Monitoring, Security, Knowledge, and custom APIs with environment scoping. |
| **Plan** | Structured plan for the current idea — ordered steps, dependencies, status, and progress. |
| **Task** | Individual tasks on that plan — running, waiting, done, or blocked. |
| **SubAgent** | Delegated sub-agents in isolation — their own transcript and status, without crowding main chat. |

Arrange and switch these views in the workspace so coding, browsing, planning, and chat stay
together. Follow along on **Chat** / **Plan** / **Task**, or pin **FileView**, **Terminal**, and
**Browser** next to the same conversation.

### Planning & Isolated Task Execution

Ask the agent to plan a multi-step change and it builds a dependency-ordered **Plan** and **Task** DAG in the **Tasks** panel, running isolated tasks in parallel or in dedicated Git worktrees:

<p align="center">
  <a href="assets/planning-workflow.png"><img src="assets/planning-workflow.png" alt="Planning workflow with TaskWrite DAG and Tasks panel" width="900" /></a>
</p>

Drill into any task or sub-agent to inspect its live transcript and status without cluttering the main chat, or use the integrated **Editor**, **Terminal**, and **Browser** panes side-by-side:

<p align="center">
  <a href="assets/tasks-subagents.png"><img src="assets/tasks-subagents.png" alt="Isolated task detail and live transcript" width="760" /></a>
</p>

<p align="center">
  <a href="assets/subagents-panel.png"><img src="assets/subagents-panel.png" alt="Sub-agent board with live streams, reports, and token costs" width="900" /></a>
</p>

<p align="center">
  <a href="assets/fileview-multirepo.png"><img src="assets/fileview-multirepo.png" alt="Multi-repo FileView and editor tabs with per-repo Git branches and status badges" width="840" /></a>
</p>

<p align="center">
  <a href="assets/editor-panel.png"><img src="assets/editor-panel.png" alt="Integrated code editor panel" width="760" /></a>
</p>

<p align="center">
  <a href="assets/terminal-panel.png"><img src="assets/terminal-panel.png" alt="In-browser terminal panel" width="760" /></a>
</p>

<p align="center">
  <a href="assets/browser-panel.png"><img src="assets/browser-panel.png" alt="Embedded browser panel" width="760" /></a>
</p>

> **Install note:** the full web stack (chat UI + browser-worker) needs Node.js. If you installed
> mux only, use the terminal client instead — see the note under [Run](#run).

### `single_user` capabilities (this release)

This public download runs under a **`single_user`** license. Any SSO/login configuration is
cleared: there is no sign-in screen, no Google/GitHub/Okta button, and no separate team-member
accounts. Sign-in only gates *who* can connect — not what the agent can do.

Everything in [Core building blocks](#core-building-blocks) that is **not** marked
*(multi_users/team only)* works here: channels & ideas, A2A idea-agents, sub-agents, plans &
tasks, models, tools, playbooks, shared memory, historical record, multi-language support, and
the code graph. Usage stats are recorded and attributed to the single implicit user.

**Not available on the public `single_user` download:**

| | |
|---|---|
| 🔐 **SSO login (Google/GitHub/Okta)** | Disabled — `[auth]` is cleared regardless of config file contents. |
| 👥 **Multiple separate accounts** | No distinct signed-in identities under a `single_user` license. |
| 🧑‍💼 **Per-person usage/cost breakdown** | Everything rolls up to the one local user. |
| 📨 **Invite teammates** (`/invite`) | Needs separate identities — team license only. |

You get the full AI-agent toolset with minimal setup. Multi-account sign-in and invites are what
**`multi_users` / team** (separate license) adds — not something a server host alone unlocks on
this download.

### Team capabilities (`multi_users` / team only)

> **Not in the public download.** The following applies only with a `multi_users` / team license.

With team mode, each user gets their **own channel** by default — a personal space to work in.
When more than one person needs the same thread, **invite them into that channel**: same
conversation, plan, and results for everyone on the guest list. A personal channel and a team
channel are the same concept with a different roster — there is no separate "shared mode" switch.

SSO is what creates those separate signed-in identities in the first place. A `single_user`
install has no second identity to invite — see
[`single_user` capabilities](#single_user-capabilities-this-release) above.

> **Coming soon:** fine-grained **permissions** for who can do what inside a shared channel —
> on the roadmap, not yet available.

### Running multiple agent processes (optional, any license mode)

By default, a single agent process keeps every live event (chat messages, `ask_user` prompts,
pane operations, etc.) in an in-process broadcast — fine for one process serving all connected
clients. If you need to run **more than one agent process** behind the same deployment (e.g.
horizontal scale-out, or a load-balanced multi-instance setup), enable the optional **NATS bus
engine** so live events fan out correctly across every process:

```toml
[bus]
engine = "nats"
servers = ["nats://127.0.0.1:4222"]
```

This requires running your own `nats-server` (or NATS cluster) and a build of the agent with the
`nats` Cargo feature enabled. A few important clarifications:

- **This is independent of `single_user` vs. `multi_users` licensing.** It is a deployment-topology
  setting, not a licensed feature — either license mode can run with one process (default,
  in-process bus) or several processes (NATS bus).
- **Agents do not become stateless.** The durable conversation record (`message_log` in the
  database) remains the single source of truth regardless of bus engine — NATS only relays
  *ephemeral* live UI events (so an `ask_user` answered on one process resolves correctly on the
  process that asked it, for example). Nothing about conversation history, plans, or tasks moves
  into NATS; it is not a data store.
- **Opt-in, not automatic.** Selecting `multi_users` / team licensing does **not** switch the bus
  engine to NATS by itself — you choose it explicitly in config when your deployment actually
  needs multiple agent processes.

See the [configuration reference](../rust/crates/agent/docs/config-reference.md#bus--2-keys) for
full `[bus]` setup steps, including installing and starting `nats-server`.

### Why the durable record matters (all license modes)

These benefits come from the app keeping a persistent record on the machine that hosts the
process. They apply on **`single_user`** and **`multi_users` / team** alike — they are not
exclusive to "server mode":

| Benefit | What it means in practice |
|---|---|
| 🔌 **Disconnect anytime, work keeps going** | Close the laptop or lose the connection mid-task — the agent keeps running on the host. Reconnect later (same client or another) and the finished result is waiting. |
| 🔁 **Restarts don't lose your place** | If the agent process stops and comes back, in-flight plans and tasks are picked up again — no need to re-explain where you left off. |
| 🧑‍🤝‍🧑 **One shared source of truth** *(multi_users/team only)* | Every teammate reconnecting sees the same conversation and results. Not applicable to `single_user` (no second person to share with). |
| 🕵️ **Nothing is lost to a cleared screen** | Clearing the client view only trims the *display* — the durable record stays intact. |
| 📈 **A growing, searchable history** | The record lives with the process, not one browser tab, so history accumulates instead of resetting when someone closes the app. |

Local vs server only changes *where* that process lives: a local install runs while your machine
is on; a server install keeps the same durability independent of any one laptop — see
[Where to run it](#where-to-run-it).

## Core building blocks

### Collaboration

| | |
|---|---|
| 🧵 **Channels & Ideas** | A channel is a room; an idea is a focused side-thread inside it — branch exploratory work without losing the main conversation. See [Project → Channel → Idea](#project--channel--idea). |
| 🤝 **Agent-to-Agent (A2A)** | Any idea can optionally become its own callable agent, on owner-controlled terms. See [Agent-to-Agent (A2A)](#agent-to-agent-a2a). |
| 🧩 **Sub-agents & delegation** | Delegate work to a sub-agent that runs separately — long research or a large task never blocks or crowds the main conversation. |
| 🗂️ **Trackable plans & tasks** | Work is a plan of tracked tasks with explicit dependencies (todo → in progress → done) — independent tasks run in parallel; dependents wait. |
| 🤖 **Choice of AI models** | Anthropic (Claude) · OpenAI (GPT) · Google (Gemini) · Amazon Bedrock (incl. Bedrock Mantle) · Microsoft Azure OpenAI · Nvidia OpenAI · DeepSeek · Meta (Muse Spark) · GitHub Copilot · self-hosted/local (Ollama). |
| 🧰 **Skills & MCP tool servers** | Extend the agent with installed skills/playbooks (`/skill`) and external MCP (Model Context Protocol) tool servers (`/mcp`) — add, enable, or disable them per project or channel. |
| 🛠️ **Real tools, not just chat** | The AI edits files, tracks tickets, checks in code, sends messages, and browses the web — not just suggestions. |
| 📖 **Reusable playbooks** | Named, repeatable playbooks for recurring work (planning, reviewing, looking things up). |
| 🧠 **Shared memory** | Facts at four nested levels (idea → channel → project → global); narrowest match wins. |
| 🌲 **Worktree isolation** | Run parallel tasks in isolated Git worktrees snapshotted from your dirty working tree with clean 3-way merge on completion. |
| ⏰ **Schedules & cron** | One-shot timers and recurring cron triggers (`/schedule`) for unattended background tasks and digests. |
| ⚡ **Declarative Flow DAGs** | Export plans (`tasks_to_flow`) and run standalone DAG pipelines from `.toml` files with the `flow` CLI. |
| 🎙️ **Native offline voice** | Hands-free speech recognition in macOS and Windows chat input powered by local OS engines. |
| 🎨 **Living Artifacts** | Interactive canvases for Slide Decks, Documents, Spreadsheets, and Dashboards with Office (Word, Excel, PowerPoint) and CSV import/export, live sidecar chat, and precision block targeting. See [Living Artifacts](#living-artifacts-decks-docs-sheets--dashboards). |
| 🔌 **Enterprise Connectors** | Connect agents securely to GitHub, GitLab, Jira, Linear, Postgres, Snowflake, Datadog, Slack, and custom APIs with environment scoping. See [Enterprise Connectors](#enterprise-connectors). |
| 🕓 **Full historical record** | Every message, decision, and AI action is a persistent, searchable record — not a disappearing chat. |
| 🌍 **Multi-language support** | Works in the language you write in; response language follows the active LLM/model. |
| 🔐 **Google/GitHub/Okta SSO** *(multi_users/team only)* | Sign in with Google, GitHub, or Okta — no separate team credentials. **Not on the public `single_user` download** (no SSO screen on this release). |

### Insight & tooling

| | |
|---|---|
| 📊 **Usage stats** | Built-in stats on activity and AI usage at **idea** (`/stat`) and **channel** (`/channel stat`) scope — zoom from one idea out to the whole channel. |
| 💰 **Per-person cost allocation** *(multi_users/team only)* | Cost is broken down and attributed to each individual, not just a single team-wide total. |
| 🛡️ **Safety modes** | Granular execution permissions (`/readonly`, `/nonet`, `/god`) tailored for careful review vs. unattended overnight execution. |
| 💬 **Non-interrupting asides** | Ask quick side questions with `/btw` while agents run mid-task without queueing or context pollution. |
| 🗺️ **Built-in code graph** | Indexes the codebase for structural lookups, and keeps the index updated as the code changes — no separate indexing step to remember. |

## Who sees what

| Role | What they see |
|---|---|
| **You (`single_user`)** | Your channels, ideas, plans, tasks, and AI output on this install. |
| **Everyone in the channel** *(multi_users/team)* | The same live conversation, plan/task progress, and AI output — regardless of how they connect. |
| **Idea owner (A2A)** | Controls whether that idea is an agent: enable/disable A2A, private vs public, goal, exposed skills, concurrency. Callers only get what the owner allow-lists. |
| **Remote A2A callers** | Only ideas the owner enabled (and, if public, exposed). They see the Agent Card and may invoke listed skills — nothing more. Private ideas require the authenticated owner. |
| **Org admin** *(multi_users/team)* | Usage logs and conversation history across the org, including per-person stats and cost. |
| **Sub-agents** | Isolated from the main conversation — detailed work stays off the main thread; the result comes back. |
| **The AI** | The project context and credentials configured for this install — one shared setup, not a siloed copy per person. |

## Durable record

Every message, decision, and AI action is kept as a persistent record per channel — not an
ephemeral chat session. See [Why the durable record matters](#why-the-durable-record-matters-all-license-modes)
for disconnect/resume behavior. Planned ahead: semantic search over past discussion, and a full
audit trail of AI actions.

---

## Living Artifacts (Decks, Docs, Sheets & Dashboards)

Living Artifacts bridge conversational AI with tangible visual deliverables. Instead of ephemeral
chat messages or loose files, `tossakan` provides an integrated multi-modality canvas workspace
where you and AI agents collaborate directly on rich documents, presentations, workbooks, and
dashboards in real time.

### Four Visual Modalities

| Modality | Key Capabilities | Formats & Integrations |
|---|---|---|
| 📽️ **Slide Decks (`deck`)** | Dynamic presentation canvas with pan & zoom, auto slide generation from ideas, corporate design templates (*Pitch*, *Minimal*, *Corporate*, *Neon*, *Slate*), slide reordering, presentation mode, and speaker notes. | Export to **PowerPoint (`.pptx`)** and **PDF (`.pdf`)** with preserved typography and layouts. |
| 📄 **Living Documents (`doc`)** | Rich structured documentation canvas with multi-tab chapters, headings, blockquotes, code fences, and page breaks. Supports block-level AI directives (`/explain`, `/summarize`, `/rewrite`) for in-place text synthesis. | Bidirectional import & export for **Microsoft Word (`.docx`, `.doc`)**, **Markdown (`.md`, `.txt`)**, and standalone styled **HTML (`.html`)**. |
| 📊 **Formula Spreadsheets (`sheet`)** | Virtualized workbook grid with multi-sheet tabs, live syntax-highlighted formula bar, built-in formula engine (`SUM`, `AVERAGE`, `COUNT`, `MIN`, `MAX`, `IF`, etc.), row & column freeze panes (`ตรึงแนว`), cell borders, and color fills with opacity control. | Bidirectional import & export for **CSV (`.csv`)** and **Microsoft Excel (`.xls`, `.xlsx`)**. |
| 📈 **KPI Dashboards (`dashboard`)** | Real-time operational and engineering metric dashboards. Customizable grid of KPI cards, trend graphs, auto-refresh polling intervals, and quick-jump time range selectors (*Last 24h*, *Last 7d*, *Last 30d*, custom date range). | Live in-browser telemetry monitoring. |

### Collaboration & AI Features

- 👥 **Real-time Presences** — See live cursor positions and active presence badges for teammates and autonomous agents co-editing the canvas simultaneously.
- 💬 **Dedicated Sidecar Chat** — Every artifact features an integrated, collapsible sidecar chat thread. Discuss, critique, and direct edits specifically for that artifact without polluting the main idea chat.
- 🎯 **Precision Block Targeting** — Click any specific slide, section heading, table cell, or metric widget to prompt the AI for targeted edits. The agent rewrites only the selected element while keeping surrounding content untouched.
- 🎨 **Dynamic Theme Engine** — Seamlessly adapts to light and dark modes with harmonized contrast palettes, custom accents, and typography.
- ⏪ **Version Checkpoints & History** — Snapshots are preserved across turns, allowing one-click visual rollbacks and branching of artifact states.
- 🚀 **Hierarchy Scoping & Promotion** — Artifacts live at the idea scope by default and can be promoted (`/artifact promote`) to channel-wide or project-wide visibility for organization-wide reuse.

<p align="center">
  <a href="assets/artifact-panel.png"><img src="assets/artifact-panel.png" alt="Living Artifacts workspace showing Deck, Doc, Sheet, and Dashboard modalities" width="900" /></a>
</p>

<p align="center">
  <a href="assets/artifact-doc.png"><img src="assets/artifact-doc.png" alt="Living Document (Doc) with multi-tab chapters, formatting bar, and AI directives" width="900" /></a>
</p>

<p align="center">
  <a href="assets/artifact-sheet.png"><img src="assets/artifact-sheet.png" alt="Formula Spreadsheet (Sheet) with live SUM/percent formulas, freeze panes, and multi-sheet tabs" width="900" /></a>
</p>

<p align="center">
  <a href="assets/artifact-dashboard.png"><img src="assets/artifact-dashboard.png" alt="Live telemetry Dashboard artifact bound to Prometheus and Postgres widgets" width="900" /></a>
</p>

---

## Enterprise Connectors

Enterprise Connectors bridge `tossakan` agents securely into your engineering toolchain, cloud
infrastructure, databases, and collaboration platforms. Agents can inspect tickets, create pull requests,
query metrics, inspect database schemas, and trigger builds under strict permission guardrails.

### Preset Categories (Out of the Box)

| Category | Supported Integrations | Agent Operations |
|---|---|---|
| 🐙 **Git & Code Hosting** | GitHub, GitLab, Bitbucket | Repository search, code cloning, branch creation, pull request generation, and commit management with branch protection checks. |
| 🔄 **SDLC & CI/CD** | Jira, Linear, Jenkins, GitHub Actions | Ticket triage, sprint backlog management, status transitions, pipeline triggering, and automated build failure root-cause analysis. |
| 📋 **Project Management** | Trello, ClickUp, Asana, Monday.com | Task assignment, board synchronization, milestone tracking, and cross-team work handoffs. |
| 🗄️ **Databases & Warehouses** | PostgreSQL, MySQL, Redis, Snowflake, BigQuery | Read-only analytics, schema introspection, table structure inspection, and database migration helper scripts. |
| 📊 **Monitoring & Observability** | Datadog, Grafana, Sentry, Prometheus | Error log analysis, metric querying, trace inspection, and automated incident triage. |
| 🛡️ **Security & Secrets** | SonarQube, HashiCorp Vault, AWS Secrets Manager | Static vulnerability scanning, security compliance checks, and secure credential injection. |
| 📚 **Knowledge & Collaboration** | Confluence, Notion, Slack, Microsoft Teams, Google Docs | Internal wiki search, documentation retrieval, channel notifications, and team handoffs. |
| ⚡ **Custom APIs & Services** | Generic REST, GraphQL, Webhooks, OpenAPI | Connect any proprietary internal microservice or endpoint with custom auth headers and payload schemas. |

### Enterprise Guardrails & Architecture

- 🛡️ **Environment-Aware Scoping** — Scope connectors globally, per-project, per-channel, or by environment tier (`dev`, `staging`, `production`). Safety policies prevent destructive commands on production while allowing autonomous actions in development.
- 🧠 **AI-Assisted Instruction Refinement** — Built-in AI prompt refiner (`onRefineWithAi`) helps you draft natural-language operating rules and safety constraints for each connector (e.g., *"Confirm before closing customer tickets"* or *"Never execute DROP or ALTER statements"*).
- 🔐 **Zero-Leak Credential Vault** — Sensitive API tokens, private keys, and service passwords are encrypted and injected only at runtime inside sandboxed executors. Raw credentials are never leaked to conversation transcripts or browser clients.
- 📦 **Export & Import** — Export connector configurations to JSON for automated team provisioning, with options to securely include or strip encrypted credentials.

<p align="center">
  <a href="assets/connectors-panel.png"><img src="assets/connectors-panel.png" alt="Enterprise Connectors scoped by environment" width="840" /></a>
</p>

---

## Process Monitor & Multi-Stack Debugger (`/process`)

Inspect live processes, stream colored console output, track CPU/memory/port telemetry, and attach
real debuggers directly from the web UI — using **platform/SDK-native debuggers** with no third-party
VS Code extensions required.

### Supported Tech Stacks

| Stack | Native Backend |
|---|---|
| **C / C++ / Rust / Swift / Xcode** | `lldb-dap` (macOS prefers CommandLineTools `lldb-dap`, with `gdb -i dap` fallback on Linux/Windows) |
| **Java / Android** | JDK built-in `jdb` (`+ adb forward` for Android JDWP & `logcat`) |
| **Node.js / TypeScript** | Native WebSocket Chrome DevTools Protocol (`--inspect` ports) |
| **Go / Python** | `dlv dap` / `debugpy.adapter` |

### Key Features

- **Focused Target Picker** — Segmented **Debuggable** and **Processes** tabs with live counts,
  instant filtering, and custom **Launch & Monitor** / **Launch & Debug** commands. Non-debuggable
  local PIDs offer **Inspect Stats** (`Telemetry` view); active sessions hide the picker until you
  switch targets or press **Stop**.
- **Full-Featured Web Debugger** — Single-row segmented transport toolbar (Resume/Pause, Stop, Step
  Over/Into/Out, Mute Breakpoints), Threads & Frames with framework filtering, Variables & Evaluate,
  ANSI-colored Console with sticky auto-scroll, and live CPU/Memory/Threads/Ports telemetry.
- **Shared User + Tossakan Debugging** — Both you and the agent can set breakpoints (with optional
  `reason`), read the live **Tossakan Research** event feed, and coordinate via a per-user control
  lease (**Take Over**). Logs, telemetry, and breakpoints stay isolated per session when switching
  processes.
- **Cross-Platform, Multilingual & Themed** — Works on macOS, Linux, and Windows; supports Light and
  Dark themes and all 10 UI locales.

#### Screenshots (Light & Dark themes)

**Target Picker (`Debuggable` / `Processes` tabs)**

<p align="center">
  <a href="assets/debug-picker.png"><img src="assets/debug-picker.png" alt="Process & Debug target picker (Light & Dark themes)" width="840" /></a>
</p>

**Paused Debugger Session (Threads, Frames, Variables, ANSI Logs & Control Lease)**

<p align="center">
  <a href="assets/debug-paused.png"><img src="assets/debug-paused.png" alt="Process & Debug paused session (Light & Dark themes)" width="840" /></a>
</p>

**Monitor-Only Mode (ANSI Console Logs & Telemetry)**

<p align="center">
  <a href="assets/debug-monitor.png"><img src="assets/debug-monitor.png" alt="Process & Debug monitor-only mode (Light & Dark themes)" width="840" /></a>
</p>

---

## Advanced Execution, Automation & Resilience

`tossakan` is engineered for dependable, unattended production workflows. Beyond interactive chat,
it includes a standalone pipeline runtime, automated cron triggers, conflict-free Git worktrees,
and crash recovery.

### Declarative Flow DAG Pipelines (`flow` CLI)

The standalone `flow` CLI binary (`rust/crates/flow`) executes declarative directed acyclic graphs
(DAGs) of AI-agent nodes defined in `.toml` configs:

```bash
flow run <config.toml>        # execute the flow with streaming progress
flow validate <config.toml>   # validate DAG dependency structure (no LLM calls)
flow list <config.toml>       # inspect node topology and per-node model assignments
```

- **Tasks to Flow Bridge** — Any interactive plan and its dependencies in the web UI can be exported
  directly to a flow TOML config (`tasks_to_flow`), allowing teams to develop plans interactively and then
  execute them repeatedly in CI/CD via `flow run`.
- **Per-Node Model Overrides** — Assign different models or providers to individual steps (e.g. fast models
  for code search; reasoning models for architecture and review).
- **Process-Group Isolation & Timeouts** — Subprocess execution with graceful cancellation and timeout policies.

### Automated Schedules & Cron Triggers (`/schedule`)

Set up background agents to run automatically on a recurring schedule or one-shot countdown:

```bash
/schedule 300 "Check server logs for anomalies"             # one-shot timer (5 minutes)
/schedule "0 9 * * 1-5" "Summarize unmerged PRs & blockers"   # recurring cron (weekdays at 9am)
```

- **Unattended Dispatch** — Scheduled jobs fire independently on the server; your browser tab does not need to stay open.
- **Workflow Automation** — Schedule a prompt that invokes `run_flow` or triggers multi-agent reviews to build unattended maintenance routines.

### Conflict-Free Git Worktree Isolation

When executing parallel tasks on a plan, `tossakan` protects your workspace using isolated Git worktrees:

- **Dirty Snapshot Branching** — A task configured with `worktree` isolation forks an isolated worktree from a live snapshot of your dirty working tree, so uncommitted changes are safely carried into the task.
- **Safe 3-Way Merge** — On completion, the task cleanly 3-way merges results back into your working copy as uncommitted changes (without moving branch HEADs or committing prematurely).
- **Conflict Safeguards** — If conflicting changes occur between parallel tasks, the task is flagged as `done_conflicts` with an auto-generated patch file, preserving partial progress without corrupting your build.

### Crash Recovery & Self-Healing (`--resume`)

When started with the `--resume` flag (`tossakan.sh start --resume`), the server self-heals in-flight operations:

- **In-Flight Registry (`inflight_subagents`)** — Actively running tasks and sub-agents maintain persistent heartbeats in the database.
- **Stale Dead Run Reaping** — If the machine reboots or the process terminates abruptly, stale runs are automatically cleaned up on next startup.
- **Automatic Re-Dispatch** — Any plan with `InProgress` or `Interrupted` tasks is automatically re-dispatched and resumed right where it left off, with zero manual intervention.

### Safety Modes & Execution Guardrails

Control agent autonomy based on the sensitivity of the task:

| Mode | Command | Behavior |
|---|---|---|
| **Read-Only** | `/readonly` | Agent can read files, inspect trees, and analyze code, but prompts for explicit human approval before writing or editing. |
| **No-Network** | `/nonet` | Completely disables external network access for strictly air-gapped or offline development. |
| **God Mode** | `/god` | Escalated permission mode auto-approving every tool call without prompts — built for trusted, autonomous overnight jobs. |
| **Permission Slider** | `/permission` | Interactively dial tool approval strictness up or down per session. |

### Interactive Workflow Conveniences

- 💬 **Instant Asides (`/btw <question>`)** — Ask quick side questions while the agent is executing a long task without pausing execution, queuing behind in-flight tools, or polluting the conversation context.
- 🎙️ **Offline Native Speech-to-Text** — Dictate prompts directly into chat with zero cloud latency using local OS speech recognition (`SFSpeechRecognizer` on macOS via Swift, `System.Speech` on Windows via C#).
- 📋 **Active Queue Management** — View, edit (`/edit-queue`), revise (`/revise-queue`), or cancel (`/cancel-queue`) messages submitted while the agent is busy before execution begins.
- 🎭 **Communication Styles & Personas (`/personality`)** — Switch the agent's tone on the fly between `direct`, `concise`, `friendly`, `analytical`, or `professional`.
- 🗃️ **Scoped Environment & User Variables (`/env`, `/variable`)** — Manage scoped environment variables, secret tokens, and prompt template parameters with encrypted JSON export/import.

---

## Setting up an LLM provider

Tossakan needs at least one LLM provider configured before it can respond. The first `start`
launches an interactive **setup wizard** that walks you through picking providers and entering
credentials — it writes `~/.tossakan/tossakan.toml`, so you only do this once. You can edit that
file by hand later using the same keys shown below.

| Provider | What you need | Notes |
|---|---|---|
| **AWS Bedrock (Converse)** | Nothing extra — uses your existing AWS credential chain (env vars, shared config profile, SSO, or an assumed role/IMDS) | Always available; no separate API key |
| **AWS Bedrock (Anthropic-native)** | Same AWS credential chain as above | Always available; unlocks the latest Claude-specific features via Bedrock |
| **AWS Bedrock Mantle** | Nothing required by default — auto-generates bearer tokens from your AWS credentials | Optional: `AWS_BEARER_TOKEN_BEDROCK` for a static key, `BEDROCK_MANTLE_BASE_URL` to override the endpoint, or `BEDROCK_MANTLE_ENABLED=false` to turn it off |
| **Anthropic (direct API)** | `ANTHROPIC_API_KEY` (starts with `sk-ant-…`) | |
| **OpenAI** | `OPENAI_API_KEY` (starts with `sk-…`) | Optional `OPENAI_BASE_URL` for a proxy/custom gateway |
| **Google Gemini** | `GOOGLE_API_KEY` (from Google AI Studio) | |
| **Azure OpenAI** | `AZURE_OPENAI_API_KEY` + `AZURE_OPENAI_ENDPOINT` (e.g. `https://<resource>.openai.azure.com`) | Both required |
| **Nvidia OpenAI** | `NVIDIA_OPENAI_API_KEY` (required) + `NVIDIA_OPENAI_ENDPOINT` (optional, defaults to `https://integrate.api.nvidia.com/v1`) | API key required; endpoint optional |
| **DeepSeek** | `DEEPSEEK_API_KEY` | Optional `DEEPSEEK_BASE_URL` for a proxy/self-hosted gateway |
| **Muse Spark (Meta AI)** | `MUSE_SPARK_API_KEY` | Fixed endpoint (`https://api.meta.ai/v1`) |
| **Ollama (local models)** | Nothing required | Optional `OLLAMA_BASE_URL` if your Ollama server isn't on `http://localhost:11434` |
| **GitHub Copilot** | `GITHUB_COPILOT_OAUTH_TOKEN` (or alias `COPILOT_GITHUB_TOKEN`) | Token env vars only on the public download. `install.sh` / `install.ps1` do **not** ship `copilot-login.sh` / `.ps1`. Use a token you already have, or the device-flow helper in the source tree (`scripts/copilot-login.sh` / `.ps1`) when you have repo access. |

Enable as many providers as you like — each configured provider appears in the model picker.
Switching models or providers is a dropdown choice, not a reconfiguration.


## Useful commands

Slash commands work the same in the web UI and the terminal. Type `/` in the chat input to open
the command palette, or run any of the commands below directly.

<p align="center">
  <a href="assets/slash-picker.png"><img src="assets/slash-picker.png" alt="Slash command and skill autocomplete palette" width="520" /></a>
  <a href="assets/model-picker.png"><img src="assets/model-picker.png" alt="Multi-provider model picker with provider brand icons" width="460" /></a>
</p>

Use `/btw <question>` for quick out-of-band questions without interrupting the running agent, or `/profile` to manage your account profile and preferences:

<p align="center">
  <a href="assets/btw-dialog.png"><img src="assets/btw-dialog.png" alt="Out-of-band /btw sidecar question dialog" width="560" /></a>
  <a href="assets/user-profile.png"><img src="assets/user-profile.png" alt="User profile settings dialog" width="460" /></a>
</p>

Manage environment-scoped and encrypted variables with `/env` or `/variable`:

<p align="center">
  <a href="assets/variables-panel.png"><img src="assets/variables-panel.png" alt="Environment and user variables panel" width="840" /></a>
</p>

### Navigate workspace

| Command | What it does |
|---|---|
| `/channel` | List or switch channels inside the current project. |
| `/idea <name>` | Create or switch to an idea inside the current channel. |

### Agent & work

| Command | What it does |
|---|---|
| `/a2a` | Open A2A settings for the current idea — enable/disable, visibility, goal, exposed skills, concurrency. |
| `/a2a-conversation` | Open this idea's A2A conversations board (web client; terminal shows a not-yet-available notice). |
| `/a2a-directory` | Browse the directory of other A2A-enabled agents available to call. |
| `/plan` | Open the plan for the current idea — ordered steps, dependencies, and progress. |
| `/task` | Open the plan/task list for the current idea. |
| `/model` | Pick the AI model (and provider) for this idea. |
| `/effort` | Set how hard the agent should try on the next turn. |
| `/skill` | Browse and run installed skills / playbooks. |
| `/mcp` | Browse, add, enable/disable, or remove MCP (Model Context Protocol) servers, scoped to global, project, or channel. |
| `/connector` | Open the profile panel on the Connectors section to configure, test, and manage enterprise integrations. |
| `/artifact` | Open the Artifacts manager and canvas workspace (browse, view, clone, promote, or export). |
| `/artifact list` | List active artifacts across idea, channel, and project scopes. |
| `/artifact show <id>` | Open a specific artifact directly in the canvas viewer. |
| `/artifact new <topic>` | Generate a new presentation deck, document, or canvas on a topic. |
| `/artifact add-slide <instructions>` | Append a new slide to the active presentation deck. |
| `/artifact clone <id>` | Clone an existing artifact into a new editable draft. |
| `/artifact promote <id> <tier>` | Promote an artifact to `channel` or `project` tier. |
| `/artifact export <id> [pptx\|pdf]` | Export presentation decks to PowerPoint or PDF. |
| `/schedule` | Set a one-shot countdown or recurring cron schedule for background jobs. |
| `/btw <question>` | Ask a quick side question without pausing or interrupting the running agent. |
| `/personality` | Adjust communication style (`direct`, `concise`, `friendly`, `analytical`, `professional`). |
| `/readonly` | Toggle read-only mode (inspect/read files; asks before every write). |
| `/nonet` | Toggle network access (air-gapped/offline execution). |
| `/god` | Toggle autonomous god mode (auto-approves all tool calls without prompts). |
| `/env` | Open profile panel on Environment variables. |
| `/variable` | Open profile panel on User variables. |
| `/agent` | Inspect or manage running sub-agents. |
| `/process` | Open the Process Monitor & Multi-Stack Debugger pane (aliases: `/processes`, `/debug`). |

### Memory, search & review

| Command | What it does |
|---|---|
| `/memory` | View or edit shared memory (idea → channel → project → global). |
| `/review` | Run a code review pass. |
| `/security-review` | Run a security-focused review. |
| `/stat` | Show session statistics for the **current idea**. |
| `/channel stat` | Channel-wide session statistics across **all ideas** in the channel. |

### Connecting AI providers (`/login`)

Run `/login` in chat to configure your personal API keys or OAuth logins (Anthropic, OpenAI,
Google Gemini, GitHub Copilot, Azure OpenAI, DeepSeek, NVIDIA NIM, Meta Muse Spark, Bedrock Mantle,
and local Ollama). Any unconfigured provider falls back to the organization default.

<p align="center">
  <a href="assets/login-provider.png"><img src="assets/login-provider.png" alt="Provider Login modal (/login) supporting API keys and OAuth across AI providers" width="820" /></a>
</p>

### Code graph

<p align="center">
  <a href="assets/code-graph.png"><img src="assets/code-graph.png" alt="Interactive Code Graph showing packages, classes, search, and language filters" width="760" /></a>
</p>

| Command | What it does |
|---|---|
| `/index-repo` | Index the whole repository into the built-in code graph (repeat until coverage converges, then sync). |
| `/index-stat` | Show code-graph coverage — files, symbols, stale entries, per-language breakdown, indexer counters. |
| `/index-reset` | Wipe the code graph for the current project (shows before/after status; does not auto-reindex). |

### Session

| Command | What it does |
|---|---|
| `/clear` | Clear the on-screen view (durable record is untouched). |
| `/compact` | Summarize older context to free room for new work. |
| `/edit-queue` | Edit pending queued messages while agent is busy. |
| `/cancel-queue` | Cancel pending queued messages before execution. |
| `/permission` | Adjust tool-permission mode for this session. |
| `/invite` | Invite teammates into the current channel. *(multi_users/team only — not on the public `single_user` download.)* |

> Tip: the table above is the short day-to-day set, not every command. Team-only entries simply
> do not apply on `single_user`.

## Support

Created by **Nattawut Ngampatipatpong**.  
For issues or questions, contact: **iam.tossakan.ai@gmail.com**
