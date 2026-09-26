# ⚡ Quick Start

Five minutes from a fresh install to Rexo Code doing real work in your
project.

## 1. Install

Pick your platform: [Windows](Windows) · [macOS](macOS) · [Linux](Linux)
— or [build from source](Building-From-Source).

## 2. Launch it inside a project

```bash
cd /path/to/your/project
rexo
```

The first time you launch Rexo in a new folder, you'll see:

1. A **workspace trust** prompt — confirm you trust this folder.
2. A **first-launch setup wizard** — pick a provider, connect it (or
   enter a base URL/key for a custom or local endpoint), and pick a
   model.

Both only happen once per install/workspace. See
[Configuration Overview](Configuration-Overview) for what each step
does under the hood.

## 3. Give it a task

Just type — no special syntax needed for a plain request:

```text
Find where authentication is implemented and explain the flow.
```

Rexo reads the relevant files, reasons about the task, and answers. For
anything that touches your files or shell, it'll ask first:

```text
y → Allow once
a → Allow for this session
n → Deny
```

## 4. Try a few commands

```text
/help            full command list
/model           switch models
/provider        switch providers
/resume          list and reopen past sessions
rexo doctor      check your whole setup end to end
```

`{?}` (or a bare `?` as the first character you type) opens the
keyboard shortcut list — see [Keyboard Shortcuts](Keyboard-Shortcuts).

## 5. Something not working?

Run:

```bash
rexo doctor --verbose
```

It checks your config, provider/credential resolution, MCP servers,
skills, permissions, network reachability, git, and shell — and it's
safe to paste the output into a bug report, since it never prints a
credential's value. Otherwise, see [Common Problems](Common-Problems),
[Provider Errors](Provider-Errors), or [FAQ](FAQ).

---

## Where to next

* [How Rexo Works](How-Rexo-Works) — what actually happens when you send a task
* [Providers](Providers) — the full provider list and how to connect one
* [Skills](Skills) and [Custom Commands](Custom-Commands) — make repeated workflows reusable
* [Background Jobs](Background-Jobs) — run something without blocking your session
