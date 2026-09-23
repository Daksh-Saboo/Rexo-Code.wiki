<html>
<body>
<!--StartFragment--><html><head></head><body><h1>📋 Changelog</h1><p>This page tracks notable changes across Rexo Code releases.</p><p>For downloadable builds and complete release notes, see the <strong><a href="https://github.com/Daksh-Saboo/Rexo-Code/releases">Releases</a></strong> page.</p><hr><h2>🚀 v0.9.0 — Stable / LTS Candidate</h2><h3>✨ Added</h3><ul><li><p>Major stability and reliability improvements</p></li><li><p>Improvements across the terminal agent workflow</p></li><li><p>Continued refinement of shell execution and interactive controls</p></li><li><p>Improved task management</p></li><li><p>Improvements to MCP and tool handling</p></li><li><p>General CLI and user experience improvements</p></li></ul><h3>🐛 Fixed</h3><ul><li><p>Issues discovered during v0.8 testing</p></li><li><p>Various edge cases across interactive workflows</p></li><li><p>Stability issues affecting tools and integrations</p></li></ul><h3>🔧 Changed</h3><ul><li><p>Continued cleanup and polish across the codebase</p></li><li><p>Improved behavior consistency across supported platforms</p></li></ul><blockquote><p>v0.9.0 is intended to serve as the polished stable release following the v0.8 development cycle.</p></blockquote><hr><h2>⚡ v0.8.0</h2><h3>✨ Added</h3><ul><li><p>Interactive shell live preview</p></li><li><p>Shell command undo support</p></li><li><p>Improved shell interaction controls</p></li><li><p><code inline="">Shift + Tab</code> workflow controls</p></li><li><p><code inline="">$EDITOR</code> integration</p></li><li><p><code inline="">Ctrl + S</code> stash functionality</p></li><li><p><code inline="">Ctrl + O</code> workflow support</p></li><li><p>Multiline input</p></li><li><p>Image input support</p></li><li><p>Task panel</p></li><li><p>Hooks</p></li><li><p>MCP stdio JSON-RPC support</p></li><li><p>Skills support</p></li><li><p>Plugin/tool workflow improvements</p></li><li><p>Expanded interactive terminal controls</p></li></ul><h3>🖼️ Image Input</h3><p>Image input was added for supported providers and workflows.</p><p>Keyboard support includes:</p><pre><code class="language-text">Alt + V
</code></pre><p>Image formats are translated into the appropriate provider request format where supported.</p><h3>🧩 MCP</h3><p>Rexo introduced MCP stdio JSON-RPC support, allowing compatible MCP servers to provide additional tools and capabilities to the agent.</p><h3>🧠 Tasks</h3><p>A dedicated task workflow was introduced for managing longer or multi-step operations.</p><h3>🔌 Hooks</h3><p>Hooks provide additional points for integrating custom actions into Rexo workflows.</p><h3>🐛 Fixes &amp; Polish</h3><p>The v0.8 development cycle also included extensive testing, bug fixing, and internal cleanup.</p><hr><h2>🛠️ v0.7.3</h2><h3>✨ Added</h3><ul><li><p>Continued improvements to the Rexo terminal coding workflow</p></li><li><p>Provider compatibility improvements</p></li><li><p>CLI reliability improvements</p></li><li><p>Installation and distribution improvements</p></li></ul><h3>🐛 Fixed</h3><ul><li><p>Multiple bugs identified during v0.7.x testing</p></li><li><p>General stability improvements</p></li></ul><h3>📦 Distribution</h3><p>The release included the standard installation scripts:</p><pre><code class="language-text">install.ps1
install.bat
install.sh
</code></pre><hr><h2>🔄 v0.7.2</h2><h3>✨ Added</h3><ul><li><p>Continued development of the Rexo Code CLI</p></li><li><p>Improvements to provider handling</p></li><li><p>General agent and terminal workflow improvements</p></li></ul><h3>🔧 Changed</h3><ul><li><p>Installation and distribution workflow improvements</p></li><li><p>Internal reliability improvements</p></li></ul><hr><h2>🧱 Earlier Releases</h2><p>Rexo Code evolved through multiple development releases before the current stable line.</p><p>Earlier versions focused on establishing the core architecture:</p><ul><li><p>Terminal-based AI coding</p></li><li><p>Provider-agnostic model support</p></li><li><p>File operations</p></li><li><p>Shell execution</p></li><li><p>Interactive coding workflows</p></li><li><p>Cross-platform support</p></li><li><p>Configuration and authentication</p></li><li><p>CLI tooling</p></li></ul><p>Older versions remain available through the Git history and GitHub Releases.</p><hr><h1>📌 Version History</h1>
Version | Status | Focus
-- | -- | --
v0.9.0 | 🚀 Stable / LTS Candidate | Stability, polish & refinement
v0.8.0 | 🧪 Development milestone | MCP, tasks, hooks, images & advanced terminal workflows
v0.7.3 | 📦 Previous release | Stability & distribution
v0.7.2 | 📦 Previous release | Core CLI improvements
Earlier | 🧱 Development | Core Rexo architecture

<hr><h1>🔗 Useful Links</h1><ul><li><p><strong><a href="https://github.com/Daksh-Saboo/Rexo-Code/releases">Latest Releases</a></strong></p></li><li><p><strong><a href="https://github.com/Daksh-Saboo/Rexo-Code">GitHub Repository</a></strong></p></li><li><p><strong><a href="https://github.com/Daksh-Saboo/Rexo-Code/issues">Issues</a></strong></p></li><li><p><strong><a href="https://discord.gg/KvBVgQYZh">Discord</a></strong></p></li></ul><hr><blockquote><p><strong>Note:</strong> This changelog summarizes major project changes. Individual GitHub releases may contain additional fixes, internal changes, and platform-specific details.</p></blockquote></body></html><!--EndFragment-->
</body>
</html># 📋 Changelog

This page tracks notable changes across Rexo Code releases.

For downloadable builds and complete release notes, see the **[[Releases](https://github.com/Daksh-Saboo/Rexo-Code/releases)](https://github.com/Daksh-Saboo/Rexo-Code/releases)** page.

---

## 🚀 v0.9.0 — Stable / LTS Candidate

### ✨ Added

* Major stability and reliability improvements
* Improvements across the terminal agent workflow
* Continued refinement of shell execution and interactive controls
* Improved task management
* Improvements to MCP and tool handling
* General CLI and user experience improvements

### 🐛 Fixed

* Issues discovered during v0.8 testing
* Various edge cases across interactive workflows
* Stability issues affecting tools and integrations

### 🔧 Changed

* Continued cleanup and polish across the codebase
* Improved behavior consistency across supported platforms

> v0.9.0 is intended to serve as the polished stable release following the v0.8 development cycle.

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
| **v0.9.0** | 🚀 Stable / LTS Candidate | Stability, polish & refinement                          |
| **v0.8.0** | 🧪 Development milestone  | MCP, tasks, hooks, images & advanced terminal workflows |
| **v0.7.3** | 📦 Previous release       | Stability & distribution                                |
| **v0.7.2** | 📦 Previous release       | Core CLI improvements                                   |
| Earlier    | 🧱 Development            | Core Rexo architecture                                  |

---

# 🔗 Useful Links

* **[[Latest Releases](https://github.com/Daksh-Saboo/Rexo-Code/releases)](https://github.com/Daksh-Saboo/Rexo-Code/releases)**
* **[[GitHub Repository](https://github.com/Daksh-Saboo/Rexo-Code)](https://github.com/Daksh-Saboo/Rexo-Code)**
* **[[Issues](https://github.com/Daksh-Saboo/Rexo-Code/issues)](https://github.com/Daksh-Saboo/Rexo-Code/issues)**
* **[[Discord](https://discord.gg/KvBVgQYZh)](https://discord.gg/KvBVgQYZh)**

---

> **Note:** This changelog summarizes major project changes. Individual GitHub releases may contain additional fixes, internal changes, and platform-specific details.