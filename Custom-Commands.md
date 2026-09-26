# ⌨️ Custom Commands

Custom commands turn a frequently repeated prompt into your own slash
command.

---

## 📁 Where they live

```text
.rexo/
└── commands/
    └── review.md
```

Each file becomes a command named after the file (`review.md` →
`/review`).

## 📝 Writing one

```markdown
Review the diff for this branch against main. Focus on:
- Obvious bugs
- Missing error handling
- Anything that doesn't match this project's existing style

Arguments given: $ARGUMENTS
```

Use placeholders to accept arguments when you run the command:

```text
$ARGUMENTS   everything typed after the command name, as one string
$1  $2 ... $9   individual positional arguments
```

For example:

```text
/review the auth module
```

with `$ARGUMENTS` in the template becomes "the auth module" in the
prompt Rexo actually receives.

## ⚡ Using a custom command

```text
/review
/review the payments module
```

Custom commands show up alongside built-in commands in autocomplete and
`/help`.

---

## See also

* [Skills](Skills) — for instructions that should apply automatically based on context, not by name
* [Configuration Overview](Configuration-Overview)
