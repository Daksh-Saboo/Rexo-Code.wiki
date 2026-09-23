# 🧠 How Rexo Works

Rexo Code is an AI coding agent that works directly from your terminal.

Instead of only generating code, Rexo can understand your project, reason about a task, use available tools, modify files, run commands, and continue working based on the results.

---

## 🔄 The Basic Flow

A typical Rexo interaction looks like this:

```text
You
 ↓
Rexo Code
 ↓
Understand the request
 ↓
Inspect project / context
 ↓
Plan the task
 ↓
Use available tools
 ↓
Read results
 ↓
Continue reasoning
 ↓
Make changes
 ↓
Verify the result
 ↓
Respond
```

Rexo repeats this process when a task requires multiple actions.

---

## 💬 1. You Give Rexo a Task

You start by describing what you want.

For example:

```text
Fix the authentication bug in src/auth.rs
```

Rexo receives your request and uses the current project context to understand what needs to be done.

---

## 🔎 2. Rexo Understands the Context

Before making changes, Rexo can inspect relevant information such as:

* Project files
* Source code
* Configuration
* Existing code structure
* Previous conversation context
* Tool results
* Instructions and skills

This gives the model information about the environment it is working in.

---

## 🧠 3. Rexo Reasons About the Task

Rexo determines what actions may be required to complete the task.

For example:

```text
Find authentication code
        ↓
Read relevant files
        ↓
Identify the problem
        ↓
Determine a fix
        ↓
Modify the code
        ↓
Run tests
```

The exact process depends on the task and the model being used.

---

## 🛠️ 4. Rexo Uses Tools

Rexo can interact with your development environment through its available tools.

Depending on the configuration, this can include actions such as:

* Reading files
* Editing files
* Searching the project
* Running shell commands
* Running tests
* Inspecting command output
* Using MCP tools
* Working with other configured integrations

Tools allow Rexo to work with the actual project instead of only describing what you could do manually.

---

## 🔁 5. Rexo Reads the Results

After using a tool, Rexo receives its result.

For example:

```text
Rexo
 ↓
Run test
 ↓
Test fails
 ↓
Read failure output
 ↓
Analyze failure
 ↓
Modify code
 ↓
Run test again
```

This feedback loop allows Rexo to adapt its actions based on what actually happens.

---

## ✏️ 6. Rexo Makes Changes

When Rexo determines that a code change is required, it can modify the relevant files using its available tools.

Depending on your configuration and permissions, Rexo may ask for confirmation before performing certain actions.

You remain in control of what Rexo is allowed to do.

---

## 🧪 7. Rexo Can Verify the Result

After making changes, Rexo can use available tools to verify its work.

For example:

```text
Edit code
   ↓
Run formatter
   ↓
Run tests
   ↓
Check output
   ↓
Fix remaining issues
```

This is particularly useful for larger changes where simply generating code is not enough.

---

## 🧩 Context

Rexo maintains context throughout an interaction so it can understand what has already happened.

Context can contain information such as:

* Your messages
* Rexo's previous responses
* Tool calls
* Tool results
* Relevant project information

For long sessions, Rexo also provides features such as **Context** and **Compact** to help manage the available context.

See [[Context & Compact](https://chatgpt.com/c/6ab35cda-51c0-83e8-a93a-395511f944c0#)](#).

---

## 🔌 Providers and Models

Rexo itself is the coding-agent layer.

The configured **provider and model** supply the AI capabilities used to process your requests.

```text
                 ┌───────────────┐
                 │   Rexo Code   │
                 └───────┬───────┘
                         │
                  Request / Context
                         │
                         ▼
                 ┌───────────────┐
                 │    Provider   │
                 └───────┬───────┘
                         │
                         ▼
                 ┌───────────────┐
                 │     Model     │
                 └───────────────┘
```

Different providers and models can therefore be used without changing the core Rexo workflow.

---

## 🧰 Tools, MCP & Skills

Rexo can be extended beyond its built-in capabilities.

### Tools

Tools allow Rexo to interact with the development environment.

### MCP

MCP allows Rexo to connect to external tools and services.

### Skills

Skills provide reusable instructions and workflows for specialized tasks.

### Custom Commands

Custom commands let users create reusable commands for their own workflows.

These features can be combined to create a workflow tailored to a particular project.

---

## 💻 Your Terminal, Your Project

Rexo runs alongside your development environment rather than requiring you to move your project into a separate web editor.

You can continue using your normal:

```text
Terminal
Editor
Git
Compiler
Runtime
Build tools
Testing tools
```

while Rexo assists with the development process.

---

## 🔒 You Stay in Control

Rexo is designed to operate with user-controlled permissions and confirmations.

You can review actions, control tool access, and decide what Rexo is allowed to do.

For sensitive operations, always review the command or change before allowing it to run.

---

## 🚀 In Simple Terms

Think of Rexo as a development loop:

```text
Ask
 ↓
Understand
 ↓
Inspect
 ↓
Act
 ↓
Observe
 ↓
Adapt
 ↓
Verify
 ↓
Complete
```

Instead of only telling you **how** to modify your project, Rexo can work with the project itself and use available tools to carry out the task.