<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🧠 Models</h1><p>Models are the AI systems that Rexo Code uses to understand requests, reason about code, and generate responses.</p><p>A provider can expose multiple models, allowing you to choose the model that best fits your workflow.</p><hr><h2>🎯 Selecting a Model</h2><p>Your selected model is the model Rexo sends requests to during a session.</p><p>The model can affect:</p><ul><li><p>Code generation quality</p></li><li><p>Reasoning capability</p></li><li><p>Response speed</p></li><li><p>Context capacity</p></li><li><p>Tool-use capabilities</p></li><li><p>Cost</p></li></ul><p>Different models may behave differently even when used through the same provider.</p><hr><h2>🔄 Changing Models</h2><p>You can change the model when you need different capabilities.</p><p>For example:</p><pre><code class="language-text">Provider
├── Fast Model
├── General Model
└── Reasoning Model
</code></pre><p>A faster model may be useful for simple tasks, while a more capable model may be preferable for complex debugging, architecture, or large code changes.</p><hr><h2>📏 Context Capacity</h2><p>Models have different context limits.</p><p>Context determines how much information Rexo can provide to the model during a request, including:</p><ul><li><p>Conversation history</p></li><li><p>Source code</p></li><li><p>Tool output</p></li><li><p>Files</p></li><li><p>Instructions</p></li><li><p>Previous actions</p></li></ul><p>Larger context capacity can be useful when working with large repositories or long sessions.</p><hr><h2>🛠️ Model Capabilities</h2><p>Not every model supports the same capabilities.</p><p>Depending on the provider and model, available capabilities may include:</p><ul><li><p>Text generation</p></li><li><p>Code generation</p></li><li><p>Reasoning</p></li><li><p>Tool calling</p></li><li><p>Image input</p></li><li><p>Large-context processing</p></li></ul><p>Rexo uses the capabilities available through the configured model and provider.</p><hr><h2>⚡ Choosing a Model</h2><p>Choose a model based on the task you're performing.</p>
Task | Consider
-- | --
Quick edits | Speed and low latency
General coding | Balanced capability
Complex debugging | Strong reasoning
Large repositories | Larger context
Multimodal work | Image input support

<p>There is no single model that is optimal for every workflow.</p><hr><h2>💡 Model Overrides</h2><p>A workspace can use a different model from your global default when your configuration supports it.</p><p>For example:</p><pre><code class="language-text">Global
└── Default Model
    └── Model A

Workspace
└── Model Override
    └── Model B
</code></pre><p>This allows different projects to use different models without changing your global setup.</p><hr><h2>🔒 Model Access</h2><p>Model availability depends on the configured provider and your account or API access.</p><p>If a model cannot be selected or requests fail, verify that:</p><ul><li><p>The model name is correct.</p></li><li><p>The provider exposes the model.</p></li><li><p>Your account has access to it.</p></li><li><p>The configured endpoint supports it.</p></li><li><p>The model supports the features Rexo is trying to use.</p></li></ul><hr><h2>📚 Related Pages</h2><ul><li><p><a href="https://chatgpt.com/c/6ab35cda-51c0-83e8-a93a-395511f944c0#">Providers</a></p></li><li><p><a href="https://chatgpt.com/c/6ab35cda-51c0-83e8-a93a-395511f944c0#">Credentials</a></p></li><li><p><a href="https://chatgpt.com/c/6ab35cda-51c0-83e8-a93a-395511f944c0#">Global Configuration</a></p></li><li><p><a href="https://chatgpt.com/c/6ab35cda-51c0-83e8-a93a-395511f944c0#">Workspace Configuration</a></p></li><li><p><a href="https://chatgpt.com/c/6ab35cda-51c0-83e8-a93a-395511f944c0#">Environment Variables</a></p></li></ul></body></html><!--EndFragment-->
</body>



