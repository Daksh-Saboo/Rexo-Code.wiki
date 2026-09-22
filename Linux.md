# 🐧 Linux Installation

This guide explains how to install **Rexo Code on Linux** using a packaged release or by building it from source.

Rexo Code provides native Linux builds and can be run directly from the terminal.

---

## 📋 Requirements

Before installing Rexo Code, make sure you have:

* A supported Linux distribution
* A supported Rexo Code Linux release
* A terminal
* An AI provider and model
* The required credentials for your provider

You do **not** need Rust installed when using a packaged Rexo release.

---

# 📥 1. Download Rexo Code

Download the latest release from:

**[[Rexo Code Releases](https://github.com/Daksh-Saboo/Rexo-Code/releases)](https://github.com/Daksh-Saboo/Rexo-Code/releases)**

Open the latest release and find the Linux package under **Assets**.

Download the package matching your system architecture.

> **Tip:** If you are unsure which architecture your system uses, run:
>
> ```bash
> uname -m
> ```
>
> Common results include `x86_64` for 64-bit Intel/AMD systems and `aarch64` for 64-bit ARM systems.

---

# 📦 2. Extract the Release

If the downloaded release is an archive, extract it:

```bash
tar -xf <rexo-release>.tar.gz
```

Then enter the extracted directory:

```bash
cd <rexo-directory>
```

You should find the Rexo executable inside the release.

For example:

```text
rexo
```

---

# 🔐 3. Make Rexo Executable

If Linux does not already mark the binary as executable, run:

```bash
chmod +x rexo
```

Then test it directly:

```bash
./rexo --help
```

If the help output appears, the binary is working.

---

# 🛣️ 4. Add Rexo to Your PATH

For a user-local installation, you can place the executable in:

```text
~/.local/bin/
```

For example:

```bash
mkdir -p ~/.local/bin
cp rexo ~/.local/bin/rexo
chmod +x ~/.local/bin/rexo
```

Make sure `~/.local/bin` is in your `PATH`.

Check:

```bash
echo "$PATH"
```

If necessary, add it to your shell configuration.

### Bash

```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

### Zsh

```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

Then verify:

```bash
rexo --help
```

---

# 🔎 5. Verify the Installation

Run:

```bash
rexo --help
```

You can also check the available tools:

```bash
rexo --list-tools
```

If both commands work, Rexo is available from your terminal.

You can verify which executable is being used with:

```bash
which rexo
```

---

# 🚀 6. Start Rexo

Launch Rexo with:

```bash
rexo
```

On the first launch, Rexo will guide you through its initial setup.

Depending on your configuration, you may be asked to select or configure:

* Provider
* Model
* API credentials
* Base URL
* Workspace

---

# 🧙 7. First-Launch Configuration

Rexo provides commands for managing providers, models, credentials, and configuration.

Useful commands include:

```text
/provider
/providers
/model
/models
/connect
/config
```

You can also specify a provider or model when starting Rexo:

```bash
rexo --provider <provider>
```

```bash
rexo --model <model>
```

For more information:

→ **[[Providers](https://chatgpt.com/Configuration/Providers)](../Configuration/Providers)**

→ **[[Models](https://chatgpt.com/Configuration/Models)](../Configuration/Models)**

→ **[[Credentials](https://chatgpt.com/Configuration/Credentials)](../Configuration/Credentials)**

---

# 📁 8. Open a Project

Rexo operates within a workspace.

The simplest approach is to enter your project directory:

```bash
cd ~/Projects/my-project
```

Then start Rexo:

```bash
rexo
```

You can also specify a workspace directly:

```bash
rexo -C ~/Projects/my-project
```

For example:

```bash
rexo -C ~/Projects/my-app
```

---

# 🛡️ 9. Workspace Security

Rexo applies security boundaries around the active workspace.

The security system includes:

* Workspace filesystem boundaries
* Workspace trust
* Permission controls
* Command-risk classification
* Tool execution controls

These controls are designed to keep agent operations within the intended project boundaries and require permission for operations that need user approval.

Learn more:

→ **[[Security Model](https://chatgpt.com/Security/Security-Model)](../Security/Security-Model)**

→ **[[Workspace Boundaries](https://chatgpt.com/Security/Workspace-Boundaries)](../Security/Workspace-Boundaries)**

→ **[[Permission Engine](https://chatgpt.com/Security/Permission-Engine)](../Security/Permission-Engine)**

---

# ⚡ 10. Run Your First Task

Once Rexo is running inside your project, give it a task.

For example:

```text
Find where authentication is implemented
```

Or:

```text
Find all API endpoints and explain how authentication works
```

You can also request code changes:

```text
Add error handling to the login flow and update the tests
```

Rexo can inspect your project, search files, use its available tools, propose or apply edits, and execute commands according to its permission system.

---

# 🖥️ 11. Headless Usage

Rexo can also be used without the interactive interface.

Run a task directly:

```bash
rexo "find where authentication is implemented"
```

For JSON output:

```bash
rexo "fix the failing test" --output json
```

Supported output modes include:

```text
text
json
jsonl
```

---

# 🔧 12. Useful Linux Commands

### Show help

```bash
rexo --help
```

### Specify a workspace

```bash
rexo -C /path/to/project
```

### Specify a provider

```bash
rexo --provider <provider>
```

### Specify a model

```bash
rexo --model <model>
```

### Specify a base URL

```bash
rexo --base-url <url>
```

### List available tools

```bash
rexo --list-tools
```

### Skip the intro

```bash
rexo --no-intro
```

### Non-interactive mode

```bash
rexo --non-interactive
```

---

# 🩺 13. Troubleshooting

If Rexo is installed but something is not working, start with:

```text
/doctor
```

You can also inspect the configuration:

```text
/config
```

And check your provider and model:

```text
/provider
/model
```

### `rexo: command not found`

Check:

```bash
which rexo
```

If nothing is returned, verify that the directory containing `rexo` is included in your `PATH`.

For a user-local installation:

```bash
echo "$HOME/.local/bin"
```

Then check:

```bash
ls -l ~/.local/bin/rexo
```

If necessary, restart your terminal after modifying your shell configuration.

---

### `Permission denied`

If Linux refuses to execute the binary:

```bash
chmod +x rexo
```

Then try:

```bash
./rexo --help
```

If you installed it into `~/.local/bin`:

```bash
chmod +x ~/.local/bin/rexo
```

---

### Provider authentication errors

Check the configured provider:

```text
/provider
```

Reconnect or configure credentials:

```text
/connect
```

Then verify the selected model:

```text
/model
```

See **[[Credentials](https://chatgpt.com/Configuration/Credentials)](../Configuration/Credentials)** and **[[Providers](https://chatgpt.com/Configuration/Providers)](../Configuration/Providers)** for provider-specific configuration.

---

# 🧑‍💻 Building From Source

Developers can build Rexo Code directly from the source repository.

Clone the repository:

```bash
git clone https://github.com/Daksh-Saboo/Rexo-Code.git
cd Rexo-Code
```

Check the project:

```bash
cargo check
```

Build the release:

```bash
cargo build --release
```

Run Rexo from the source tree:

```bash
cargo run
```

For the complete development workflow:

→ **[[Building From Source](https://chatgpt.com/Development/Building-From-Source)](../Development/Building-From-Source)**

---

# 📚 Next Steps

Rexo is now installed on Linux.

Continue with:

**[[First Run](https://chatgpt.com/c/First-Run)](First-Run)**
Complete the initial setup.

**[[Quick Start](https://chatgpt.com/c/Quick-Start)](Quick-Start)**
Run your first coding task.

**[[Configuration](https://chatgpt.com/Configuration/Configuration-Overview)](../Configuration/Configuration-Overview)**
Learn how Rexo configuration works.

**[[Providers](https://chatgpt.com/Configuration/Providers)](../Configuration/Providers)**
Configure your AI provider and model.

**[[Security](https://chatgpt.com/Security/Security-Model)](../Security/Security-Model)**
Understand Rexo's security model.