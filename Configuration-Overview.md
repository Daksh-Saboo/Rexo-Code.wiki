# ⚙️ Configuration Overview

Rexo Code is designed to work out of the box, while still giving you full control over how the agent behaves.

Configuration lets you customize providers, models, API keys, permissions, sessions, commands, skills, MCP servers, and other advanced features.

---

## 🚀 How Configuration Works

Rexo Code can be configured through a combination of:

* **Interactive configuration** — configure Rexo directly from the CLI.
* **Environment variables** — provide API keys and provider settings through your environment.
* **Configuration files** — store persistent settings for your Rexo installation.
* **Custom Commands** — create your own reusable commands.
* **Skills** — extend Rexo with specialized workflows.
* **MCP** — connect Rexo to external tools and services.
* **Hooks** — run custom actions around Rexo events.

You can use only the configuration you need. Rexo does not require a large configuration file to get started.

---

## 🔑 Providers & API Keys

Rexo Code is **provider-agnostic** and supports compatible AI providers through their APIs.

Provider configuration generally includes:

| Setting          | Purpose                                    |
| ---------------- | ------------------------------------------ |
| Provider         | Select the AI service                      |
| Model            | Select the model Rexo should use           |
| API Key          | Authenticate with the provider             |
| Base URL         | Use a custom or OpenAI-compatible endpoint |
| Model Parameters | Customize supported model behavior         |

API keys should be stored securely and should **never be committed to a Git repository**.

See:

* [Providers](Providers)
* [Models](Models)
* [API Keys](Credentials)
* [Environment Variables](Environment-Variables)

---

## 🧠 Agent Behavior

Rexo's behavior can be customized through features such as:

### Permissions

Control what actions Rexo can perform and when confirmation is required.

### Context

Manage the amount of conversation and project information available to the agent.

### Compact

Reduce an oversized context while preserving the information needed to continue working.

### Sessions

Keep work available across multiple Rexo sessions and resume previous work when needed.

### Output Formats

Control how generated output is presented by Rexo.

---

## 🧩 Extending Rexo

Rexo can be extended beyond its built-in commands.

### Custom Commands

Create your own commands and invoke them directly from Rexo.

For example, a user can create a custom command for a frequently repeated workflow instead of manually giving Rexo the same instructions every time.

### Skills

Skills provide reusable specialized instructions and workflows that Rexo can use when performing particular tasks.

### MCP

Model Context Protocol (MCP) allows Rexo to connect to external tools and services through MCP servers.

### Hooks

Hooks allow custom actions to run when specific Rexo events occur.

These features make it possible to adapt Rexo to different development workflows without modifying the Rexo source code.

---

## 💻 Shell & Tool Configuration

Rexo can interact with the operating system through its shell capabilities.

Shell-related configuration can control how commands are executed and how users interact with command execution.

Rexo also provides interactive controls for reviewing and managing tool actions.

See [Shell Mode](Shell-Mode) for details.

---

## 📁 Configuration Scope

Configuration can be separated depending on how you want Rexo to behave.

### User Configuration

Settings that should apply across your Rexo installations and projects.

### Project Configuration

Settings intended for a specific project or repository.

### Environment Configuration

Settings supplied through environment variables, commonly used for API keys, provider endpoints, and deployment-specific values.

---

## 🔒 Security

Configuration can contain sensitive information, especially API keys and credentials.

Follow these rules:

* Never commit API keys to Git.
* Never publish configuration files containing secrets.
* Use environment variables or secure secret storage where appropriate.
* Review custom MCP servers and external tools before enabling them.
* Only grant tools the permissions they actually need.

> **Tip:** If a configuration value contains a secret, treat it like a password.

---

## 🛠️ Recommended Setup

For most users, the setup is simple:

```text
Install Rexo
    ↓
Choose a provider
    ↓
Configure API key
    ↓
Choose a model
    ↓
Start Rexo
    ↓
Customize features as needed
```

You do **not** need to configure every advanced feature before using Rexo.

Start with the provider and model you want to use, then add custom commands, skills, MCP servers, hooks, and other features as your workflow grows.

---

## 📚 Configuration Reference

| Page                      | Description                                  |
| ------------------------- | -------------------------------------------- |
| **Providers**             | Configure AI providers and endpoints         |
| **Models**                | Select and configure models                  |
| **API Keys**              | Configure authentication credentials         |
| **Environment Variables** | Configure Rexo through environment variables |
| **Permissions**           | Control tool and command permissions         |
| **Custom Commands**       | Create reusable Rexo commands                |
| **Skills**                | Add specialized workflows                    |
| **MCP**                   | Connect external tools through MCP           |
| **Hooks**                 | Automate actions around Rexo events          |

---

## 💡 Keep It Simple

Rexo is designed so that advanced configuration is **optional**.

You can start with a basic provider configuration and progressively customize Rexo as your development workflow becomes more advanced.