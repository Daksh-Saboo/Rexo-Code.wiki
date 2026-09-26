# 🧠 Models

A model is the specific AI system your provider sends requests to.
Providers can expose more than one — switching models changes
capability, speed, and cost without changing anything else about how
Rexo works.

---

## 🎯 Selecting a model

```text
/model            interactive picker
/models           list what's available (if the provider supports discovery)
```

Model choice can affect:

* Code generation and reasoning quality
* Response speed
* Context window size
* Whether tool calling / vision / streaming are supported at all — see
  [Providers](Providers) for how `Provider::capabilities()` differs
  between drivers

Not every provider supports live model discovery — Anthropic and Gemini
(both native drivers) don't expose a simple discovery endpoint the way
most OpenAI-compatible providers do, so `/model` falls back to typing a
model name directly for those.

## 🔄 Changing models

```text
Provider
├── fast, cheap model       — quick edits, simple lookups
├── general-purpose model   — everyday coding
└── stronger reasoning model — complex debugging, architecture, large changes
```

Switching is immediate — no restart needed.

## 🌍 Global vs. workspace

```text
Global   → default model, used everywhere
Workspace (rexo.toml) → override, used only in this project
```

A workspace can pin a different model from your global default without
touching your general setup — useful when one project genuinely needs
a bigger-context or stronger-reasoning model than your usual choice.

## 🔒 If a model won't work

* Confirm the model name is exactly right — provider APIs are usually
  strict about this.
* Confirm your account/API key actually has access to it.
* Run `rexo doctor` to rule out a configuration or connectivity problem
  before assuming the model itself is the issue.
* Some capabilities (image input, tool calling) aren't universal —
  check what the model actually supports before relying on it.

---

## See also

* [Providers](Providers)
* [Credentials](Credentials)
* [Configuration Overview](Configuration-Overview)
