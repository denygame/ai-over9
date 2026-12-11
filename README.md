<p align="center">
  <img src="images/hero.jpg" alt="AI Over9: the main window, the menu bar panel and a Telegram chat with several agent sessions" width="100%">
</p>

<h3 align="center">Run your AI coding agents from anywhere. Your computer works — and rests.</h3>

<p align="center">
  AI Over9 watches every Claude Code and Codex session on your computer, brings their answers to your phone,<br>
  lets you reply to any of them from Telegram, keeps the computer awake while they work and puts it to sleep when they are done.
</p>

<p align="center">
  <a href="https://github.com/denygame/ai-over9/releases/latest"><b>⬇️ Download the latest release</b></a>
  &nbsp;·&nbsp; <a href="https://denygame.github.io/ai-over9/">🌐 Website</a>
  &nbsp;·&nbsp; <a href="README_VI.md">🇻🇳 Vietnamese</a>
  &nbsp;·&nbsp; <a href="docs/telegram.md">📖 Guides</a>
</p>

<p align="center">
  <b>macOS</b> 14 or later · Apple silicon &nbsp;|&nbsp; <b>Windows</b> 10 / 11 · x64, ARM64 &nbsp;|&nbsp; <b>Linux</b> x64 <i>(Windows and Linux: preview)</i>
</p>

---

## What it does

AI agents now work for hours, in several sessions, in several projects at once. AI Over9 is the control room for that:

| | |
|---|---|
| 👀 **See every agent and session** | Claude Code (terminal, VS Code, desktop app) and Codex (CLI, VS Code, ChatGPT app) report through their official hooks: working, waiting for your approval, finished, limited, interrupted. Ten more CLI agents are detected from their process. |
| 💬 **Talk to them from your phone** | Each agent's final answer arrives on Telegram — formatted, with the project and the session's title. **Reply to it and that session continues.** Many agents, many sessions, one chat. |
| ☕ **Keep the computer awake — only while needed** | Awake while an agent works, free to sleep when nothing does. The display can still turn off. |
| 🌙 **Finish, then sleep** | When every agent is done and you are away, a short cancellable countdown and the computer sleeps. |
| 📊 **Know your limits** | 5-hour and weekly plan usage with the real numbers from your Claude and ChatGPT accounts; alerts before you hit them; an optional rule continues stopped sessions when the limit resets. |
| 📱 **Everything from Telegram** | Status, sessions, usage, keep awake, sleep, fans, automations — with roles and confirmation buttons. Never a shell command. |

Everything runs locally. No account, no analytics — only an anonymous daily install count (see [Privacy](#privacy-and-security)).

<p align="center">
  <a href="media/ai-over9-launch.mp4"><img src="images/launch-video.jpg" alt="AI Over9 in about a minute: the real app, approvals from Telegram, the lock screen in seven looks, and the guard rails" width="860"></a>
  <br><sub>🎬 <b>AI Over9 in about a minute</b> (real app footage with sample data, with sound) — <a href="media/ai-over9-launch.mp4">play the video</a> · <a href="media/ai-over9-launch-vi.mp4">Vietnamese version</a></sub>
</p>

<p align="center">
  <img src="images/demo-telegram.gif" alt="Demo: the real AI Over9 window while two agent sessions run, a permission request and a usage limit, with the matching Telegram chat beside it" width="860">
  <br><sub>▶️ 38-second demo with sample data and sound — <a href="media/ai-over9-telegram-demo.mp4">watch in full HD</a>. The real app window next to the Telegram chat: sessions start, one asks permission, a usage limit hits and lifts, everything finishes.</sub>
</p>

**📖 Guides:** [Connect Claude Code and Codex](docs/connect-agents.md) · [Telegram and chatting with agents](docs/telegram.md) · [Performance: CPU and memory](docs/benchmark.md)

---

## Contents

- [Quick start (10 minutes)](#quick-start-10-minutes)
  - [1. Install](#1-install)
  - [2. Connect Claude Code](#2-connect-claude-code)
  - [3. Connect Codex](#3-connect-codex)
  - [4. Connect Telegram](#4-connect-telegram)
  - [5. Turn on chat with your agents](#5-turn-on-chat-with-your-agents)
  - [6. Try it](#6-try-it)
- [Managing many agents and sessions from Telegram](#managing-many-agents-and-sessions-from-telegram)
- [Telegram commands](#telegram-commands)
- [Features](#features)
- [The lock screen](#the-lock-screen)
- [macOS, Windows and Linux](#macos-windows-and-linux)
- [Installation details](#installation-details)
- [Updates](#updates)
- [Privacy and security](#privacy-and-security)
- [Permissions](#permissions)
- [FAQ and troubleshooting](#faq-and-troubleshooting)
- [Uninstall](#uninstall)
- [Trademarks and licences](#trademarks-and-licences) · [License](#license) · [Support](#support)

---

## Quick start (10 minutes)

### 1. Install

1. Download `AIOver9-<version>-macos-arm64.dmg` from the [latest release](https://github.com/denygame/ai-over9/releases/latest), open it and drag **AI Over9** to **Applications**.
2. **First launch only:** the app is signed by its author but not notarized by Apple. Right-click **AI Over9** › **Open** › **Open** (or *System Settings › Privacy & Security › Open Anyway*).
3. The 🌙 icon appears in the menu bar and a short setup assistant opens.

Or with Homebrew: `brew install --cask denygame/tap/ai-over9` (if Homebrew asks you to trust the tap first: `brew trust denygame/tap`, then run the install again).

Windows and Linux: see [Installation details](#installation-details).

### 2. Connect Claude Code

AI Over9 follows Claude Code through its hooks — small entries in `~/.claude/settings.json` that call AI Over9 when something happens. They work for every Claude Code you use: terminal, VS Code and the Claude desktop app.

1. Open **Integrations**. AI Over9 has already found your agents and their versions.
2. Open the **Claude Code** card › **Preview install** — you see exactly what will be added — › **Apply**.
3. Your file is merged and backed up first; only AI Over9's own entries are added (and removed again with *Preview removal*).

<p align="center">
  <img src="images/shot-integrations.jpg" alt="Integrations: Claude Code and Codex found on this Mac" width="860">
  <br><sub>Integrations finds your agents and installs their hooks — merged and backed up.</sub>
</p>

> Moved Claude's folder (`CLAUDE_CONFIG_DIR`)? Pick it in the same card; hooks, limits and token counts follow it.
> Full details: [Connect Claude Code and Codex](docs/connect-agents.md).

The next time you start a prompt, the session appears in **Agents** as *Working*:

<p align="center">
  <img src="images/shot-agents.jpg" alt="Agents: a Claude Code and a Codex session working" width="860">
  <br><sub>Every session appears with its state the moment the agent starts working.</sub>
</p>

### 3. Connect Codex

1. In **Integrations**, open the **Codex** card › **Codex hooks (recommended)** › **Preview install** › **Apply**. This writes `~/.codex/hooks.json`.
2. **Trust the hooks in Codex — once.** Codex runs a hook only after you approved it; until then it silently skips it and AI Over9 sees nothing.
   - The Codex card shows **"Codex has not trusted AI Over9's hooks"** with a **Review in Terminal…** button: it opens Codex, which shows **Hooks need review**.
   - Choose **Review hooks**, check that they are AI Over9's (`aio-hook --agent codex`), then **Trust all and continue**. Quit Codex (Ctrl+C twice).
   - No button? Run Codex in a terminal and type `/hooks`.
3. **Restart Codex where you use it** so open windows load the trusted hooks: VS Code › *Developer: Reload Window*, or quit and reopen the ChatGPT app.

> Codex asks again whenever a hook changes. If Codex sessions stop appearing, look at the Codex card first.
> Full details and troubleshooting: [Connect Claude Code and Codex](docs/connect-agents.md#codex).

### 4. Connect Telegram

You use your own bot — one bot per computer. It takes two minutes:

1. In Telegram, open [@BotFather](https://t.me/BotFather), send `/newbot` and pick a name. BotFather replies with a **token**.
2. In AI Over9: **Integrations › Telegram**, paste the token and click **Save to Keychain**. The token is stored only in the macOS Keychain — never paste it into a chat.
3. Click **Create pairing code (you become Owner)**, open a private chat with your bot and send what the app shows (e.g. `/pair 7AB6NS2B`). The code works once and expires in a few minutes.
4. Send `/status` to the bot. You now get messages when an agent starts, finishes, needs approval or hits a limit.

Roles, notifications and every command: [Telegram guide](docs/telegram.md).

Other people can be added with **Create code for another person**, as **Viewer** (read only) or **Operator** (everyday actions). Only the **Owner** can change power, fans, users — and talk to agents.

### 5. Turn on chat with your agents

Writing to agents from a phone is powerful: an agent can run commands and change files. So it is off by default, Owner only, and protected by a second factor.

1. **Settings › Dangerous actions › Send the agents' final answers to the Owner on Telegram** — confirm.
2. **Let the Owner write into agent sessions from Telegram** — a setup sheet opens:
   - scan the QR code with an authenticator app (Google Authenticator, 1Password, Authy…);
   - enter the 6-digit code it shows › **Turn on**.

<p align="center">
  <img src="images/shot-dangerous.jpg" alt="Settings › Dangerous actions and the authenticator setup" width="860">
  <br><sub>Settings › Dangerous actions, and the one-time authenticator setup.</sub>
</p>

3. Choose how long one unlock lasts (1 hour by default, up to 24). **Lock now** ends it at once; **New authenticator…** replaces the key.

### 6. Try it

1. Give an agent a task in Claude Code or Codex.
2. When it finishes, its answer arrives on Telegram, with the project and the session title.
3. **Reply** to that message. The first time, the bot asks for `/unlock` and the current code from your authenticator app: send `/unlock 123456`.
4. Reply again — the bot confirms where your message went, and the agent's next answer arrives a moment later.

---

## Managing many agents and sessions from Telegram

Full guide: [Telegram › Chatting with your agents](docs/telegram.md#chatting-with-your-agents).

**Where does my message go?**

- **Reply to an answer** → into the session that wrote it. This is the reliable way with several sessions: every answer names its agent, project and session title (🧵).
- **A plain message** (no reply) → into the session of the latest answer you received.
- An answer the bot can no longer place (very old) is refused with a note — your message never lands in another session by mistake.

**What happens then** — the bot always tells you:

| Session | Your message |
|---|---|
| **Claude Code**, open (terminal, VS Code, desktop app) | 📨 Delivered **at once**, even mid-turn. The agent starts its answer with `📱 Telegram: …` so you also see your message in the session window. |
| **Codex**, open in VS Code or the ChatGPT app, idle | 📨 Delivered **at once** through that window — it shows there like a typed message. |
| **Codex**, busy with a turn | ⏳ Handed over the moment the current turn ends. |
| **Closed session** (window closed, terminal ended) | 🔄 **Continued in the background** (`claude --resume` / `codex exec resume`); the answer comes back to Telegram, and the session shows the turn when you reopen it. |

**Answers on your phone** keep their formatting: bold, lists, links, code blocks, and tables (as aligned columns). Very long answers are shortened, with a note.

**Approve from your phone** *(optional, Settings › Dangerous actions)*: permission prompts of Claude Code and Codex
arrive with **Allow / Deny** — also while you sit at the computer (then it waits for the phone only a short while, 2
minutes by default, before the agent asks on the computer). No answer → the agent asks on the computer; nothing is ever
approved by itself.
Risky commands (push, publish, deploy, deleting files) are never sent to the phone unless you turn on a separate
switch (off by default, with a disclaimer); then they need **Allow**, a fresh authenticator code (`/confirm`) and one
more confirmation of the exact command.

**Command shield** *(optional, macOS, Claude Code)*: commands that delete files or lose work in Git (`rm`,
`git reset --hard`, `git clean`, `git push --force`…) are refused before they run, and commands that leave the computer
(`git push`, `gh release`, `npm publish`, deploy…) always ask first. Turn the built-in groups on or off, add your own
commands to block, ask about or allow, and try a command to see what would happen. It reads the command line, so what a
script does inside is not seen — keep your work committed.

**"Commit often" skill** *(optional, Claude Code and Codex)*: the agent commits each finished step locally and sets up
Git in projects that have none, so every change can be restored. It never pushes on its own.

**Quick chat** *(optional, macOS)*: `/ask <question>` asks a light model (ChatGPT, Claude, Gemini, OpenRouter, DeepSeek, Ollama…); `/ask done` turns the chat into a task that one button hands to an agent session — the agents' usage goes to the work.

**Voice messages** *(optional, macOS)*: speak your request on Telegram; it is turned into text on your computer (the audio never leaves it) and goes to the session.

**Photos and files** *(optional, Settings › Dangerous actions)*: send a screenshot or a document with your request as
the caption; it is saved in the session's project (kept out of git) and the agent opens it.

**Session buttons and new work:** `/current_sessions` (open only), `/sessions` (all, including older conversations from
Claude Code's and Codex's history, so you can continue one that ended days ago) and `/session_project <folder>` number
the sessions with buttons to choose where your next message goes
(also `/sessions 3`), show its project's uncommitted changes, or stop a Codex turn. `/new <folder> <task>` starts a new
session in a folder inside the parent folder you chose — created if needed, never outside it.

**Continue after a usage limit** *(optional rule, Settings › Dangerous actions)*: a session stopped by a usage limit gets your text (default `continue`) once the limit resets — at most 3 times per session. The computer stays awake until then, so *Finish, then sleep* waits for the session instead of sleeping through the reset. Good for long tasks that run overnight.

**Safety, by design:**

- Owner only. Viewers and Operators never receive answers and cannot write to agents.
- Writing needs an **unlock with a code from your authenticator app** — not from Telegram. A stolen Telegram account alone cannot drive your agents. Wrong codes are rate-limited, and the code is never kept in the message history.
- The agents' own permission rules always apply. Nothing is bypassed, and the bot never runs a command itself.
- `/lock` (or **Lock now** in the app) closes it at once.

---

## Telegram commands

| Command | What it does |
|---|---|
| `/status`, `/menu` | Overview with quick buttons |
| `/why` | Why the computer is awake, what still blocks sleep |
| `/agents`, `/current_sessions`, `/sessions`, `/session_project <folder>` | Agents; open sessions, all sessions (older ones too), one project's sessions |
| `/usage`, `/reset` | Plan limits, reset times, token usage |
| `/awake`, `/awake 30`, `/awake off` | Keep-awake status, keep awake N more minutes, stop |
| `/sleep`, `/cancel` | Request sleep (safety checks, countdown), cancel it |
| `/unlock <code>`, `/lock` | Open / close writing to agents (Owner, authenticator code) |
| `/testapproval` | A sample approval request, same steps as a real one — nothing runs (Owner) |
| `/open`, `/lockscreen` | Open an app from the list you chose on the Mac (Operator) · lock the screen; unlocking only at the Mac (Owner) |
| `/new <folder> [claude/codex] <task>` | Start a new session in a folder inside the allowed parent (Owner, unlocked) |
| `/fans`, `/fans auto`, `/fans cool`, `/fans set <1/2/all> <rpm>` | Fan status, Automatic, cool now, constant speed (Owner, if allowed) |
| `/mission`, `/missions`, `/report` | Tonight's work and its report |
| `/recap` | What happened while you were away |
| `/queue`, `/queue add <folder> <task>` | The night queue: list, add (Owner, unlocked) |
| `/week` | The week in one picture (a text summary on Windows / Linux) |
| `/battery`, `/power`, `/profile <name>` | Battery, power modes |
| `/schedule`, `/automation`, `/run <name>` | Schedules and allowed automations |
| `/devices`, `/device <name> on/off` | Smart devices |
| `/users`, `/lang en` · `/lang vi`, `/help` | Paired people, message language, help |

Every risky action asks for a confirmation button, and permissions are checked again when you press it. Commands sent while the computer slept are not replayed one by one — you get a short summary instead.

---

## Features

### Agent monitoring

- **Claude Code** and **Codex** through their official hooks, with states: working, waiting for approval, idle, finished, limited, interrupted. Background tasks keep a session *working* until the last one ends — one "finished" message, not five.
- **Other agents detected automatically** from their process: Cursor Agent, Gemini CLI, Qwen Code, Kimi CLI, Aider, OpenCode, Goose, Amp, Crush, Factory Droid (start, working, exit).
- **"Why is my Mac awake?"** in plain words: which agents, which other apps, what still blocks sleep.
- **Missions:** a night's work is grouped when you turn on *Finish, then sleep*, with a report at the end.

### While you are away

- **Recap:** when you come back (or with `/recap`) a short summary of what happened — sessions finished, approvals, limits, sleep — with project names only if you allow them.
- **Night queue:** list tasks for the night; each starts in its folder when the previous one is done, and can hand over to the other agent when one hits a limit (off by default, one switch). Only you can add tasks; a task never starts while something waits for your approval.
- **Night timeline:** one picture of the night — when each agent worked, waited, was limited, and when the Mac slept. Share it from the Agents page or Telegram.
- **Week picture:** hours worked per day and per agent, with an **estimated** Claude API cost from public list prices. It is an estimate for models with a known price; Codex and unknown models are never priced.
- **Supervisor (off by default):** if an agent stops with a question you did not need to answer, a local rule can send one short "continue" nudge, with a budget. Every nudge is labelled as automatic in the session.
- **Sounds:** optional sounds and spoken alerts for approvals, finished work and limits, with their own quiet hours.
- **What is it doing now:** a short label per session (reading, editing, running tests…) on the lock screen and AI screen. Only the kind of action is shown — never file names, prompts or code.

<p align="center">
  <img src="images/night-timeline.jpg" alt="Night timeline" width="420">
  <img src="images/week-card.jpg" alt="Week picture" width="420">
  <br><sub>Night timeline and week picture (sample data).</sub>
</p>

### Quick actions

| | | |
|---|---|---|
| 🌙 | **Finish, then sleep** | Waits until every agent is done, nothing waits for approval and you have been away a few minutes; then a 2-minute cancellable countdown (in the menu bar and on Telegram) and sleep. New work cancels it. |
| ❄️ | **Cool the Mac** | Faster fans until the CPU is cool, then back to Automatic. Optional auto-cool at 85 °C. |
| ☕ | **Keep awake** | One hour, or until you stop it. |

### Usage limits

- **Exact numbers** (optional): 5-hour and weekly percentages and reset times from your Claude and ChatGPT accounts, using the sign-in those tools already stored. Tokens stay in memory for the request only. Percentages are shown only when they come from the provider — never guessed.
- **Token usage** from local session files: today, 7 and 30 days, by agent, model and project (numbers only).
- **Alerts** when a limit is almost used, reached, or available again.

### Notifications

- Telegram, Notification Center, and small messages under the menu bar icon.
- **Only when I am away:** turn messages wait until you have left the computer for 2 minutes. Approvals and limits always come through.
- Quiet hours, minimum severity, per-kind rules.

### On the Mac

- **Night-shift lock screen:** while the Mac is locked and agents work, a full-screen view shows a large headline (AI at work, or the countdown to sleep), each session with the one that needs you lit up, recent activity (new prompts, approvals, finished turns), kept awake and fans, usage left and battery — on every display, with the password field left clear. Short opening and change animations, nothing that moves all night. The compact card is still available (Settings › Lock screen and AI screen).
- **Seven looks:** Compact, Big number, Orbit, Night timeline, Terminal, Clock and Bento — the same information laid out differently (Settings › Lock screen and AI screen › Look). Pick the one you like to read from across the room.

<p align="center">
  <img src="images/lock-number.jpg" alt="Big number look" width="420">
  <img src="images/lock-clock.jpg" alt="Clock look" width="420">
  <br><sub>Two of the seven looks (sample data).</sub>
</p>

- **AI worked today:** how long your agents worked today — overlapping sessions count once, time waiting for approval does not — with the Claude / Codex split, at the top of the menu bar panel and on the lock screen and AI screen.
- **AI screen:** the same view in a window on any display you choose, without locking — to keep an eye on the agents from a second screen: one button per display in the menu bar. Esc closes it.
- **Several macOS accounts on one Mac:** each account can share a summary of its AI work (agents, projects, approvals, sleep countdown — never prompts or code) and sees the others' on its lock screen and AI screen. Off by default. One account never puts the Mac to sleep under another account's running agents.
- **Keeps running:** if AI Over9 is killed or crashes, macOS opens it again within seconds (Quit still quits). Every minute it checks that the agents' hooks still point to it and puts them back if something changed them.
- **Menu bar apps:** when the menu bar is full or behind the notch, the panel lists every app's icon and opens any of them. **⌥⌘9** (changeable) opens the panel from anywhere.
- **Fans:** read every fan; with a small helper (installed once with your password) set constant speeds, cool now, auto-cool and saved profiles. Fans return to Automatic on quit, on high temperature and if the app stops responding.
- **Claude Remote Control:** one switch for every new Claude Code session, to continue it from claude.ai or the Claude app.
- **Ollama (local models):** a page of its own for an [Ollama](https://ollama.com) you installed yourself — start and stop it, install, update and remove models, run or free one, chat with it right in the page, use it for quick chat. Each model shows what it can do (vision, tools, thinking, embedding), its context and an **estimate** of whether it fits this Mac (from the model's size, the memory and the GPU's share of it). AI Over9 does not include Ollama or any model — see *Trademarks and licences* below.
- **Automations, schedules, power modes** (Advanced mode), **Home Assistant and HTTP devices**, **system and storage** views, **backup and restore**.

---

## The lock screen

Lock the Mac while agents work and the screen turns into a **night-shift dashboard** — readable from across the room,
calm enough to leave on all night.

<p align="center">
  <img src="images/lock-screen.jpg" alt="Night-shift lock screen: AI at work, two named sessions with live timers, one waiting for approval, AI working time today, the last 8 hours, activity, widgets, usage and battery" width="100%">
</p>

| | |
|---|---|
| <img src="images/lock-countdown.jpg" alt="Lock screen counting down to sleep" width="100%"><br>**Finish, then sleep** — a big countdown before the Mac sleeps; unlock or use Telegram to cancel. | <img src="images/lock-done.jpg" alt="Lock screen when every agent is done, with another account's agents" width="100%"><br>**All done** — every agent finished; other accounts on the Mac and their agents at a glance. |
| <img src="images/lock-display2.jpg" alt="The full dashboard on a second display" width="100%"><br>**Second display** — no password field there: the whole screen is the dashboard. | <img src="images/menu.png" alt="Menu bar panel with today's AI working time" width="62%"><br>**Menu bar** — the same story in small: what the agents do now and how long AI worked today. |

What it shows:

- **Sessions by name** — titles instead of folder names, a live timer for each, and a warm glow on the one waiting for your approval.
- **AI worked today** — how long your agents really worked (overlapping sessions count once, waiting for approval does not), split by Claude and Codex.
- **The last 8 hours** — turns finished, new prompts, approvals asked, usage limits hit; then a live activity feed.
- **A week of tokens** — a 7-day chart by agent.
- **Widgets** — CPU with its last minutes, temperature, memory, network, today's tokens and answers; kept awake, fans, usage left and battery.
- **Every display** — the main display keeps the password field clear; the others show the full view.
- **The AI screen** — the same view in a window on any display, without locking (one button per display in the menu bar).
- **Several macOS accounts** — each can share a summary of its AI work; the others see it here.
- **Alive, and light** — the constellation turns, the core breathes, signals travel along the wires and dust drifts up, all run by the system's animation engine: the app itself only redraws the clocks ([benchmark](docs/benchmark.md)). Motion can be turned off in Settings › Lock screen.

All pictures use sample data.

---

## macOS, Windows and Linux

Every version is published for all three at once. Windows and Linux share one app (preview).

| | macOS | Windows / Linux (preview) |
|---|---|---|
| Claude Code and Codex hooks | ✅ | ✅ |
| Chat with agents from Telegram, continue after a limit | ✅ | ✅ ¹ |
| Approve permission prompts from Telegram, command shield, commit-often skill | ✅ | ✅ ¹ |
| Quick chat (/ask), voice messages, What's new and Feedback | ✅ | ✅ ¹ |
| Keep awake, Finish then sleep | ✅ sleep | ✅ shut down, hibernate or sleep |
| Usage limits and token totals | ✅ | ✅ |
| Telegram remote and notifications | ✅ full command set | ✅ core commands, plus `/recap`, `/queue`, `/week` ² |
| Away recap, night queue and handover, night timeline, week picture, supervisor, sounds, activity label | ✅ | ✅ ² |
| Other agents from the process list | ✅ | — |
| Fans, accounts sharing, menu bar apps, automations, devices | ✅ | — |
| Lock screen view and AI screen, seven looks | ✅ | ✅ AI screen with the same seven looks (closing it locks the computer) ² |
| Signed automatic updates | ✅ | ✅ |

¹ Not yet verified on real Windows / Linux machines: a message for an open session may wait until its current turn ends; voice messages need a processor with AVX2 (x64) and are shown as not supported otherwise.

² New in 0.9.23 and not yet verified on real Windows / Linux machines: locking, sounds and speech, and notifications on the lock screen may behave differently per system.

<p align="center">
  <img src="images/shot-windows.jpg" alt="AI Over9 for Windows" width="860">
  <br><sub>AI Over9 for Windows (preview).</sub>
</p>

---

## Installation details

**macOS** — see [Quick start](#1-install). Each release has a `.sha256` file: `shasum -a 256 -c AIOver9-<version>-macos-arm64.dmg.sha256`.

**Windows**

1. Download `AIOver9-<version>-windows-x64-setup.exe` (most PCs) or `…-windows-arm64-setup.exe` (Windows on ARM). *Settings › System › About › System type* tells which.
2. Run it — installs for your user, no administrator rights. If SmartScreen warns (not code-signed yet): **More info › Run anyway**.
3. Connect agents in **Agents**, Telegram in **Telegram**, dangerous actions in **Settings**. The bot token lives in Windows Credential Manager. Data: `%APPDATA%\AIOver9`.
4. *Finish, then sleep* shuts the PC down by default (Modern Standby sleep often keeps draining the battery); hibernate or sleep are options. Shutdown is never forced.

**Linux**

- **AppImage** (any distribution, updates itself): `chmod +x`, keep it in one place (e.g. `~/Applications`), run it. After moving it, use *Agents › Repair*.
- **.deb**: `sudo apt install ./AIOver9-<version>-linux-amd64.deb`.
- Tray icon needs AppIndicator (GNOME: the *AppIndicator* extension). Token in the system keyring. Idle detection on GNOME and KDE. Data: `~/.local/share/AIOver9`.

---

## Updates

- Checked every 4 hours or from **Settings › Updates**; a new version shows at the top of the menu bar panel. One click installs it and the app restarts.
- Every update is verified before installing (author's signature, same certificate). Settings, pairing, Keychain items and the fan helper are kept.

---

## Privacy and security

- **Local first.** Sessions, history and usage numbers stay in `~/Library/Application Support/AIOver9`.
- **No account, no analytics.** Network only for what you turn on: your Telegram bot, *Exact numbers* (your Claude / ChatGPT usage), your Home Assistant / HTTP devices, update checks (GitHub).
- **Anonymous install count** (always on, shown in Settings › General): once a day the app sends a random install id made on your computer, the app version, the system version and the chip type — nothing else (no names, projects, agents or usage). It shows how many computers use AI Over9 and which versions still need support.
- **Secrets** (bot token, authenticator key, device tokens) live only in the Keychain — never in files, logs or backups.
- **Agent content** leaves the computer only if you turn on *Dangerous actions*, and then only to your own Telegram chat, for the Owner. Otherwise only token counts are read from session files. Project names in messages are optional.
- **Telegram:** paired people only, roles, confirmations, an authenticator code to write to agents; no shell commands, ever.
- **Agent configuration files** are merged and backed up; only AI Over9's own entries are added or removed.
- **Ollama:** AI Over9 only talks to the Ollama server on your computer (`localhost:11434`, or the address you set) through Ollama's own local API. Installing or updating a model makes **Ollama** download it from ollama.com — AI Over9 sends nothing there itself. Chats on the Ollama page are not saved. The memory, chip and free-disk figures used for the fit estimate are read on the computer and never sent anywhere.

---

## Permissions

| macOS may ask for | Why | When |
|---|---|---|
| Notifications | Alerts on this Mac | First launch |
| Administrator password | Installing the fan helper | Only if you install it |
| Accessibility | Opening other apps' menu bar icons; screen-lock shortcut | Only when you use *Menu bar apps* or that automation |
| Automation (System Events) | Graceful shutdown, screen lock | Only if you enable those automations |
| Documents / Desktop / Downloads | Measuring build folders | Only when you scan storage there |

---

## FAQ and troubleshooting

**Codex sessions never appear (no status, no messages).**
Codex has not trusted the hooks. Open **Integrations › Codex** and use **Review in Terminal…** ([step 3](#3-connect-codex)), then restart Codex where you use it.

**I replied to a Codex answer and the bot says "⏳ when its current turn ends".**
That session is working right now; your message goes in when the turn ends. If it is open in another Codex window that does not answer, close that window: the message then continues the session in the background.

**The bot asks for `/unlock` again.**
The unlock period ended (Settings › Dangerous actions › *Unlock lasts*), you sent `/lock`, or the app restarted. Send `/unlock` with a fresh code.

**No Telegram message when an agent finished.**
*Settings › Notifications › Only when I am away* holds turn messages while you use the computer. Answers (💬) need *Dangerous actions › Send the agents' final answers*.

**The Mac did not sleep after the agents finished.**
It waits until you have been away a few minutes and nothing is still running. The 🌙 tile and `/why` say what it waits for.

**Usage percentages are missing.**
Turn on **Exact numbers** (Usage, or the green link on the Dashboard). Without it only token counts are shown — percentages are never estimated.

**The menu bar icon is missing.** The menu bar is full or behind the notch: press ⌥⌘9, or open AI Over9 from Spotlight.

**macOS says the app cannot be opened.** See [Install](#1-install), step 2 — needed once.

**Windows: SmartScreen blocks the installer.** **More info › Run anyway** (not code-signed yet).

**Linux: no tray icon.** Enable the *AppIndicator and KStatusNotifierItem Support* extension (GNOME).

---

## Uninstall

1. Optional, in the app: remove the agent hooks (Integrations › Claude Code / Codex › Preview removal), the fan helper (Fans & Power) and Remote Control.
2. Quit AI Over9 from the menu bar and delete it from Applications.
3. Optional: `rm -rf ~/Library/Application\ Support/AIOver9`. Keychain items are under `dev.huynt.aiover9`.

---

## Trademarks and licences

- **Ollama** is an independent open-source project; "Ollama" and its logo belong to their owners. AI Over9 is **not affiliated with, endorsed or sponsored by Ollama**. It works with an Ollama you install yourself from [ollama.com](https://ollama.com) and **does not include, bundle or redistribute** Ollama or any of its files. The Ollama page shows the icon of the Ollama app installed on your computer, as macOS provides it; this README and the website do not use the Ollama logo.
- **Models** are not part of AI Over9. Each one is published by its own author under **its own licence or terms of use** (for example the Llama, Gemma or Qwen licences), shown on its page in the [Ollama library](https://ollama.com/library). AI Over9 only asks your Ollama to download, run or remove a model at your request; complying with a model's licence — including any limits on commercial use — is up to you.
- **Claude, Claude Code, Codex, ChatGPT, Telegram** and other product names belong to their owners and are used only to say what AI Over9 works with.

## License

- Copyright © 2026 HuyNT. All rights reserved.
- Provided "as is", without warranty. Automations that sleep or shut down the computer, control fans or devices, or let you write to agents from Telegram are used at your own risk.
- Third-party software: [Sparkle](https://sparkle-project.org) (MIT) on macOS; [Tauri](https://tauri.app) and open-source Rust crates (MIT / Apache-2.0) on Windows and Linux. Native fan control was written for AI Over9, informed by the MIT-licensed [AutoFansMac](https://github.com/garyhooi/AutoFansMac), [MacFanControl](https://github.com/raminsharifi/MacFanControl) and [macsfan](https://github.com/matejrondzik/macsfan).

## Support

AI Over9 is free, with no ads. If it makes your nights easier, you can buy the author a coffee from **About** in the app, or from abroad via [PayPal](https://paypal.me/HuyNT2202) — entirely optional.

Questions, ideas or bugs: open an [issue](https://github.com/denygame/ai-over9/issues).
