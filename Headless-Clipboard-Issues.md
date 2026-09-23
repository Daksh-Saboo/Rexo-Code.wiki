# 📋 Headless Clipboard Issues

Clipboard functionality can behave differently when Rexo is running in a **headless environment**, such as an SSH session, remote server, container, or terminal without a desktop display.

## 🖥️ Why It Happens

Linux clipboard tools such as `xclip` and `wl-copy` normally depend on an available X11 or Wayland session. A headless machine may not have either available.

Common environments include:

* SSH sessions
* Remote development machines
* Docker containers
* CI environments
* Servers without a desktop environment
* tmux sessions on remote machines

## 🔧 What to Check

First check whether a display session is available:

```bash
echo $DISPLAY
echo $WAYLAND_DISPLAY
```

If both are empty, the machine may not have a local graphical clipboard available.

## 🧩 tmux / SSH

When running Rexo through SSH or tmux, the clipboard may belong to your **local terminal**, while Rexo is running on the remote machine.

In this situation, installing `xclip` or `wl-clipboard` on the remote server may not solve the problem because there is no local display on that server.

## 💡 Workaround

If clipboard operations aren't available, use your terminal's normal copy/paste functionality or run Rexo in an environment with a supported clipboard.

For tmux users, clipboard forwarding depends on the terminal and tmux configuration.

## 🆘 Still Having Problems?

If clipboard functionality is still failing, provide:

* Operating system
* Local or remote environment
* SSH / tmux usage
* Terminal application
* Rexo version
* Error message

Then ask in the **[Rexo Discord Support Channel](https://discord.com/channels/1548239215999852696/1548245664431869962)**.