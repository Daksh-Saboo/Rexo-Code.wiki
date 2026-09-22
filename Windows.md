# 🪟 Windows Installation

This guide walks you through installing **Rexo Code on Windows** using the packaged release.

Rexo Code provides native Windows builds, so you do not need Rust or a development environment to use the released application.

---

## 📋 Requirements

Before installing Rexo Code, make sure you have:

* Windows 10 or later
* A supported Rexo Code Windows release
* An AI provider and model you want to use
* The required API credentials for your provider

> **Note:** The exact release filename may change between versions.

---

# 📥 1. Download Rexo Code

Download the latest Windows release from the Rexo Code GitHub Releases page:

**[[Rexo Code Releases](https://github.com/Daksh-Saboo/Rexo-Code/releases)](https://github.com/Daksh-Saboo/Rexo-Code/releases)**

Look for the Windows package in the release's **Assets** section.

Download the package corresponding to your Windows architecture.

---

# 📦 2. Install Rexo Code

After downloading the Windows release:

1. Open the downloaded package.
2. Extract it if it is provided as an archive.
3. Locate the Rexo executable.
4. Install or place the executable in your preferred installation directory.
5. Make sure the directory containing `rexo.exe` is available from your terminal.

A typical installation may look like:

```text
RexoCode/
└── rexo.exe
```

If you are using a packaged installer, follow the installer prompts and allow it to complete.

---

# 🔎 3. Verify the Installation

Open a **new PowerShell or Command Prompt window**.

Run:

```powershell
rexo --help
```

If Rexo is installed correctly, the CLI help information should appear.

You can also check the available tools:

```powershell
rexo --list-tools
```

If both commands work, Rexo is ready to use.

---

# 🛣️ 4. If `rexo` Is Not Recognized

If Windows shows an error similar to:

```text
'rexo' is not recognized as the name of a cmdlet,
function, script file, or operable program.
```

the directory containing `rexo.exe` is probably not in your `PATH`.

### Option A — Restart Your Terminal

If you have just installed Rexo, close the current PowerShell or Command Prompt window and open a new one.

Then try:

```powershell
rexo --help
```

### Option B — Run Rexo Directly

Navigate to the directory containing `rexo.exe` and run:

```powershell
.\rexo.exe --help
```

### Option C — Add Rexo to PATH

Add the directory containing `rexo.exe` to your Windows user `PATH`.

After changing `PATH`, open a **new terminal window** and run:

```powershell
rexo --help
```

---

# 🚀 5. Start Rexo Code

Once the installation is verified, start Rexo with:

```powershell
rexo
```

Rexo will launch its terminal interface.

On the first launch, follow the setup prompts to configure your provider and model.

---

# 🧙 6. First-Launch Setup

Rexo includes a first-launch setup flow for configuring your environment.

Depending on your provider, you may be asked to configure:

* Provider
* Model
* API credentials
* Base URL
* Workspace

You can also configure these later from inside Rexo.

Useful commands include:

```text
/provider
/providers
/model
/models
/connect
/config
```

---

# 📁 7. Open a Project

Rexo works around the workspace you give it.

The easiest approach is to open a terminal inside your project directory and run:

```powershell
rexo
```

You can also specify a workspace directly:

```powershell
rexo -C C:\path\to\your\project
```

For example:

```powershell
rexo -C C:\Users\admin\Projects\my-app
```

Rexo will use that location as the active workspace.

---

# 🛡️ 8. [Workspace Trust](https://chatgpt.com/Security/Workspace-Trust)

When working with a project, Rexo applies its workspace security boundaries.

These boundaries help prevent the agent from accessing files outside the workspace through its filesystem tools.

Rexo also includes:

* Workspace boundaries
* Workspace trust
* Permission prompts
* Command-risk classification
* Tool execution controls

For more information:

→ **[Workspace Trust](../Security/Workspace-Trust)**

→ **[[Permission Engine](https://chatgpt.com/Security/Permission-Engine)](../Security/Permission-Engine)**

→ **[[Security Model](https://chatgpt.com/Security/Security-Model)](../Security/Security-Model)**

---

# 💻 9. Run Your First Task

Once Rexo is running inside your project, give it a task in natural language.

For example:

```text
Find where authentication is implemented
```

Or:

```text
Find all API endpoints and explain how authentication works
```

You can also ask it to modify your project:

```text
Add error handling to the login flow and update the tests
```

Rexo can inspect the project, search files, propose or apply edits, execute tools, and iterate toward the requested task according to its permission and security controls.

---

# ⚡ 10. Run Rexo in One Command

You can also give Rexo a task directly from PowerShell:

```powershell
rexo "find where authentication is implemented"
```

For machine-readable output:

```powershell
rexo "fix the failing test" --output json
```

Supported output modes include:

```text
text
json
jsonl
```

---

# 🔧 11. Useful Windows Commands

### Show help

```powershell
rexo --help
```

### Specify a workspace

```powershell
rexo -C C:\path\to\project
```

### Specify a provider

```powershell
rexo --provider <provider>
```

### Specify a model

```powershell
rexo --model <model>
```

### Specify a base URL

```powershell
rexo --base-url <url>
```

### List available tools

```powershell
rexo --list-tools
```

### Skip the intro

```powershell
rexo --no-intro
```

### Non-interactive mode

```powershell
rexo --non-interactive
```

---

# 🩺 12. Troubleshooting

If something does not work correctly, start with:

```text
/doctor
```

You can also inspect the current configuration:

```text
/config
```

And check the current provider and model:

```text
/provider
/model
```

### `rexo` command not found

Check that:

* Rexo is installed.
* `rexo.exe` exists.
* Its directory is in `PATH`.
* You opened a new terminal after changing `PATH`.

### Provider authentication fails

Check your configured credentials and provider:

```text
/provider
/connect
```

Then verify that the selected model is available from that provider.

### Windows blocks the executable

Only download Rexo from the official GitHub Releases page and verify that you are using an official release.

If Windows displays a security warning, review the publisher and file location before allowing the application to run.

---

# 🧑‍💻 Building Rexo From Source

If you are a developer and want to build Rexo yourself instead of using the packaged Windows release, see:

→ **[[Building From Source](https://chatgpt.com/Development/Building-From-Source)](../Development/Building-From-Source)**

The source build requires the Rust development environment.

---

# ➡️ Next Steps

Rexo is now installed.

Continue with:

**[[First Run](https://chatgpt.com/c/First-Run)](First-Run)**
Complete the initial configuration.

**[[Quick Start](https://chatgpt.com/c/Quick-Start)](Quick-Start)**
Run your first real coding task.

**[[Configuration](https://chatgpt.com/Configuration/Configuration-Overview)](../Configuration/Configuration-Overview)**
Learn how Rexo stores and resolves configuration.

**[[Providers](https://chatgpt.com/Configuration/Providers)](../Configuration/Providers)**
Configure your AI provider and model.