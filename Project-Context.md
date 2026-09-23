# 📂 Project Context

**Project Context** is the information Rexo Code uses to understand the project it is currently working in.

Instead of treating every request as an isolated prompt, Rexo can work with the files, structure, configuration, and other relevant information available within the workspace.

---

## 🧠 What Is Project Context?

When you start Rexo inside a project, the current workspace provides the environment in which the agent operates.

For example:

```text id="j8s4xq"
Project
├── src/
├── tests/
├── package.json
├── README.md
└── configuration files
```

Rexo can inspect relevant parts of this project when completing tasks.

---

## 🔎 What Can Be Part of Context?

Depending on the task and available tools, project context can include:

* Source code
* Project files
* Directory structure
* Configuration files
* Documentation
* Tests
* Build files
* Tool output
* Git-related information
* Previous interaction context
* Skills and instructions

Rexo does not need to load every file for every request. It can use the information relevant to the current task.

---

## 🎯 Context Is Task-Dependent

Rexo can gather different information depending on what you ask it to do.

For example:

```text id="x3p2vy"
"Fix the login bug"
        ↓
Authentication files
        ↓
Related configuration
        ↓
Relevant tests
        ↓
Error output
```

A request such as:

```text
"Update the README"
```

may require completely different project information.

This allows the agent to focus on the context that matters for the current task.

---

## 🛠️ How Rexo Gets Project Information

Rexo can use its available tools to inspect the workspace.

A typical workflow might look like:

```text id="4g1z6b"
User Request
     ↓
Identify Relevant Context
     ↓
Search / Read Files
     ↓
Analyze Project
     ↓
Perform Actions
     ↓
Use New Results
     ↓
Continue Agent Loop
```

Tool results can become part of the context used during subsequent iterations.

---

## 📁 Files and Directories

Files are an important part of project context.

Rexo can inspect relevant files to understand:

* Existing implementations
* Dependencies
* Project conventions
* Configuration
* Tests
* Documentation
* Related components

This allows Rexo to make changes based on the actual project rather than guessing how the repository is structured.

---

## 🧩 Project Instructions

Projects can contain instructions that influence how Rexo should work.

These instructions can define things such as:

* Coding conventions
* Preferred commands
* Testing requirements
* Architecture rules
* File-specific practices
* Project workflows

When applicable, Rexo can use these instructions while completing tasks.

---

## 🧠 Context and the [Agent Loop](https://chatgpt.com/c/6ab35cda-51c0-83e8-a93a-395511f944c0#)

Project Context works together with the **Agent Loop**.

For example:

```text id="1v2x4k"
Task
 ↓
Inspect Project
 ↓
Build Context
 ↓
Reason
 ↓
Use Tool
 ↓
Receive Result
 ↓
Update Context
 ↓
Continue
```

As the agent performs actions, new information can become available and influence subsequent decisions.

See [Agent Loop](#).

---

## 📏 Context Limits

AI models have a finite context capacity.

Large repositories, long conversations, and large tool outputs can consume this capacity.

Rexo provides **[Context & Compact](https://chatgpt.com/c/6ab35cda-51c0-83e8-a93a-395511f944c0#)** functionality to help manage long-running sessions.

When necessary, context can be compacted so the session can continue without keeping every previous detail at full size.

See [Context & Compact](#).

---

## 🔒 Project Context and Security

Be aware that files and tool output provided to an AI model may contain sensitive information.

Before allowing Rexo to work on a project, consider whether the workspace contains:

* API keys
* Passwords
* Access tokens
* Private certificates
* Personal information
* Other sensitive files

Use appropriate permissions and secret-management practices.

Never assume that a file is safe to expose simply because it is inside the project directory.

---

## 💡 Example

Suppose you ask:

```text
Add dark mode to the settings page.
```

Rexo may need to understand:

```text
Project
├── Settings component
├── Styling system
├── Theme configuration
├── Existing UI components
└── Related tests
```

It can then use that information to determine where the change belongs and how it should fit into the existing project.

---

## 🚀 In Simple Terms

Think of Project Context as **the information Rexo has available about the project while it works**.

```text id="0m4r8v"
Project
   ↓
Relevant Files
   ↓
Instructions
   ↓
Tool Results
   ↓
Conversation Context
   ↓
AI Model
   ↓
Better Project-Aware Actions
```

The more relevant context Rexo has access to, the better it can understand how a requested change fits into the existing project.