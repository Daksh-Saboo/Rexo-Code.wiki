# 💾 Session Persistence

Rexo maintains the current interaction context while you work inside an active session.

## 🔄 During a Session

The active session keeps the conversation and tool interactions available so Rexo can continue working with the context from earlier actions.

This allows you to:

* Continue multi-step tasks
* Refer to previous responses
* Build on earlier tool results
* Keep working without restarting the interaction

## ⚠️ Session Lifetime

Session behavior depends on the current Rexo process and its configuration. Do not assume that an interactive session is permanently saved after Rexo exits unless persistent session storage is explicitly enabled.

For configuration details, see [Configuration Overview](https://github.com/Daksh-Saboo/Rexo-Code/wiki/Configuration-Overview).