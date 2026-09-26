<div align="center">

# ⚡ Rexo Code

### An open-source, provider-agnostic AI coding agent for your terminal.

**Bring your own model. Own your workflow. Run AI directly in your terminal.**

<br>

[![Release](https://img.shields.io/github/v/release/Daksh-Saboo/Rexo-Code?style=flat&label=release&color=2ea44f)](https://github.com/Daksh-Saboo/Rexo-Code/releases)
[![Stars](https://img.shields.io/github/stars/Daksh-Saboo/Rexo-Code?style=flat&color=e3b341)](https://github.com/Daksh-Saboo/Rexo-Code/stargazers)
[![Downloads](https://img.shields.io/github/downloads/Daksh-Saboo/Rexo-Code/total?style=flat&label=downloads&color=0969da)](https://github.com/Daksh-Saboo/Rexo-Code/releases)
[![License](https://img.shields.io/github/license/Daksh-Saboo/Rexo-Code?style=flat&color=8957e5)](https://github.com/Daksh-Saboo/Rexo-Code/blob/main/LICENSE)
[![Rust](https://img.shields.io/badge/Rust-2024-dea584?style=flat&logo=rust&logoColor=white)](https://www.rust-lang.org/)

[![Discord](https://img.shields.io/discord/1548239215999852696?style=flat&logo=discord&logoColor=white&label=Discord&color=5865F2)](https://discord.gg/KvBVgQYZh)
[![Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/E1E71SEJEY)
[![Patreon](https://img.shields.io/badge/Patreon-support-F96854?style=flat&logo=patreon&logoColor=white)](https://www.patreon.com/cw/FronoBear)

<br>

Rexo Code reads and searches your project, proposes and applies edits,<br>
runs commands, uses tools, and iterates toward the task you give it —<br>
while keeping a permission and security layer between the model and your machine.

<br>

**Windows • macOS • Linux**

</div>

---

<!--
  SCREENSHOT / GIF PLACEHOLDER — main hero shot.
  Suggested: a GIF of the full-screen TUI mid-session — header, streaming
  response, a tool call being approved, and the input box — 1200px wide,
  captured with a dark terminal theme. Upload it via a page edit
  (drag-and-drop into the wiki editor, or commit into this wiki repo's
  images/ folder) and update the path below.
-->
## 📸 Rexo in Action

<p align="center">
  <img src="https://github.com/Daksh-Saboo/Tron-Assets/blob/main/Screenshot%202026-09-26%20084029.jpg?raw=true" width="48%">
  <img src="https://github.com/Daksh-Saboo/Tron-Assets/blob/main/Screenshot%202026-09-26%20084605.jpg?raw=true" width="48%">
</p>

---

## 🚀 What is Rexo Code?

**Rexo Code** is an open-source AI coding agent built in **Rust** for developers who want an AI-powered coding workflow directly inside their terminal.

Rexo is designed around a **provider-agnostic architecture** — you're never locked into one AI company. Point it at a hosted API, a native provider driver, or a model running on your own machine, and the same terminal UI, permission system, and tool set work identically underneath.

Instead of being tied to a single AI provider, Rexo gives you control over:

* Your terminal
* Your model
* Your provider
* Your workspace
* Your permissions
* Your workflow

---

## ✨ What Can Rexo Do?

Rexo works with your project through a controlled set of developer tools, gated by the same permission system on every call.

### 🔎 Understand Your Code
* Explore project files
* Read source code
* Search files
* Build project context automatically (project type, top-level tree, README excerpt, `REXO.md`)
* Follow `@file` references with an ignore-aware, searchable picker

### ✏️ Modify Your Project
* Edit files, create files, delete files
* Single-level undo for the most recent file change (`/undo`, Ctrl+Shift+_)
* Apply changes through the agent, with a permission prompt for anything that isn't read-only

### 💻 Work With Your Terminal
* Run terminal commands
* Use shell mode (`!`) to run raw shell commands without going through the model
* Execute multi-step tasks with a bounded, safety-limited tool-calling loop
* Return machine-readable output for scripting (`--output json`)

### 🌿 Work With Git
Rexo includes Git tooling for working with repositories — status, diffs, commits — while keeping Git-write operations subject to its permission and security model.

### 🧩 Extend Your Workflow
* **Skills** — reusable, keyword-triggered project/global instructions
* **Custom commands** — your own slash commands with `$ARGUMENTS`/`$1..$9`
* **Session persistence** — resume, branch, fork, rewind a conversation
* **Provider & model switching** — live, no restart
* **MCP** — a real stdio JSON-RPC client that connects external tool servers
* **Lifecycle hooks** — run your own shell commands around tool calls and session start/end
* **Plugins** — installable bundles of skills, commands, and hooks
* **Background jobs** — run a task without blocking the session you're in (see below)

---

## 🆕 New: Background Jobs & More

Rexo Code's latest release adds real, non-blocking background execution:

* **`/background <task>`** — hands a task off to run on its own, while you keep working in the same session
* **`/agents run <name> <task>`** — runs a defined persona as a background job instead of blocking the session on it
* **Ctrl+B** — an arrow-key-navigable panel showing every background job (running or finished), with its status, elapsed time, and full output
* **`rexo doctor`** — a real diagnostic pass over your installation: config, provider, MCP servers, skills, permissions, network reachability, git, and shell — safe to paste into a bug report, since it never prints a credential's value
* **A native Anthropic driver**, alongside the existing native Google Gemini driver, for providers whose wire protocol genuinely isn't OpenAI-compatible

See **[Background Jobs](Background-Jobs)** and the **[Changelog](Changelog)** for the full picture, including what's honestly still scoped down (there's no workspace isolation between concurrent jobs yet — they share the same files on disk).

<!--
  SCREENSHOT / GIF PLACEHOLDER — background jobs panel.
  Suggested: Ctrl+B panel open, showing 2–3 jobs in different states
  (working / completed / failed), with the detail pane for the selected
  job visible.
-->
<p align="center">
  <img src="images/rexo-background-panel.gif" alt="The Ctrl+B background jobs panel showing running and completed jobs" width="750">
</p>

---

## 🤖 Provider-Agnostic

Rexo is not designed around a single AI provider.

| Provider | Support |
| :--- | :--- |
| Anthropic (Claude) | ✅ Native driver |
| Google Gemini | ✅ Native driver |
| NVIDIA NIM | ✅ |
| OpenAI | ✅ |
| OpenRouter | ✅ |
| Groq | ✅ |
| Together AI | ✅ |
| Fireworks AI | ✅ |
| Mistral | ✅ |
| DeepSeek | ✅ |
| Cerebras | ✅ |
| DeepInfra | ✅ |
| xAI (Grok) | ✅ |
| SambaNova Cloud | ✅ |
| Hugging Face Inference | ✅ |
| Cloudflare Workers AI | ✅ |
| GitHub Models | ✅ |
| Hyperbolic | ✅ |
| AI21 Labs | ✅ |
| Local model servers | ✅ |
| Custom OpenAI-compatible endpoints | ✅ |

Local model servers such as **Ollama, vLLM, LM Studio, and llama.cpp servers** are supported through the `local` provider kind.

A custom endpoint isn't assumed to be OpenAI-compatible by default anymore — `/connect` and the first-launch wizard both ask which wire format it actually speaks (OpenAI-compatible, Anthropic-native, or Gemini-native) before connecting.

See **[Providers](Providers)** for the full picture, including how native drivers differ from the OpenAI-compatible ones.

---

## 🖥️ Built for the Terminal

Rexo uses a persistent, full-screen terminal interface built on `ratatui`. It includes:

* Live streaming responses
* Provider and model pickers (arrow-key, type-to-filter)
* Workspace information and permission state in the header
* A model-driven task list (Ctrl+T)
* A background-jobs panel (Ctrl+B)
* Scrollable conversation history with mouse-wheel support
* Command and path completion
* A full-screen interactive help browser (`/help`, `{?}`)
* Session controls (`/resume`, `/branch`, `/fork`, `/rewind`)

The interface is designed so the terminal stays the central workspace instead of turning every request into a separate command-line invocation.

<!--
  SCREENSHOT / GIF PLACEHOLDER — TUI overview.
  Suggested: a static screenshot annotated (or a short GIF) pointing out
  the header, transcript, task panel, and input box.
-->
<p align="center">
  <img src="images/rexo-tui-overview.png" alt="Annotated overview of the Rexo Code terminal UI" width="850">
</p>

---

## 🔐 Security First

Rexo does not automatically give the AI unlimited control over your machine.

Its security system includes:
* Workspace boundaries (every file operation is validated against the workspace root)
* A startup workspace-trust dialog for folders you haven't worked in before
* Permission prompts for anything that isn't read-only
* Command-risk classification for shell commands
* Session-level "always allow" grants, cleared automatically when you switch workspaces

Commands are classified as:

```text
Automatic
Ask
Blocked
```

When approval is required:

```text
y → Allow once
a → Allow for this session
n → Deny
```

> **Important:** Rexo is not a complete OS sandbox. It runs with the permissions of the operating-system user running it. Its security system provides controls and hard stops around agent operations, but should not be treated as protection against a fully compromised operating system.

See **[Security Model](Security-Model)** for the full detail.

---

## 🧠 Sessions

Rexo can persist conversations and restore them later.

```text
/resume
/branch <name>
/fork <name>
/rewind
```

Sessions let you continue work, create named branches of a conversation, fork off a divergence point, or rewind conversation history.

`/rewind` affects conversation history only. It does **not** revert file changes — see **[Rewind](Rewind)**.

---

## 🧩 Skills & Custom Commands

Rexo can be extended with reusable project and global workflows.

### Skills

```text
.rexo/
└── skills/
    └── commit-style/
        └── SKILL.md
```

```text
/skills
/skill <name>
```

### Custom Commands

```text
.rexo/commands/
```

Custom commands can use:

```text
$ARGUMENTS
$1  $2  $3  ...  $9
```

This turns frequently repeated workflows into reusable slash commands. See **[Skills](Skills)** and **[Custom Commands](Custom-Commands)**.

---

## ⚡ Quick Example

Start Rexo:

```bash
rexo
```

Then give it a task:

```text
Find where authentication is implemented.
```

Or:

```text
Find all API endpoints and explain how authentication works.
```

Or:

```text
Add error handling to the login flow and update the tests.
```

Rexo inspects the project, uses its available tools, requests permission where required, and returns the result.

---

## 🖥️ Headless Mode

Rexo can also run without its interactive TUI.

```bash
rexo "find where authentication is implemented"
```

Machine-readable output:

```bash
rexo "fix the failing test" --output json
```

Available output formats:

```text
text
json
jsonl
```

And a diagnostic pass, at any time:

```bash
rexo doctor --verbose
```

---

## 📚 Documentation

Use the Wiki to explore Rexo in detail.

### 🚀 Getting Started
* [Installation](Installation)
* [Windows](Windows)
* [Linux](Linux)
* [macOS](macOS)
* [Quick Start](Quick-Start)

### ⚙️ Configuration
* [Configuration Overview](Configuration-Overview)
* [Global Configuration](Global-Configuration)
* [Providers](Providers)
* [Models](Models)
* [Credentials](Credentials)
* [Environment Variables](Environment-Variables)

### 🛠️ Features
* [How Rexo Works](How-Rexo-Works)
* [Agent Loop](Agent-Loop)
* [Background Jobs](Background-Jobs)
* [CLI Options](CLI-Options)
* [Keyboard Shortcuts](Keyboard-Shortcuts)
* [Permissions & Security](Security-Model)
* [Session Persistence](Session-Persistence)
* [MCP](MCP)
* [Shell Mode](Shell-Mode)
* [Screenshots & Media](Screenshots)

### 👨‍💻 Development
* [Architecture](Architecture)
* [Repository Structure](Repository-Structure)
* [Building From Source](Building-From-Source)
* [Testing](Testing)
* [Contributing](Contributing)

### 🧰 Help
* [FAQ](FAQ)
* [Common Problems](Common-Problems)
* [Provider Errors](Provider-Errors)
* [Permission Errors](Permission-Errors)
* [Workspace Errors](Workspace-Errors)
* [Headless & Clipboard Issues](Headless-Clipboard-Issues)

---

## 🗺️ Project
* [Roadmap](Roadmap)
* [Changelog](Changelog)
* [Releases](https://github.com/Daksh-Saboo/Rexo-Code/releases)
* [License](License)

---

## 💚 Support Rexo Code

Rexo Code is free and open source.

If Rexo has been useful to you, support helps fund continued development, testing, maintenance, and future releases.

[![Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/E1E71SEJEY)

You can also support Rexo through [Patreon](https://www.patreon.com/cw/FronoBear). See **[Support](Support)** for every way to help.

---

## 💬 Community

Join the Rexo Code community for releases, support, bug reports, feature discussions, development updates, and community projects:

**[Discord — Rexo Code Community](https://discord.gg/KvBVgQYZh)**

---

<div align="center">

**Rexo Code**
*Your terminal. Your models. Your code.*

Open Source • Provider-Agnostic • Rust • Cross-Platform

</div>
