<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🔑 Credentials</h1><p>Credentials are authentication details used by Rexo Code to connect to AI providers and other external services.</p><p>Depending on the provider or integration, credentials may include:</p><ul><li><p>API keys</p></li><li><p>Access tokens</p></li><li><p>Authentication tokens</p></li><li><p>Provider credentials</p></li><li><p>Other secrets required by an external service</p></li></ul><hr><h2>🚀 API Keys</h2><p>The most common credential used by Rexo is an <strong>API key</strong>.</p><p>An API key allows Rexo to authenticate requests sent to an AI provider.</p><p>Example:</p><pre><code class="language-text">API Key
    ↓
Rexo Code
    ↓
AI Provider
    ↓
Model Response
</code></pre><p>The exact credential required depends on the provider you configure.</p><hr><h2>🔐 Where to Store Credentials</h2><p>Credentials should be kept separate from source code whenever possible.</p><p>Recommended options include:</p><ul><li><p>Environment variables</p></li><li><p>Secure credential storage supported by your system</p></li><li><p>Provider-specific authentication mechanisms</p></li><li><p>Local configuration that is excluded from Git</p></li></ul><p>Avoid placing secrets directly inside project files that may be committed to a repository.</p><hr><h2>🌐 Environment Variables</h2><p>Environment variables are a convenient way to provide credentials to Rexo without writing them directly into configuration files.</p><p>For example:</p><pre><code class="language-text">REXO_API_KEY=your_api_key
</code></pre><p>The exact variable name depends on the provider and configuration supported by Rexo.</p><p>See <a href="https://chatgpt.com/c/6ab35cda-51c0-83e8-a93a-395511f944c0#">Environment Variables</a> for setup instructions.</p><hr><h2>🧩 Provider Credentials</h2><p>Different providers may require different authentication methods.</p><p>A provider may use:</p>
Credential | Purpose
-- | --
API Key | Authenticate API requests
Access Token | Authenticate an authorized session
Custom Token | Provider-specific authentication
Endpoint + Key | Authenticate against a custom API endpoint

<p>Always use the authentication method documented by the provider.</p><hr><h2>🔒 Protect Your Credentials</h2><p>Treat credentials like passwords.</p><h3>Do</h3><ul><li><p>Keep credentials private.</p></li><li><p>Store secrets outside source code.</p></li><li><p>Use environment variables where appropriate.</p></li><li><p>Rotate credentials if they are exposed.</p></li><li><p>Give credentials only the permissions they require.</p></li></ul><h3>Don't</h3><ul><li><p>Commit API keys to Git.</p></li><li><p>Upload credentials to GitHub.</p></li><li><p>Share credentials in screenshots.</p></li><li><p>Paste secrets into public issues or Discord messages.</p></li><li><p>Include credentials in example configuration files.</p></li></ul><blockquote><p>⚠️ <strong>Never publish a real API key in your repository.</strong></p></blockquote><hr><h2>🧪 Example</h2><p>Instead of putting a secret directly into a project:</p><pre><code class="language-text">api_key = "sk-your-real-key"
</code></pre><p>use an environment variable:</p><pre><code class="language-text">REXO_API_KEY=your_api_key
</code></pre><p>Then configure Rexo to use that environment variable.</p><p>This keeps the secret outside the project source code.</p><hr><h2>🚨 If a Credential Is Exposed</h2><p>If an API key or other credential is accidentally published:</p><ol><li><p><strong>Revoke or rotate the credential immediately.</strong></p></li><li><p>Remove it from the exposed location.</p></li><li><p>Create a replacement credential.</p></li><li><p>Update your Rexo configuration.</p></li><li><p>Check the provider for unexpected usage if available.</p></li></ol><p>Simply deleting the key from the latest commit may not be enough because it can remain in Git history.</p><hr><h2>🛡️ Credentials and Git</h2><p>Before pushing a project to GitHub, check for:</p><pre><code class="language-text">.env
.env.*
API keys
Access tokens
Passwords
Private credentials
Provider secrets
</code></pre><p>Use <code inline="">.gitignore</code> where appropriate:</p><pre><code class="language-gitignore">.env
.env.*
</code></pre><p>Never use real credentials in documentation examples.</p><hr><h2>📚 Related Pages</h2><ul><li><p><a href="https://chatgpt.com/c/6ab35cda-51c0-83e8-a93a-395511f944c0#">Configuration Overview</a></p></li><li><p><a href="https://chatgpt.com/c/6ab35cda-51c0-83e8-a93a-395511f944c0#">Global Configuration</a></p></li><li><p><a href="https://chatgpt.com/c/6ab35cda-51c0-83e8-a93a-395511f944c0#">Workspace Configuration</a></p></li><li><p><a href="https://chatgpt.com/c/6ab35cda-51c0-83e8-a93a-395511f944c0#">Environment Variables</a></p></li><li><p><a href="https://chatgpt.com/c/6ab35cda-51c0-83e8-a93a-395511f944c0#">Providers</a></p></li><li><p><a href="https://chatgpt.com/c/6ab35cda-51c0-83e8-a93a-395511f944c0#">Models</a></p></li></ul></body></html><!--EndFragment-->
</body>
</html># 🔑 Credentials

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

See [[Environment Variables](https://chatgpt.com/c/6ab35cda-51c0-83e8-a93a-395511f944c0#)](#) for setup instructions.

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

* [[Configuration Overview](https://chatgpt.com/c/6ab35cda-51c0-83e8-a93a-395511f944c0#)](#)
* [[Global Configuration](https://chatgpt.com/c/6ab35cda-51c0-83e8-a93a-395511f944c0#)](#)
* [[Workspace Configuration](https://chatgpt.com/c/6ab35cda-51c0-83e8-a93a-395511f944c0#)](#)
* [[Environment Variables](https://chatgpt.com/c/6ab35cda-51c0-83e8-a93a-395511f944c0#)](#)
* [[Providers](https://chatgpt.com/c/6ab35cda-51c0-83e8-a93a-395511f944c0#)](#)
* [[Models](https://chatgpt.com/c/6ab35cda-51c0-83e8-a93a-395511f944c0#)](#)