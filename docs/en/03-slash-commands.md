---
title: "Slash Commands"
section: 3
lang: en
tags:
  - claude-code
  - slash-commands
  - commands
aliases:
  - "Slash Commands"
related:
  - "[[02-cli-commands]]"
  - "[[11-skills]]"
  - "[[04-keyboard-shortcuts]]"
---

# Slash Commands

### Benefits and Use Cases

> **Why use slash commands?**
>
> Slash commands are **shortcuts for tasks you do often**. Just type `/` followed by the command name and Claude executes the predefined steps automatically — reducing the time spent typing long commands and the chance of mistakes.

**Use Cases:**

| Scenario | Slash Command | Description |
|----------|---------------|-------------|
| **Done coding, want to commit** | `/commit` | Claude analyzes the diff, writes a meaningful commit message, stages the right files, and commits — no message-writing required |
| **Send a PR for team review** | `/pr` | Claude summarizes all changes, writes a title/description, pushes, and creates the PR — clear, well-explained PRs |
| **Want AI to review the code first** | `/review` | Claude reads the changes, finds bugs, security issues, and code smells, and provides recommendations |
| **Complex code that needs planning first** | `/plan` | Claude analyzes the problem and proposes a step-by-step plan before acting — reducing the risk of going down the wrong path |
| **Very tough problem, need deep thinking** | `/think` | Claude uses Extended Thinking to analyze deeply before answering — perfect for complex bugs |
| **Conversation is long, context near full** | `/compact` | Summarize the conversation to free up space and keep working |
| **Want to ask a quick aside** | `/btw what is the Config File name?` | Ask small questions without using tools — saves context |
| **Need to check the system repeatedly** | `/loop 5m "check error log"` | Claude repeats every 5 minutes — good for monitoring tasks |
| **Editing many files, want to do them in parallel** | `/batch` | Claude splits the work into chunks and runs them in parallel — much faster than one file at a time |
| **New project with no CLAUDE.md** | `/init` | Claude analyzes the project and creates a CLAUDE.md containing build commands, naming conventions, architecture |

Press `/` in a session to see all available commands.

### Session Management

| Command | Description |
|---------|-------------|
| `/help` | Show usage instructions |
| `/clear` | Start a new session (clear context) |
| `/compact` | Summarize the conversation to save context |
| `/memory` | View and edit CLAUDE.md and Auto Memory |
| `/config` | Open the settings page |
| `/doctor` | Diagnose basic problems |
| `/keybindings` | Configure keyboard shortcuts |
| `/rename` | Rename the session |
| `/resume` | Pick a previous session to continue |

### Code and Git

| Command | Description |
|---------|-------------|
| `/commit` | Stage and commit changes |
| `/pr` | Create a pull request |
| `/review` | Review code |
| `/code-review` | Review the diff for bugs/quality at chosen effort level. `--fix` applies fixes; `--comment` posts inline PR comments. (Renamed from the old `/simplify`.) |
| `/simplify` | Re-introduced as a **cleanup-only** review (reuse/simplify/efficiency) that applies its fixes. |
| `/init` | Generate CLAUDE.md from project analysis |

### Workflow and Control

| Command | Description |
|---------|-------------|
| `/plan` | Enter plan mode |
| `/think` | Turn on Extended Thinking (deeper reasoning) |
| `/debug` | Turn on debug logging |
| `/btw` | Ask a side question without affecting context |
| `/loop 5m "command"` | Repeat the command on the given interval |
| `/batch` | Run large work in parallel |
| `/schedule` | Create a scheduled task |
| `/goal` | Set a completion condition Claude keeps working toward across turns |
| `/reload-skills` | Re-scan skill directories without restarting |

### Extensions and Settings

| Command | Description |
|---------|-------------|
| `/agents` | ~~View and configure subagents~~ **Removed in v2.1.198** — ask Claude to create/manage subagents, or edit `.claude/agents/` directly |
| `/mcp` | Configure MCP servers |
| `/permissions` | View and manage tool permissions |
| `/plugins` | Browse and manage plugins |
| `/claude-api` | Help build apps with the Claude API |
| `/scroll-speed` | Adjust scroll speed with live preview |
| `/chrome` | Pick the browser for "Claude in Chrome" |
| `/usage-credits` | Show usage credits (renamed from `/extra-usage`; old name still works). `/usage` now shows a per-category breakdown (skills, subagents, plugins, MCP). |

> Note: `/effort` slider labels are now **"Faster" / "Smarter"** (was Speed/Intelligence).

### New in v2.1.191

| Command | Description |
|---------|-------------|
| `/rewind` | Resume a conversation from a point **before `/clear`** was run. |
| `/cd <dir>` | Move the session to a new working directory without breaking the prompt cache. |
| `/config key=value` | Set any setting from the prompt (e.g. `/config thinking=false`); `/config --help` lists shorthand keys. Works in interactive, `-p`, and Remote Control. |
| `/plugin list` | List installed plugins (`--enabled` / `--disabled` filters). |

Note: `!<cmd>` now makes Claude **respond to the command's output automatically**; set `respondToBashCommands: false` in `settings.json` to keep the old context-only behavior.
- **Bash mode (`!`)** now has live file-path autocomplete. *(v2.1.193)*

### New in v2.1.198

| Command | Description |
|---------|-------------|
| `/dataviz` | Chart & dashboard design guidance, with a runnable color-palette validator. |

### New in v2.1.201
- **Stacked skill invocations** — `/skill-a /skill-b do XYZ` now loads *all* leading skills (up to 5), not just the first *(v2.1.199)*.

### New in v2.1.205
- **`/doctor` is now a full setup checkup** that can diagnose *and fix* issues; `/checkup` is an alias.
- `/review <pr>` is a fast single-pass review again — use `/code-review <level> <pr#>` for the multi-agent review at a chosen effort level *(v2.1.202)*.

### New in v2.1.207
- `/cd` now suggests directory paths as you type, matching `/add-dir` *(v2.1.206)*.
- `/doctor` gained a check that proposes trimming checked-in `CLAUDE.md` files by cutting content Claude could derive from the codebase itself *(v2.1.206)*.

### New in v2.1.211
- `/usage-credits` now asks for confirmation before sending a request to organization admins.

### New in v2.1.212
- `/fork` now copies the conversation into a **new background session** (its own row in `claude agents`) while you keep working — the old in-session subagent behavior moved to the new **`/subtask`** command.
- Typing `/resume` in the agent view opens a picker of past sessions (including ones deleted from the list) and resumes your pick as a background session.
- Bare `/btw` reopens the side-question panel on your most recent exchange so you can browse earlier answers.

### New in v2.1.215
- **`/verify` and `/code-review` are manual-only now** — Claude no longer runs these skills on its own; invoke them with `/verify` or `/code-review` when you want them.

### New in v2.1.218
- **`/code-review` runs as a background subagent** — review work no longer fills your conversation, and stacked slash commands stay as its review target.
- **`/deep-research` is manual-only now** — it starts only when you invoke it; Claude no longer launches it on its own.

### New in v2.1.221
- **`/status` shows the session kind** — `interactive`, or a background job that is `attached` or `unattended`.
- **`/fork` creates its own worktree** — a forked session now works in a fresh worktree instead of the original session's checkout.
- **`/plugin install` retries on a stale catalog** — it refreshes the marketplace catalog and tries again before reporting a plugin as not found; plugins installed from `/plugin` also activate immediately when it's safe, instead of always needing `/reload-plugins`.

### New in v2.1.222
- **Diffs read raw git blobs** — the `/diff` view, the Remote Control workspace diff, and file-edit diffs in Claude Code on the web now use raw git blob content, ignoring workspace-configured diff drivers and `textconv`.
- **ultraplan is gone** — the ultraplan feature (`/ultraplan`, and "Refine with Ultraplan" in plan mode) has been removed.

### New in v2.1.223
- **`/review` is now an alias of `/code-review`** — one command reviews the current diff or a PR (`/code-review <level> <pr#>`); use `/code-review ultra` for a deep cloud review.
- **`/code-review` remembers your effort level** — calling it with no level reuses the level you typed last; type a level like `/code-review high` to change it.

### New in v2.1.229
- **`/commit-push-pr` no longer auto-approves dangerous flags** — git/gh commands carrying flags like `--force`, `--amend`, or `--no-verify` now go through the normal permission prompt instead of being approved for you.
- **`/login` repeats the token-override warning** — after a successful login it reminds you again that `CLAUDE_CODE_OAUTH_TOKEN` overrides the credentials you just created.

### New in v2.1.232
- **Fable 5 is an `/advisor` option again** — organizations with Fable access can pick Fable 5 as an advisor; the usage-credits consent is set up through `/model fable`.
- **`/feedback` and `/bug` open immediately** — invoking them while Claude is responding no longer waits for the turn to finish.
- **`/plugin install plugin@marketplace` refreshes the marketplace first** — a newly published plugin installs without you updating the marketplace by hand.
- **`/config` gained two rows** — "Dialog expiry" and "Messages from your other sessions" (accept / hold / refuse for cross-session inbound). See [[06-configuration]].

### New in v2.1.234
- **`/permissions` opens while Claude is working** — rule changes apply to the rest of the current turn. See [[05-permissions]].
- **More dialogs open mid-turn** — `/add-dir <path>` can be used while Claude is working, and the `/add-dir`, `/autocompact`, `/theme`, `/help`, `/config` and `/advisor` dialogs open mid-turn in the fullscreen TUI.
- **`/goal` clears itself on an unrecoverable error** — when a turn dies on something it can't recover from (revoked auth, an exhausted credit balance, a context overflow), the goal clears with a notice instead of staying armed.
- **`/goal` checks in on long-waiting background tasks** — when background tasks keep a goal waiting for 30+ minutes, Claude checks in on them instead of waiting indefinitely; set `CLAUDE_CODE_GOAL_CHECKIN_MINUTES=0` to opt out. See [[23-environment-variables]].
- **`/config` gained "Continue automatically at usage limit" and lost "Default teammate model"** — see [[06-configuration]].
- **`/tui` no longer drops launch tool restrictions** — it used to lose `--allowed-tools` / `--disallowed-tools` rules when restarting; now it declines to switch, and says why, when the session has restrictions a restart can't carry over.

### New in v2.1.236
- **A slash-command typo is reported, not guessed** — pressing Enter on a misspelled command, or one that isn't available in this session, now tells you instead of running the closest fuzzy match; prefixes and aliases still run as before.
- **`/goal` checks in on its own while parked** — an idle session whose goal is waiting on long-running background work now checks in automatically after 30 minutes, then 1 hour, then 2 hours, instead of waiting for you to come back. See [[23-environment-variables]].
- **`/usage` shows usage-credits spend for Team and Enterprise** — the spend row now appears for Team and Enterprise members, and shows a capped row at 0% before anything has been spent.

### New in v2.1.239
- **`/claude-api upgrade`** — migrates a Python project from the `anthropic` SDK 0.x to 1.x, and the skill's Python reference is updated for 1.x (timeouts use `anthropic.Timeout`, not `httpx.Timeout`).
- **`/goal` check-ins back off** — repeat check-ins on long-running background work now wait 30 minutes, then 1 hour, then every 2 hours, instead of repeating every 30 minutes.
- **`/goal` survives the resume picker** — resuming a session from the `claude --resume` picker now restores its active goal.

### New in v2.1.243
- **`/usage` gains a Loops breakdown** — per-loop run count, total tokens, tokens per run, and last run, so runaway or chatty `/loop` tasks are easy to spot. See [[31-cost-management]].
- **Keyless Console sign-in in `/login`** — the Anthropic Console path now offers "Sign in with your Console account" (recommended) alongside creating an API key, so organizations that don't allow API keys can still sign in.
- **`/status` reports more** — a `Skipped sources` line lists managed settings sources that are present but not applied because a higher-precedence managed source is active, and a new line shows whether GitHub is connected for Claude Code on the web (Pro/Max), pointing to `/web-setup` when it isn't.
- **`/model`, `/fast` and `/effort` apply immediately everywhere** — on Bedrock, Vertex and Foundry, and when telemetry is disabled, they now run right away instead of queueing until the turn ends.

### New in v2.1.246
- **`/cd` applies the new directory's setup immediately** — project settings, hooks, `.mcp.json` servers (behind the usual approval prompt), skills, and agents take effect right after the move instead of waiting for `--resume`.
- **Claude can start `/code-review` on its own everywhere** — including on Bedrock, Vertex AI and Foundry, through the Claude apps gateway, and when telemetry or non-essential traffic is disabled.
- **`/goal` check-ins are capped** — idle sessions start at most three check-ins on long-running background work per goal; your next message allows three more.

### New in v2.1.247
- **Claude can draft feedback reports** — when something goes wrong in a session, Claude can draft a feedback report with the new `SendFeedback` tool for you to review and send from `/feedback`. Turn it off with the `feedbackDrafts` setting (see [[06-configuration]]).
- **`/claude-api cost-optimize`** — profiles an existing project's Claude API spend and works through cost levers (caching, token hygiene, batch, effort, model choice) one measured change at a time. The `/claude-api` skill also gains Admin API coverage (organization members, invites, workspaces, API keys, rate limit reports, workload identity federation, CMEK).

### New in v2.1.248
- **`/usage-credits`** — for Enterprise organizations billed through AWS Marketplace, self-serve Enterprise, and Enterprise trials: members can request a higher usage limit from their admin.
- **`/loop` self-paced mode is available everywhere** — the self-paced dynamic mode and the no-prompt autonomous default now also work on Bedrock, Vertex, and Foundry.
- **`/doctor` and `/status` explain server-managed settings** — a startup warning appears when the settings fail to load, and a line explains the load failure or why they weren't fetched (Bedrock/Vertex/third-party provider, custom `ANTHROPIC_BASE_URL`).

### New in v2.1.251
- **`/usage` gains a Spend limit bar** — for developers behind a Claude apps gateway with spend limits; status line scripts get a matching `rate_limits.spend_limit` field.
- **`/cost` shows per-session prompt-cache stats** — hit ratio, misses, tokens re-cached, and warm/cold status, with a matching `prompt_cache` object for status line scripts. See [[31-cost-management]].
- **`/effort` saves your default per model** — each model keeps its own effort setting when you switch models.
- **`/radio` is available everywhere** — on Bedrock, Vertex AI, Foundry, and Claude Platform on AWS, and when telemetry is disabled.

### New in v2.1.257
- **`s` in `/effort`** — change the effort level for the current session only, matching `/model`.
- **`/btw` history keys changed** — browse your recent side questions with `Shift+←`/`Shift+→` (or `[`/`]`), stepping back to the live answer; plain `←`/`→` no longer browse history.

### New in v2.1.260
- **`/diff` panel** — in fullscreen mode, `/diff` toggles a diff panel beside the conversation that shows your uncommitted changes as Claude edits.
- **`/advisor` text form** — `/advisor`, `/advisor <model>`, and `/advisor off` work as text commands in the desktop app, Remote Control, and other headless (`-p`/Agent SDK) sessions. See [[16-headless-mode]].
- **`/cost` explains prompt-cache misses** — `/cost` and the status line's `prompt_cache` field now include a likely cause for cache misses (e.g. tool definitions or system prompt changed, idle past the TTL). See [[31-cost-management]].

### New in v2.1.261
- **`/skill-doctor`** — shows which loaded skills go unused and what they cost in context, so you can prune them. See [[11-skills]].
- **"Organization policy" line in `/status` and `claude doctor`** — says why your organization's policy could not be loaded, such as a proxy not passing the endpoint through.
- **`/context` counts tokens locally when the token-counting API is unavailable** — a local estimate replaces the extra small-model requests. See [[14-context-management]].

### New in v2.1.265
- **Slash commands typed mid-prompt show a match list** — matches appear as a list instead of a single suggestion (outside fullscreen, `Tab` opens the list), and a plugin skill is now found by its bare name. See [[18-plugins]].

### New in v2.1.269
- **`/output-style [name]`** — lists the available output styles and switches to one. It works over Remote Control and in cloud and other headless sessions, not only interactive ones. See [[16-headless-mode]].
- **`/ultrareview --post` posts the PR comment itself** — the findings go to the PR as soon as they arrive and the comment link is printed, instead of a second cloud session being started to post them.

### New in v2.1.271
- **`/desktop`** — offers to download the Claude desktop app. The claude.ai desktop tip in the spinner now suggests it, and Bedrock, Vertex AI, Foundry and LLM gateway users get a tip pointing at the app too.
- **`/fast` works in Claude Code Remote sessions** — fast mode now applies in cloud and self-hosted runner sessions, either from the host's fast-mode setting or from `/fast` typed in the session, where your organization allows it. See [[41-background-agents]].

### New in v2.1.273
- **`/bug` and `/feedback` send only model-behavior params** — a report now carries just the model, system prompt and tools from the last API request; request metadata and `CLAUDE_CODE_EXTRA_BODY` fields are left out.

### New in v2.1.275
- **`/status` shows the account you signed in as through a gateway** — when a Claude apps gateway names the signed-in account during sign-in, you confirm that account before the credential is saved, and `/status` then reports it.
- **`/plugin install <plugin> --marketplace <source>`** — installs a plugin from a named marketplace; if that marketplace isn't added yet, Claude Code offers to add it first. See [[18-plugins]].

### New in v2.1.277
- **`/config` → "Project instructions"** — picks which instruction file the project uses. A project with no CLAUDE.md now reads `AGENTS.md` instead; this setting is where you change that. Not available on Bedrock, Vertex or Foundry yet. See [[07-claude-md]].

### New in v2.1.278
- **`/status` shows an "Auto mode server" row** — it tells you whether this session's auto mode classifier runs on the server or locally in the CLI. See [[05-permissions]].

### New in v2.1.280
- **`/effort` no longer carries an old saved level onto new models** — a level saved before `/effort` became per-model no longer applies to newly released models such as Opus 5.5; each starts at its own default until you pick a level there.
- **Opus 4.7, Opus 4.8 and Fable 5 respect the level you set** — they no longer hold their launch-default effort over `/effort` in `-p` or the Agent SDK, over a project, managed or `--settings` `effortLevel`, or over a per-model level. See [[06-configuration]].
- **`/autocompact` and `/fast` name their keys** — `/autocompact`'s footer hint now names ←/→, the keys that adjust other ordered values, and `/fast`'s footer names Space as the toggle key.
- **`/cost` explains more cache misses** — its cache-miss causes now name thinking mode and thinking display changes.

### New in v2.1.281
- **`/insights` recommends auto mode** — it estimates how many permission prompts auto mode could have handled in your recent sessions. See [[05-permissions]].
- **Artifact links become one footer pill** — the session's artifact links under the prompt are now a single pill (`⧉ name` or `⧉ N`) that opens `/artifacts`, which lists this session's artifacts first.
- **`/batch` works with a WorktreeCreate hook** — it runs wherever a WorktreeCreate hook provides the agent worktrees, not only inside a git repository. See [[10-hooks]].
- **Send now keeps running tools** — send now (`Ctrl+Enter` or `Ctrl+X Ctrl+S`) moves running tools to the background instead of cancelling the turn.
- **Leftover `/agents` entry removed** — the "(removed)" `/agents` entry is gone from the command menu and `/help`; typing `/agents` still explains where the wizard went.
- **`/tasks` confirms before stopping `/ultrareview`** — pressing `x` on a running `/ultrareview` now asks for confirmation first.

### New in v2.1.283
- **`/doctor prompt-audit`** (also `/checkup prompt-audit`) — audits your CLAUDE.md files, skills, agents and commands for prompting patterns written for older models; stale paths, stale commands and contradicting instruction files lead the report. See [[07-claude-md]].
- **`/context` counts MCP server instructions** — they appear as their own row and count toward the total. See [[09-mcp-servers]].
- **`/ultrareview` warns about uploads** — its launch dialog says that reviewing a local branch may upload uncommitted changes to tracked files.
- **`/model` drops "(1M context)"** — the Opus row and the Default model's name no longer show it where Opus already has a 1M context window; the window is unchanged.
- **`/rewind` and `/diff` use the shared list keybindings** — they move on the same `select:*` actions as every other list; `messageSelector:*`/`diff:*` rebinds still work. See [[04-keyboard-shortcuts]].

### New in v2.1.284
- **Ultracode is its own toggle in `/effort`** — press Tab in the slider or run `/effort ultracode [on|off]`; it no longer forces xhigh effort and stays on at any effort level. See [[39-dynamic-workflows]].
- **Rebindable `/effort` slider keys** — new `effortSlider:decreaseEffort`, `increaseEffort` and `toggleUltracode` keybinding actions let you rebind the slider's arrow and Tab keys in `keybindings.json`. See [[04-keyboard-shortcuts]].
- **`/mcp reconnect all`** — in the interactive terminal, retries every MCP server that failed to connect or needs authentication at once. See [[09-mcp-servers]].
- **`/rate-limit-options` is listed** — claude.ai subscribers now find it in `/help` and the command menu, so the usage-limit notices that mention it point to a command you can find.
- **`/usage` shows gateway spend in dollars** — the Claude apps gateway spend limit reads like "$271.40 / $500.00 spent this month" when the gateway runs this version or later. See [[06-configuration]].
- **`/recap` declines relayed requests** — arriving from a chat thread (your own included), a routine or a webhook it answers with a short notice; typed in the terminal, the Claude apps, Remote Control, `-p` or an SDK host it runs as before.

### New in v2.1.288
- **`/code-review --max-findings <n>|all`** — reports more or fewer findings than the usual limit; the choice is reused until you pass `--max-findings default`.
- **`/autocompact` is saved per model** — each model keeps its own auto-compact window when you switch. See [[14-context-management]].

### New in v2.1.290
- **`/code-review` at medium effort reports more** — on models without tuned review settings, including Opus 5.5 and Sonnet 5.5, it now also reports cleanup and CLAUDE.md-conventions findings.
- **`/claude-api managed-agents-onboard <url>|<quickstart-name>`** — sets up the Managed Agents pattern a page describes as `ant apply` files, or builds a Console quickstart template (such as `deep-researcher`) with the `ant` CLI.

### New in v2.1.299
- **`/effort` and `/fast` in agent view** — set what new sessions start with; a bare `/model`, `/effort` or `/fast` there opens a picker.
- **`/usage` warns about costly patterns** — max effort, workflows, always-on context and large tool results.
- **`/reload-skills` re-sends the full skill list to Claude** — the way to get skills back after compaction. See [[11-skills]].

### New in v2.1.300
- **`/advisor` on Claude Platform on AWS** — no advisor runs until you pick one with `/advisor`, the `advisorModel` setting or `--advisor`; `CLAUDE_CODE_DISABLE_ADVISOR_TOOL=1` turns it off. See [[23-environment-variables]].
- **`/sandbox` mode options read "Sandbox commands"** instead of "Sandbox BashTool".

### New in v2.1.304
- **`/auto-mode-setup`** — a guided setup that reads your project and recent sessions to teach auto mode about your environment; also available on Bedrock, Vertex, Foundry, Claude apps gateway and telemetry-disabled sessions. See [[05-permissions]].
- **`/claude-api managed-agents-secure`** — compares a Managed Agents agent's settings with Anthropic's published security guide, without changing anything.
- **`/reload-skills` sends only new or changed skills** — compaction now sends Claude the skill list again by itself. See [[11-skills]].
- **`/artifacts` delete confirmation uses numbered choices** — 1 or Enter keeps the artifact, 2 deletes it; y, n and Esc still work.
- **`/fast` on Opus 5.5 drops "(research preview)"** from its dialog title.

### New in v2.1.305
- **`/usage` warnings are one-line fixes** — each warning names its source, and `f` applies the fixes; the same fixes appear in VS Code and `/doctor`. See [[17-ide-integration]].
- **`/artifacts` delete confirmation no longer answers to `y`/`n`** — 1 or Enter keeps the artifact, 2 deletes it, Esc cancels.

### New in v2.1.307
- **`/claude-api api-version`** — moves Claude API code to API version `2026-10-21`. See [[11-skills]].

### New in v2.1.319
- **`/claude-api latency-optimize`** — finds where your Claude API code makes people wait and tries faster settings against your eval. See [[11-skills]].
- **`/tasks` has an "Earlier in this session" row** — it lists finished subagents, so you can reopen one and message it even after it leaves the list or you restart.
- **Self-paced `/loop` ends when a turn finishes without rescheduling** — it no longer schedules a fallback wakeup; set `CLAUDE_CODE_LOOP_KEEPALIVE=1` to keep the old behavior. See [[23-environment-variables]].
- **`/model` picker groups older models under a "More models" row** instead of listing them after the current ones.

### New in v2.1.323
- **`/security-review` asks before Claude runs it** — and skills' inline git commands stop in bare-repository worktrees and similar folders until you allow them, outside auto mode and bypass. See [[11-skills]].

### New in v2.1.327
- **`/tui classic`** is the new name for the non-fullscreen renderer; `/tui default` still works.
- **`/status` lists broken setup** — broken agent, skill, command and output style files, keybinding errors, an unavailable sandbox, ignored permission settings and hook matchers that never match.
- **`/config` notes overridden rows** — a note shows when other settings override a row; `/sandbox` and most `/config` value lists are unnumbered outside screen reader mode (use the arrow keys and Enter).
- **`/install-github-app` asks for confirmation** before it changes a repository.
- **`/export` no longer overwrites silently** — the dialog asks before replacing an existing file, and `/export <name>` keeps the file and says to run `/export`.

### New in v2.1.328
- **`/code-review` reports only bugs and CLAUDE.md violations** on most models — run `/simplify` for reuse, simplification and efficiency cleanups. Each finding is marked Important, Pre-existing or Nit, each summary ends with a suggested fix, and a clean review reads "Code review found no issues."
- **`/bug` asks Yes or No before sending**, so repeated Enters no longer send a report or open GitHub.
- **`/list-agents` shows its list to you alone** — Claude lists sessions itself when needed.
- **`/status` and `claude doctor` warn about a lost OpenTelemetry exporter** — a notice shows when an exporter has no endpoint and its data would likely be lost.
- **`/chrome` and the Claude in Chrome welcome screen** say that Claude Code asks before Claude acts on a site, unless your permission mode or a rule in `/permissions` answers.

### New in v2.1.329
- **`/tasks` lists more** — this session's scheduled tasks, `/loop` wakeups, the goal and this conversation's forks; `x` stops one after asking.
- **`/status` adds a "Marketplace auto-update" row** naming managed marketplaces that get no automatic updates, and why.

### New in v2.1.330
- **Recurring scheduled tasks and `/loop` run up to 30 days** instead of 7 while their session keeps running, and say when they end; tasks made before this release still end at 7 days. See [[20-scheduled-tasks]].

### New in v2.1.333
- **`/code-review` follows `REVIEW.md`** — local reviews now follow the root `REVIEW.md` on your repository's default branch.
- **Built-in tab in `/plugin`** — lists built-in plugins by group with plain names and shows the ones your organization's settings lock on or off; an "Example prompts" switch turns the "Try …" examples off. See [[18-plugins]].
- **Extras moved into built-in plugins** — `/stickers`, `/radio`, shipped spinner tips and words, example prompts, the terminal progress bar and the tab title's busy mark now need their built-in plugins running and can be turned off in `/plugin`; `spinnerTipsOverride` tips and `spinnerVerbs` still show. A command whose built-in plugin is off or not running names the plugin as `/plugin` lists it.

### New in v2.1.334
- **Search box in `/model`** — when the list has more than 25 models, typing matches model names and IDs; press ↓ to use `s` and the number keys.
- **Auto-compact window row in `/config`** — see and change the size that `/autocompact` sets.
- **Auto-compact defaults near 400K on 1M models** — the per-model auto setting is now near 400K on most current 1M-context models, in `-p` and SDK runs too (rolling out; on now with third-party providers or telemetry off). See [[14-context-management]].
- **`/code-review` follows folder-level `REVIEW.md`** — local reviews also follow `REVIEW.md` files in folders above a committed change.

### New in v2.1.335
- **Tab completion for command arguments** — for `/model`, `/effort`, `/mcp`, `/advisor`, `/tui` and `/color`; in these and the `/plugin` and `/config` menus, Enter runs what you typed unless you arrow to a row.
- **`/access`** — view the verification programs your claude.ai account is in, such as the Cyber Verification Program.
- **`/claude-api harness-audit`** — finds agent harness code written for older models (loop limits, sub-agents, context management, injected reminders, session-start code) and proposes fixes as a diff.
- **Gateway sign-in from `/login`** — finish signing in to your organization's gateway through its identity provider, over SSH or on Linux with no display.
- **`/mcp enable` / `/mcp disable` with no server name** — now open the MCP screen in the terminal; type `all` to change every server. See [[09-mcp-servers]].
- **Click to view files** — in fullscreen outside VS Code, in a git repository and a window 110 columns or wider, click a file path in a reply or tool row to see the file beside the chat, at the line named.

### New in v2.1.336
- **Search in `/help`** — the command lists in `/help` can now be searched; search fields are one line instead of a box.
- **`/status` rows for Enterprise Admin Console organizations** — the AWS profile the organization chose, and how its sign-in relates to your own `ANTHROPIC_BASE_URL`.
- **`/model` leaves out retired models** — except the one in use.
- **Amazon Bedrock proxy sign-in from `/login`** — identity provider sign-in in Enterprise Admin Console organizations, once an admin has registered the `/gateway-sign-in/callback` address.

### New in v2.1.345
- **`/release-notes` is now `/changelog`** — shows what's new since your last update and can be searched; the old name still works.

### New in v2.1.347

- **`/eval-builder` (beta on paid Claude plans)** — tests `/code-review` on your past pull requests, so you can see if a `REVIEW.md` change helps.
- **`/desktop` for API key and Console accounts** — also `claude --desktop`; `/desktop` asks before it copies your session to Claude Desktop.
- **`/remote-control <message>` turns Remote Control on and sends the message to Claude** — to name the session, use `/rename`. `/remote-control off` now turns it off.
- **`/code-review` with no target reviews only the current branch of a Graphite or git-town stack** — for all of it: `/code-review origin/main...HEAD plus uncommitted changes`.
- **`/code-review` findings are labeled** — ones about security or your `REVIEW.md` carry a label, and "Important" is gone, because any finding with no label is important.
- **`/logout` asks MCP servers to revoke recently used logins** — where possible; it names the MCP server logins that could not be revoked.

### New in v2.1.348

- **`/code-review` looks for missed bugs and hides minor findings** — in the terminal and cloud, on Opus 5.5 and Fable below max effort. `--include-nits` or `--include-pre-existing` shows them.

### New in v2.1.352
- **`/code-review --stack`** — reviews a branch and those it is stacked on in one run, with findings grouped by branch; with `--comment`, each finding goes to its own branch's pull request.
- **`/code-review` in `claude -p` and VS Code** — on Opus 5.5 and Fable below max effort, it looks for missed bugs and hides minor findings; `--include-nits` or `--include-pre-existing` shows them.
- **`/diff` tabs per repository** — one tab for each of your session's repositories (such as one added with `/add-dir`), and `/diff` works in sessions started in a folder that holds several repositories.
- **`/mcp` lists pending and rejected `.mcp.json` servers** — with what to do about each.
- **`/doctor` and `claude doctor` warnings** — when macOS's file-watching service uses too much memory, or your shell is slow to start even without its startup files.

### New in v2.1.354

- **`Shift+Up/Down` sets effort** — Apple Terminal: `Ctrl+X` then `=` or `-`; on clouds, newest models only; not on the Claude apps gateway or the Claude API with telemetry off.
- **Effort starts at medium on Opus 5.6 and Sonnet 5.6** — a level or auto-compact window saved for Opus 5.5 or Sonnet 5.5 doesn't carry over; set it again with `/effort` or `/autocompact`.
- **`/goal` takes up to 8,000 characters** (was 4,000) — Claude stops sooner once the goal is met, and says when only a limit such as "or stop after 20 turns" ended the goal.
- **`/rewind` keeps the current permission mode** when you pick a prompt from before a resume or `/branch`; a plan mode prompt still turns plan mode on.
- **`/fast` on Google Cloud's Agent Platform** — in the terminal it switches to Opus 5.6 where that can run fast.
- **`/doctor prompt-audit` checks saved memories** — and finds writing-style rules, such as "sacrifice grammar", that make Claude's writing worse.
- **`/status` flags an oversized `MEMORY.md`** — a start-up warning and a `/status` line appear when auto memory's `MEMORY.md` is over its 200-line or 25KB load limit.

---

---

## Navigation

- ⬅️ Previous: [[02-cli-commands]]
- ➡️ Next: [[04-keyboard-shortcuts]]
- 🏠 Index: [[README]]
- 🌐 Other language: [[../th/03-slash-commands]]
