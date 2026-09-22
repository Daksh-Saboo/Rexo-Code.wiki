<div align="center">

# 🚀 Installing Rexo Code

### Seamless setup across Windows, macOS, and Linux.

**Get up and running with your own models and provider-agnostic terminal agent in minutes.**

<br>

[![Windows](https://img.shields.io/badge/Windows-0078D6?style=flat&logo=windows&logoColor=white)](#-windows)
[![macOS](https://img.shields.io/badge/macOS-000000?style=flat&logo=apple&logoColor=white)](#-macos)
[![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)](#-linux)
[![Rust](https://img.shields.io/badge/Build%20from%20Source-Rust-dea584?style=flat&logo=rust&logoColor=white)](#-installing-from-source)

</div>

---

## 📋 System Requirements

Before installing Rexo Code, ensure your system meets the following prerequisites:

| Requirement | Details |
| :--- | :--- |
| **Operating System** | Windows 10/11, macOS 11+, or modern Linux distribution |
| **AI Model / Provider** | Any supported AI provider (NVIDIA NIM, OpenAI, Gemini, DeepSeek, etc.) or local models (Ollama, LM Studio) |
| **API Credentials** | Valid API Key(s) for your preferred hosted provider |
| **Shell Environment** | PowerShell / Windows Terminal (Windows), Zsh / Bash (macOS/Linux) |

> 💡 **Note:** Rexo Code operates with a provider-agnostic architecture—you are never locked into a single AI service or cloud provider.

---

## 📦 Choose Your Platform

Select your operating system below for platform-specific instructions:

<br>

<div align="center">

### 🪟 Windows
Download and execute the pre-packaged `.exe` or run via Windows Terminal.
<br>
[**Read Windows Installation Guide →**](https://github.com/Daksh-Saboo/Rexo-Code/wiki/Windows)

<br>

### 🐧 Linux
Install via binary download, package management, or terminal execution.
<br>
[**Read Linux Installation Guide →**](https://github.com/Daksh-Saboo/Rexo-Code/wiki/Linux)

<br>

### 🍎 macOS
Launch seamlessly in Terminal or iTerm2 via pre-built Darwin binaries.
<br>
[**Read macOS Installation Guide →**](https://github.com/Daksh-Saboo/Rexo-Code/wiki/macOS)

</div>

<br>

---

## ⚡ Quick Start

Once Rexo Code is installed and available in your environment PATH, launch it by running:

```bash
rexo
```

On your **first run**, Rexo triggers an interactive setup wizard to configure your preferred AI provider, model endpoints, and workspace trust boundaries.

### Example Workflows

#### 🔎 Code Base Exploration
```text
Find where authentication is implemented.
```
```text
Find all API endpoints and explain how authentication works.
```

#### ✏️ Automated Refactoring & Edits
```text
Add error handling to the login flow and update unit tests.
```

---

## 🧪 Verifying Your Installation

Confirm that Rexo is globally available in your environment:

```bash
rexo --help
```

To view all built-in tools registered with Rexo:

```bash
rexo --list-tools
```

> ⚠️ **Troubleshooting PATH:** If your terminal returns `command not found: rexo` or `'rexo' is not recognized`, verify that the installation directory is added to your system's `PATH` variable.

---

## 🛠️ Installing From Source

To build Rexo Code directly using the **Rust toolchain**:

### 1. Clone Repository
```bash
git clone https://github.com/Daksh-Saboo/Rexo-Code.git
cd Rexo-Code
```

### 2. Build Release Binary
```bash
cargo build --release
```

### 3. Development Commands
```bash
# Typecheck and verify compilation
cargo check

# Run directly from source tree
cargo run
```

---

## 🤖 Configuring Providers & Models

Rexo allows switching between multiple cloud APIs and local engines on the fly. 

Inside the interactive terminal interface, use these built-in slash commands:

| Command | Action |
| :--- | :--- |
| `/provider` | View active provider setup |
| `/providers` | List and switch available providers |
| `/model` | View active model configuration |
| `/models` | Search and switch models |
| `/connect` | Connect a new API key or provider endpoint |
| `/config` | Manage session and workspace settings |

You can also pass provider/model flags directly from the command line:

```bash
rexo --provider openrouter --model deepseek/deepseek-r1
```

---

## 🛡️ Workspace Trust & Security Model

When Rexo targets a project workspace, it initializes a boundary security check before executing files or commands.

```text
├── Workspace Boundary Protection
├── Command Risk Level (Automatic | Ask | Blocked)
├── Permission Prompts (y = Once, a = Session, n = Deny)
└── Tool Execution Constraints
```

---

## 🆘 Troubleshooting & Support

If Rexo installs but fails during launch, run the diagnostic tool:

```bash
rexo --help
```

Once inside Rexo, execute `/doctor` to evaluate environment state and health:

```text
/doctor
```

> 🔗 For deeper setup queries or error resolutions, consult the [Troubleshooting Guide](https://github.com/Daksh-Saboo/Rexo-Code/wiki/Troubleshooting).

---

## 📚 Next Steps

Now that Rexo Code is installed, continue with the following documentation guides:

- 🚀 [**First Run Setup**](https://github.com/Daksh-Saboo/Rexo-Code/wiki/First-Run) — Complete the initial onboarding wizard.
- ⚡ [**Quick Start Guide**](https://github.com/Daksh-Saboo/Rexo-Code/wiki/Quick-Start) — Run your first AI-assisted coding task.
- ⚙️ [**Configuration**](https://github.com/Daksh-Saboo/Rexo-Code/wiki/Configuration) — Tailor Rexo to your terminal preferences.
- 🔑 [**Providers & Credentials**](https://github.com/Daksh-Saboo/Rexo-Code/wiki/Providers) — Set up API keys and endpoint settings.
- 🔒 [**Security Model**](https://github.com/Daksh-Saboo/Rexo-Code/wiki/Security) — Understand permissions and file access.

<br>

---

<div align="center">

**Rexo Code** • *Your terminal. Your models. Your code.*

</div>