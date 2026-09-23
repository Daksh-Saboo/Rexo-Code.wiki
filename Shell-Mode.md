# 🐚 Shell Mode

Rexo can run shell commands directly from the input box using the `!` prefix.

## ⚡ Using Shell Mode

Type `!` followed by the command in the Rexo input box:

```text
!git status
```

For example:

```text
!cargo test
```

Rexo recognizes the `!` prefix and executes the command through Shell Mode.

## 🖥️ Command Output

Shell command output is displayed directly in the Rexo terminal interface, allowing you to review the result without leaving Rexo.

## 🔐 Safety

Review shell commands before executing them, especially commands that modify or delete files or change system configuration.

For permission-related issues, see [Permission Errors](https://github.com/Daksh-Saboo/Rexo-Code/wiki/Permission-Errors).