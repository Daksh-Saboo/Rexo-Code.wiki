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

## 🚀 What is Rexo Code?

**Rexo Code** is an open-source AI coding agent built in **Rust** for developers who want an AI-powered coding workflow directly inside their terminal.

Rexo is designed around a **provider-agnostic architecture**, allowing you to use different AI providers, hosted models, or local model servers through a unified workflow.

Instead of being tied to a single AI provider, Rexo gives you control over:

* Your terminal
* Your model
* Your provider
* Your workspace
* Your permissions
* Your workflow

---

## ✨ What Can Rexo Do?

Rexo can work with your project through a controlled set of developer tools.

### 🔎 Understand Your Code
* Explore project files
* Read source code
* Search files
* Build project context
* Follow `@file` references

### ✏️ Modify Your Project
* Edit files
* Create files
* Delete files
* Apply changes through the agent

### 💻 Work With Your Terminal
* Run terminal commands
* Use shell mode
* Execute multi-step tasks
* Return machine-readable output

### 🌿 Work With Git
Rexo includes Git tooling for working with repositories while keeping Git-related operations subject to its permission and security model.

### 🧩 Extend Your Workflow
Rexo supports:
* Skills
* Custom commands
* Session persistence
* Provider switching
* Model switching
* MCP configuration

---

## 🤖 Provider-Agnostic

Rexo is not designed around a single AI provider.

Supported provider types include:

| Provider | Support |
| :--- | :--- |
| NVIDIA NIM | ✅ |
| OpenAI-compatible APIs | ✅ |
| Google Gemini | ✅ Native driver |
| Local model servers | ✅ |
| Custom endpoints | ✅ |
| OpenRouter | ✅ |
| Groq | ✅ |
| Together | ✅ |
| Fireworks | ✅ |
| Mistral | ✅ |
| DeepSeek | ✅ |
| Cerebras | ✅ |
| xAI | ✅ |

Local model servers such as **Ollama, vLLM, LM Studio, and llama.cpp servers** can be used through the supported local/OpenAI-compatible interfaces.

---

## 🖥️ Built for the Terminal

Rexo uses a persistent full-screen terminal interface. It includes:

* Live streaming responses
* Provider and model pickers
* Workspace information
* Permission state
* Scrollable conversation history
* Command completion
* Path completion
* Interactive help
* Session controls

The interface is designed so that the terminal remains the central workspace instead of turning every request into a separate command-line invocation.

---

## 🔐 Security First

Rexo does not automatically give the AI unlimited control over your machine.

Its security system includes:
* Workspace boundaries
* Workspace trust
* Permission prompts
* Command-risk classification
* Blocked operations
* Session-level permissions

Commands can be classified as:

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

---

## 🧠 Sessions

Rexo can persist conversations and restore them later.

```text
/resume
/branch <name>
/fork <name>
/rewind
```

Sessions allow you to continue work, create named branches of a conversation, create forks, or rewind conversation history.

`/rewind` affects conversation history only. It does **not** revert file changes.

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

Use:

```text
/skills
/skill <name>
```

### Custom Commands

Custom commands live inside:

```text
.rexo/commands/
```

They can use:

```text
$ARGUMENTS
$1
$2
$3
...
$9
```

This allows you to turn frequently repeated workflows into reusable slash commands.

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

Rexo can inspect the project, use its available tools, request permissions where required, and return the result.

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

---

## 📚 Documentation

Use the Wiki to explore Rexo in detail.

### 🚀 Getting Started
* [Installation](https://github.com/Daksh-Saboo/Rexo-Code/wiki/Installation)
* [Windows](https://github.com/Daksh-Saboo/Rexo-Code/wiki/Windows)
* [Linux](https://github.com/Daksh-Saboo/Rexo-Code/wiki/Linux)
* [macOS](https://github.com/Daksh-Saboo/Rexo-Code/wiki/macOS)
* [First Run](https://github.com/Daksh-Saboo/Rexo-Code/wiki/First-Run)
* [Quick Start](https://github.com/Daksh-Saboo/Rexo-Code/wiki/Quick-Start)

### ⚙️ Configuration
* [Configuration Overview](https://github.com/Daksh-Saboo/Rexo-Code/wiki/Configuration)
* [Providers](https://github.com/Daksh-Saboo/Rexo-Code/wiki/Providers)
* [Models](https://github.com/Daksh-Saboo/Rexo-Code/wiki/Models)
* [Credentials](https://github.com/Daksh-Saboo/Rexo-Code/wiki/Credentials)
* [Environment Variables](https://github.com/Daksh-Saboo/Rexo-Code/wiki/Environment-Variables)

### 🛠️ Features
* [CLI Reference](https://github.com/Daksh-Saboo/Rexo-Code/wiki/CLI-Reference)
* [Tools](https://github.com/Daksh-Saboo/Rexo-Code/wiki/Tools)
* [Permissions](https://github.com/Daksh-Saboo/Rexo-Code/wiki/Permissions)
* [Sessions](https://github.com/Daksh-Saboo/Rexo-Code/wiki/Sessions)
* [Skills](https://github.com/Daksh-Saboo/Rexo-Code/wiki/Skills)
* [Custom Commands](https://github.com/Daksh-Saboo/Rexo-Code/wiki/Custom-Commands)
* [MCP](https://github.com/Daksh-Saboo/Rexo-Code/wiki/MCP)

### 👨‍💻 Development
* [Architecture](https://github.com/Daksh-Saboo/Rexo-Code/wiki/Architecture)
* [Building From Source](https://github.com/Daksh-Saboo/Rexo-Code/wiki/Building-From-Source)
* [Testing](https://github.com/Daksh-Saboo/Rexo-Code/wiki/Testing)
* [Contributing](https://github.com/Daksh-Saboo/Rexo-Code/wiki/Contributing)

### 🧰 Help
* [FAQ](https://github.com/Daksh-Saboo/Rexo-Code/wiki/FAQ)
* [Troubleshooting](https://github.com/Daksh-Saboo/Rexo-Code/wiki/Troubleshooting)
* [Security](https://github.com/Daksh-Saboo/Rexo-Code/wiki/Security)

---

## 🗺️ Project
* [Roadmap](https://github.com/Daksh-Saboo/Rexo-Code/wiki/Roadmap)
* [Changelog](https://github.com/Daksh-Saboo/Rexo-Code/wiki/Changelog)
* [Releases](https://github.com/Daksh-Saboo/Rexo-Code/releases)
* [License](https://github.com/Daksh-Saboo/Rexo-Code/blob/main/LICENSE)

---

## 💚 Support Rexo Code

Rexo Code is free and open source.

If Rexo has been useful to you, support helps fund continued development, testing, maintenance, and future releases.

[![Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/E1E71SEJEY)

You can also support Rexo through [Patreon](https://www.patreon.com/cw/FronoBear).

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