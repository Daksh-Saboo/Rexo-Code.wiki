# 🔐 Environment Variables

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

* [Configuration Overview](Configuration-Overview)
* [Global Configuration](Global-Configuration)
* [Workspace Configuration](Configuration-Overview)
* [Providers](Providers)
* [Models](Models)
* [API Keys](Credentials)
* [Troubleshooting](Common-Problems)