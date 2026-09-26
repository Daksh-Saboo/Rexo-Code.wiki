# 🕓 Background Jobs

Rexo Code can run a task without blocking the session you're already in
— a real background job, not a UI trick. This page covers `/background`,
the non-blocking `/agents run`, and the Ctrl+B panel that watches them.

---

## 🧵 The two ways to start one

### `/background <task>`

Hands a task straight to the model, using your session's normal
provider, model, and system prompt — but on its own, independent job
instead of the conversation you're currently in.

```text
/background Review the error handling in src/api and list anything that swallows an error silently
```

Run with no arguments to open the panel instead of starting a job:

```text
/background
```

### `/agents run <name> <task>`

Runs a defined persona (see below) against a task, also as a background
job.

```text
/agents run reviewer "Check this PR's diff for obvious bugs"
```

Both commands return immediately with a job number — the model doesn't
start responding to *you*, it starts working in the background.

---

## 👤 Personas (`/agents`)

A persona is its own system prompt, saved under `.rexo/agents/<name>.toml`:

```text
/agents create reviewer "reviewing code for bugs and style issues"
/agents list
/agents delete reviewer
```

Running `/agents` with no arguments opens the same panel `/background`
does — personas and jobs live in one place.

---

## 📋 The Ctrl+B panel

**Ctrl+B** toggles a side panel listing every defined persona and every
background job, live or finished:

```text
┌─ Agents & Background (Ctrl+B) ─┐
│ Personas                        │
│  ▶ reviewer                     │
│                                  │
│ Jobs                            │
│    ● #2 [background] working    │
│    ✓ #1 [reviewer] completed    │
└──────────────────────────────────┘
```

* **↑ / ↓** — move the selection
* **Ctrl+X** — act on whatever's selected: delete a persona, cancel a
  running job, or remove a finished one from the list
* The lower half of the panel shows the full task text and (once it's
  done) the full output for whichever row is selected

The panel refreshes on its own while it's open and something's actually
running — you don't need to press a key to see a job's status change.

The header also shows a small indicator (`⏵ N background`) whenever a
job is running, even with the panel closed.

---

## 🚦 Job status

| Status | Meaning |
| :--- | :--- |
| `working` | Still running |
| `completed` | Finished normally |
| `failed` | Hit an error (a provider error, a permission denial, a bug) |
| `cancelled` | You cancelled it with Ctrl+X before it finished |

---

## 🔐 Permissions in the background

A background job runs **non-interactively** — there's no one to answer a
permission prompt. So:

* Tools with an `Automatic` permission (reading files, listing a
  directory, safe git commands) run freely.
* Anything that would normally trigger an `Ask` prompt (editing a file,
  running a shell command, a git write) is **refused automatically**,
  with a message explaining why, rather than silently doing it or
  hanging forever waiting for an approval that will never come.

This means a background job is genuinely useful for research,
multi-step reading, and planning tasks — and safely inert for anything
that would otherwise need your explicit yes.

---

## ⚠️ Honest limitations

* **No workspace isolation.** Every background job — and your own
  foreground session — reads and writes the same files on disk. Two
  jobs (or a job and you) editing overlapping files can race each other,
  the same way two people editing the same repo at once would.
  Git-worktree isolation between jobs is on the roadmap, not built yet.
* **Cancellation is cooperative, not instant.** Ctrl+X asks a running
  job to stop; it's checked between steps, not mid-request. A job that's
  already waiting on a response from the provider finishes that one
  request before it notices the cancellation.
* **`/agents run` used to block the session.** If you're reading older
  notes or an earlier release's behavior, this changed — both
  `/background` and `/agents run` are non-blocking as of this release.

---

## See also

* [Agent Loop](Agent-Loop) — what actually happens inside a single turn
* [Keyboard Shortcuts](Keyboard-Shortcuts)
* [Security Model](Security-Model) — the permission system background
  jobs run under
* [Changelog](Changelog)
