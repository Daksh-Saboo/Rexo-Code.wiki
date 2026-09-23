# 🔌 MCP

Rexo supports the **Model Context Protocol (MCP)**, allowing the agent to connect to external tools and services through MCP servers.

## ⚡ What MCP Enables

MCP can extend Rexo with additional capabilities such as:

* External tools
* Custom integrations
* Additional data sources
* Project-specific workflows

## 🧩 MCP Servers

Rexo communicates with MCP servers using the supported MCP protocol.

A configured server can expose tools that Rexo can use during an interaction.

## ⚙️ Configuration

MCP configuration is handled through Rexo's configuration system.

See [MCP Reference](https://github.com/Daksh-Saboo/Rexo-Code/wiki/MCP-Reference)for configuration and protocol details.

## 🔐 Security

Only connect MCP servers that you trust. MCP tools may have access to files, services, or other resources depending on how the server is configured.