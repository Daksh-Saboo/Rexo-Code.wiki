# 🖼️ Screenshots & Media

A visual tour of Rexo Code. This page is a set of placeholders — replace
each one with a real capture before (or as you) publish this wiki.

## How to add your own

1. Take a screenshot or record a short GIF (screen capture tools like
   [ScreenToGif](https://www.screentogif.com/) on Windows, `asciinema` +
   [agg](https://github.com/asciinema/agg) for a crisp terminal-accurate
   GIF, or `peek`/`kooha` on Linux, all work well for a TUI).
2. Upload it: open this page in the wiki editor and drag the image/GIF
   into the text box — GitHub uploads it and inserts the right URL — or
   `git clone` the wiki repo (`https://github.com/Daksh-Saboo/Rexo-Code.wiki.git`),
   add the file under an `images/` folder, and push.
3. Replace the matching placeholder below with the real
   `![alt text](images/your-file.png)` (or embed it as HTML with a
   `width=` attribute if you want to control size, as the examples here
   do).
4. Keep GIFs reasonably short (10–20s) and trimmed to the interesting
   part — a full session recording is more useful as a link to an
   asciinema cast than as an inline GIF.

---

## 🖥️ The Terminal UI

<!-- Full-screen TUI: header, transcript, streaming response, input box -->
<p align="center">
  <img src="images/rexo-tui-overview.png" alt="Rexo Code's full-screen terminal UI" width="800">
</p>

## 🔌 Connecting a Provider

<!-- The /connect picker: searchable provider catalog -->
<p align="center">
  <img src="images/rexo-connect-picker.png" alt="The /connect provider picker, searchable and arrow-key navigable" width="700">
</p>

## ⚡ A Task, Start to Finish

<!-- GIF: a real task — reading files, proposing an edit, approving it, seeing the result -->
<p align="center">
  <img src="images/rexo-task-flow.gif" alt="Rexo Code completing a task end to end" width="800">
</p>

## 🔐 Permission Prompts

<!-- A permission prompt for an edit/command, with the y/a/n choices visible -->
<p align="center">
  <img src="images/rexo-permission-prompt.png" alt="A Rexo Code permission prompt" width="700">
</p>

## 📋 The Task Panel (Ctrl+T)

<!-- Task list panel open alongside the transcript -->
<p align="center">
  <img src="images/rexo-task-panel.png" alt="The Ctrl+T task list panel" width="700">
</p>

## 🕓 Background Jobs (Ctrl+B)

<!-- Background/agents panel: a couple of jobs in different states, detail pane visible -->
<p align="center">
  <img src="images/rexo-background-panel.gif" alt="The Ctrl+B background jobs panel" width="700">
</p>

## 🩺 rexo doctor

<!-- Terminal output of `rexo doctor --verbose` -->
<p align="center">
  <img src="images/rexo-doctor.png" alt="rexo doctor --verbose output" width="700">
</p>

## 🧩 MCP & Skills

<!-- /mcp connect and a skill being triggered -->
<p align="center">
  <img src="images/rexo-mcp-skills.png" alt="Rexo Code connecting an MCP server and triggering a skill" width="700">
</p>

## 🌓 Themes

<!-- Side-by-side of a couple of accent-color options, if the UI supports switching -->
<p align="center">
  <img src="images/rexo-themes.png" alt="Rexo Code accent color options" width="800">
</p>

---

## 🎬 Full session recordings

If you'd rather link a full recording than embed a GIF, an
[asciinema](https://asciinema.org/) cast is the better format for a
terminal app — it's text-based (small, searchable, copyable) and plays
back at the viewer's own pace:

```text
asciinema rec rexo-demo.cast
# ...use rexo normally...
asciinema upload rexo-demo.cast
```

Then link the resulting `asciinema.org` URL here, or embed it with the
player snippet asciinema provides.

---

See also: [Home](Home) for the badges and feature summary, and
[How Rexo Works](How-Rexo-Works) for what's actually happening behind
each screenshot.
