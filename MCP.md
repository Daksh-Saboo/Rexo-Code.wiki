# 🔌 MCP

Rexo Code includes a real **Model Context Protocol (MCP)** client — a
stdio JSON-RPC 2.0 implementation, not a stub. Connecting a server
spawns it, completes the `initialize` handshake, discovers its tools,
and registers each one as a real, permission-gated Rexo tool the agent
can call.

---

## ⚡ What MCP gives you

An MCP server can expose tools Rexo doesn't have natively — a
project-specific integration, access to another service, a custom data
source — without Rexo needing to know about that integration ahead of
time.

## 🧩 Connecting a server

```text
/mcp add <name> <command>       register a server (a local command to spawn)
/mcp connect <name>              connect it — spawns it, runs the handshake, discovers tools
/mcp disconnect <name>           disconnect — kills the child process
/mcp status                      show connected servers and their tools
/mcp list                        list configured servers
/mcp enable <name> / disable <name>
/mcp remove <name>                remove a server's configuration entirely
```

Example:

```text
/mcp add filesystem "npx -y @modelcontextprotocol/server-filesystem /path/to/allow"
/mcp connect filesystem
```

## 🏷️ Tool naming

A tool discovered from server `foo` named `search` is registered as
`mcp__foo__search` — namespaced by server, so two servers exposing a
tool with the same name never collide.

## ⏱️ Timeouts

* **Handshake (`initialize`)** — 15 seconds. A server that can't even
  complete its handshake promptly is unlikely to ever work, and
  shouldn't make `/mcp connect` look hung for half a minute.
* **Tool calls (`tools/call`)** — 180 seconds. A real tool invocation (a
  build, a long-running script) can legitimately take minutes; Rexo has
  no way to tell "still working" from "stuck" other than time, so this
  errs toward patience.
* Everything else — 30 seconds.

A timed-out or crashed server's pending requests are cleaned up with a
clear error rather than left hanging.

## 🔐 Security

MCP tools are registered **`Ask`-by-default** — unlike Rexo's own
built-in tools, an MCP tool's side effects aren't something Rexo can
inspect ahead of time, so it doesn't assume they're safe. You'll get a
normal permission prompt the first time a session tries to use one.

**Only connect MCP servers you trust.** A connected server's tools run
with whatever access the server itself has — treat adding one the same
way you'd treat installing a dependency.

`/mcp disconnect` kills the child process directly, and disconnecting,
disabling, or removing a server's configuration all clean up its
running process — see `rexo doctor` for confirming nothing was left
behind.

---

## ⚠️ Honest limitations

* **stdio transport only.** The SSE/HTTP transport (for a remote MCP
  server reachable over a URL rather than a local command) isn't built
  yet.
* **No automatic reconnect.** If a connected server crashes, its tools
  start erroring until you run `/mcp connect` again.
* **Tool-calling only.** The resource and prompt halves of the MCP
  spec — the parts outside what Rexo's own agent loop can act on
  directly — aren't implemented.

See [Roadmap](Roadmap) for what's planned here.

---

## See also

* [Security Model](Security-Model)
* [Background Jobs](Background-Jobs)
* [Configuration Overview](Configuration-Overview)
