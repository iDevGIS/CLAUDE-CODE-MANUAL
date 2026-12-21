---
title: "Hooks (Event Handler System)"
section: 10
lang: en
tags:
  - claude-code
  - hooks
  - automation
aliases:
  - "Hooks"
related:
  - "[[09-mcp-servers]]"
  - "[[11-skills]]"
---

# Hooks (Event Handler System)

**Overview: where hooks fire in a turn**

```mermaid
flowchart TD
    S["Session starts"] --> SS["SessionStart"]
    SS --> U["You type a prompt"]
    U --> UP["UserPromptSubmit"]
    UP --> E{"Claude calls a tool?"}
    E -- "calls" --> PRE["PreToolUse"]
    PRE -- "allow" --> TL["Tool runs"]
    PRE -- "block" --> U
    TL --> POST["PostToolUse"]
    POST --> E
    E -- "no more calls" --> RE["Claude replies"]
    RE --> ST["Stop / SubagentStop"]
    ST -- "additionalContext" --> U
    N["Notification<br/>(permission needed · idle · agent_needs_input / agent_completed)"] -. "fires anytime" .-> U
```

### Benefits and Use Cases

> **Why use hooks?**
>
> Hooks let you **build automated workflows** that run whenever Claude does certain things — no need to repeat "remember to run lint after editing" because the hook does it for you.

**Use Cases:**

| Hook | Use Case | Real-World Example |
|------|----------|--------------------|
| **PostEdit + Prettier** | Auto-format after editing | Every time Claude edits a `.ts` file, Prettier formats it automatically — code is always clean |
| **PostEdit + ESLint** | Auto-lint after editing | Every time Claude edits a file, ESLint checks it; if there are errors, Claude sees them immediately and fixes |
| **PostWrite + Test runner** | Auto-test after creating files | Every time Claude creates a new file, tests run automatically; if they fail, Claude fixes them |
| **PreCommit + Lint** | Check before committing | Prevents commits with lint errors from going into Git |
| **PostCommit + Slack** | Notify after commit | Sends a notification to Slack each time Claude commits |
| **Init + Setup** | Set up when starting a session | Run `docker-compose up`, check dependencies, configure environment |
| **PreToolUse + Custom logic** | Custom permission checks | Block Claude from accessing certain file types or running specific commands |
| **TaskCompleted + Verify** | Verify the result | When Claude finishes a task, run the test suite to confirm nothing broke |

**Real-world example:**

```
Without hooks:
  Claude edits file → code isn't formatted → you say "run Prettier too"
  Claude edits another file → forgets to format again → you repeat
  → Wastes time repeating yourself

With a PostEdit hook:
  Claude edits file → Prettier runs automatically → properly formatted
  Claude edits another file → Prettier runs automatically → properly formatted
  → No repetition; every file is formatted automatically
```

### What are Hooks?

Event handlers that run shell commands automatically when events happen in Claude Code.

### Available Hooks

| Hook | When | Used For |
|------|------|----------|
| `Init` | Session starts | Initial setup |
| `Maintenance` | Maintenance mode | Clean up temp files |
| `PreToolUse` | Before using a tool | Custom permission checks |
| `PostToolUse` | After using a tool | Auto-format, validate |
| `MessageDisplay` | Before a message is displayed | Transform messages before display |
| `PostWrite` | After writing a file | Lint, format |
| `PostEdit` | After editing a file | Auto-test |
| `PreCommit` | Before a Git commit | Pre-commit checks |
| `PostCommit` | After a Git commit | Notifications |
| `PermissionRequest` | When permission is requested | Auto-approve |
| `PermissionDenied` | When permission is denied | Logging |
| `TaskCreated` | A task is created | Inspect the task |
| `TaskCompleted` | A task is completed | Verify the result |
| `TeammateIdle` | A teammate is idle | Quality gates |

### Configuring Hooks

**In `.claude/settings.json`:**

```json
{
  "hooks": {
    "PostWrite": [
      {
        "matcher": "Edit(src/**/*.ts)",
        "hooks": [
          {
            "type": "command",
            "command": "npx prettier --write $FILE"
          }
        ]
      }
    ],
    "PostEdit": [
      {
        "matcher": "Edit(src/**/*.py)",
        "hooks": [
          {
            "type": "command",
            "command": "black $FILE"
          }
        ]
      }
    ],
    "PreCommit": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "npm run lint"
          }
        ]
      }
    ]
  }
}
```

### Example: Auto-Format TypeScript After Editing

```json
{
  "hooks": {
    "PostEdit": [
      {
        "matcher": "Edit(src/**/*.{ts,tsx})",
        "hooks": [
          {
            "type": "command",
            "command": "npx prettier --write $FILE && npx eslint --fix $FILE"
          }
        ]
      }
    ]
  }
}
```

### New Hook Capabilities

- **`MessageDisplay` hook event** — transform messages before they're displayed.
- **`SessionStart` hooks** can return `reloadSkills: true` and set the session title via `hookSpecificOutput.sessionTitle`.
- **`PostToolUse` / `PostToolUseFailure` inputs** now include `duration_ms` (tool execution time).
- **`PostToolUse`** can replace tool output via `hookSpecificOutput.updatedToolOutput`.
- **Exec form** — hooks support `args: string[]` (run without a shell). Hooks also receive the effort level (`$CLAUDE_EFFORT` / JSON).
- `Stop` and `SubagentStop` hooks can return `hookSpecificOutput.additionalContext` to give Claude feedback and keep the turn going (not flagged as a hook error).
- Self-hosted runner: a `post-session` lifecycle hook runs after the session ends and before the workspace is deleted (snapshot uncommitted work, export logs).
- Matchers can be **comma-separated**, e.g. `"Bash,PowerShell"`.
- Hook `if` conditions can match tool paths — `Edit(src/**)`, `Read(~/.ssh/**)`, `Read(.env)` now match correctly.

### New in v2.1.195
- **Hook matchers exact-match hyphenated identifiers** — names like `code-reviewer` or `mcp__brave-search` no longer substring-match. To match all tools from a hyphenated MCP server, use a pattern like `mcp__brave-search__.*`.

> Skills & slash commands can set `disallowed-tools` in their frontmatter.

### New in v2.1.198

- The **`Notification`** hook now fires for background agents: `agent_needs_input` (a session is waiting on you) and `agent_completed` (a session finished).

### New in v2.1.214

- **Single-segment `dir/**` in hook `if:` conditions now matches only `<cwd>/dir`** — write `**/dir/**` to match at any depth. (`deny`/`ask` permission rules keep their any-depth match.)
- **SessionStart reports source `"fork"`** — a session that begins as a fork now reports `"fork"` instead of `"resume"`.

### New in v2.1.219

- **`DirectoryAdded` hook** — fires after `/add-dir` (or the SDK `register_repo_root` control request) registers a new working directory mid-session.

### New in v2.1.229

- **Server-supplied hooks on self-hosted runners** — self-hosted runner sessions can now receive hooks supplied by the server, matching how managed environments already behave.

### New in v2.1.233

- **Todo/task tools are gone on newer models** — `TaskCreate`, `TaskGet`, `TaskUpdate`, `TaskList` and `TodoWrite` (the tools behind the `TaskCreated` event) are offered only on Claude 3.x, Opus 4.0–4.7, Sonnet 4.0–4.6 and Haiku 4.5; set `CLAUDE_CODE_ENABLE_TODO_TOOLS=1` to bring them back elsewhere. *(clarified in v2.1.268)*

### New in v2.1.251

- **`PreModelSwitch` / `PostModelSwitch` hook events** — run when the model is about to change and after it has changed; a `PreModelSwitch` hook can block, confirm, or annotate the switch.
- **`SessionStart` resume hooks learn about staleness** — on resume they now receive the session's staleness and the estimated re-cache cost.

### New in v2.1.280

- **`PermissionRequest` no longer accepts an agent-type hook** — an agent hook's answer could never allow or deny the request, so one configured there now shows an error pointing you at a `command` or `http` hook instead.
- **Richer `hook_execution_complete` telemetry** — the OpenTelemetry event now carries hook output sizes and the number of oversized outputs that were saved to a file. See [[23-environment-variables]].
- **A timed-out `UserPromptSubmit` hook is named** — both the timeout notice and the debug log now say which hook command timed out.

### New in v2.1.286

- **`/hooks` opens on one grouped list** — it now opens on a single list of your configured hooks grouped by event, so viewing a hook takes one Enter instead of three. See [[03-slash-commands]].

### New in v2.1.288

- **A failed hook match blocks the call** — when matching `PreToolUse` or `PermissionRequest` hooks fails, or the tool's input can't be serialized to JSON, the call is now blocked instead of the hooks being skipped.
- **`InstructionsLoaded` reports more** — it now includes `agent_id` and `agent_type` when a subagent's file access loads a rule or nested CLAUDE.md; rules and nested CLAUDE.md files loaded on file access also report effort.
- **`idle_prompt` notification hooks wait for background agents** — they no longer fire while background agents are still running.

### New in v2.1.292

- **`<system-reminder>` tags in hook output are escaped** — tags a hook writes in its output are escaped before they reach Claude.

### New in v2.1.295

- **`onFailure: "block"` for command and HTTP hooks** — a hook that can't start, times out, or exits with an unexpected code blocks the action instead of letting it through.

### New in v2.1.299

- **`UserPromptSubmit` runs before a skill or custom slash command expands** — a hook that blocks the prompt now also stops the command's embedded shell commands. A skill's own front-matter `UserPromptSubmit` hook first runs on the prompt after the one that invokes the skill.
- **Windows: guard hooks fail closed** — `PreToolUse` and `PermissionRequest` hooks that set no shell no longer fail open when Git for Windows isn't installed; a guard that fails now blocks the call.
- **Plugin hooks refuse what they can't check** — an action a plugin hook can block is refused when the hook can't be handed it or can't hand back its answer; a tool that already ran has its result withheld.

### New in v2.1.300

- **`updatedInput` is validated like Claude's own input** — from `PreToolUse` and `PermissionRequest` hooks, unknown keys are dropped and input the tool rejects denies the call.
- **Agent hooks honor their `model`** — aliases like `haiku` resolve, a subagent's model no longer overrides it, and an unavailable model falls back to the caller's instead of allowing the action.
- **Cowork cloud sessions ignore `setMode` in a `PermissionRequest` hook's allow** — the rest of the approval still applies.

### New in v2.1.302

- **Prompt and agent hooks are capped at 12 at a time per event** — at most 12 prompt/agent hooks of one event run concurrently; the rest wait their turn.

### New in v2.1.312

- **Prompt and agent hooks capped at 24 at a time per session** — sub-agents included, plus at most 12 more that have waited longer than their event's timeout. A hook `timeout` under 1 second now counts as 1 second.

### New in v2.1.314

- **Hook `if` conditions match Monitor commands** — a condition such as `Monitor(tail *)` matches the Monitor tool's shell commands the way `Bash(tail *)` matches Bash's; hooks matching Bash now also run on shell commands started by Monitor (they can block or ask, but not approve or rewrite them).
- **PreCompact hook output is cut at 10,000 characters** per hook, so very large output no longer makes compaction fail or repeat.

### New in v2.1.323

- **Failed permission checks after a hook answered** — when a tool's permission check fails with an error after a `PreToolUse` hook returned "allow", Claude Code now decides the call as if no hook had answered; when it fails on input that a `PermissionRequest` hook rewrote, Claude Code asks again, or refuses the call where nobody can answer. See [[05-permissions]].
- **Progress heartbeat for long hooks** — every 30 seconds while hooks run long in `claude -p` and SDK sessions, so a host such as Claude Desktop won't end the turn as hung.

### New in v2.1.326

- **`"decision": "block"` holds in more cases** — a hook that always prints one may start blocking calls.
- **`PreToolUse` `updatedInput` is kept when more than one hook answers** a tool call; the rewrite now runs in more cases.
- **A `PreToolUse` hook that exits 127** now shows an error saying its check may not have run.
- **HTTP hooks ignore `Content-Length` and `Transfer-Encoding` in their `headers` setting** — the request's length comes from its body. `allowedHttpHookUrls` and `httpHookAllowedEnvVars` also apply differently to hooks from managed settings.
- **Hook results in the transcript** — failures are red instead of grey, a hook that stops Claude is yellow, and the reason is shown under them.

### New in v2.1.328

- **`"onFailure": "block"` for `mcp_tool` hooks**, as for command and HTTP hooks — a hook whose call fails blocks the action.
- **Managed `PostToolUse` hooks no longer fire for calls refused before they ran** — no log entry, rewrite, block or stop there; `PostToolBatch` gets most of them, not marked as refused.
- **Code Mode no longer runs `UserPromptSubmit` hooks** (managed ones included) on scripts' output — to redact that output, use a `PostToolUse` hook with `updatedToolOutput`.
- **A shell command rewritten by a `PermissionRequest` hook** to a sandbox-excluded command runs outside the sandbox.
- **`CLAUDE_CODE_DISABLE_DEFERRED_TOOL_RESUME`** lets a host stop `claude -p --resume` and `--continue` from running a tool call that a hook deferred. See [[23-environment-variables]].

### New in v2.1.329

- **The trust dialog says where a folder's hooks are declared.**
- **Managed-settings hooks that fail to load** now raise a warning in the conversation in Claude Desktop and other non-interactive hosts.

### New in v2.1.330

- **Prompt hooks accept model aliases** such as `haiku` or `sonnet` in their `model` field.

### New in v2.1.331

- **`PermissionDenied` hook `retry: true` message changed** — it now tells Claude to make the refused call again only if you asked for that call.

### New in v2.1.332

- **`PreSkillShellCommand` hook event** — can refuse a skill or command's inline shell commands as it loads. On 2.1.331 and older, a settings file naming it opens a dialog at start. See [[11-skills]].

### New in v2.1.334

- **Managed `PostToolUse` rewrites report failures** — when a tool can't use a rewrite, Claude gets an error that says so; return the tool's own output shape to keep the rewrite.

### New in v2.1.335

- **`Interrupt` hook event** — fires when a turn is interrupted and says whether a person, another session or the system stopped it.
- **Read's PDF page images** — hooks and scripts should read them while the call and the `PostToolUse` hooks it waits for run, not later.

### New in v2.1.337

- **`built_in` in the MCP server details hooks receive** — Claude Desktop sets it on its own servers, some of which run commands or control the computer.

### New in v2.1.339

- **HTTP hooks behind a company proxy with the Bash sandbox on** — list each hook's host in `sandbox.network.allowedDomains`.

### New in v2.1.340

- **Windows: Bash treats backslashes like Git Bash** — check skills and instructions for commands with two backslashes in a row.

### New in v2.1.341

- **Windows: Bash refuses most commands whose backslashes a `PreToolUse` hook doubled** — remove such a hook; since 2.1.340 it is not needed.

### New in v2.1.345

- **`model` and `context_window.context_window_size` in hook input** — for tool, permission and Stop hooks.

### New in v2.1.346

- **Auto mode checks Claude's edits to scripts that your `PreToolUse` and `PermissionRequest` hooks run.**

### New in v2.1.348

- **`attachments` in the input of `UserPromptSubmit` hooks** — the images and documents sent with the prompt, with a file path for each image.
- **`claude -p` warns on stderr when it continues although a managed hook failed** — the hook couldn't run, timed out or returned invalid JSON (on Windows, only with text output in a terminal).

### New in v2.1.349

- **`PostToolUse` hooks get little or no output from a `sleep` command that moves to the background** — `CLAUDE_CODE_DISABLE_BACKGROUND_TASKS=1` avoids this, but turns off all background tasks.

### New in v2.1.352

- **`PostToolUse` sees an empty success for a command moved to the background** — commands over a minute old now move to the background when a subagent has a message (Bedrock, Vertex, Foundry, or telemetry off); `PostToolUse` hooks then see an empty success with no output. `CLAUDE_CODE_DISABLE_BACKGROUND_TASKS=1` avoids this but turns off all background tasks.

### New in v2.1.353

- **`mcp_tool` hooks can block when their server is lost** — in some cases they block the action they guard when their server's connection or session is lost; set `"onFailure": "continue"` on the hook to let the action go ahead.
- **`SubagentStop` can block a subagent that reports through `SubagentHandback`** — up to `CLAUDE_CODE_STOP_HOOK_BLOCK_CAP` times; `last_assistant_message` now holds that report.
- **`disableAllHooks` in user settings wins over a project's `.claude/settings.json`** — but not over `settings.local.json`.

### New in v2.1.354

- **`mcp_tool` hooks retry instead of blocking** when their server restarts or its connection keeps dropping, so they may run twice; set `"onFailure": "block"` to block if the retry fails.
- **Managed `PostToolUse` hooks can't turn a failed tool call into a success** — it stays an error when they rewrite its output.
- **Reverted: `SubagentStop` and structured output** — the 2.1.353 change that let `SubagentStop` hooks block structured output or read it in `last_assistant_message` is undone; use a `PreToolUse` hook on `StructuredOutput` instead.

---

---

## Navigation

- ⬅️ Previous: [[09-mcp-servers]]
- ➡️ Next: [[11-skills]]
- 🏠 Index: [[README]]
- 🌐 Other language: [[../th/10-hooks]]
