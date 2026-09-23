# 🧠 Context & Compact

Rexo uses conversation context to give the model the information it needs while working on a task.

## 🧠 Context

Context can include information from the current interaction, previous messages, tool results, and relevant work performed during the session.

Keeping useful context allows Rexo to continue multi-step tasks without repeatedly providing the same information.

## 📦 Compact

As a session grows, the amount of available context can become large.

**Compact** reduces the amount of conversation context that needs to be carried forward while preserving the important information needed to continue the task.

This helps longer sessions remain usable without manually restarting the workflow.

## 💡 Tip

For large or long-running tasks, compacting context can help keep the session focused on the information that still matters.
