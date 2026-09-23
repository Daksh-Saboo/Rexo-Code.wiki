# 🔐 Permission Errors

Permission errors happen when Rexo cannot read, write, create, or execute something required by the current workspace or command.

## 🔍 Common Causes

* The workspace is not accessible
* A file is read-only
* Your user account lacks permission
* A process is locking the file
* Security software is blocking access
* Rexo is running under a different user

## 🛠️ Quick Checks

Make sure you can manually access the affected file or folder.

On Linux/macOS:

```bash id="z4v7pq"
ls -la
```

On Windows:

```powershell id="7j5n3s"
Get-Acl .
```

## 🪟 Windows

If a file is locked or protected, check whether another application is using it.

Avoid running Rexo as Administrator unless necessary.

## 🐧 Linux / macOS

Check the ownership and permissions of the affected file:

```bash id="v4yq5s"
ls -l <file>
```

Make sure your user has the required access.

## 🔄 Try Again

After correcting the permissions:

1. Restart Rexo.
2. Open the workspace again.
3. Retry the operation.

## 🆘 Still Getting an Error?

Provide:

* Rexo version
* Operating system
* Command or operation
* Full error message
* Affected file or directory

Ask in the **[Rexo Discord Support Channel](https://discord.com/channels/1548239215999852696/1548245664431869962)** or report a reproducible problem through **[GitHub Issues](https://github.com/Daksh-Saboo/Rexo-Code/issues)**.