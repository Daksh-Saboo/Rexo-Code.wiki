# 🍎 macOS Installation

This guide walks you through installing **Rexo Code on macOS** using the
packaged release.

---

## 📋 Requirements

* macOS 11 (Big Sur) or later
* A supported Rexo Code macOS release (Apple Silicon or Intel, matching your Mac)
* An AI provider and model you want to use
* The required API credentials for your provider

---

## 📥 1. Download Rexo Code

Download the latest macOS release from the
[Rexo Code GitHub Releases](https://github.com/Daksh-Saboo/Rexo-Code/releases)
page. Pick the archive matching your Mac's chip (Apple Silicon/`arm64`
or Intel/`x86_64`).

## 📦 2. Install Rexo Code

1. Extract the downloaded archive.
2. Move the `rexo` binary somewhere on your `PATH`, e.g.:

```bash
sudo mv rexo /usr/local/bin/rexo
chmod +x /usr/local/bin/rexo
```

## 🛡️ 3. Gatekeeper (unsigned binary)

Rexo Code's macOS builds aren't code-signed — that needs a paid Apple
Developer account, which isn't set up for this project. This is an
honest limitation, not an oversight. macOS will refuse to run an
unsigned binary downloaded from the internet until you approve it once:

```bash
xattr -d com.apple.quarantine /usr/local/bin/rexo
```

Or: right-click the binary in Finder → **Open** → confirm **Open** in
the dialog that appears. You only need to do this once per binary.

## 🔎 4. Verify the Installation

```bash
rexo --help
rexo --list-tools
```

If both commands work, Rexo is ready to use.

## 🚀 5. Start Rexo Code

```bash
rexo
```

On first launch, follow the setup prompts to configure your provider
and model — or run `rexo doctor` afterward to confirm everything's
wired up correctly.

## 📁 6. Open a Project

```bash
cd /path/to/your/project
rexo
```

Or point at a workspace directly:

```bash
rexo -C /path/to/your/project
```

---

## See also

* [Installation](Installation) — the platform-overview page
* [Windows](Windows) / [Linux](Linux) — the other platform guides
* [Quick Start](Quick-Start)
* [Common Problems](Common-Problems)
