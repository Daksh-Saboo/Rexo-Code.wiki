# 🔐 Security Model

Rexo Code never gives the AI unlimited, silent control over your
machine. Every tool call goes through the same permission system before
it runs.

---

## 🧭 Workspace boundaries

Every file operation is validated against the workspace root before it
runs. A path that resolves outside the workspace — including via `..`
traversal or a symlink — is rejected, not silently redirected.

On Windows, this comparison uses a canonicalized path with the
extended-length `\\?\` prefix stripped, so the boundary check (and
anything shown to you) is never confused by that prefix leaking through.

## 🛂 Workspace trust

The first time you point Rexo at a folder, it shows a trust dialog
before doing anything else — you have to explicitly confirm you trust
the workspace. This only happens once per folder, and only in the
interactive session (not in headless/non-interactive runs).

## ✅ Permission classification

Every tool call is classified before it runs:

```text
Automatic   — runs without asking (reading a file, listing a directory)
Ask         — needs your approval (editing a file, running a shell command, a git write)
Blocked     — refused outright, no prompt
```

When something needs approval, you get:

```text
y → Allow once
a → Allow for this session (until you change workspace)
n → Deny
```

"Allow for this session" grants are cleared automatically when you
change workspace with `/workspace` — a grant for one project's files
doesn't silently carry over to another.

## 🎯 Command-risk classification

Shell commands get their own risk classification on top of the general
permission system — a command that's more likely to be destructive
(deleting files, force-pushing, modifying system state) is treated with
more caution than a read-only one, even within the "Ask" tier.

## 🤖 Background jobs

A background job (`/background`, `/agents run`) has no one to answer a
permission prompt, since it runs without a live terminal session
attached. Anything that would need an `Ask` approval is refused
automatically instead — see [Background Jobs](Background-Jobs).

## 🔌 MCP tools

Tools discovered from a connected MCP server are registered as
`Ask`-by-default — an MCP tool's side effects aren't something Rexo can
inspect ahead of time, so it doesn't assume they're safe. See [MCP](MCP).

## 🪝 Hooks

`pre_tool`/`post_tool` hooks (see `.rexo/hooks.toml`) run around every
tool call. A `pre_tool` hook can block a call outright (exit code `2`,
with its `stderr` shown to the model as the reason) — this runs
independently of, and in addition to, the permission system above.

## 🛡️ What this is not

> Rexo is **not** a complete OS sandbox. It runs with the permissions of
> the operating-system user running it. This system provides controls
> and hard stops around agent *operations* — it is not protection
> against a fully compromised operating system, a malicious dependency
> executed outside Rexo's tools, or a user who approves something
> dangerous.

Treat permission prompts as a real decision point, not a formality —
read what's being asked before answering `y` or `a`.

---

## See also

* [Permission Errors](Permission-Errors) — troubleshooting denied/blocked operations
* [Workspace Errors](Workspace-Errors)
* [Background Jobs](Background-Jobs)
* [MCP](MCP)
