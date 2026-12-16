---
title: "IDE Integration"
section: 17
lang: en
tags:
  - claude-code
  - ide
  - editor
aliases:
  - "IDE Integration"
related:
  - "[[09-mcp-servers]]"
  - "[[15-git-integration]]"
---

# IDE Integration

### Benefits and Use Cases

> **Why use IDE integration?**
>
> IDE integration lets you **use Claude Code without leaving your editor** — visual diffs, clickable file links, select-and-send code to Claude. Smoother than CLI alone.

**Use Cases:**

| Use Case | IDE | Description |
|----------|-----|-------------|
| **Highlight code and have Claude explain it** | VS Code | Select code you don't understand → Claude explains it instantly, no copy-paste needed |
| **See visual diffs before approving** | VS Code / Desktop | See red/green changes Claude made before you accept |
| **Reference files with @** | VS Code | Type `@src/auth.ts` → Claude reads that file instantly without copy-pasting contents |
| **Watch the task list while working** | VS Code / Desktop | See the tasks Claude is working on and follow progress |
| **Multiple tabs at once** | Desktop | Open many sessions in tabs to work on multiple things in parallel |
| **Use Claude during debugging** | JetBrains | Claude sees IDE context like variable values and stack traces |

### VS Code Extension

**Install:**
1. Open Extensions (`Ctrl+Shift+X`)
2. Search for "Claude Code"
3. Click Install

**Features:**
- Visual diff view
- Use `@` to reference files
- Review plans before execution
- Conversation history
- Click file links to open them directly

**VS Code settings:**
- `claudeCode.initialPermissionMode` — initial permission mode

### New in v2.1.221

- **Focus view (VS Code)** — a chat-menu toggle that hides tool activity behind an expandable per-turn summary, with a live indicator of the running tool. Toggle it with `Ctrl+Alt+F` or the **"Claude Code: Toggle Focus view"** command.

### New in v2.1.229

- **Session groups (VS Code)** — group sessions in the sidebar: right-click to create, rename, or delete a group, and Cmd/Ctrl- or Shift-click to move several sessions at once.
- **Resizable `/btw` panel (VS Code)** — drag the boundary of the side-question panel, in both the side-docked and stacked layouts.
- **"Report a problem" and `/bug` open the built-in feedback dialog** in VS Code, instead of a retired survey link.

### New in v2.1.236

- **Screen reader support for the transcript (VS Code)** — live announcements for replies, permission requests, errors and status changes, plus per-turn heading navigation.

### New in v2.1.265

- **Inactive sessions are archived automatically (VS Code)** — the new **"Archive inactive sessions"** setting archives sessions untouched for a set period, 14 days by default. See [[19-session-management]].

### New in v2.1.280

- **Typed slash commands reach more dialogs (VS Code)** — `/status`, `/sandbox`, `/chrome`, `/export`, `/skills` and `/plan` now work in the chat box. `/status` opens a Status dialog with the session's version, account, model and server details; `/sandbox` opens a Sandbox dialog for the sandbox mode, the unsandboxed fallback and excluded commands; `/chrome` opens a Claude in Chrome dialog; `/export` copies or saves the conversation as plain text; `/plan` switches to plan mode, sends a first planning prompt, or shows the session's plan. See [[03-slash-commands]].
- **The Slash commands dialog shows skill details (VS Code)** — each skill's source, token estimate and on/off state, with a click to change the state. See [[11-skills]].
- **Pasted text is marked and cleaned (VS Code)** — a paste over 800 characters or over 2 line breaks is marked so Claude can tell it from what you typed, and invisible Unicode formatting and tag characters are removed from pasted text with a notice, and from anything else before it is sent.
- **The plan approval card offers auto mode (VS Code)** — when auto mode is available, its first option is now "Yes, and use auto mode", as in the terminal. See [[05-permissions]].
- **"Open in New Tab" opens beside your editor group (VS Code)** — rather than after the last group.

### New in v2.1.286

- **Bookmarks (VS Code)** — save Claude's responses and keep them in view in a Bookmarks side panel.
- **Stop and Escape end only the current turn (VS Code)** — background agents keep running and can be stopped one by one from the agent map. See [[41-background-agents]].
- **Answered questions stay in the conversation (VS Code)** — after you answer a question card, a Questions row shows each question with your picks; question cards also preview the highlighted option's mockup or snippet.
- **The "✻ Claude Code" status bar item shows in every window (VS Code)** — so you can open Claude when no file is open.

### New in v2.1.287

- **"Run in background" (VS Code)** — move a running command or subagent to the background and keep working. See [[41-background-agents]].
- **Background shells and Monitors in the agent map (VS Code)** — their output now shows on their cards.
- **Claude in Chrome "Enabled by default" covers the editor's sessions (VS Code)** — the switch now also connects the editor's own sessions, which still ask before browser actions. See [[40-claude-in-chrome]].

### New in v2.1.300

- **`claudeCode.attachSelection` (VS Code)** — a setting to stop text selected in the editor from being added to your messages.

### New in v2.1.301

- **LaTeX math in VS Code** — Claude's responses render `$$` and multi-line `\[ … \]` blocks and inline `$…$` and `\(…\)` math.
- **"Get more usage" link** — on the usage-limit banner for Pro and Max plans in the VS Code and JetBrains panels.

### New in v2.1.304

- **Background sub-agents in VS Code show as one status line** — under their Agent card instead of streaming every step into the chat; the full transcript stays in /tasks. See [[41-background-agents]].
- **Mod drawing in the VS Code chat panel on more setups** — sessions on Amazon Bedrock, Google Vertex AI and Microsoft Foundry, behind an LLM gateway, or with telemetry turned off. See [[18-plugins]].

### New in v2.1.330

- **`/fork` (VS Code)** — fork a conversation after its last reply.
- **`/workflows` (VS Code)** — opens the agent map with running workflows. See [[39-dynamic-workflows]].
- **New VS Code settings** — `claudeCode.escapeStopsClaude` (turn it off so Escape does not stop Claude), `claudeCode.pinPrompt` (let your message scroll away instead of staying pinned) and `claudeCode.contextUsageThreshold` (when the context indicator shows).
- **A `prompt` argument for "Open in Side Bar" (VS Code)** — for keybindings and extensions.
- **Move up and Move down in a session group's menu (VS Code).**

### New in v2.1.349

- **`full` option for `claudeCode.transcriptWidth` (VS Code)** — lets the chat fill the panel in the new look; the plan tab now follows this setting too.
- **Claude in Chrome follows the session's permission mode (VS Code)** — when it's enabled by default, auto and bypass mode no longer ask before browser actions.

### JetBrains IDEs

**Install:**
1. Open Settings > Plugins
2. Search for "Claude Code" in the Marketplace
3. Click Install

**Features:**
- Run Claude in the integrated terminal
- Same shortcuts as the CLI
- Access to IDE context

### Desktop App

**Additional features:**
- Visual diff review
- Multiple sessions in tabs
- UI for scheduled tasks
- PR status display
- Git isolation

---

---

## Navigation

- ⬅️ Previous: [[16-headless-mode]]
- ➡️ Next: [[18-plugins]]
- 🏠 Index: [[README]]
- 🌐 Other language: [[../th/17-ide-integration]]
