---
title: "Background Sessions & claude agents (Deep Dive)"
section: 41
lang: en
tags:
  - claude-code
  - background
  - agents
  - sessions
  - deep-dive
aliases:
  - "Background Agents"
  - "claude agents"
related:
  - "[[19-session-management]]"
  - "[[16-headless-mode]]"
  - "[[20-scheduled-tasks]]"
  - "[[39-dynamic-workflows]]"
---

# Background Sessions & claude agents (Deep Dive)

> **Goal:** send work to the background, run many sessions at once, and drive the whole fleet from a single screen — all the way to draft PRs opened for you automatically.

Some work shouldn't need babysitting — a big refactor, a test suite that runs for an hour, or a bug you'd rather let Claude chase across a whole repo. A **background session** keeps running detached from your current screen, and **`claude agents`** is the command center: dispatch new work, watch progress, answer questions, and harvest results from every session in one place.

## Sending work to the background

There are three entry points:

| Entry point | How | Best for |
|-------------|-----|----------|
| **Start a new session detached** | `claude --bg` — name it with `--name <n>`, or use `--bg --exec "<cmd>"` to run a shell command in the background | Work you know up front will run long |
| **Push the current turn to the background** | `/bg` or `Ctrl+B` (or `←` `←` after a turn) | A turn that turns out to be slow — no need to cancel and restart |
| **Background a running subagent** | Send an already-running subagent to the background without restarting it | Long subagent work you don't want to wait on in the main session |

```bash
claude --bg --name nightly-refactor      # start a named background session
claude --bg --exec "npm run test:e2e"    # run a shell command as a background job
```

## Driving the fleet with claude agents

`claude agents` opens the **agent view** — a session manager for many concurrent sessions:

- **Dispatch new sessions from inside it** — respects the `agent` field in settings, overridable with `--agent <name>`
- **Attach / reply** to any session — or attach directly from the terminal with `claude attach <id>`
- **Fast search** — typing a URL filters to the session whose first prompt contained it (PR-URL search works too)
- **Rows show progress** as `done/total`
- A **single** `←` press opens the agent view (since v2.1.196)

### Scripting: `--json`

```bash
claude agents --json          # session state as JSON
claude agents --json --all    # include completed sessions
```

The output includes `id`, `state`, and `waitingFor` fields — the last one tells you what a blocked session is waiting on.

## Lifecycle & resilience

- **Pinned background sessions stay alive** — they restart in place and shed gracefully under memory pressure
- **Long-running commands and workflows survive the session process being stopped, restarted, or updated** — including on Windows, where background shells are handed off instead of killed (v2.1.196)
- **Workers killed by a daemon restart auto-resume** the next time the agents view opens (v2.1.196)
- **Background agent sessions update to a new Claude Code version in the background** (v2.1.163)

## Finishing the job: auto draft-PR (v2.1.198)

Background agents launched from `claude agents` that finish code work in a worktree now **commit → push → open a draft PR automatically** instead of stopping to ask.

- Results that mention a PR show a **clickable link**
- Stalled agents are labeled **"Needs attention"**

## Notifications via the Notification hook (v2.1.198)

Sessions that **need input** or **finish** fire the `Notification` hook with the events `agent_needs_input` / `agent_completed` — so you can pipe alerts anywhere (hook details in [[10-hooks]]).

```json
{
  "hooks": {
    "Notification": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "curl -s -d 'Claude Code: agent update' ntfy.sh/my-agents"
          }
        ]
      }
    ]
  }
}
```

## Good to know

- **Permission prompts surface in the MAIN session** — a background subagent asking for permission shows a dialog there, labeled with which agent is asking; `Esc` denies just that tool (v2.1.186)
- `claude agents --dangerously-skip-permissions` shows the bypass disclaimer and applies bypass to spawned agents (v2.1.196)
- **Idle background shell commands are reaped under memory pressure** — disable with `CLAUDE_CODE_DISABLE_BG_SHELL_PRESSURE_REAP=1` (v2.1.193)
- **`claude --bg` cannot be combined with `-p`/`--print`** — rejected up front (v2.1.198); for headless runs see [[16-headless-mode]]
- Come back to a background session later via `/resume` — look for the `bg` marker in the list

### New in v2.1.221

- **How a background session wraps up changed** — it commits and pushes to preserve the work, opens a **draft PR only when the task calls for one** (no longer on every code change), follows the git instructions in your `CLAUDE.md`, and always ends by reporting where the work lives.
- **`/status` shows the session kind** — `interactive`, or a background job that is `attached` or `unattended`.
- **`/fork` creates its own worktree** instead of working in the original session's checkout.

### New in v2.1.234

- **Between-turn task notifications are wrapped** — background task notifications delivered between turns are sent to the model inside `<system-reminder>` tags, matching how mid-turn notifications are delivered.

## Use cases

- Let a long refactor or a heavy test suite run in the background while you keep coding
- Dispatch one session per repo or per bug, then watch them all from the agent view
- Overnight jobs — pair with [[20-scheduled-tasks]]
- Review many PRs in parallel, then find each session again by its PR URL

### New in v2.1.260

- **No more one-hour limit on subagent background commands** — background commands started by subagents now run until they exit or are stopped, matching the main session. See [[12-subagents]].

### New in v2.1.269

- **Remote and headless sessions no longer claim to be idle while background agents run** — they stop reporting "waiting for your input" when background work is still going; set `CLAUDE_CODE_BG_TASKS_REPORT_RUNNING=0` to restore the old behavior.
- **Cleaner task notifications on resume** — terminal escape codes, line breaks and oversized text from a background task's on-disk record no longer reach the task list or task notifications.

### New in v2.1.271

- **Monitor watches always have a deadline** — a watch now runs at most 30 minutes (10 in a single-prompt `-p` run) and notifies Claude to re-arm it; the no-timeout `persistent` option is gone.
- **Up to 10 watched artifacts per session** — a session can watch 10 published artifacts at once for republishes made elsewhere, up from 5, and background sessions (`claude --bg`, `claude agents`) watch the artifacts they publish too.
- **Fast mode in Claude Code Remote sessions** — cloud and self-hosted runner sessions honour the host's fast-mode setting or `/fast` typed in the session, where the organization allows it. See [[03-slash-commands]].

### New in v2.1.273

- **Fork a Remote Control session from the Claude app** — a session started with `claude --remote-control` or `/remote-control` can be forked from the Claude app; the fork runs as a background session on your computer. See [[19-session-management]].

### New in v2.1.286

- **Send now (ctrl+enter) backgrounds the running command** — in a subagent's view it moves the subagent's running command to the background so your message is read right away; for a skill's own shell command it now moves it to the background instead of ending it. See [[12-subagents]].
- **`/compact`, `/clear` and `/rewind` ask first in an agent's view** — typed while viewing a background agent's or teammate's transcript, they open a dialog naming the target instead of silently acting on the main conversation.
- **No recap in replies** — background agents' replies to your messages no longer open with a separate recap of what you said.

### New in v2.1.287

- **`n:<text>` filter in the agents view** — matches session names and tasks; a filter now shows matches in collapsed sections, and Enter opens the first match.
- **Replies from `claude agents` arrive as queued messages** — and slash commands other than `/stop` sent while a turn is running now run when it ends.

### New in v2.1.288

- **Ctrl+F finds a session by name; Alt+↑/↓ jumps between groups** — both, and rename, can be rebound in `keybindings.json`. See [[04-keyboard-shortcuts]].
- **Enter opens the best match** — the `n:` filter (and Ctrl+F search) now opens the session whose name matches best instead of the top row.
- **Background command time limit only in unattended sessions** — it applies to `-p`, Agent SDK, CI and cloud sessions; terminal, desktop app and VS Code sessions have no limit.

### New in v2.1.290

- **`claude attach <name>` / `claude logs <name>`** — part of a session name works in place of the id.
- **`/model`, `/effort` and `/rename` apply right away** — sent from `claude agents` to a busy background session, they now take effect immediately without a confirmation instead of when the turn ends.
- **Sessions waiting on a scheduled wakeup (`/loop`) are kept running** — through updates and low memory, where a restart or shutdown could silently lose the wakeup.
- **Sessions whose scheduled task is gone move to Completed** — about 20 seconds later, and can then be updated or shut down when idle.

### New in v2.1.295

- **Ctrl+C leaves a pending `/loop` wakeup alone** — at the idle prompt of an attached background session, Ctrl+C no longer stops a pending `/loop` wakeup, so pressing it twice detaches and the loop keeps running; press Esc to stop it.
- **Stopping `claude agents` with its background service** — on macOS, or Linux without the service installed, running sessions now stop in about a minute unless `claude agents` is run again, and a notice says so.

### New in v2.1.296

- **`←` stops work started mid-move** — a turn or `!` command started while the session moves to the background is now stopped instead of finishing out of sight.

### New in v2.1.310

- **Monitor everywhere** — the Monitor tool and plugin monitors now work on Bedrock, Vertex and Foundry, and when telemetry or nonessential traffic is disabled; long foreground sleeps are now blocked there too.

### New in v2.1.321

- **Long commands are shortened in notifications** — background command notifications and TaskStop results show Claude only the start and end of a command over 1,000 characters, which saves context.

### New in v2.1.323

- **`claude rm` removes a session from the list, not deletes it** — the conversation is kept and `claude --resume` lists it; the agents view says the same.
- **`/logout` in a background session works** — it signs out every session on the computer, deletes stored MCP logins and plugin secrets, and ends the session, as in a terminal.

### New in v2.1.341

- **Background sessions and demo mode (`IS_DEMO`) ask for folder trust** — to skip it, set `projects["<path>"].hasTrustDialogAccepted` to `true` in `~/.claude.json` (use `/` in Windows paths).
- **The agents view keeps finished agents ready longer** — while it is open, usually up to 4 hours instead of one.

### New in v2.1.352

- **Long commands move to the background when a subagent has a message** — commands over a minute old do this on Bedrock, Vertex and Foundry, or with telemetry off (not in `claude -p` or on self-hosted runners).

---

---

## Navigation

- ⬅️ Previous: [[40-claude-in-chrome]]
- ➡️ Next: [[README]]
- 🏠 Index: [[README]]
- 🌐 Other language: [[../th/41-background-agents]]
