# 🗺️ Roadmap

What's ahead for Rexo Code, and — just as important — what's
deliberately **not** planned. See [Changelog](Changelog) for what's
already shipped.

---

## 🔜 Near-term

* **Git-worktree isolation for background jobs.** The one clear
  architectural gap left now that background execution itself is real
  (see [Background Jobs](Background-Jobs)) — every job currently shares
  the workspace on disk with no isolation between concurrent edits.
* **A real editor extension** (VSCode first) to connect to `/ide`'s
  server — the server side is real and tested; no client ships yet.
* **MCP's SSE/HTTP transport**, plus automatic reconnect if a connected
  server crashes. Stdio-only and no-reconnect are today's honest scope
  cuts — see [MCP](MCP).
* **Native provider drivers** for Cohere and AWS Bedrock, following the
  same pattern the Gemini and Anthropic drivers established — see
  [Providers](Providers).
* **Session/workspace checkpoints** beyond conversation-only `/rewind`
  and the current single-file `/undo` — reverting a whole set of file
  edits together, and surviving a restart.
* **Real, model-generated conversation summarization** — `/compact`
  today is a placeholder-substitution heuristic, not an actual summary.

## 🧭 Further out

* Capability-aware provider behavior — actually gating what the agent
  attempts on `Provider::capabilities()`, not just displaying it.
* A text/XML tool-call fallback protocol for models without native tool
  calling.
* Tree-sitter/LSP-backed code intelligence, beyond plain file reads and
  text search.
* A full, CI-verified LTS release: cross-platform (Windows/macOS/Linux)
  automated test matrix, `cargo audit`/`cargo deny`, signed releases,
  and a documentation freeze where every command/config option is
  verified against the actual implementation.

## 🚫 Explicitly not planned

* A GUI. Rexo stays terminal-first — everything lives inside the
  existing `ratatui` TUI.
* Being tied to one AI provider. Provider-agnosticism is a permanent
  design constraint, not a temporary state before a "real" default
  provider gets picked.
* Silently downgrading a feature's honesty for the sake of a longer
  feature list — see the [Changelog](Changelog) and this wiki's general
  tone: what's real is described as real, what's scoped down is
  described as scoped down.

---

## How this list changes

Large blueprint-style plans get delivered in slices, not all at once —
a roadmap item moves to [Changelog](Changelog) only once it's actually
built and tested against the real binary, not when it's merely started.
If you'd like to influence priority, [Discord](Discord) and the
project's issue tracker are the places to raise it.
