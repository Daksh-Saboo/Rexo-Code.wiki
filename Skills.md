# 🧩 Skills

A skill is a reusable, keyword-triggered set of instructions — a way to
teach Rexo a house style, a checklist, or a workflow once and have it
apply automatically whenever it's relevant, instead of repeating the
same instructions in every conversation.

---

## 📁 Where skills live

```text
.rexo/
└── skills/
    └── commit-style/
        └── SKILL.md
```

* **Project skills** — `.rexo/skills/` inside your workspace. Specific
  to that project.
* **Global skills** — the same structure under your global config
  directory. Available in every workspace.

If a project skill and a global skill share the same name, the
**project skill wins** — a deterministic, predictable priority rather
than depending on discovery order.

## 📝 Writing a SKILL.md

```markdown
---
name: commit-style
description: how this project writes commit messages
triggers: [commit, commit message]
---

Use conventional commits: `type(scope): summary`.
Keep the summary line under 72 characters.
Reference the issue number in the body if one exists.
```

* `name` — defaults to the folder name if omitted.
* `description` — defaults to the first non-empty line of the body if
  omitted.
* `triggers` — keywords that cause this skill to be injected
  automatically when they appear in your message.

A `SKILL.md` body beyond roughly 8,000 characters gets truncated (with a
note) rather than injected in full — a skill is meant to be a focused
set of instructions, not a place to paste an entire reference document.

## ⚡ Using a skill

Skills are triggered two ways:

```text
Automatically — when a message contains one of the skill's trigger words
/skill <name>  — explicitly, on demand
/skills        — list every discovered skill (project + global)
```

Skills are only injected when actually relevant — Rexo doesn't preload
every skill's full contents into every request, which would waste
context on a large skill library.

---

## See also

* [Custom Commands](Custom-Commands) — for a fixed sequence of steps rather than contextual instructions
* [Configuration Overview](Configuration-Overview)
* [Global Configuration](Global-Configuration)
