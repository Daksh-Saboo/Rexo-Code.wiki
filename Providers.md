<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🤖 Providers</h1><p>Rexo Code is designed to be <strong>provider-agnostic</strong>, allowing you to connect it to different AI providers and compatible API endpoints.</p><p>A provider determines where Rexo sends requests and which models are available to the agent.</p><hr><h2>🧠 What Is a Provider?</h2><p>An AI provider is the service that supplies the model Rexo uses.</p><p>The basic flow is:</p><pre><code class="language-text">Rexo Code
    ↓
Provider
    ↓
AI Model
    ↓
Response
</code></pre><p>Rexo handles the coding-agent workflow, while the configured provider handles model inference.</p><hr><h2>⚙️ Provider Configuration</h2><p>A provider configuration generally contains:</p>
Setting | Purpose
-- | --
Provider | Selects the AI service
Model | Selects the model to use
API Key | Authenticates requests
Base URL | Specifies the API endpoint when required
Additional Settings | Provider-specific configuration

<p>The exact settings depend on the provider and API format being used.</p><hr><h2>🔑 Authentication</h2><p>Most providers require authentication before Rexo can make requests.</p><p>Common authentication methods include:</p><ul><li><p>API keys</p></li><li><p>Access tokens</p></li><li><p>Provider-specific credentials</p></li></ul><p>Credentials should be stored securely.</p><p>See <a href="https://chatgpt.com/c/6ab35cda-51c0-83e8-a93a-395511f944c0#">Credentials</a> for more information.</p><hr><h2>🌐 API Endpoints</h2><p>Some providers allow requests to be sent through a custom or OpenAI-compatible endpoint.</p><p>A provider configuration may therefore contain a base URL such as:</p><pre><code class="language-text">https://example.com/v1
</code></pre><p>Custom endpoints can be useful for:</p><ul><li><p>Self-hosted models</p></li><li><p>OpenAI-compatible services</p></li><li><p>Local inference servers</p></li><li><p>Proxies</p></li><li><p>Custom deployments</p></li></ul><p>Only use endpoints that you trust.</p><hr><h2>🧩 OpenAI-Compatible Providers</h2><p>Rexo can work with providers that expose an <strong>OpenAI-compatible API</strong>, where supported by the configured integration.</p><p>The general structure is:</p><pre><code class="language-text">Rexo Code
    ↓
OpenAI-Compatible API
    ↓
Provider
    ↓
Model
</code></pre><p>This allows compatible services to be used without requiring Rexo to be tightly coupled to a single AI provider.</p><hr><h2>🤖 Models</h2><p>A provider can expose multiple models.</p><p>For example:</p><pre><code class="language-text">Provider
├── Model A
├── Model B
└── Model C
</code></pre><p>The selected model determines which AI model processes Rexo's requests.</p><p>Model availability, capabilities, context limits, pricing, and supported features are determined by the provider.</p><p>See <a href="https://chatgpt.com/c/6ab35cda-51c0-83e8-a93a-395511f944c0#">Models</a> for more information.</p><hr><h2>🔄 Switching Providers</h2><p>You can change providers when your workflow requires a different model or service.</p><p>For example:</p><pre><code class="language-text">Project A
└── Provider A
    └── Model A

Project B
└── Provider B
    └── Model B
</code></pre><p>This allows different projects or workflows to use different AI backends where your configuration supports it.</p><hr><h2>📁 Global &amp; Workspace Providers</h2><p>Provider configuration can be organized according to its scope.</p><h3>Global</h3><p>Use global configuration when you want a provider and model available as your general Rexo setup.</p><pre><code class="language-text">Global
└── Provider
    └── Default Model
</code></pre><h3>Workspace</h3><p>Use workspace configuration when a particular project requires different provider settings.</p><pre><code class="language-text">Workspace
└── Provider
    └── Project Model
</code></pre><p>See:</p><ul><li><p><a href="https://chatgpt.com/c/6ab35cda-51c0-83e8-a93a-395511f944c0#">Global Configuration</a></p></li><li><p><a href="https://chatgpt.com/c/6ab35cda-51c0-83e8-a93a-395511f944c0#">Workspace Configuration</a></p></li></ul><hr><h2>🔒 Security</h2><p>Provider configuration can contain sensitive credentials.</p><p><strong>Never commit API keys or access tokens to Git.</strong></p><p>Use environment variables or another secure credential mechanism when appropriate.</p><p>If a credential is accidentally exposed, revoke or rotate it immediately.</p><hr><h2>🛠️ Troubleshooting</h2><p>If Rexo cannot connect to a provider, check:</p><ol><li><p>The provider is configured correctly.</p></li><li><p>The selected model exists and is available.</p></li><li><p>The API key or credential is valid.</p></li><li><p>The API endpoint is correct.</p></li><li><p>Your account has access to the selected model.</p></li><li><p>Your network can reach the provider.</p></li><li><p>The provider's API is currently available.</p></li></ol><p>If using a custom endpoint, verify that it implements the API format expected by the configured provider.</p><hr><h2>📚 Related Pages</h2><ul><li><p><a href="https://chatgpt.com/c/6ab35cda-51c0-83e8-a93a-395511f944c0#">Configuration Overview</a></p></li><li><p><a href="https://chatgpt.com/c/6ab35cda-51c0-83e8-a93a-395511f944c0#">Global Configuration</a></p></li><li><p><a href="https://chatgpt.com/c/6ab35cda-51c0-83e8-a93a-395511f944c0#">Workspace Configuration</a></p></li><li><p><a href="https://chatgpt.com/c/6ab35cda-51c0-83e8-a93a-395511f944c0#">Environment Variables</a></p></li><li><p><a href="https://chatgpt.com/c/6ab35cda-51c0-83e8-a93a-395511f944c0#">Credentials</a></p></li><li><p><a href="https://chatgpt.com/c/6ab35cda-51c0-83e8-a93a-395511f944c0#">Models</a></p></li><li><p><a href="https://chatgpt.com/c/6ab35cda-51c0-83e8-a93a-395511f944c0#">Troubleshooting</a></p></li></ul></body></html><!--EndFragment-->
</body>
</html># 🤖 Providers

Rexo Code is designed to be **provider-agnostic**, allowing you to connect it to different AI providers and compatible API endpoints.

A provider determines where Rexo sends requests and which models are available to the agent.

---
