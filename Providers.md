# 🤖 Providers

Rexo Code is **provider-agnostic**: a provider determines where Rexo
sends requests and which models are available. Switching providers
doesn't change anything else about how Rexo works — the same tools,
permission system, and terminal UI sit on top of whichever one you
connect.

```text
Rexo Code
    ↓
Provider (wire protocol + auth)
    ↓
AI Model
    ↓
Response
```

---

## 🧬 Two kinds of driver

Every provider Rexo talks to falls into one of two categories:

### OpenAI-compatible

Most providers — including most "custom endpoints" — speak the same
`/chat/completions`-shaped protocol OpenAI's API defined. Rexo has one
shared HTTP client for all of these; only the base URL, model name, and
key differ.

| Provider | Notes |
| :--- | :--- |
| OpenAI | the reference implementation of this protocol |
| NVIDIA NIM | many open models, some with a free tier |
| OpenRouter | one key routes to many providers/models |
| Groq | very fast inference, generous free tier |
| Together AI | wide open-model selection |
| Fireworks AI | strong, inexpensive coding models |
| Mistral | requires a key |
| DeepSeek | very fast, inexpensive coding models |
| Cerebras | very fast inference, free tier for open models |
| DeepInfra | requires a key |
| xAI (Grok) | requires a key |
| SambaNova Cloud | OpenAI-compatible; free tier for some models |
| Hugging Face Inference | provider-router; base URL from their docs |
| Cloudflare Workers AI | account-specific endpoint |
| GitHub Models | base URL from GitHub's docs |
| Hyperbolic | requires a key |
| AI21 Labs | requires a key |
| Local servers (Ollama, vLLM, LM Studio, llama.cpp) | any OpenAI-compatible local server |
| Custom endpoint | any OpenAI-compatible API you point at yourself |

### Native drivers

A few providers have a genuinely different wire protocol — different
auth header, different request/response shape, different streaming
format — and get a real, dedicated driver instead of being forced
through the OpenAI-compatible client (which would just 401 or 400 no
matter what key you gave it):

| Provider | What's different |
| :--- | :--- |
| **Google Gemini** | `x-goog-api-key` auth, `contents`/`functionCall` request shape, its own SSE streaming format |
| **Anthropic (Claude)** | `x-api-key` + `anthropic-version` headers, content-block messages (`tool_use`/`tool_result` blocks instead of a separate tool role), `content_block_*` SSE streaming with incrementally-reassembled tool-call arguments |

Not every provider has a native driver yet — **Cohere** and **AWS
Bedrock** don't, and aren't in the connect catalog for exactly that
reason: listed-but-broken is worse than not listed. See [Roadmap](Roadmap).

---

## 🔌 Connecting a provider

```text
/connect
```

Opens a searchable, arrow-key-navigable catalog of providers. Picking
one asks for whatever it needs — an API key, a base URL, a model — and
saves it to your global config (or session-only, your choice).

For a **custom endpoint**, you're also asked which wire format it
actually speaks:

```text
OpenAI-compatible     — the /chat/completions shape most endpoints use
Anthropic-native       — Messages API shape
Google Gemini-native   — generateContent shape
```

This matters if you're pointing Rexo at a self-hosted proxy in front of
Anthropic's or Gemini's real API rather than an OpenAI-compatible one —
guessing wrong used to mean a confusing, unexplained 401.

Other ways to configure a provider:

```text
/api set               set the current provider/model for this session
/api set --permanent   save it to global config
/provider add           add a new provider profile
/model                  switch models within the current provider
```

See [Configuration Overview](Configuration-Overview) and
[Global Configuration](Global-Configuration) for where these settings
actually get written.

---

## 🔑 Authentication

Most providers need an API key. Rexo resolves one from, in order:

1. A key entered through `/connect` or `/api set`, saved to your
   credential store
2. The provider's own conventional environment variable, where one
   exists (e.g. `ANTHROPIC_API_KEY` — the same variable Anthropic's own
   tools already read, so a key you've set for other tooling just
   works)
3. A REXO-namespaced fallback: `REXO_<PROVIDER>_API_KEY`

**Never commit an API key to Git.** See [Credentials](Credentials) and
[Environment Variables](Environment-Variables) for the full detail —
and `rexo doctor` to confirm a key actually resolves, without ever
printing its value.

---

## 🌍 Global vs. workspace

```text
Global
└── default provider + model — used everywhere by default

Workspace (rexo.toml)
└── override — used only in this project
```

A workspace-level override lets one project use a different
provider/model than your global default without touching your general
setup. See [Global Configuration](Global-Configuration).

---

## 🛠️ Troubleshooting

If Rexo can't reach a provider, check, roughly in order:

1. Run `rexo doctor` — it checks exactly this: config, credential
   resolution, and DNS reachability to the configured host.
2. The model name is correct and your account actually has access to it.
3. The base URL is correct (and, for a custom endpoint, that the wire
   format you picked actually matches what it speaks).
4. Your network can reach the provider at all.

See [Provider Errors](Provider-Errors) for specific error messages.

---

## See also

* [Models](Models)
* [Credentials](Credentials)
* [Environment Variables](Environment-Variables)
* [Configuration Overview](Configuration-Overview)
* [Provider Errors](Provider-Errors)
