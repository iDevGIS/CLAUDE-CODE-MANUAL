---
title: "CLI Commands and Flags"
section: 2
lang: en
tags:
  - claude-code
  - cli
  - commands
aliases:
  - "CLI Commands"
related:
  - "[[01-installation]]"
  - "[[03-slash-commands]]"
  - "[[04-keyboard-shortcuts]]"
---

# CLI Commands and Flags

### Benefits and Use Cases

> **Why learn CLI flags?**
>
> CLI flags are the key to **tailoring Claude Code to specific situations** — for example, running automatically in CI/CD, capping the budget, choosing a suitable model, or running multiple tasks in parallel.
>
> Think of `claude` as a **car**, and flags as the **buttons on the dashboard** — headlights, AC, locks, and so on. Knowing every button means you get the most out of your ride.

**Use Cases:**

| Use Case | Command | Description |
|----------|---------|-------------|
| **Quick question, no interactive session** | `claude -p "explain function X"` | Get an answer immediately and exit. Great for piping into scripts |
| **Resume yesterday's conversation** | `claude -c` | Pick up where you left off; Claude remembers all the context |
| **Work on two features simultaneously** | `claude -w feature-a` + `claude -w feature-b` | Each worktree has its own branch — no conflicts |
| **Cap costs** | `claude --max-budget-usd 5` | Prevent overspending — great for teams with limited budgets |
| **Use a cheaper model for simple tasks** | `claude --model sonnet` | Save money on tasks that aren't complex |
| **Run an automation script** | `claude --bare -p "..." --output-format json` | Clean output with no UI clutter — ideal for CI/CD |
| **Send an error log for analysis** | `cat error.log \| claude -p "analyze"` | Pipe data straight to Claude for analysis |
| **Work across projects** | `claude --add-dir ../other-project` | Access files from multiple projects at once |

---

### Session Commands

#### `claude` — Open an Interactive Session (the basics)

**What it does:** Opens a real-time chat with Claude. You type, Claude replies, you type again, and so on — until you press `Ctrl+D` or type `/exit`.

**When to use:** Whenever you want to sit down for serious work — debugging, refactoring, building a big feature — that needs back-and-forth.

**Example:**
```bash
$ claude
╭─────────────────────────────────────────╮
│ Welcome to Claude Code v2.1.358         │
│ Working directory: ~/my-project         │
╰─────────────────────────────────────────╯
> Please read src/index.ts for me
```

#### `claude "question"` — Open with an Initial Question

**What it does:** Same as `claude`, but you don't have to type the first question — it's sent immediately when the session opens.

**When to use:** You already know what to ask, so skip the empty-prompt shuffle.

**Example:**
```bash
claude "Explain the structure of this project"
```

#### `claude -p "question"` — Non-Interactive Mode (Print mode)

**What it does:** Asks once → Claude answers → exits. No follow-up session. The output is printed straight to stdout.

**When to use:** Inside scripts, pipes, or automation — because it doesn't wait for further input.

**Example:**
```bash
$ claude -p "Summarize README.md in 2 lines"
README explains how to install and use the Thai-language Claude Code guide.
It covers everything from installation to CI/CD integration.
$
```

> 💡 **Tip:** `-p` stands for "print" — easy to remember as "print and exit".

#### `cat file | claude -p "question"` — Sending Data via Pipe

**What it does:** Takes the output of another command (like `cat`, `git log`, `curl`) and feeds it to Claude as input.

**When to use:** Whenever you want Claude to analyze data from a file or command without copy-paste.

**Example:**
```bash
# Analyze an error log
cat /var/log/app.log | claude -p "find the main error patterns"

# Summarize commits
git log --oneline -20 | claude -p "summarize what shipped in the last 20 commits"

# Analyze JSON
curl https://api.example.com/data | claude -p "find anomalies"
```

#### `claude -c` — Continue the Latest Conversation

**What it does:** Re-enters the most recent session — Claude remembers everything you talked about before.

**When to use:** You stopped mid-task yesterday and want to pick up without re-explaining anything.

**Example:**
```bash
$ claude -c
[Resumed session from 2 hours ago]
> Which files did you edit earlier?
```

> ⚠️ **Gotcha:** `-c` continues only from the **current directory** — change folders and you'll lose the previous session.

#### `claude -r "name"` — Resume a Specific Session

**What it does:** Picks a specific session from history. With no name, a picker UI appears.

**When to use:** When several sessions are pending and you want a particular one.

**Example:**
```bash
claude -r              # open the picker
claude -r "auth-bug"   # find a session called "auth-bug"
```

#### `claude -w branch-name` — Create a Git Worktree (Parallel Work)

**What it does:** Creates a new git worktree + new branch + opens Claude inside it. Now you can work on 2-3 features in parallel.

**When to use:** Let Claude work on feature A while you work on feature B — no locks, no conflicts.

**Example:**
```bash
# Terminal 1: let Claude tackle a big feature
claude -w add-payment-gateway

# Terminal 2: you fix small bugs yourself
git checkout main
# fix bug, commit, push
```

> 💡 **Analogy:** Like opening two Word windows with two different documents — they don't interfere.

#### `claude --fork-session` — Fork a New Session from the Current One

**What it does:** Copies the current state (memory, context) into a new session. The original stays intact.

**When to use:** Want to try a new direction without breaking the main session — for example, attempt implementation A and B, then keep the better one.

#### `claude --remote` — Create a Session on claude.ai

**What it does:** The session runs on Anthropic's servers (not your machine) — close your terminal, the session keeps going.

**When to use:** Long jobs like big migrations or refactors across hundreds of files — you can shut down your laptop and sleep.

---

### Model and Effort Options

#### `--model <name>` — Select a Model

**What it does:** Tells Claude Code which model to use.

**When to use:** Save money (use Sonnet) or get a smarter brain (use Opus).

**Example:**
```bash
claude --model claude-fable-5-2  # Fable 5.2 — most capable, 1M context (new default Fable)
claude --model opus              # Opus 5.6 (new default Opus, 1M context)
claude --model sonnet            # Sonnet 5.6 (new default Sonnet, 1M context)
claude --model haiku             # Haiku 5.5 (new default Haiku, 1M context)
claude --model claude-opus-5     # Full name (specify exact version)
```

> 💡 **Analogy:**
> - **Opus** = a professor — top of the class, but slow and expensive
> - **Sonnet** = a researcher — solid, fast, fair price
> - **Haiku** = a quick-witted student — answers fast, cheap, fine for easy work

#### `--effort low|medium|high|max` — Effort Level

**What it does:** Tells the model how thoroughly to think before answering — higher = slower + more expensive + more accurate.

**When to use:** Hard problems that need detailed reasoning (use `high`/`max`); easy questions that need speed (use `low`).

**Example:**
```bash
claude --model opus --effort max         # Opus thinking at full power
claude --model sonnet --effort low       # Sonnet at fast speed
```

> ⚠️ **Gotcha:** `--effort max` is for the **Opus** family (e.g. Opus 4.8, which defaults to high effort on demanding tasks). Models that don't support an effort parameter ignore it / fall back to their default.

#### `--fallback-model <name>` — Backup Model

**What it does:** If the primary model is overloaded, use a backup instead.

**When to use:** When you can't afford interruptions — like CI/CD running 24/7.

**Example:**
```bash
claude --model opus --fallback-model sonnet
# Opus busy → automatically use Sonnet
```

---

### Permission Options

#### `--permission-mode <mode>` — Permission Mode

**What it does:** Controls how often Claude asks before running tools.

**Options:**

| Mode | Meaning | When to use |
|------|---------|-------------|
| `default` | Asks every time before using a tool | Normal work, safest |
| `acceptEdits` | Auto-approves Edit, still asks for Bash | You trust Claude's edits |
| `plan` | Plan Mode — Claude plans first, doesn't act | Big jobs, want a roadmap first |
| `auto` | Auto-approves most tools, still asks about destructive ones | Long jobs, want it smooth |
| `dontAsk` | Doesn't ask about tools listed in `allowedTools` | Used with `--allowedTools` |
| `bypassPermissions` | Skip every permission (dangerous!) | Sandbox only |

**Example:**
```bash
claude --permission-mode plan          # See the plan first
claude --permission-mode acceptEdits   # Smoother but still safe
```

#### `--enable-auto-mode` — Enable Auto Mode

**What it does:** Starts the session in Auto mode (the same one toggled by `Shift+Tab`) — fewer permission prompts.

**When to use:** You want to start in Auto mode without pressing Shift+Tab afterwards.

#### `--dangerously-skip-permissions` — Skip Everything ⚠️

**What it does:** Claude can run **any** command — `rm -rf`, `curl | bash`, **anything**.

**When to use:** Only inside a **throwaway container/VM** — like GitHub Actions or a Docker container.

**❌ Never use on:**
- Personal machines
- Production servers
- Machines holding important files
- When the prompt pulls data from the internet (prompt injection risk!)

**OK CI/CD example:**
```yaml
# GitHub Actions (in a throwaway VM)
- run: claude --dangerously-skip-permissions -p "run tests and fix failing"
```

#### `--allowedTools "Tool1,Tool2"` — Pre-Approve Tools

**What it does:** Pre-declares which tools can be used without asking.

**When to use:** You want Claude to run certain tools freely (no prompt every time) but still block dangerous ones.

**Example:**
```bash
# Allow Read and Edit, still ask before Bash
claude --allowedTools "Read,Edit,Grep,Glob"

# Allow Bash only for git/npm commands
claude --allowedTools "Bash(git *),Bash(npm *)"
```

#### `--disallowedTools "Tool1,Tool2"` — Block Tools

**What it does:** Forbids specific tools — regardless of any other permission.

**When to use:** When you want to forbid certain tools — like "never delete files" or "never push commits".

**Example:**
```bash
claude --disallowedTools "Bash(rm *),Bash(git push *)"
```

---

### System Prompt Options

#### `--system-prompt "text"` — Replace Entirely

**What it does:** Overwrites the entire System Prompt — Claude forgets it's "Claude Code".

**When to use:** You want Claude Code as a base but with a totally different persona/role (very advanced).

**Example:**
```bash
claude --system-prompt "You are a security auditor. Only point out vulnerabilities."
```

> ⚠️ **Gotcha:** Be careful — Claude stops being a normal coding assistant. Use only for special personas.

#### `--system-prompt-file <path>` — Load from File

**What it does:** Same as `--system-prompt`, but reads from a file — handy for long prompts.

**Example:**
```bash
claude --system-prompt-file ./prompts/security-auditor.md
```

#### `--append-system-prompt "text"` — Append (recommended!)

**What it does:** Adds extra instructions **after** the original System Prompt — Claude is still Claude Code.

**When to use:** When you want to add a special behavior just for this session, without overwriting core behavior.

**Example:**
```bash
claude --append-system-prompt "Always reply in Thai with lots of emoji"
claude --append-system-prompt "Never modify files in the /legacy folder"
```

---

### Output Options

#### `--output-format text|json|stream-json` — Output Format

**What it does:** Tells Claude what format the output should be in.

**Options:**

| Format | When to use | Looks like |
|--------|-------------|------------|
| `text` (default) | For humans to read | Normal text + nice UI |
| `json` | Scripts that process the result | One JSON blob |
| `stream-json` | Streaming + real-time processing | Multiple JSON blobs separated by newlines |

**Example:**
```bash
# Human-readable
claude -p "summarize README"

# Script-readable
claude -p "summarize README" --output-format json | jq '.result'
```

#### `--json-schema <schema>` — Force JSON Format

**What it does:** Forces Claude to answer in JSON matching a given schema — no need to guess the format.

**When to use:** When you want predictable structured output like `{name, age, email}`.

**Example:**
```bash
claude -p "extract user info from this email" \
  --json-schema '{"type":"object","properties":{"name":{"type":"string"},"email":{"type":"string"}}}'
# Output: {"name":"John","email":"john@example.com"}
```

#### `--input-format text|stream-json` — Input Format

**What it does:** Tells Claude what format the piped input is in.

**When to use:** When sending input with metadata as JSON (advanced).

#### `--verbose` — Show Detailed Logs

**What it does:** Shows every tool call and decision Claude makes — step by step.

**When to use:** Debug why Claude did something, or profile where time/tokens went.

**Example:**
```bash
claude -p "add tests for utils.ts" --verbose
# You'll see: Reading utils.ts... Writing utils.test.ts... etc.
```

#### `--debug <categories>` — Enable Debug Mode

**What it does:** Sends very detailed logs to stderr — only for selected categories.

**When to use:** Bug-reporting to Anthropic, or debugging a deep issue.

**Example:**
```bash
claude --debug api,mcp -p "test"   # debug only API + MCP
```

---

### Advanced Options

#### `--bare` — Bare Mode ⭐ (very important)

**What it does:** Disables **everything** related to customization: Hooks, Skills, Plugins, MCP, Memory (CLAUDE.md).

**When to use:**
- CI/CD that needs **predictable** behavior, independent of personal config
- Reproduce a bug that might come from a plugin
- Benchmark Claude Code core itself

**Example:**
```bash
# CI/CD safe — no personal hook/plugin interference
claude --bare -p "lint the code" --output-format json
```

> 💡 **Analogy:** Like Chrome Incognito + all extensions disabled — clean default state.

> ⚠️ **Gotcha:** `--bare` ≠ `-p`. `-p` means "answer once and quit"; `--bare` means "don't load customization". They can be combined.

#### `--max-turns <n>` — Limit the Number of Turns

**What it does:** Forbids Claude from running more than `n` turns (1 turn = 1 think + tool use cycle).

**When to use:** When you fear an infinite loop or scope creep — force the job to finish in N steps.

**Example:**
```bash
claude -p "fix this bug" --max-turns 10
# Claude tries to finish in 10 turns; if it goes over → stops with a report
```

#### `--max-budget-usd <amount>` — Cap the Budget

**What it does:** Stops once the token cost reaches the given USD amount.

**When to use:** When you fear runaway costs — especially in CI/CD or large batch jobs.

**Example:**
```bash
claude -p "refactor whole codebase" --max-budget-usd 5
# Hits $5 → stops immediately
```

> 💡 **Tip:** Combine with `--max-turns` for double protection.

#### `--config <file>` — Load an MCP Config

**What it does:** Use a specific MCP config file instead of the default.

**When to use:** When you have multiple MCP server sets and switch between them per task.

#### `--add-dir <path>` — Add a Directory

**What it does:** Extends the working directory so Claude can read/write in another folder too.

**When to use:** Cross-monorepo work, or when you want Claude to see another project's code as reference.

**Example:**
```bash
cd ~/my-app
claude --add-dir ../shared-lib --add-dir ~/docs
```

#### `--agent <name>` — Specify a Subagent

**What it does:** Starts the session with a specific subagent (like code-reviewer, security-auditor).

**When to use:** You want a specialized persona right away, without spawning from the main session.

**Example:**
```bash
claude --agent code-reviewer -p "review this PR"
```

#### `--init` — Run Initialization Hooks

**What it does:** Runs init hooks before starting the session (e.g., load env, fetch data).

#### `--bg` / `--bg --exec "<cmd>"` — Background Session

**What it does:** Starts a background session, or runs a shell command in the background (also via `! <command>` inside a session). `--bg --name <name>` labels it.

**Example:**
```bash
claude --bg --name nightly --exec "npm run build"
```

#### `--plugin-url <url>` — Install a Plugin from a URL

**What it does:** Installs a plugin straight from a URL. `--plugin-dir` also accepts `.zip` archives.

#### `--from-pr <url>` — Start from a Pull Request

**What it does:** Now accepts GitHub, **GitHub Enterprise, GitLab MR, and Bitbucket** PR URLs.

#### `--version` — Show Version

**Example:**
```bash
$ claude --version
2.1.191
```

---

### Other Commands

```bash
claude auth login          # Log in
claude auth logout         # Log out
claude auth status         # Check status
claude setup-token         # Generate a token for CI
claude mcp                 # Manage MCP servers
claude plugin              # Manage plugins
claude update              # Update to the latest version
claude agents              # List subagents
claude remote-control      # Start the remote control server
claude ultrareview [target]   # Non-interactive code review for CI/scripts; prints findings to stdout (--json for raw). Exit 0 on completion, 1 on failure
claude purge [path]           # Delete all Claude Code state for a project. Flags: --dry-run, -y (yes), -i (interactive), --all (was `claude project purge`, still works with a notice)
claude plugin prune        # Remove orphaned auto-installed plugin dependencies (claude plugin uninstall --prune cascades)
```

### New in v2.1.191

- `claude mcp login <name>` / `claude mcp logout <name>` — authenticate or sign out of an MCP server from the CLI without opening `/mcp`. Add `--no-browser` to complete OAuth over SSH by pasting the URL.
- `claude plugin init <name>` — scaffold a new plugin under `.claude/skills` (no marketplace needed).
- `--safe-mode` (env `CLAUDE_CODE_SAFE_MODE=1`) — start Claude Code with ALL customizations disabled (CLAUDE.md, plugins, skills, hooks, MCP) for troubleshooting.
- `--agent <name>` — choose which configured agent a dispatched/background session runs as (overrides the `agent` field in `settings.json`).
- `--fallback-model <model>` — now also applies to interactive sessions; pairs with the `fallbackModel` setting (up to 3 models tried in order on overload).

### New in v2.1.208

- `--ax-screen-reader` — opt-in **screen reader mode** with plain-text rendering; can also be enabled via `CLAUDE_AX_SCREEN_READER=1` or `"axScreenReader": true` in settings.

### New in v2.1.211

- `--forward-subagent-text` — include subagent text and thinking in `stream-json` output; can also be enabled via `CLAUDE_CODE_FORWARD_SUBAGENT_TEXT=1`.

### New in v2.1.212

- `claude auto-mode reset` — restore the default auto-mode configuration, with a confirmation prompt (pass `--yes` to skip).

### New in v2.1.223

- `claude --teleport <session id>` — cloud sessions now show a `/teleport` hint telling you how to continue that session locally.

### New in v2.1.224

- `claude self-hosted-runner` — turn your own machines or containers into **self-hosted environments**: a place where Claude Code web, mobile, and desktop sessions run (Team and Enterprise plans).

### New in v2.1.226

- `claude agents` now shows the **workspace trust prompt** when it starts in an untrusted directory, matching what `claude` already does *(v2.1.225)*.

### New in v2.1.229

- `claude remote-control --continue` — resume the most recent Remote Control session instead of starting a new one.
- **`claude self-hosted-runner` requires `--base-dir` on Windows** — Windows startup no longer has a default checkout directory, so you must pass the base directory explicitly.

### New in v2.1.233

- **GitLab merge requests in `--worktree` and `claude agents`** — the `--worktree` flag accepts a GitLab merge request URL, and the `claude agents` view displays merge requests as `!N`.
- **`[claude-code:unrecognized_model]` diagnostics in print mode** — when a request goes out for a model ID Claude Code doesn't recognize, print mode writes a `[claude-code:unrecognized_model]` line to stderr; map the ID with `modelOverrides` to silence it.
- **`claude self-hosted-runner` starts faster** — the session branch is created without rewriting the working tree, and two server round trips no longer block the agent's launch.

### New in v2.1.234

- **`claude setup-token` rejects unexpected extra arguments** — stray arguments now produce an error instead of being silently ignored.

### New in v2.1.235

- **`claude rc` checks enterprise gateway availability** — Remote Control now runs the same enterprise-gateway availability check that interactive startup does.

### New in v2.1.238

- **`claude self-hosted-runner --defer-shutdown-max-min <minutes>`** — on `SIGTERM` the runner keeps serving sessions that are still attached, parks whatever is left after that many minutes, then exits.
- **`claude self-hosted-runner --proxy-authorization-command` / `--proxy-authorization-file`** — for egress proxies that require a freshly issued `Proxy-Authorization` header on every connection.
- **`claude plugin install` / `claude plugin update` ask for confirmation** — both now prompt `[y/N]`, showing a catalog entry's `headersHelper` command before it runs; pass `-y` to skip the prompt. See [[18-plugins]].

### New in v2.1.246

- **Non-interactive sessions auto-continue after a dropped stream** — `claude -p`, SDK and cloud sessions now automatically continue a response cut off mid-stream by a server error, connection loss, or stall, instead of ending with an error.

### New in v2.1.248

- **`--restricted` flag** — removes the built-in tools that run commands or code and `WebFetch` (unless named in `--tools`), keeps file tools inside the working directory, refuses `bypassPermissions`, and ignores user, project, and local settings files. Also available as `CLAUDE_CODE_RESTRICTED=1` — see [[23-environment-variables]].
- **`claude self-hosted-runner --client-label <label>`** — override the label the runner registers with (default: the hostname); also settable via `SELF_HOSTED_RUNNER_CLIENT_LABEL`.

### New in v2.1.251

- **Background session commands in `claude --help`** — `attach`, `logs`, `stop`, `respawn`, and `rm` are now listed in the help text, and the `--resume` message for a running background session names the exact `claude attach <id>` command to use. See [[41-background-agents]].

### New in v2.1.257

- **`--effort` no longer permanently lifts a default-effort hold** — using it on a model whose default effort is still held now applies for that session only; an effort picked on claude.ai for a Remote Control session also applies during the hold.
- **`claude --resume <session-id> --bg` continues the session itself** — when nothing else is running it, the session resumes under its own ID instead of silently starting a copy; when a copy is made, it is announced. See [[41-background-agents]].
- **Network paths are refused for extra directories** — `--add-dir`, `/add-dir`, and the `additionalDirectories` setting reject UNC shares and `/net/<host>` automounts with a message before touching them; on Windows, use a mapped drive letter instead.

### New in v2.1.259

- **`--permission-prompts none` for unattended headless hosts** — anything that would show a permission prompt is denied automatically, while the active permission mode (including auto mode) keeps deciding everything else. See [[05-permissions]].

### New in v2.1.261

- **`--append-subagent-system-prompt-file`** — reads the subagent system prompt from a file, for prompts too large to pass on the command line. See [[12-subagents]].

### New in v2.1.265

- **`--worktree` starts faster on large repositories** — the new worktree is checked out in parallel (needs git 2.32+).

### New in v2.1.267

- **`--system-prompt-snapshot off`** — renders the system prompt fresh on every request instead of reusing the prompt recorded with the conversation. Useful while iterating on prompt text.

### New in v2.1.268

- **`--json` on the `claude plugin` commands** — `install`, `uninstall`, `update`, `enable` and `disable` all accept `--json`, and every row of `claude plugin list --json` now carries `errorDetails` and `noteDetails`. See [[18-plugins]].
- **`claude self-hosted-runner --remove-session-state`** — off by default; when on, each session's per-session directories under `<base-dir>/_sessions/` are deleted when the session ends.
- **`configDirectory` in `claude auth status --json`** — the JSON output now names the config directory the session is using.

### New in v2.1.269

- **`claude plugin eval`** — runs a plugin's eval suite against Claude Code and returns scored, reproducible results as JSON plus an HTML report. See `claude plugin eval --help` and [[18-plugins]].

### New in v2.1.271

- **`--accept-command <sha256>` on `claude plugin install` / `claude plugin update`** — accepts exactly the command a previous `--json` run displayed, instead of blanket-approving with `-y`. See [[18-plugins]].
- **`claude self-hosted-runner --drain-marker-file <path>`** — when that file exists at a SIGTERM drain, the runner reports its exit to the server as a host drain (telemetry only).
- **`claude self-hosted-runner --host-config-snapshot disk|memory`** — for hosts whose config directory exceeds 64 MiB, which previously made runner sessions silently lose all host config (settings, skills, plugins, MCP servers).

### New in v2.1.281

- **`--agents` takes a JSON file path** — with `-p`, `--agents` accepts the path to a JSON file as well as inline JSON, and an agent's `prompt` may be empty. See [[12-subagents]].
- **`claude --bg` asks for workspace trust first** — a background session, and its project hooks, no longer starts in a directory that hasn't passed the workspace trust prompt; when not run interactively it exits instead. See [[41-background-agents]].
- **Self-hosted runners pass system prompts as files** — `claude self-hosted-runner` now hands system prompts to Claude Code as private files instead of command-line text, so large prompts no longer fail the launch. A wrapper or `command` hook that appends `--system-prompt` or `--append-system-prompt` must switch to `--system-prompt-file` or `--append-system-prompt-file`.

### New in v2.1.283

- **`--system-prompt` / `--append-system-prompt` combine with their `-file` forms** — you can pass the text flag and its `-file` flag together; the file's text comes first.
- **`--plugin-dir` load failures name the directory** — `plugin_errors` entries in the stream-json `system/init` message now carry a `path` for the directory that did not load. See [[18-plugins]].
- **`claude -p` starts faster** — it no longer loads the interactive UI.

### New in v2.1.285

- **`claude --desktop`** — opens the Claude desktop app on the current directory, or on a session with `--continue` / `--resume <id>`.
- **`claude plugin configure <plugin>`** — shows a plugin's options and which are unset, or saves new values read from stdin with `--values-stdin`. See [[18-plugins]].
- **`claude plugin install --config <server>.<key>=<value>`** — sets a bundled `.mcpb` MCP server's own settings at install time, so it starts without visiting `/plugin` → Configure.

### New in v2.1.286

- **`--bare` is leaner** — it now connects only the MCP servers named on the command line, sends the model no system reminders and starts no background tasks; under `--bare`, a shell command that reaches its timeout stops instead of moving to the background.
- **`claude auth status` reports `api_key` for a Console sign-in** — a Console sign-in's stored API key was reported as `claude.ai`; it now reports `api_key`.
- **`claude ultrareview` no longer prints a browser link** — the same goes for `/ultrareview`.

### New in v2.1.288

- **`claude project purge` → `claude purge`** — the command is renamed; the old name still works and prints a notice.
- **Background command time limit only in unattended sessions** — it now applies only to `-p`, Agent SDK, CI and cloud sessions; terminal, desktop app and VS Code sessions have no limit.
- **Up brings back a prompt cleared with Ctrl+C** — pressing Up on the empty prompt restores the draft, including pasted text and images.

### New in v2.1.290

- **`claude attach <name>` / `claude logs <name>`** — part of a session name now works in place of the session id. See [[41-background-agents]].

### New in v2.1.292

- **`claude plugin install --marketplace <source>`** — adds the marketplace if needed (under the same policy checks as `claude plugin marketplace add`), then installs the plugin from it. See [[18-plugins]].

### New in v2.1.293

- **`claude purge` reports what it couldn't delete** — when a file or folder can't be deleted, it now deletes the rest, lists what it could not delete, and exits 1 instead of stopping silently.

### New in v2.1.295

- **`claude -p` says what it's waiting for** — when a print-mode run stays open after its last turn and stderr is a terminal, a line on stderr says what the run is waiting for.

### New in v2.1.299

- **Resume command at exit names the session by ID** — the line printed at exit no longer uses the session name, so nothing in a name can run when the line is pasted; worktree sessions use `-w` and `-r` when the long flags don't fit the terminal.
- **`--shutdown-drain-sec` for `claude self-hosted-runner orchestrator`** — on SIGTERM it stops polling and gives the poll in flight and running spawn hooks up to that many seconds to finish.

### New in v2.1.300

- **`claude remote-control` drops `--sandbox` and `--no-sandbox`** — the flags never had an effect; passing either now exits with an error. Set `sandbox.enabled` in settings to sandbox sessions. See [[05-permissions]].
- **Exit force-kills lingering background commands** — a background command still running 1.5 seconds after being asked to stop is force-killed; in fullscreen mode such commands could previously be left running. See [[41-background-agents]].

### New in v2.1.307

- **Self-hosted runner checkout hooks time out after 30 minutes** — a checkout hook still running after 30 minutes is now stopped by default, failing the session's setup. If yours needs longer, raise `--checkout-hook-timeout-min` or set it to `0`. See [[41-background-agents]].

### New in v2.1.309

- **`claude ultrareview` requires workspace trust** — it asks on a terminal, else refuses. Scripts pass `--trust-workspace`, which takes no value (put a PR number or base branch before it), or set `CLAUDE_CODE_DISABLE_ULTRAREVIEW_TRUST_CHECK=1`. See [[23-environment-variables]].

### New in v2.1.311

- **`claude self-hosted-runner --hold-idle-file` / `--max-hold-min`** — keep an idle session while your host reports processes it left running. See [[41-background-agents]].
- **`ultrathink` runs at xhigh effort** — in the interactive terminal, `ultrathink` now runs its turn at xhigh effort on Opus 5.5, Sonnet 5.5, Haiku 5.5 and Fable 5.1 through Anthropic's API; typed while Claude is working, it raises the rest of that turn. The rainbow highlight appears only where the keyword can raise effort (not when quoted or part of a file path).
- **`[1m]` suffix dropped where it has no effect** — model names and IDs no longer show the `[1m]` suffix and its label on models where it changes nothing; the suffix is still accepted.
- **`--output-format json` / `stream-json` escaping** — DEL, C1 control and Unicode format characters inside strings are now written as `\uXXXX` escapes; parsed values are unchanged.

### New in v2.1.318

- **Sign-in expiry date** — `claude auth status` now reports when a stored claude.ai sign-in ends (`loginExpiresAt`), and `claude -p` JSON results include it as `credential_expires_at`.
- **Expiry warning in `claude -p` text output** — a one-line stderr warning appears starting 10 days before a stored claude.ai sign-in ends; when the login reaches its time limit, the error says so and names `claude auth login` and `claude setup-token`.

### New in v2.1.321

- **`claude remote-control --settings <file>`** — applies a settings file to every session it starts; if the file changes, no new session starts until you restart `claude remote-control`.
- **Remote Control sessions keep their folder** — a session stays in the folder it was started in; a connected client can no longer move it to another folder.

### New in v2.1.326

- **Startup warning for incomplete tool rules** — an `--allowedTools`, `--disallowedTools` or `--tools` entry that doesn't look like a complete rule now triggers a warning at start-up.
- **`--add-dir` and `/add-dir` show the trust prompt** in local terminal sessions for a folder you have not trusted yet; `claude --bg` refuses such a folder.
- **`--await-initialize` is refused with `--bg` or `--worktree --tmux`** — those never read the initialize request, so it no longer starts without the fields it carries.
- **`claude --bare --bg` on an unapproved API key** exits with an error if the background service lacks the key; moving such a `--bare` session to the background is refused in most setups.
- **Ctrl+O shows hidden startup notices.**

### New in v2.1.328

- **Self-hosted runner `--repository-folder`** — names the folder that sessions use for a repository at `--capacity 1`, in place of its path under the base folder (which can't be a symbolic link).
- **Labels for the `spawn-runner` hook** — `claude self-hosted-runner orchestrator --hook-label` hands chosen session labels to the hook, and `claude --environment --metadata key=value` labels a session for it.
- **New orchestrator metrics on `/metrics`** — `claude_code_self_hosted_orchestrator_session_queue_wait_by_reason_seconds` (tells a re-opened session's wait from a new one's) and `claude_code_self_hosted_orchestrator_sessions_given_up_total` (counts by cause how often Anthropic gave up starting a runner).
- **Self-hosted runner defaults** — a start-up warning when the host's settings.json sets a default permission mode that sessions ignore; the built-in `gh api` is off by default where settings guard Claude's GitHub tools by name (`--use-anthropic-gh true` turns it on); `CLAUDE_RUNNER_SESSION_UUID` and `CLAUDE_CODE_REMOTE_SESSION_UUID` are both set for the session and its `checkout`, `post-session` and `spawn-runner` hooks.

### New in v2.1.330

- **Sign in to organizations managed in Anthropic's Enterprise Admin Console** — after `claude auth login`, Claude Code applies the organization's settings and uses its cloud provider or gateway.
- **Shorter sign-in link** — `/login`, `claude auth login` and `claude setup-token` show a much shorter claude.ai link; set `CLAUDE_CODE_FULL_SIGN_IN_LINK=1` to print the full one if the short one shows an error or a script reads values from it. See [[23-environment-variables]].
- **`claude --teleport` may print the git commands** — in some setups it prints the commands for switching branch instead of running them; with `-p` it exits 1 until you switch.
- **Self-hosted runner `--start-dir`** (or `SELF_HOSTED_RUNNER_START_DIR`) — Claude starts its work in a folder of a repository, while settings and hooks load as without it.
- **`spawn-runner` hooks run side by side** — up to `--hook-concurrency` per orchestrator (4 by default); set it to 1 if yours can't run beside another. A checkout hook that exits with status 108 stops the session's start at once, without trying other runners.
- **New runner metrics on `/metrics`** — `claude_code_self_hosted_runner_order_to_registered_seconds` (work order issued to registration accepted, on orchestrator-spawned runners) and `claude_code_self_hosted_runner_order_to_first_session_seconds` (work order to first session handed over, on runners started for a session).

### New in v2.1.331

- **API connectivity section in `claude doctor`** — reports whether the API can be reached, with the HTTP status or the error, or says why it wasn't tested.

### New in v2.1.333

- **`--allowedTools` / `--tools` take the list as one value** — some lists given as several values now stop the launch; write the list in one value, such as `--allowedTools "Read,Edit,Write"`.
- **SDK sessions end background work when the host is gone** — background commands, monitors and wakeups end once the host has gone and no subagent runs; `CLAUDE_CODE_PRINT_BG_WAIT_CEILING_MS=0` opts out, and stream-json output adds `keep_alive` lines. See [[23-environment-variables]].

### New in v2.1.334

- **`claude --desktop` and `/desktop` on Windows Arm** — now available on Arm computers running Windows.
- **`--system-prompt` dynamic boundary on more providers** — on Bedrock, Agent Platform, Foundry, gateways or with experimental betas off, the text above a `__SYSTEM_PROMPT_DYNAMIC_BOUNDARY__` line gets its own cache breakpoint.
- **`claude gateway --config <file> --check config`** — checks a gateway config file without starting it; a start now reports a bad managed policy before it connects to Postgres.

### New in v2.1.335

- **`claude --desktop` and `/desktop` on Linux** — now available on Linux desktops.
- **`claude mcp add --web`** — adds a remote MCP server as a claude.ai connector from your terminal, on paid plans. See [[09-mcp-servers]].

### New in v2.1.336

- **Answering No at the startup `--add-dir` trust prompt** — now starts the session without that directory in most cases instead of exiting; Esc still exits.

### New in v2.1.339

- **Account-switch prompt** — before a conversation continues on a different account or organization than it started on, the terminal asks whether to exit, change login or continue in a copy; the "This session belongs to another account" dialog has a "don't ask again" choice, and `CLAUDE_CODE_DISABLE_ACCOUNT_DIALOG=1` turns the dialog off.

### New in v2.1.341

- **`--allow-account-switch`** — `claude -p` now stops before continuing a session from another account or API key (rolling out); `--allow-account-switch` or `CLAUDE_CODE_DISABLE_ACCOUNT_DIALOG=1` lets it continue.
- **`--callback-port` for MCP sign-in** — MCP sign-in now picks its local port differently; if your provider accepts only one port, set it with `--callback-port`.

### New in v2.1.345

- **`claude login` / `claude logout` point to `claude auth login` / `claude auth logout`** — instead of starting a session.

### New in v2.1.346

- **`claude -p` exits with status 1 when a skill or custom command can't build its prompt** — such as when its shell command fails; with text or JSON output it used to exit 0.

### New in v2.1.347

- **`claude --desktop` for API key and Console accounts** — `/desktop` and `claude --desktop` now work for people signed in with an API key or a Console account; `/desktop` asks before it copies your session to Claude Desktop.
- **`claude auth status` shows when an Enterprise Admin Console sign-in expires** — in the last 7 days before it expires, a warning also shows at startup and on stderr in `claude -p`.
- **`claude auth logout` asks MCP servers to revoke recently used logins** — where possible (some servers also sign you out on your other computers); it warns and names the MCP server logins that could not be revoked. `/logout` does the same.
- **`--rewind-files` exits with status 1 when nothing was restored** — when a file has no usable backup and that left nothing restored.
- **Prompt before a conversation continues on a different account or organization in VS Code and background sessions** — than the one it started on (rolling out).

### New in v2.1.348

- **`claude -p` can restore a damaged `~/.claude.json`** — set `CLAUDE_CODE_RESTORE_CONFIG_FROM_BACKUP` and it restores the file from its newest good backup instead of exiting.
- **`claude -p` warns on stderr when it continues although a managed hook failed** — the hook couldn't run, timed out or returned invalid JSON (on Windows, only with text output in a terminal).
- **`claude -p` and VS Code stop before a Claude plan's chat continues on a Console API key** — to go on, use `--fork-session` or `--allow-account-switch` with `claude -p`, or `/fork` in VS Code.

### New in v2.1.349

- **Background commands that reach the two-hour limit** — in cloud, `claude -p` and Agent SDK sessions, Claude can now keep waiting for a long job, or resume it.
- **Self-hosted runner: a repository's agent named like a built-in one is ignored without workspace trust (breaking)** — such as `Explore`, along with its tool and turn limits; rename the agent.
- **Self-hosted runner: `--release-idle-session-min` also releases a session that waits at a nested subagent's permission prompt** — save uncommitted changes in a `post-session` hook.

### New in v2.1.352

- **Folder trust in `claude remote-control` and `claude ultrareview`** — the question is now a menu that starts on No.
- **Self-hosted runner (breaking)** — log text changed: `may be severed` and `NOT reaching the child` are gone; look for `WARNING` lines with `NOT delivered` or `never acked`. `EnterWorktree`, with workspace trust, refuses a submodule or a repository the session didn't start with; use `cd`, or add `--add-dir <path>` in your wrapper. New log warnings cover a broken `managed-mcp.json`, invalid managed settings, `mcpServers` in `settings.json` (ignored there), and a host's MCP server that fails or needs a sign-in.

### New in v2.1.353

- **`earlier_results` in `claude -p --output-format json`** — the answers of earlier turns, when background work starts another turn.
- **`claude doctor` checks more** — a Claude in Chrome section that shows when your organization's policy disables it and names the policy key; on macOS and Linux, warnings for Windows-style sandbox paths in your own settings and for a managed `sandbox.enabled: false` that turns off your own sandbox setting.
- **`claude plugin disable --all` leaves default-on built-in plugins alone** — if an earlier run turned one off, run `claude plugin enable cc-plugin-<name>@builtin`.
- **Native installs and channel rollbacks** — from January 6, 2027, native installs stay on their version when a release channel moves back to a release before 2.1.353; `claude install <version>` still installs it.
- **Self-hosted runner** — `claude self-hosted-agent-proxy` supports Claude Tag configurations on self-hosted environments (public beta, Linux); `--hide-token-from-sandbox` (not on Windows) gives commands in the Bash sandbox a stand-in for the session token; (breaking) git reads without workspace trust fail on a split index (`git update-index --no-split-index` undoes it) and refuse to search submodules.

---

## 🎯 Real Examples (with Output)

### Example 1: Quick Question, No Session

```bash
$ claude -p "What's the difference between JavaScript and TypeScript? Briefly."
```

**Output:**
```
TypeScript = JavaScript + Type System
- JavaScript: dynamic typing, types checked at runtime
- TypeScript: static typing, types checked at compile time
- TypeScript must compile to JavaScript before running
- TypeScript catches bugs earlier but requires more boilerplate
```

---

### Example 2: Analyze Git Log

```bash
$ git log --oneline -10 | claude -p "Summarize what was developed this round"
```

**Output:**
```
This past week the team focused on:
1. Login bug fixes (3 commits) — fixed session timeout, OAuth refresh
2. Payment integration (5 commits) — Stripe + PromptPay
3. User service refactor (2 commits) — extracted repository pattern
```

---

### Example 3: Plan Mode Before Acting

```bash
$ claude --permission-mode plan "Refactor the auth system to support OAuth"
```

**Output (summary):**
```
[Plan Mode] Here's my plan:

Step 1: Extract auth logic from user.service.ts → auth.service.ts
Step 2: Create an OAuth provider interface
Step 3: Implement Google + GitHub providers
Step 4: Add middleware for token validation
Step 5: Write tests covering the OAuth flow

Proceed? [Approve / Modify / Cancel]
```

---

### Example 4: Run in CI/CD

```bash
# .github/workflows/ai-review.yml
- run: |
    git diff origin/main | \
    claude --bare -p "Review this diff. Output JSON: {issues: [], suggestions: []}" \
           --output-format json \
           --max-budget-usd 1 \
           --allowedTools "Read,Grep,Glob" \
           --dangerously-skip-permissions \
    > review.json
```

**Output (`review.json`):**
```json
{
  "issues": [
    {"file": "src/auth.ts:42", "severity": "high", "msg": "Missing input validation"}
  ],
  "suggestions": [
    {"file": "src/utils.ts", "msg": "Consider extracting helper function"}
  ]
}
```

---

### Example 5: Batch Processing

```bash
# Analyze every file in src/, one at a time
for f in src/*.ts; do
  echo "=== $f ==="
  cat "$f" | claude -p "find code smells" --model sonnet --max-budget-usd 0.10
done
```

---

### Example 6: Parallel Work with Worktrees

```bash
# Terminal 1: Claude on a big feature
claude -w refactor-auth "Refactor all auth to OAuth"

# Terminal 2: You handle an urgent bug fix
git checkout main
git pull
# fix bug, commit, push

# Terminal 3: Check on Claude's work
cd ../my-project-refactor-auth
git log
```

---

### Example 7: Combine Subagent + Plan Mode

```bash
$ claude --agent security-auditor \
         --permission-mode plan \
         --append-system-prompt "Focus on OWASP Top 10" \
         -p "audit this codebase"
```

**Output:**
```
[Security Auditor — Plan Mode]

I will check:
✓ Injection vulnerabilities (SQL, NoSQL, Command)
✓ Broken authentication
✓ Sensitive data exposure
✓ XXE
✓ Broken access control
... [all OWASP Top 10]

Estimated ~50 turns and ~$2. Continue?
```

---

## 🔧 Combo Patterns Used in Real Life

### Pattern 1: CI/CD Code Review (safe + cheap)

```bash
claude --bare \
       -p "$REVIEW_PROMPT" \
       --output-format json \
       --max-budget-usd 1 \
       --max-turns 20 \
       --allowedTools "Read,Grep,Glob" \
       --dangerously-skip-permissions \
       --model sonnet
```

**Why:** `--bare` keeps plugins from skewing results, `--max-budget-usd` caps the spend, `--allowedTools` restricts to read-only tools, `sonnet` is cheap, and `--dangerously-skip-permissions` is OK because we're in a throwaway VM.

---

### Pattern 2: Long-Running Refactor (big + safe)

```bash
claude --model opus \
       --effort high \
       --permission-mode plan \
       --max-budget-usd 20 \
       --fallback-model sonnet \
       "refactor entire payment module"
```

**Why:** Opus + high effort = max smarts; plan mode = preview before acting; fallback = no interruptions; max-budget = no runaway cost.

---

### Pattern 3: Quick Q&A (fast + cheap)

```bash
alias ask='claude -p --model haiku --max-budget-usd 0.05'

ask "Differences between let, const, var"
ask "Explain closure in one sentence"
```

**Why:** Haiku = fast + cheap; small max-budget = no waste; alias = easy to call.

---

### Pattern 4: Multi-project Analysis

```bash
cd ~/main-app
claude --add-dir ~/api-server \
       --add-dir ~/shared-types \
       "find type mismatches across these 3 projects"
```

**Why:** Claude sees all 3 repos at once → can cross-reference types.

---

### Pattern 5: Structured Output for a Pipeline

```bash
cat error.log | \
  claude -p "categorize errors" \
         --json-schema '{"type":"array","items":{"type":"object","properties":{"category":{"type":"string"},"count":{"type":"number"}}}}' \
         --output-format json | \
  jq 'sort_by(.count) | reverse | .[0:5]' | \
  curl -X POST https://slack.webhook -d @-
```

**Why:** json-schema = predictable output; pipe to jq + curl = pushes results to Slack.

---

### Pattern 6: Safe Sandbox Exploration

```bash
claude --bare \
       --disallowedTools "Bash(rm *),Bash(git push *),Bash(npm publish *)" \
       --max-turns 30 \
       --append-system-prompt "Read-only exploration. Don't modify anything."
```

**Why:** `--bare` = clean state; `--disallowedTools` = blocks destructive commands; the prompt reinforces the behavior.

---

### Pattern 7: Headless Cron Job

```bash
# crontab: 0 */6 * * *
0 */6 * * * cd /var/myapp && \
  claude --bare -p "check logs and alert if errors > 100" \
                --max-budget-usd 0.50 \
                --output-format json \
                --allowedTools "Read,Bash(grep *)" \
                --dangerously-skip-permissions \
  | mail -s "Claude Health Report" admin@example.com
```

**Why:** Every 6 hours Claude checks logs and emails — done in one command.

---

## ⚠️ Common Pitfalls (the traps beginners fall into)

### Pitfall 1: Confusing `-p` with `--bare`

| | `-p` | `--bare` |
|---|------|----------|
| **What it does** | Answer once and exit, no session | Disable customization (Hooks/Skills/MCP/Memory) |
| **Can continue session?** | ❌ No | ✅ Yes (without `-p`) |
| **Loads CLAUDE.md?** | ✅ Yes | ❌ No |

**They combine:** `claude --bare -p "..."` = answer once + don't load customization (CI/CD's favorite).

---

### Pitfall 2: Using `--dangerously-skip-permissions` on Your Own Machine 💀

❌ **Don't:**
```bash
# On your personal MacBook
claude --dangerously-skip-permissions "fix the build"
# Claude could run rm -rf, curl | bash, anything!
```

✅ **OK:**
- Inside a throwaway Docker container
- Inside a GitHub Actions VM
- Inside a VM you snapshot before running

> 💡 **Rule of thumb:** If you'd cry over losing the machine → **don't use it**.

---

### Pitfall 3: Forgetting Quotes Around a Multi-Word Prompt

❌ **Wrong:**
```bash
claude -p please refactor the calculateTotal function
# Shell splits the args → Claude only sees "please"
```

✅ **Right:**
```bash
claude -p "please refactor the calculateTotal function"
```

---

### Pitfall 4: Piping Binary Files into Claude

❌ **Doesn't work:**
```bash
cat image.png | claude -p "analyze this"
# Binary → Claude can't read it; crash or wrong result
```

✅ **Use the Read tool inside a session:**
```bash
claude
> Please read image.png   # Claude uses the Read tool which supports binary
```

---

### Pitfall 5: Expecting `-c` to Work Across Folders

❌ **Wrong:**
```bash
cd ~/project-a && claude   # have a chat
cd ~/project-b && claude -c   # ❌ doesn't find the project-a session!
```

✅ **Right:** `-c` is always tied to the working directory — `cd` back to the same folder.

---

### Pitfall 6: Using `--model opus --effort max` for Easy Tasks

❌ **Wasteful:**
```bash
claude --model opus --effort max -p "What is 2+2?"
# Paying premium to answer something Haiku could nail
```

✅ **Match model to difficulty:**
- General questions → `haiku`
- Normal coding → `sonnet`
- Complex tasks needing approach choice → `opus`

---

### Pitfall 7: Thinking `--max-budget-usd` Excludes Cache Hits

⚠️ **Watch out:** The budget counts every token sent (including cached ones) — not just "real cost".

If you use heavy caching, the actual cost may be lower than the cap — that's good for you, but don't set the cap so low it hard-fails often.

---

### Pitfall 8: `--allowedTools` with Bash Needs Patterns

❌ **Too broad (dangerous):**
```bash
claude --allowedTools "Bash"
# Any Bash command passes — including rm -rf!
```

✅ **Be specific:**
```bash
claude --allowedTools "Bash(git *),Bash(npm test),Bash(npm run *)"
# Only git, npm test, npm run xxx
```

---

### Pitfall 9: Running `claude update` in CI/CD

❌ **Don't do this:**
```yaml
# CI workflow
- run: claude update   # ❌ installs the new version every run → reproducibility broken
```

✅ **Pin the version in setup:**
```yaml
- run: npm install -g @anthropic-ai/claude-code@2.1.358
```

---

### Pitfall 10: Expecting `--bare` to Disable the **Network** Too

❌ **Misconception:** `--bare` = cuts internet
✅ **Truth:** `--bare` cuts **local customization** (Hooks/Skills/MCP/Memory) only — the Anthropic API still runs over the internet as usual.

---

## 📌 Beginner Cheat Sheet

**3 commands you'll use 80% of the time:**
```bash
claude                       # start working
claude -c                    # continue from earlier
claude -p "..."              # quick question
```

**3 flags to know before fully trusting Claude:**
```bash
--permission-mode plan       # see the plan first
--max-budget-usd 5           # cap the spend
--model sonnet               # save money
```

**3 flags for CI/CD:**
```bash
--bare                       # disable customization
--output-format json         # easy for scripts to parse
--allowedTools "..."         # restrict tools
```

---

---

## Navigation

- ⬅️ Previous: [[01-installation]]
- ➡️ Next: [[03-slash-commands]]
- 🏠 Index: [[README]]
- 🌐 Other language: [[../th/02-cli-commands]]
