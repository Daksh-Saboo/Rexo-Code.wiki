# 🏗️ Architecture

Rexo Code is a **Rust-based terminal AI coding agent** designed around an interactive agent loop.

## 🔄 High-Level Flow

```text
User
  ↓
Rexo CLI
  ↓
Agent Loop
  ↓
Model Provider
  ↓
Tool Calls
  ├── Files
  ├── Shell
  ├── Tasks
  ├── MCP
  └── Other Tools
  ↓
Result
  ↓
Terminal
```

## 🧠 Core Components

### CLI

Handles user input, terminal interaction, commands, keyboard controls, and output.

### Agent

Coordinates the reasoning loop between the user, model, and available tools.

### Providers

Connects Rexo to supported AI model APIs and compatible endpoints.

### Tools

Allow the agent to interact with the development environment, including files and shell commands.

### MCP

Provides support for external tools and services through the Model Context Protocol.

### Configuration

Rexo uses configuration files and environment variables to control providers, models, and other settings.

## 🦀 Technology

Rexo is built primarily with:

* **Rust**
* **Cargo**
* **Terminal-based UI**
* **OpenAI-compatible APIs**
* **MCP**

## 🔗 Related Pages

* **[Configuration](https://github.com/Daksh-Saboo/Rexo-Code/wiki/Configuration-Overview)**
* **[Providers](https://github.com/Daksh-Saboo/Rexo-Code/wiki/Providers)**
* **[MCP](https://github.com/Daksh-Saboo/Rexo-Code/wiki/MCP)**
* **[Building From Source](https://github.com/Daksh-Saboo/Rexo-Code/wiki/Building-From-Source)**