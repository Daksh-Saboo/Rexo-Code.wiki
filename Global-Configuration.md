<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🌐 Global Configuration</h1><p>Global configuration controls how Rexo Code behaves across your system.</p><p>These settings are useful when you want the same provider, model, API settings, commands, skills, or preferences to be available across multiple projects.</p><hr><h2>📌 What Is Global Configuration?</h2><p>Global configuration contains settings that are not limited to a single project.</p><p>For example, you can configure:</p><ul><li><p>Default AI provider</p></li><li><p>Default model</p></li><li><p>API endpoints</p></li><li><p>Authentication settings</p></li><li><p>Global custom commands</p></li><li><p>Global skills</p></li><li><p>MCP servers</p></li><li><p>General Rexo preferences</p></li></ul><p>Once configured globally, these settings can be used whenever you launch Rexo.</p><hr><h2>📂 Global vs Project Configuration</h2><p>Rexo can separate configuration based on its scope.</p>
Configuration | Applies To
-- | --
Global | All Rexo projects and sessions
Project | A specific project or repository
Environment | Settings supplied through environment variables

<p>Use <strong>global configuration</strong> for preferences you want everywhere.</p><p>Use <strong>project configuration</strong> when a setting should only affect one repository.</p><hr><h2>🔑 Common Global Settings</h2><p>Typical global configuration may include:</p><pre><code class="language-text">Provider
Model
API Endpoint
Authentication
Custom Commands
Skills
MCP Servers
General Preferences
</code></pre><p>This allows you to configure Rexo once instead of repeating the same setup for every project.</p><hr><h2>🧩 Global Custom Commands</h2><p>Custom commands can be configured globally so they are available across your projects.</p><p>For example:</p><pre><code class="language-text">/project-review
</code></pre><p>could be created as a reusable command for reviewing code.</p><p>After configuring it globally, the command can be used from any Rexo project where the global configuration is available.</p><p>See <a href="https://chatgpt.com/c/6ab35cda-51c0-83e8-a93a-395511f944c0#">Custom Commands</a> for more information.</p><hr><h2>🧠 Global Skills</h2><p>Skills can also be configured globally.</p><p>A global skill can provide reusable instructions or workflows that you want Rexo to have access to across different projects.</p><p>This is useful for workflows such as:</p><ul><li><p>Code review</p></li><li><p>Documentation</p></li><li><p>Testing</p></li><li><p>Security checks</p></li><li><p>Project analysis</p></li><li><p>Custom development workflows</p></li></ul><p>See <a href="https://chatgpt.com/c/6ab35cda-51c0-83e8-a93a-395511f944c0#">Skills</a> for more information.</p><hr><h2>🔌 Global MCP Servers</h2><p>MCP servers configured globally can provide external tools and services to Rexo across multiple projects.</p><p>For example:</p><pre><code class="language-text">Rexo
 ├── Global MCP Server
 │    ├── Tool A
 │    ├── Tool B
 │    └── Tool C
 │
 ├── Project A
 └── Project B
</code></pre><p>Only enable MCP servers you trust and understand, especially when they can access files, execute commands, or interact with external services.</p><p>See <a href="https://chatgpt.com/c/6ab35cda-51c0-83e8-a93a-395511f944c0#">MCP</a> for more information.</p><hr><h2>🔒 Keep Secrets Secure</h2><p>Global configuration may contain sensitive information such as API keys or credentials.</p><p><strong>Never commit global configuration containing secrets to a public repository.</strong></p><p>For sensitive values, prefer environment variables or another secure secret-management method supported by your environment.</p><hr><h2>⚙️ When Should You Use Global Configuration?</h2><p>Use global configuration when:</p><ul><li><p>You use the same AI provider across projects.</p></li><li><p>You have a preferred default model.</p></li><li><p>You want custom commands available everywhere.</p></li><li><p>You want reusable skills across projects.</p></li><li><p>You use the same MCP servers across projects.</p></li><li><p>You want consistent Rexo behavior.</p></li></ul><p>Use project configuration when a setting is specific to one repository.</p><hr><h2>💡 Example</h2><p>You might configure:</p><pre><code class="language-text">Global
├── Provider: Your preferred provider
├── Model: Your preferred model
├── Custom Commands
│   ├── /review
│   └── /test
├── Skills
│   └── security-review
└── MCP
    └── filesystem
</code></pre><p>Then each project can use those global capabilities without recreating the configuration.</p><hr><h2>📚 Related Pages</h2><ul><li><p><a href="https://chatgpt.com/c/6ab35cda-51c0-83e8-a93a-395511f944c0#">Configuration Overview</a></p></li><li><p><a href="https://chatgpt.com/c/6ab35cda-51c0-83e8-a93a-395511f944c0#">Project Configuration</a></p></li><li><p><a href="https://chatgpt.com/c/6ab35cda-51c0-83e8-a93a-395511f944c0#">Environment Variables</a></p></li><li><p><a href="https://chatgpt.com/c/6ab35cda-51c0-83e8-a93a-395511f944c0#">Providers</a></p></li><li><p><a href="https://chatgpt.com/c/6ab35cda-51c0-83e8-a93a-395511f944c0#">Models</a></p></li><li><p><a href="https://chatgpt.com/c/6ab35cda-51c0-83e8-a93a-395511f944c0#">Custom Commands</a></p></li><li><p><a href="https://chatgpt.com/c/6ab35cda-51c0-83e8-a93a-395511f944c0#">Skills</a></p></li><li><p><a href="https://chatgpt.com/c/6ab35cda-51c0-83e8-a93a-395511f944c0#">MCP</a></p></li></ul></body></html><!--EndFragment-->
</body>
</html># 🌐 Global Configuration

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

[MCP](https://chatgpt.com/c/6ab35cda-51c0-83e8-a93a-395511f944c0#) servers configured globally can provide external tools and services to Rexo across multiple projects.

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

See [MCP](#) for more information.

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

* [[Configuration Overview](https://chatgpt.com/c/6ab35cda-51c0-83e8-a93a-395511f944c0#)](#)
* [[Project Configuration](https://chatgpt.com/c/6ab35cda-51c0-83e8-a93a-395511f944c0#)](#)
* [[Environment Variables](https://chatgpt.com/c/6ab35cda-51c0-83e8-a93a-395511f944c0#)](#)
* [[Providers](https://chatgpt.com/c/6ab35cda-51c0-83e8-a93a-395511f944c0#)](#)
* [[Models](https://chatgpt.com/c/6ab35cda-51c0-83e8-a93a-395511f944c0#)](#)
* [[Custom Commands](https://chatgpt.com/c/6ab35cda-51c0-83e8-a93a-395511f944c0#)](#)
* [[Skills](https://chatgpt.com/c/6ab35cda-51c0-83e8-a93a-395511f944c0#)](#)
* [[MCP](https://chatgpt.com/c/6ab35cda-51c0-83e8-a93a-395511f944c0#)](#)