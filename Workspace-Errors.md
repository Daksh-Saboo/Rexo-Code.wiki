# 📂 Workspace Errors

Workspace errors usually occur when Rexo cannot access, read, or operate inside the current project directory.

## 🔍 Common Causes

* The workspace path doesn't exist
* Rexo was started from the wrong directory
* The directory cannot be accessed
* File permissions prevent access
* A file or folder is unavailable

## 🛠️ Quick Checks

Check your current directory:

```bash
pwd
```

On Windows:

```powershell
Get-Location
```

Make sure you're inside the intended project directory before starting Rexo.

You can also verify that the directory contains the files you expect.

## 🔐 Permissions

On Linux or macOS, check that your user has permission to access the workspace.

Avoid running Rexo as administrator/root unless it is actually required.

## 🔄 Try Again

If the workspace is valid:

1. Close Rexo.
2. Navigate to the project directory.
3. Start Rexo again.
4. Check whether the error persists.

## 🆘 Still Broken?

If the problem continues, provide:

* Rexo version
* Operating system
* Workspace path
* Command used
* Full error message

Ask for help in the **[Rexo Discord Support Channel](https://discord.com/channels/1548239215999852696/1548245664431869962)** or report a reproducible issue through **[GitHub Issues](https://github.com/Daksh-Saboo/Rexo-Code/issues)**.