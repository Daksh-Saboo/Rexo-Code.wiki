# 🔄 Agent Loop

The **Agent Loop** is the continuous process Rexo Code uses to work toward completing a task.

Instead of generating one response and stopping, Rexo can repeatedly **reason, act, observe, and adapt** until the task is complete or it needs user input.

---

## 🧠 The Core Loop

At a high level:

```text
┌─────────────┐
│    Task     │
└──────┬──────┘
       ↓
┌─────────────┐
│   Reason    │
└──────┬──────┘
       ↓
┌─────────────┐
│     Act     │
└──────┬──────┘
       ↓
┌─────────────┐
│   Observe   │
└──────┬──────┘
       ↓
┌─────────────┐
│   Evaluate  │
└──────┬──────┘
       │
       ├── Continue ──→ Reason
       │
       └── Complete
```

The loop can execute multiple times during a single task.

---

## 1. 🎯 Receive the Task

The loop begins when you give Rexo a request.

For example:

```text id="zj7gib"
Fix the failing tests in this project.
```

Rexo uses your request as the initial objective.

---

## 2. 🧠 Reason

Rexo determines what information and actions may be required.

For example:

```text id="q3f0fh"
Task
 ↓
Find failing tests
 ↓
Inspect relevant code
 ↓
Understand the failure
```

The model may determine that it needs to inspect files, search the project, or run commands before making a change.

---

## 3. 🛠️ Act

Rexo selects an available tool and performs an action.

Examples include:

```text id="x5qg6b"
Read a file
Search the project
Run a command
Edit a file
Run tests
Use an MCP tool
```

The exact tools available depend on the Rexo configuration.

---

## 4. 👀 Observe

After the action completes, Rexo receives the result.

For example:

```text id="m8i4v2"
Run tests
    ↓
Tests failed
    ↓
Error output returned to Rexo
```

The result becomes new information for the next iteration.

---

## 5. 📊 Evaluate

Rexo evaluates the result against the original task.

It may determine:

```text id="7c4v8m"
Is the task complete?
        │
   ┌────┴────┐
   │         │
  Yes        No
   │         │
Finish    Continue
             │
             ↓
           Reason
```

If the result does not solve the problem, Rexo can continue the loop.

---

## 🔁 Multiple Iterations

A task may require many iterations.

Example:

```text id="t0n7sp"
User:
Fix the authentication bug.

        ↓

Rexo:
Inspect authentication code.

        ↓

Tool:
Read auth.rs

        ↓

Rexo:
Identify incorrect token handling.

        ↓

Tool:
Edit auth.rs

        ↓

Rexo:
Run tests.

        ↓

Tool:
Test fails.

        ↓

Rexo:
Analyze failure and adjust implementation.

        ↓

Tool:
Run tests again.

        ↓

Tool:
All tests pass.

        ↓

Rexo:
Task complete.
```

The important part is that **tool results influence the next action**.

---

## 🧩 Context Between Steps

Each iteration can build on information collected during previous iterations.

Rexo can use:

* Your original request
* Previous actions
* Tool results
* Relevant files
* Conversation context
* Project information
* Skills and instructions

This allows the agent to maintain a coherent workflow instead of treating every tool call as an isolated operation.

---

## 🛑 When the Loop Stops

The agent loop can stop when:

### ✅ Task Complete

Rexo determines that the requested task has been completed.

### 👤 User Input Required

Rexo needs clarification, approval, or another decision from you.

### ⚠️ Action Cannot Continue

A tool fails, a required resource is unavailable, or another blocking condition occurs.

### 🧠 Context Limit

The available context becomes too large and needs to be managed using features such as **Compact**.

---

## 🔐 Permissions Inside the Loop

Tool actions can be subject to Rexo's permission and confirmation system.

For example:

```text id="x5t4jz"
Rexo wants to run:
rm -rf ./build

        ↓

Permission / Confirmation

        ↓

User decides
```

This prevents the agent from automatically performing every possible action without user control.

---

## 🔌 MCP in the Agent Loop

MCP tools can participate in the same loop.

For example:

```text id="t2q0wp"
Reason
  ↓
Call MCP Tool
  ↓
Receive Result
  ↓
Evaluate Result
  ↓
Continue
```

This allows external capabilities to become part of an agent workflow.

---

## 🧠 Skills in the Agent Loop

Skills can provide additional instructions or workflows that influence how Rexo approaches a task.

For example:

```text id="8xq8q5"
Task
 ↓
Skill activated
 ↓
Reason
 ↓
Use tools
 ↓
Observe
 ↓
Continue
```

Skills can therefore shape the agent's behavior without requiring changes to the core Rexo engine.

---

## ⚡ The Important Difference

A normal AI interaction can look like:

```text
Prompt → Response
```

An agent workflow looks more like:

```text
Prompt
  ↓
Reason
  ↓
Tool
  ↓
Result
  ↓
Reason
  ↓
Tool
  ↓
Result
  ↓
Verify
  ↓
Response
```

That iterative process is what allows Rexo to **work on a task rather than simply describe a solution**.

---

## 🚀 In One Sentence

> **The Rexo Agent Loop is a continuous Reason → Act → Observe → Evaluate cycle that allows Rexo to use tools, learn from their results, and iteratively work toward completing a task.**
