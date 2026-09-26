# 🔑 Credentials

Credentials are authentication details used by Rexo Code to connect to AI providers and other external services.

Depending on the provider or integration, credentials may include:

* API keys
* Access tokens
* Authentication tokens
* Provider credentials
* Other secrets required by an external service

---

## 🚀 API Keys

The most common credential used by Rexo is an **API key**.

An API key allows Rexo to authenticate requests sent to an AI provider.

Example:

```text
API Key
    ↓
Rexo Code
    ↓
AI Provider
    ↓
Model Response
```

The exact credential required depends on the provider you configure.

---

## 🔐 Where to Store Credentials

Credentials should be kept separate from source code whenever possible.

Recommended options include:

* Environment variables
* Secure credential storage supported by your system
* Provider-specific authentication mechanisms
* Local configuration that is excluded from Git

Avoid placing secrets directly inside project files that may be committed to a repository.

---

## 🌐 Environment Variables

Environment variables are a convenient way to provide credentials to Rexo without writing them directly into configuration files.

For example:

```text
REXO_API_KEY=your_api_key
```

The exact variable name depends on the provider and configuration supported by Rexo.

See [Environment Variables](Environment-Variables) for setup instructions.

---

## 🧩 Provider Credentials

Different providers may require different authentication methods.

A provider may use:

| Credential         | Purpose                                    |
| ------------------ | ------------------------------------------ |
| **API Key**        | Authenticate API requests                  |
| **Access Token**   | Authenticate an authorized session         |
| **Custom Token**   | Provider-specific authentication           |
| **Endpoint + Key** | Authenticate against a custom API endpoint |

Always use the authentication method documented by the provider.

---

## 🔒 Protect Your Credentials

Treat credentials like passwords.

### Do

* Keep credentials private.
* Store secrets outside source code.
* Use environment variables where appropriate.
* Rotate credentials if they are exposed.
* Give credentials only the permissions they require.

### Don't

* Commit API keys to Git.
* Upload credentials to GitHub.
* Share credentials in screenshots.
* Paste secrets into public issues or Discord messages.
* Include credentials in example configuration files.

> ⚠️ **Never publish a real API key in your repository.**

---

## 🧪 Example

Instead of putting a secret directly into a project:

```text
api_key = "sk-your-real-key"
```

use an environment variable:

```text
REXO_API_KEY=your_api_key
```

Then configure Rexo to use that environment variable.

This keeps the secret outside the project source code.

---

## 🚨 If a Credential Is Exposed

If an API key or other credential is accidentally published:

1. **Revoke or rotate the credential immediately.**
2. Remove it from the exposed location.
3. Create a replacement credential.
4. Update your Rexo configuration.
5. Check the provider for unexpected usage if available.

Simply deleting the key from the latest commit may not be enough because it can remain in Git history.

---

## 🛡️ Credentials and Git

Before pushing a project to GitHub, check for:

```text
.env
.env.*
API keys
Access tokens
Passwords
Private credentials
Provider secrets
```

Use `.gitignore` where appropriate:

```gitignore
.env
.env.*
```

Never use real credentials in documentation examples.

---

## 📚 Related Pages

* [Configuration Overview](Configuration-Overview)
* [Global Configuration](Global-Configuration)
* [Workspace Configuration](Configuration-Overview)
* [Environment Variables](Environment-Variables)
* [Providers](Providers)
* [Models](Models)