<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🔐 Environment Variables</h1><p>Environment variables allow you to configure Rexo Code through your operating system or shell without putting sensitive values directly into configuration files.</p><p>They are especially useful for <strong>API keys, provider credentials, custom endpoints, and environment-specific settings</strong>.</p><hr><h2>🚀 Why Use Environment Variables?</h2><p>Environment variables are useful when you want to:</p><ul><li><p>Keep API keys out of configuration files.</p></li><li><p>Use different credentials on different machines.</p></li><li><p>Configure Rexo differently for development and production.</p></li><li><p>Use CI/CD environments.</p></li><li><p>Override configuration without editing project files.</p></li><li><p>Keep secrets outside your Git repository.</p></li></ul><p>For example:</p><pre><code class="language-text">REXO_API_KEY=your_api_key
</code></pre><p>Rexo can read the value from the environment when it needs it.</p><hr><h2>💻 Setting an Environment Variable</h2><p>The exact command depends on your operating system.</p><h3>Windows — PowerShell</h3><pre><code class="language-powershell">$env:REXO_API_KEY="your_api_key"
</code></pre><p>This sets the variable for the current PowerShell session.</p><p>For a persistent user-level variable:</p><pre><code class="language-powershell">[Environment]::SetEnvironmentVariable(
    "REXO_API_KEY",
    "your_api_key",
    "User"
)
</code></pre><p>Restart your terminal after changing persistent environment variables.</p><h3>Windows — Command Prompt</h3><pre><code class="language-cmd">set REXO_API_KEY=your_api_key
</code></pre><p>This applies to the current Command Prompt session.</p><h3>Linux / macOS</h3><pre><code class="language-bash">export REXO_API_KEY="your_api_key"
</code></pre><p>To make it persistent, add the variable to your shell configuration file, such as:</p><pre><code class="language-text">~/.bashrc
~/.zshrc
</code></pre><p>Then reload the shell configuration.</p><hr><h2>🔑 API Keys</h2><p>API keys are one of the most common uses for environment variables.</p><p>Example:</p><pre><code class="language-text">REXO_API_KEY=your_api_key
</code></pre><p>Depending on the provider configuration, you may instead use the provider's specific environment variable.</p><p>Do not assume that every provider uses the same variable name. Check the corresponding provider documentation.</p><hr><h2>🌐 Custom Endpoints</h2><p>Environment variables can also be useful when working with custom or OpenAI-compatible endpoints.</p><p>For example:</p><pre><code class="language-text">REXO_BASE_URL=https://example.com/v1
</code></pre><p>This can allow Rexo to connect to a custom API endpoint when supported by the configured provider.</p><hr><h2>📁 Project <code inline="">.env</code> Files</h2><p>If your workflow uses a <code inline="">.env</code> file, keep secrets out of source control.</p><p>Example:</p><pre><code class="language-env">REXO_API_KEY=your_api_key
REXO_BASE_URL=https://example.com/v1
</code></pre><p>Add sensitive <code inline="">.env</code> files to <code inline="">.gitignore</code>:</p><pre><code class="language-gitignore">.env
.env.*
</code></pre><p><strong>Never commit real API keys or credentials to GitHub.</strong></p><hr><h2>🔄 Environment Variables vs Configuration</h2><p>Environment variables and configuration files serve different purposes.</p>
Method | Best Used For
-- | --
Environment Variables | Secrets, credentials, machine-specific settings
Global Configuration | Personal Rexo defaults
Workspace Configuration | Project-specific settings
CLI Arguments | One-time overrides

<p>A common setup is:</p><pre><code class="language-text">Global Configuration
        │
        ├── Default preferences
        │
Workspace Configuration
        │
        ├── Project settings
        │
Environment Variables
        │
        └── API keys / secrets
</code></pre><hr><h2>🔒 Security</h2><p>Treat environment variables containing credentials like passwords.</p><p><strong>Do:</strong></p><ul><li><p>Keep API keys private.</p></li><li><p>Use environment variables for secrets when appropriate.</p></li><li><p>Use <code inline="">.gitignore</code> for local secret files.</p></li><li><p>Rotate exposed credentials immediately.</p></li></ul><p><strong>Don't:</strong></p><ul><li><p>Commit API keys to Git.</p></li><li><p>Paste private keys into public issues.</p></li><li><p>Share terminal output containing credentials.</p></li><li><p>Store secrets in public configuration files.</p></li></ul><blockquote><p>⚠️ If an API key is accidentally published, revoke or rotate it immediately.</p></blockquote><hr><h2>🧪 Checking a Variable</h2><p>You can check whether a variable exists without displaying its value.</p><h3>PowerShell</h3><pre><code class="language-powershell">if ($env:REXO_API_KEY) {
    "REXO_API_KEY is configured"
} else {
    "REXO_API_KEY is not configured"
}
</code></pre><h3>Linux / macOS</h3><pre><code class="language-bash">if [ -n "$REXO_API_KEY" ]; then
    echo "REXO_API_KEY is configured"
else
    echo "REXO_API_KEY is not configured"
fi
</code></pre><p>Avoid printing the actual secret.</p><hr><h2>🛠️ Troubleshooting</h2><p>If Rexo does not detect an environment variable:</p><ol><li><p>Check that the variable name is correct.</p></li><li><p>Make sure the variable is set in the same environment where Rexo is running.</p></li><li><p>Restart the terminal after creating a persistent variable.</p></li><li><p>Check for spelling or capitalization differences.</p></li><li><p>Make sure the API key itself is valid.</p></li><li><p>Check the provider's configuration requirements.</p></li></ol><p>For Windows, remember that a variable created in one terminal session may not automatically appear in another session.</p><hr><h2>📚 Related Pages</h2><ul><li><p><a href="https://chatgpt.com/c/6ab35cda-51c0-83e8-a93a-395511f944c0#">Configuration Overview</a></p></li><li><p><a href="https://chatgpt.com/c/6ab35cda-51c0-83e8-a93a-395511f944c0#">Global Configuration</a></p></li><li><p><a href="https://chatgpt.com/c/6ab35cda-51c0-83e8-a93a-395511f944c0#">Workspace Configuration</a></p></li><li><p><a href="https://chatgpt.com/c/6ab35cda-51c0-83e8-a93a-395511f944c0#">Providers</a></p></li><li><p><a href="https://chatgpt.com/c/6ab35cda-51c0-83e8-a93a-395511f944c0#">Models</a></p></li><li><p><a href="https://chatgpt.com/c/6ab35cda-51c0-83e8-a93a-395511f944c0#">API Keys</a></p></li><li><p><a href="https://chatgpt.com/c/6ab35cda-51c0-83e8-a93a-395511f944c0#">Troubleshooting</a></p></li></ul></body></html><!--EndFragment-->
</body>
</html># 🔐 Environment Variables

Environment variables allow you to configure Rexo Code through your operating system or shell without putting sensitive values directly into configuration files.

They are especially useful for **API keys, provider credentials, custom endpoints, and environment-specific settings**.

---

## 🚀 Why Use Environment Variables?

Environment variables are useful when you want to:

* Keep API keys out of configuration files.
* Use different credentials on different machines.
* Configure Rexo differently for development and production.
* Use CI/CD environments.
* Override configuration without editing project files.
* Keep secrets outside your Git repository.

For example:

```text
REXO_API_KEY=your_api_key
```

Rexo can read the value from the environment when it needs it.

---

## 💻 Setting an Environment Variable

The exact command depends on your operating system.

### Windows — PowerShell

```powershell
$env:REXO_API_KEY="your_api_key"
```

This sets the variable for the current PowerShell session.

For a persistent user-level variable:

```powershell
[Environment]::SetEnvironmentVariable(
    "REXO_API_KEY",
    "your_api_key",
    "User"
)
```

Restart your terminal after changing persistent environment variables.

### Windows — Command Prompt

```cmd
set REXO_API_KEY=your_api_key
```

This applies to the current Command Prompt session.

### Linux / macOS

```bash
export REXO_API_KEY="your_api_key"
```

To make it persistent, add the variable to your shell configuration file, such as:

```text
~/.bashrc
~/.zshrc
```

Then reload the shell configuration.

---

## 🔑 API Keys

API keys are one of the most common uses for environment variables.

Example:

```text
REXO_API_KEY=your_api_key
```

Depending on the provider configuration, you may instead use the provider's specific environment variable.

Do not assume that every provider uses the same variable name. Check the corresponding provider documentation.

---

## 🌐 Custom Endpoints

Environment variables can also be useful when working with custom or OpenAI-compatible endpoints.

For example:

```text
REXO_BASE_URL=https://example.com/v1
```

This can allow Rexo to connect to a custom API endpoint when supported by the configured provider.

---

## 📁 Project `.env` Files

If your workflow uses a `.env` file, keep secrets out of source control.

Example:

```env
REXO_API_KEY=your_api_key
REXO_BASE_URL=https://example.com/v1
```

Add sensitive `.env` files to `.gitignore`:

```gitignore
.env
.env.*
```

**Never commit real API keys or credentials to GitHub.**

---

## 🔄 Environment Variables vs Configuration

Environment variables and configuration files serve different purposes.

| Method                      | Best Used For                                   |
| --------------------------- | ----------------------------------------------- |
| **Environment Variables**   | Secrets, credentials, machine-specific settings |
| **Global Configuration**    | Personal Rexo defaults                          |
| **Workspace Configuration** | Project-specific settings                       |
| **CLI Arguments**           | One-time overrides                              |

A common setup is:

```text
Global Configuration
        │
        ├── Default preferences
        │
Workspace Configuration
        │
        ├── Project settings
        │
Environment Variables
        │
        └── API keys / secrets
```

---

## 🔒 Security

Treat environment variables containing credentials like passwords.

**Do:**

* Keep API keys private.
* Use environment variables for secrets when appropriate.
* Use `.gitignore` for local secret files.
* Rotate exposed credentials immediately.

**Don't:**

* Commit API keys to Git.
* Paste private keys into public issues.
* Share terminal output containing credentials.
* Store secrets in public configuration files.

> ⚠️ If an API key is accidentally published, revoke or rotate it immediately.

---

## 🧪 Checking a Variable

You can check whether a variable exists without displaying its value.

### PowerShell

```powershell
if ($env:REXO_API_KEY) {
    "REXO_API_KEY is configured"
} else {
    "REXO_API_KEY is not configured"
}
```

### Linux / macOS

```bash
if [ -n "$REXO_API_KEY" ]; then
    echo "REXO_API_KEY is configured"
else
    echo "REXO_API_KEY is not configured"
fi
```

Avoid printing the actual secret.

---

## 🛠️ Troubleshooting

If Rexo does not detect an environment variable:

1. Check that the variable name is correct.
2. Make sure the variable is set in the same environment where Rexo is running.
3. Restart the terminal after creating a persistent variable.
4. Check for spelling or capitalization differences.
5. Make sure the API key itself is valid.
6. Check the provider's configuration requirements.

For Windows, remember that a variable created in one terminal session may not automatically appear in another session.

---

## 📚 Related Pages

* [[Configuration Overview](https://chatgpt.com/c/6ab35cda-51c0-83e8-a93a-395511f944c0#)](#)
* [[Global Configuration](https://chatgpt.com/c/6ab35cda-51c0-83e8-a93a-395511f944c0#)](#)
* [[Workspace Configuration](https://chatgpt.com/c/6ab35cda-51c0-83e8-a93a-395511f944c0#)](#)
* [[Providers](https://chatgpt.com/c/6ab35cda-51c0-83e8-a93a-395511f944c0#)](#)
* [[Models](https://chatgpt.com/c/6ab35cda-51c0-83e8-a93a-395511f944c0#)](#)
* [[API Keys](https://chatgpt.com/c/6ab35cda-51c0-83e8-a93a-395511f944c0#)](#)
* [[Troubleshooting](https://chatgpt.com/c/6ab35cda-51c0-83e8-a93a-395511f944c0#)](#)