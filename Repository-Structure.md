<html>
<body>
<!--StartFragment--><html><head></head><body><h1>📁 Repository Structure</h1><p>The Rexo Code repository contains the Rust source, configuration, build files, installers, assets, and GitHub workflows.</p><pre><code class="language-text">Rexo-Code/
├── .github/
│   └── workflows/       # GitHub Actions and release workflows
│
├── assets/              # Project assets
├── src/                 # Rexo source code
│
├── .env.example         # Environment variable example
├── .gitignore           # Git ignore rules
├── Cargo.toml           # Rust project configuration
├── Cargo.lock           # Locked Rust dependencies
├── LICENSE              # MIT License
├── README.md            # Project overview
├── build.rs             # Rust build script
├── rexo.toml            # Rexo configuration
│
├── install.ps1          # Windows PowerShell installer
├── install.bat          # Windows batch installer
├── install.sh           # Linux / macOS installer
│
├── uninstall.ps1        # Windows PowerShell uninstaller
└── uninstall.sh         # Linux / macOS uninstaller
</code></pre><h2>📂 Main Directories</h2>
Path | Purpose
-- | --
.github/workflows/ | CI and release automation
assets/ | Project assets
src/ | Main Rexo source code

<h2>⚙️ Configuration &amp; Build</h2><ul><li><p><code inline="">Cargo.toml</code> — Rust package and dependency configuration</p></li><li><p><code inline="">Cargo.lock</code> — Locked dependency versions</p></li><li><p><code inline="">build.rs</code> — Build-time Rust logic</p></li><li><p><code inline="">rexo.toml</code> — Rexo configuration</p></li><li><p><code inline="">.env.example</code> — Example environment variables</p></li></ul><h2>📦 Installation</h2><p>Rexo includes installers and uninstallers for supported platforms:</p><ul><li><p><code inline="">install.ps1</code> — Windows</p></li><li><p><code inline="">install.bat</code> — Windows</p></li><li><p><code inline="">install.sh</code> — Linux / macOS</p></li><li><p><code inline="">uninstall.ps1</code> — Windows</p></li><li><p><code inline="">uninstall.sh</code> — Linux / macOS</p></li></ul><h2>🔗 Repository</h2><p><strong><a href="https://github.com/Daksh-Saboo/Rexo-Code">View Rexo Code on GitHub</a></strong></p></body></html><!--EndFragment-->
</body>
</html># 📁 Repository Structure

The Rexo Code repository contains the Rust source, configuration, build files, installers, assets, and GitHub workflows.

```text
Rexo-Code/
├── .github/
│   └── workflows/       # GitHub Actions and release workflows
│
├── assets/              # Project assets
├── src/                 # Rexo source code
│
├── .env.example         # Environment variable example
├── .gitignore           # Git ignore rules
├── Cargo.toml           # Rust project configuration
├── Cargo.lock           # Locked Rust dependencies
├── LICENSE              # MIT License
├── README.md            # Project overview
├── build.rs             # Rust build script
├── rexo.toml            # Rexo configuration
│
├── install.ps1          # Windows PowerShell installer
├── install.bat          # Windows batch installer
├── install.sh           # Linux / macOS installer
│
├── uninstall.ps1        # Windows PowerShell uninstaller
└── uninstall.sh         # Linux / macOS uninstaller
```

## 📂 Main Directories

| Path                 | Purpose                   |
| -------------------- | ------------------------- |
| `.github/workflows/` | CI and release automation |
| `assets/`            | Project assets            |
| `src/`               | Main Rexo source code     |

## ⚙️ Configuration & Build

* `Cargo.toml` — Rust package and dependency configuration
* `Cargo.lock` — Locked dependency versions
* `build.rs` — Build-time Rust logic
* `rexo.toml` — Rexo configuration
* `.env.example` — Example environment variables

## 📦 Installation

Rexo includes installers and uninstallers for supported platforms:

* `install.ps1` — Windows
* `install.bat` — Windows
* `install.sh` — Linux / macOS
* `uninstall.ps1` — Windows
* `uninstall.sh` — Linux / macOS

## 🔗 Repository

**[View Rexo Code on GitHub](https://github.com/Daksh-Saboo/Rexo-Code)**