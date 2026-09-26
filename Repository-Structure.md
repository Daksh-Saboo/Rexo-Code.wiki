# 📁 Repository Structure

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