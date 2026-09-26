# 📋 Changelog

This page tracks notable changes across Rexo Code releases.

For downloadable builds and complete release notes, see the **[Releases](https://github.com/Daksh-Saboo/Rexo-Code/releases)** page.

---

## 🚀 v0.9.0

### ✨ Added

* **Real background jobs.** `/background <task>` was a `Status::Planned`
  stub since v0.6 — it now spawns a genuine, non-blocking background
  task. `/agents run <name> <task>` works the same way now instead of
  blocking the session on it.
* **Ctrl+B** — an arrow-key-navigable panel for defined personas and
  every background job (live or finished): status, elapsed time, and
  full task/output text for the selected row. Ctrl+X cancels a running
  job, removes a finished one, or deletes the selected persona. Updates
  live while it's open, not just on the next keypress.
* **`/agents delete <name>`** — was missing entirely before this release.
* **A native Anthropic provider driver** (`x-api-key`/`anthropic-version`
  headers, content-block Messages API, `content_block_*` SSE streaming)
  alongside the existing native Google Gemini driver.
* **`/connect` (and the first-launch wizard) now ask which wire format a
  custom endpoint speaks** — OpenAI-compatible, Anthropic-native, or
  Gemini-native — instead of assuming OpenAI-compatible and failing with
  no explanation if it turns out to be something else.
* **`rexo doctor`** — `--doctor` / bare `rexo doctor` / `--verbose`, and
  `/doctor` inside the interactive session. Checks installation, config,
  provider + credential resolution, configured MCP servers, skills,
  permissions, DNS reachability to the configured provider, git, and
  shell. Never prints a credential's value.
* MCP tool-call timeout separated from the handshake timeout (15s for
  `initialize`, 180s for `tools/call` — a real tool invocation can
  legitimately run for minutes; the handshake shouldn't).
* A size cap on an oversized `SKILL.md` (truncated with a note past
  ~8,000 characters) so one huge skill file can't eat an unbounded chunk
  of context on every trigger.

### 🐛 Fixed

* **The workspace-change crash.** The actual cause: every
  `.canonicalize()` call site leaked Windows' `\\?\` extended-length
  verbatim path prefix into paths shown to the user and handed to
  subprocesses. Fixed structurally (the same approach cargo/rustc/
  ripgrep use for this exact problem) everywhere a path gets
  canonicalized, not just the one call site a bug report pointed at.
* **Panic containment.** A bug anywhere in one command, one tool call,
  or one turn used to unwind straight past the agent loop and kill the
  whole process. Now caught and reported as a normal error in the
  transcript instead, at each of those three levels.
* **`/agents run`'s garbled output.** Root cause: the old synchronous
  path wrote raw, un-styled output straight to stdout while the
  terminal UI's alt-screen renderer had no idea that happened, so the
  two fought over the same terminal cells. The new background-job
  execution path writes nothing to the terminal directly.
* A first-launch-wizard bug where picking Gemini (added after the
  wizard's preset-routing logic was written) silently mis-routed it
  through the wrong client — the wizard now reads each preset's driver
  kind directly instead of re-deriving it via a hardcoded, out-of-date
  list.

### ⚠️ Known limitations, stated plainly

* No workspace isolation between concurrent background jobs — they
  share the same files on disk with the parent session, so overlapping
  edits can race each other. Git-worktree isolation is the next step —
  see [Roadmap](Roadmap).
* Background-job cancellation (Ctrl+X) is cooperative, checked between
  steps — not instant, and not able to interrupt a request already in
  flight.
* The native Anthropic driver is unit-tested against hand-written
  payloads matching Anthropic's documented format, not yet confirmed
  against a live key end-to-end.
* `rexo doctor` checks that a credential resolves and that the
  provider's host is reachable — it doesn't make an authenticated
  request, so an expired or wrong key still shows as "configured."

---

## ⚡ v0.8.0

### ✨ Added

* Interactive shell live preview
* Shell command undo support
* Improved shell interaction controls
* `Shift + Tab` workflow controls
* `$EDITOR` integration
* `Ctrl + S` stash functionality
* `Ctrl + O` workflow support
* Multiline input
* Image input support
* Task panel
* Hooks
* MCP stdio JSON-RPC support
* Skills support
* Plugin/tool workflow improvements
* Expanded interactive terminal controls

### 🖼️ Image Input

Image input was added for supported providers and workflows.

Keyboard support includes:

```text
Alt + V
```

Image formats are translated into the appropriate provider request format where supported.

### 🧩 MCP

Rexo introduced MCP stdio JSON-RPC support, allowing compatible MCP servers to provide additional tools and capabilities to the agent.

### 🧠 Tasks

A dedicated task workflow was introduced for managing longer or multi-step operations.

### 🔌 Hooks

Hooks provide additional points for integrating custom actions into Rexo workflows.

### 🐛 Fixes & Polish

The v0.8 development cycle also included extensive testing, bug fixing, and internal cleanup.

---

## 🛠️ v0.7.3

### ✨ Added

* Continued improvements to the Rexo terminal coding workflow
* Provider compatibility improvements
* CLI reliability improvements
* Installation and distribution improvements

### 🐛 Fixed

* Multiple bugs identified during v0.7.x testing
* General stability improvements

### 📦 Distribution

The release included the standard installation scripts:

```text
install.ps1
install.bat
install.sh
```

---

## 🔄 v0.7.2

### ✨ Added

* Continued development of the Rexo Code CLI
* Improvements to provider handling
* General agent and terminal workflow improvements

### 🔧 Changed

* Installation and distribution workflow improvements
* Internal reliability improvements

---

## 🧱 Earlier Releases

Rexo Code evolved through multiple development releases before the current stable line.

Earlier versions focused on establishing the core architecture:

* Terminal-based AI coding
* Provider-agnostic model support
* File operations
* Shell execution
* Interactive coding workflows
* Cross-platform support
* Configuration and authentication
* CLI tooling

Older versions remain available through the Git history and GitHub Releases.

---

# 📌 Version History

| Version    | Status                    | Focus                                                   |
| ---------- | ------------------------- | ------------------------------------------------------- |
| **v0.9.0** | 🚀 Current                | Background jobs, native Anthropic driver, `rexo doctor`, panic containment, the workspace-change fix |
| **v0.8.0** | 📦 Previous release       | MCP, tasks, hooks, images & advanced terminal workflows |
| **v0.7.3** | 📦 Previous release       | Stability & distribution                                |
| **v0.7.2** | 📦 Previous release       | Core CLI improvements                                   |
| Earlier    | 🧱 Development            | Core Rexo architecture                                  |

---

# 🔗 Useful Links

* **[Latest Releases](https://github.com/Daksh-Saboo/Rexo-Code/releases)**
* **[GitHub Repository](https://github.com/Daksh-Saboo/Rexo-Code)**
* **[Issues](https://github.com/Daksh-Saboo/Rexo-Code/issues)**
* **[Discord](https://discord.gg/KvBVgQYZh)**

---

> **Note:** This changelog summarizes major project changes. Individual GitHub releases may contain additional fixes, internal changes, and platform-specific details.