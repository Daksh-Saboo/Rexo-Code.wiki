# 🌿 Branch

Rexo can work within your existing Git branch while making code changes in a project.

## 🔀 Working With Branches

Before making changes, you can check your current Git branch:

```text
git branch --show-current
```

You can switch branches normally:

```text
git switch <branch>
```

Rexo then works with the files in the currently checked-out workspace.

## 🛡️ Recommended Workflow

For larger changes, use a dedicated Git branch:

```text
git switch -c feature/my-change
```

Review the changes before committing them.

Rexo does not replace Git's branch management; Git remains responsible for creating, switching, merging, and deleting branches.
