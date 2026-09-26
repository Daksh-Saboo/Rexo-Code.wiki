# 🌐 Global Configuration

Global configuration controls how Rexo Code behaves across your system.

These settings are useful when you want the same provider, model, API settings, commands, skills, or preferences to be available across multiple projects.

---

## 📌 What Is Global Configuration?

Global configuration contains settings that are not limited to a single project.

For example, you can configure:

* Default AI provider
* Default model
* API endpoints
* Authentication settings
* Global custom commands
* Global skills
* MCP servers
* General Rexo preferences

Once configured globally, these settings can be used whenever you launch Rexo.

---

## 📂 Global vs Project Configuration

Rexo can separate configuration based on its scope.

| Configuration   | Applies To                                      |
| --------------- | ----------------------------------------------- |
| **Global**      | All Rexo projects and sessions                  |
| **Project**     | A specific project or repository                |
| **Environment** | Settings supplied through environment variables |

Use **global configuration** for preferences you want everywhere.

Use **project configuration** when a setting should only affect one repository.

---

## 🔑 Common Global Settings

Typical global configuration may include:

```text
Provider
Model
API Endpoint
Authentication
Custom Commands
Skills
MCP Servers
General Preferences
```

This allows you to configure Rexo once instead of repeating the same setup for every project.

---

## 🔌 Global MCP Servers

[MCP](MCP) servers configured globally can provide external tools and services to Rexo across multiple projects.

For example:

```text
Rexo
 ├── Global MCP Server
 │    ├── Tool A
 │    ├── Tool B
 │    └── Tool C
 │
 ├── Project A
 └── Project B
```

Only enable MCP servers you trust and understand, especially when they can access files, execute commands, or interact with external services.

See [MCP](MCP) for more information.

---

## 🔒 Keep Secrets Secure

Global configuration may contain sensitive information such as API keys or credentials.

**Never commit global configuration containing secrets to a public repository.**

For sensitive values, prefer environment variables or another secure secret-management method supported by your environment.

---

## ⚙️ When Should You Use Global Configuration?

Use global configuration when:

* You use the same AI provider across projects.
* You have a preferred default model.
* You want custom commands available everywhere.
* You want reusable skills across projects.
* You use the same MCP servers across projects.
* You want consistent Rexo behavior.

Use project configuration when a setting is specific to one repository.

---

## 💡 Example

You might configure:

```text
Global
├── Provider: Your preferred provider
├── Model: Your preferred model
├── Custom Commands
│   ├── /review
│   └── /test
├── Skills
│   └── security-review
└── MCP
    └── filesystem
```

Then each project can use those global capabilities without recreating the configuration.

---

## 📚 Related Pages

* [Configuration Overview](Configuration-Overview)
* [Project Configuration](Configuration-Overview)
* [Environment Variables](Environment-Variables)
* [Providers](Providers)
* [Models](Models)
* [MCP](MCP)