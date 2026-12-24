---
title: "Permission System"
section: 5
lang: en
tags:
  - claude-code
  - permissions
  - security
aliases:
  - "Permission System"
related:
  - "[[06-configuration]]"
  - "[[23-environment-variables]]"
---

# Permission System

**Overview: how a tool call gets decided**

```mermaid
flowchart TD
    T["Claude requests a tool"] --> D{"Deny rule match?"}
    D -- "Yes" --> X["Blocked"]
    D -- "No" --> A{"Allow rule match?"}
    A -- "Yes" --> R["Runs immediately"]
    A -- "No" --> M{"Permission mode"}
    M -- "default" --> P["Asks you (y / n / a)"]
    M -- "acceptEdits" --> E["File edits auto-approved<br/>everything else still asks"]
    M -- "plan" --> PL["Read-only"]
    M -- "bypassPermissions" --> R
    M -- "auto" --> C{"Auto-mode classifier"}
    C -- "safe" --> R
    C -- "risky" --> P
```

### Benefits and Use Cases

> **Why have permissions?**
>
> Claude Code can run shell commands, edit files, and delete data. The permission system prevents Claude from doing things you **didn't intend**. You can choose your level of autonomy — from "ask about everything" to "do anything".

**Use Cases by Role:**

| Role/Scenario | Recommended Mode | Reason |
|---------------|------------------|--------|
| **Beginner developer** | `default` | Asks before everything — you learn what Claude does |
| **General-purpose coding** | `acceptEdits` | Can read/edit files freely; only asks for risky shell commands. Smooth without approving every step |
| **Exploring a project before editing** | `plan` | Claude can only read and propose plans, no actual edits — perfect for understanding a codebase first |
| **Long-running tasks, hands-off** | `auto` | Claude decides on its own with automatic safety checks. Good for big tasks you'll review later |
| **CI/CD pipeline** | `dontAsk` | Locked to approved tools, no prompts mid-run — runs without anyone needing to approve |
| **Secure container/VM** | `bypassPermissions` | Anything goes — only use in environments isolated from production |
| **Working with customer data** | `default` + `deny` rules | Block dangerous commands like `rm -rf` or `curl` — prevents data leaks |

**Real-world examples:**

```
Scenario: You're fixing a bug in production code
Recommendation: Start with "plan" to analyze, then switch to "acceptEdits" when ready to fix
How: Press Shift+Tab to switch modes instantly

Scenario: Have Claude refactor 50 files
Recommendation: Use "auto" mode because there are many files; with default you'd hit Approve hundreds of times
How: claude --permission-mode auto

Scenario: Run Claude in GitHub Actions
Recommendation: Use "dontAsk" + allowedTools to limit it to safe commands
How: claude --permission-mode dontAsk --allowedTools "Read,Bash(npm test)"
```

### Permission Modes

| Mode | What runs without asking | Best for |
|------|--------------------------|----------|
| `default` | File reading only | Getting started, sensitive work |
| `acceptEdits` | Read + edit files + common FS commands | General coding |
| `plan` | Read only (planning mode) | Exploring before changing anything |
| `auto` | Everything + automatic safety checks | Long-running tasks (experimental) |
| `dontAsk` | Only pre-approved tools | CI/CD with locked permissions |
| `bypassPermissions` | Everything except protected paths | Use only in containers/VMs |

### Switching Modes

- Press `Shift+Tab` in interactive mode
- Use the `--permission-mode <mode>` flag
- Configure in `settings.json`

**Auto mode** has matured: it no longer requires an opt-in consent step. A new `autoMode.hard_deny` rule type lets you hard-block actions in `settings.json`. The auto-mode classifier is improved for catching data-exfiltration patterns.

### Permission Rules

**Match all uses of a tool:**
```
Bash             # All Bash commands
Read             # Read every file
Edit             # Edit every file
```

**Add additional conditions:**
```
Bash(npm run build)              # Specific command
Bash(npm run *)                  # Wildcard
Read(./.env)                     # Specific file
Read(src/**)                     # Every file in a directory
WebFetch(domain:github.com)      # Specific domain only
Agent(Explore)                   # Specific subagent
Skill(commit)                    # Specific skill
```

### New in v2.1.191

- **Parameter-matching rules** — `Tool(param:value)` matches a tool's input parameters (with `*` wildcard), e.g. `Agent(model:opus)` to block Opus subagents.
- **Glob in deny tool-name position** — `"*"` in a deny rule denies all tools; unknown tool names in deny rules warn at startup.
- **Cross-session messaging hardened** — messages relayed via `SendMessage` from other Claude sessions no longer carry user authority; receivers refuse relayed permission requests and Auto mode blocks them.
- **Auto mode safety** — Auto mode now blocks destructive git (`git reset --hard`, `git checkout -- .`, `git clean -fd`, `git stash drop`), `git commit --amend` of commits it didn't make this session, and `terraform/pulumi/cdk destroy` unless you asked for that stack. It's also available on Bedrock/Vertex/Foundry (opt in with `CLAUDE_CODE_ENABLE_AUTO_MODE=1`).

### New in v2.1.195
- **`autoMode.classifyAllShell`** — route *all* Bash/PowerShell commands through the Auto-mode classifier, not just arbitrary-code-execution patterns.
- **Auto-mode denial reasons** now appear in the transcript, the denial toast, and `/permissions` → recent denials.

### New in v2.1.201
- **The "default" permission mode is now labeled "Manual"** across the CLI, `--help`, VS Code, and JetBrains — `--permission-mode manual` and `"defaultMode": "manual"` are accepted alongside the old `default` value *(v2.1.200)*.
- `AskUserQuestion` dialogs no longer auto-continue by default — opt into an idle timeout via `/config` *(v2.1.200)*.

### New in v2.1.205
- A grey **⏸ badge** now shows in the footer while you're in **Manual** permission mode, so the active mode is always visible *(v2.1.203)*.
- **Auto mode hardening** — blocks tampering with session transcript files, and asks before running `rm -rf` on a variable it can't resolve from context.

### New in v2.1.207
- **Auto mode is now on by default on Bedrock, Vertex AI, and Foundry** — the `CLAUDE_CODE_ENABLE_AUTO_MODE` opt-in is no longer required; turn it off with the `disableAutoMode` setting.
- Auto mode configuration is no longer read from the repo-resident `.claude/settings.local.json` — put `autoMode` settings in `~/.claude/settings.json` instead.

### New in v2.1.208
- **Hidden catastrophic removals now always prompt** — commands that wrap a catastrophic removal (e.g. `rm -rf ~`) in `$(…)`, backticks, or `<(…)` now ask for confirmation even in `--dangerously-skip-permissions` and Auto mode, matching the plain form.

### New in v2.1.210
- **Startup warning for misnamed permission rules** — `Write(path)`, `NotebookEdit(path)`, and `Glob(path)` rules now trigger a warning at startup; use `Edit(path)` or `Read(path)` instead.
- **Auto mode classifier defaults to Sonnet 5** — for external sessions the permission classifier now defaults to Sonnet 5, validated on the session's first request and pinned for the rest of the session.

### New in v2.1.211
- **"Always allow" rules now save at the repository root** — approvals granted inside a git worktree persist across sessions and other worktrees of the same repo.

### New in v2.1.214
- **`docker` daemon-redirect flags now prompt** — `docker` commands (including the Podman `docker` shim) carrying `--url`, `--connection`, `--identity`, or Podman's remote mode now require permission instead of running without one.
- **`file` magic/list flags need permission** — `file` commands using `-m`/`--magic-file` or `-f`/`--files-from` now require permission instead of being auto-allowed as read-only.

### New in v2.1.218
- **Auto mode opens fewer dialogs** — the dangerous-rm, background-`&`, and suspicious-Windows-path checks no longer open permission dialogs; the auto-mode classifier adjudicates them instead.
- **Plan mode with auto prompts less** — Bash commands the static analyzer can't prove read-only no longer trigger a prompt; the auto-mode classifier judges them instead.

### New in v2.1.221
- **Hidden zsh commands now prompt** — commands smuggled inside `[[ ]]` regex conditionals used to slip past the Bash permission check; they go through permission prompts now.
- **Quoted Windows paths now prompt** — PowerShell permission checks mishandled paths containing quote characters; such paths now ask for approval.
- **Sandboxed credential files can be masked** — the new `mode: "mask"` on `sandbox.credentials` lets a sandboxed command read a sentinel copy while the real value is substituted on egress (Linux/WSL; macOS falls back to `deny`). See [[06-configuration]].
- **Auto mode is cheaper and more predictable** — permission checks for parallel tool calls reuse the cached conversation prefix, and switching permission mode while a check is pending now prompts reliably instead of applying the stale result.

### New in v2.1.222
- **Auto mode screens agent-to-agent messages** — messages sent to other agent sessions via `SendMessage` now pass through the permission classifier before dispatch.

### New in v2.1.224
- **Sandbox violations are visible in Bash results** — a denied command now reports which file or network access the sandbox blocked and why, instead of the details never reaching the tool result.
- **Credential masking gained structured options** — `sandbox.credentials` masking now handles structured env values, JWT claims, and AWS SigV4 re-signing; the new options require `network.tlsTerminate` and are honored only from user settings, managed settings, or `--settings`. See [[06-configuration]].

### New in v2.1.228
- **Write no longer forces a read first on newer models** — the `Write` tool lets newer models overwrite an existing file they haven't read in the session, matching the `Edit` tool's rules; older models still have to read the file first.

### New in v2.1.229
- **Sandbox network domain lists are stricter** — IPv6 literals must be bracketed (`[::1]:443`), and ambiguous spellings are enforced fail-closed and flagged by `/doctor`.

### New in v2.1.232
- **GitLab secrets are redacted** — the `glrt-`, `gloas-`, `glptt-`, `glagent-`, `glimt-`, `glsoat-`, `glcbt-`, `glft-` and `glffct-` token families are redacted, and routable `glpat-` / `gldt-` tokens are redacted in full.
- **`glab` is protected like `gh`** — the GitLab CLI's config store now gets the same sandbox and credential-path protection as the GitHub CLI's.
- **Server-managed sandbox binary overrides need approval** — `sandbox.bwrapPath`, `sandbox.socatPath` and `sandbox.ripgrep` delivered through managed settings now require your approval instead of applying silently.

### New in v2.1.235
- **Permission dialogs match what a grant actually covers** — the display text and the "don't ask again" option now always describe exactly what approving would allow, and "don't ask again" is withheld when the contents can't be fully displayed.

### New in v2.1.236
- **Wildcard read-deny rules win inside allowed regions (macOS sandbox)** — a rule like `**/.env` now takes precedence inside a region the sandbox is allowed to read, covers the contents of any directory it matches, and can't be bypassed by renaming the denied file.
- **Auto mode reviews `Monitor` like Bash** — `Monitor` allow rules are set aside while auto mode is active, so Monitor commands go through the same review as Bash commands.
- **Auto mode's classifier behaves the same off the Claude API** — on Bedrock, Vertex AI and Foundry, and when telemetry is disabled, it now uses the Claude API defaults, including severity-scored classification.
- **Auto mode's git status check can't be fooled** — a repo setting `status.showUntrackedFiles=no` no longer makes it report a clean tree.

### New in v2.1.243
- **The sandboxed Bash prompt no longer lists allowed network hosts** — Claude now attempts requests (and you can approve new hosts) instead of assuming unlisted hosts are blocked.

### New in v2.1.246
- **Startup warning for wildcard-before-subcommand Bash rules** — allow rules like `Bash(git * main)` now trigger a warning at startup, since they also match options inserted before the subcommand.
- **`/permissions` gains an Auto mode tab** — view and edit auto mode classifier rules straight from the dialog.

### New in v2.1.247
- **Bash permission prompts point to auto mode** — a tip on the prompt explains auto mode, with a one-keystroke "Yes, and switch to auto mode" option.

### New in v2.1.251
- **Risky server-managed settings need your approval** — settings that terminate sandbox TLS, route sandbox traffic through your own proxy, inject credentials, or weaken sandbox isolation now require approval before they apply. `ANTHROPIC_CUSTOM_HEADERS` from managed or project settings also asks first when it sets a credential, org/tenant, routing, or API-behavior header (e.g. `Authorization`, `Host`). See [[23-environment-variables]].
- **Browser actions always go through Claude Code's permission checks** — including in sessions with telemetry disabled, which previously used the Chrome extension's own prompts. See [[40-claude-in-chrome]].

### New in v2.1.257
- **Containment Escape rule in auto mode** — cloud metadata-credential fetches, egress evasion, and cross-tenant reach are no longer auto-approved unless your environment marks them expected.
- **One-time prompt before reading outside your working directories** — auto mode now asks once before the first file read outside the working directories, with an option to block such reads (`permissions.blockReadsOutsideWorkingDirectories`).
- **Project-level `defaultMode: "bypassPermissions"` is ignored** — like `"auto"`, it no longer applies from `.claude/settings.json` or `.claude/settings.local.json`; set it in user or managed settings, or pass `--permission-mode`.

### New in v2.1.260
- **Trailing text invalidates a permission rule** — rules with text after the closing parenthesis (e.g. `Bash(ls) x`), which never matched anything, are now reported as invalid settings instead of being silently ignored.
- **`!` bash-mode runs outside the sandbox** — commands typed at the `!` bash-mode prompt run unsandboxed even when strict sandbox mode (`sandbox.allowUnsandboxedCommands: false`) is on, like typing into your own terminal.

### New in v2.1.261
- **Auto mode treats diagram-renderer links as uploads** — a link that packs content into a public diagram renderer's URL now counts as an upload to that site: no longer auto-approved unless you asked for it.

### New in v2.1.268
- **Plain `WebFetch` rules no longer cover the Artifact tool** — `WebFetch` deny and ask rules stop applying to Artifact tool reads and updates; use an `Artifact` rule (or `WebFetch(domain:claude.ai)`) to block or gate them.
- **Artifacts stay inside the session's folders when approvals are skipped** — in local Cowork sessions set to skip all approvals, the Artifact tool now refuses a local file outside the session's folders, or behind a symlink, instead of reading it without asking.

### New in v2.1.269
- **A `!` deny or ask rule stays inside its own settings source** — such a rule no longer applies beyond the settings file that wrote it, and a bare `!` negation is ignored.
- **Write rules follow a Bash `tee`** — `Edit()` deny rules and the write-path check now apply to the file a `tee` command writes, so a `Bash(tee:*)` allow rule no longer covers destinations outside the working directories.

### New in v2.1.271
- **Per-command `allowed_domains` for Bash, PowerShell and Monitor** — in auto mode with sandboxing, a command declares the hosts it needs; those hosts are reviewed together with the command and opened for that command alone, while every other host is refused.
- **A skill's or slash command's inline `!` shell commands follow default-mode rules** — in auto mode they now go through the normal permission rules instead of the classifier, and a command that no rule decides runs as a reviewed tool call. See [[11-skills]].
- **A subagent hands its result back through a reviewed call** — in auto mode the subagent reports to its caller through a dedicated hand-back call that the safety classifier reviews, instead of its last message being reviewed after the fact. See [[12-subagents]].

### New in v2.1.273
- **Auto mode judges locally on Bedrock, Vertex and Foundry** — these platforms now use the local classifier by default; set `CLAUDE_CODE_AUTO_MODE_SERVER=1` to use the platform's server-side classifier instead. See [[23-environment-variables]].
- **Bash lines the permission checker can't analyze prompt again** — the v2.1.268 change that checked Read and Edit deny rules on such lines (`eval`, `env -C`) is reverted, so a command like `time -p make build` asks for approval instead of being denied.

### New in v2.1.278
- **Auto mode defaults to the server-side classifier** — for Claude API and Enterprise users, and on Bedrock, Vertex, Foundry and gateways, auto mode is now judged by the server-side classifier, which does not charge for the classifier's own overhead. This reverses the v2.1.273 default on Bedrock, Vertex and Foundry; set `CLAUDE_CODE_AUTO_MODE_SERVER=0` there (and on gateways) to opt out and judge locally instead. See [[23-environment-variables]].
- **You get a warning when auto mode falls back to a billed classifier** — if the session can't use the server-side classifier and falls back to the billed one, Claude Code says so instead of quietly charging you; `/status` has an "Auto mode server" row showing which one this session uses. See [[03-slash-commands]].

### New in v2.1.281
- **Recursive `rm` on command-substitution output asks first** — a recursive `rm` whose only target is command-substitution output, such as `rm -rf "$(pwd)"`, no longer runs unprompted in auto mode or with `--dangerously-skip-permissions`; it asks even under a Bash allow rule, unless `CLAUDE_CODE_DISABLE_SUBSTITUTION_RM_PROMPT=1` is set. See [[23-environment-variables]].
- **The dangerous `rm` prompt times out in unattended modes** — in `--dangerously-skip-permissions` and auto mode it waits 2 minutes for an answer, then denies the command with a rewrite hint so unattended sessions keep going; `CLAUDE_CODE_DISABLE_DANGEROUS_RM_TIMEOUT=1` turns this off.
- **Wider dangerous-`rm` check** — it also flags a removal at a shell variable followed by a top-level directory name, at a variable derived from the working directory, or at a backslash-only target.
- **Server-side auto mode reviews read-only and sandboxed commands too** — where the classifier review runs server-side, read-only and sandboxed shell commands also wait for it and are blocked when it flags them.
- **`CLAUDE_CODE_AUTO_MODE_SERVER` on the direct Anthropic API** — it now applies there too: `0` opts out of the server-side classifier (the local classifier then counts toward usage), `1` opts in.
- **A permission rule containing a NUL byte matches nothing** — it is no longer expanded into a wildcard match.

### New in v2.1.282
- **Server-side auto mode is the default with telemetry off** — on a direct Anthropic API connection with telemetry turned off, auto mode now uses the server-side classifier by default; `CLAUDE_CODE_AUTO_MODE_SERVER=0` opts out. See [[23-environment-variables]].
- **`sandbox.excludedCommands` from project/local settings can be ignored** — when managed settings or `--settings` set `allowUnsandboxedCommands: false`, or managed settings set `allowManagedDomainsOnly: true`, project and local `excludedCommands` entries no longer apply.
- **Bash rules with a mid-pattern `:*` work from every source** — they were skipped in settings files while `--allowedTools` honored them; startup now warns how such a rule matches.
- **`Skill(anthropic-skills:*)` / `Skill(claude-ai:*)` cover only claude.ai-synced skills** — plugins or other skills that merely use those names are no longer covered. See [[11-skills]].

### New in v2.1.283
- **Auto mode is the starting mode on third-party providers or with telemetry off** — interactive sessions there start in auto mode when no permission mode is configured; `permissions.defaultMode` still overrides it.
- **`Skill(...)` deny rules reach further** — `Skill(anthropic-skills:<name>)` denies also block that skill when Claude Desktop delivers it as a plugin, and `Skill(skill:<name>)` denies match the skill's alias and display name. See [[11-skills]].
- **`claude-ai` reservation reverted** — `Skill(claude-ai:*)` rules are ordinary prefix rules again.
- **Managed `sandbox` block fails closed per value** — one invalid nested value no longer makes Claude Code ignore the whole managed `sandbox` block; the invalid value fails closed and the rest still applies.

### New in v2.1.284
- **Auto mode is the starting mode everywhere** — interactive terminal and VS Code sessions now start in auto mode when no permission mode is configured, on every plan and provider (v2.1.283 did this only on third-party providers or with telemetry off); `permissions.defaultMode` still overrides it.
- **"Yes, but ask again next time"** — a new answer in auto mode's prompt before a read outside the working directories: it allows that one read and still asks about later ones.

### New in v2.1.286
- **Stacked permission prompts show a count** — when several permission requests stack up, the prompt shows a count such as "2 of 5".
- **claude.ai artifact links in WebFetch ask like the Artifact tool** — no prompt while the session's network access is on, one per artifact while it is off; an auto-mode approval no longer counts where only you can answer.

### New in v2.1.287
- **Whole-tool `Bash` allow rules no longer cover writes to refused files** — a whole-tool `Bash` allow rule or an allowing hook now prompts for, instead of running, a shell write to a file Claude Code's file tools refuse outright (the Anthropic profile store, the host credentials file).
- **Symlink writes name where they land** — a shell write through a repo-committed symlink onto a sensitive file or out of the working tree names its destination and waits for a person, on lines with a `~` target too.
- **Waiting prompts show oldest first** — a new permission prompt no longer covers the one you're reading; prompts with a countdown still open on top.
- **Windows: warning when denying Bash also turns off PowerShell** — Claude Code warns at startup when a deny on the Bash tool also turns off the PowerShell tool, leaving Claude with no shell tool.

### New in v2.1.288
- **Auto mode compacts instead of failing on long conversations** — when a conversation grows too long for the client-side safety classifier to review, it is now compacted instead of prompting for, or failing, every tool call.
- **Auto mode classifier ignores a Sonnet 5.5 / Opus 5.5 pin** — the client-side classifier ignores an `ANTHROPIC_DEFAULT_SONNET_MODEL` pin that names Claude Sonnet 5.5 or Opus 5.5 and uses Claude Sonnet 5 instead.
- **Dangerous `rm` inside `bash -c` / `sh -c` now prompts** — such a command (for example on `/` or the home directory) no longer runs without a prompt in `bypassPermissions` mode or under a shell allow rule.

### New in v2.1.290
- **`pyright` and more forms of `ps` now ask** — `pyright` is no longer treated as a read-only command, and more forms of `ps` ask for approval instead of running without asking.
- **Repository settings can no longer turn on Claude in Chrome or set `CLAUDE_CODE_DISABLE_ATTACHMENTS`** — use `--chrome`, `/chrome` or your user settings for Chrome; shell, user and managed settings can still set `CLAUDE_CODE_DISABLE_ATTACHMENTS`. See [[40-claude-in-chrome]].

### New in v2.1.292
- **Strict sandbox auto-allows env-prefixed interpreter commands** — with strict sandbox mode set in user, managed or `--settings` settings, an interpreter command with an env var prefix like `FOO=bar python3 app.py` runs unprompted.

### New in v2.1.299
- **MCP allow rules reach only the server they name** — `mcp__a` no longer allows a server named `a__b` or `a_`; write `mcp__<server>__*` with the server's whole normalized name.
- **Plan mode no longer runs writes a hook allowed** — a write (MCP tool, file or shell command) that a `PreToolUse` hook or a mod's `tool.check` hook allowed is not run in plan mode; a one-time note also says when plan mode won't ask before most edits or commands because bypass permissions is available.
- **rm prompts only when a `-c` script runs `rm`** — an rm built at run time in a script Claude Code can't read no longer prompts unless `CLAUDE_CODE_STRICT_INLINE_SHELL_RM_PROMPT=1`. See [[23-environment-variables]].

### New in v2.1.302
- **`claude -p` and the Agent SDK start in `default` mode on third-party providers** — with no permission mode set, sessions on third-party providers with telemetry off or on a fresh install now start in `default`; pass `--permission-mode auto` to keep auto.
- **Server-side auto mode compacts instead of denying** — a conversation too long for the safety check is now compacted, instead of every checked tool call being denied.
- **Pick the client-side classifier's model** — `CLAUDE_CODE_AUTO_MODE_MODEL` chooses the model the client-side auto mode classifier uses; it does not change the model for server-side auto mode. See [[23-environment-variables]].

### New in v2.1.309
- **`sed -i` gets the standard Bash prompt** — it runs as written instead of showing a simulated file-edit preview; like other Bash edits, it is no longer restored by `/rewind`.
- **Dangerous `rm`/`rmdir` in bypass mode is denied at once in the Desktop app and VS Code** — instead of prompting, the command is denied with a rewrite hint, so unattended sessions keep going.
- **Sandbox-excluded commands ask before writing to write-list paths when the sandbox can't run** — while the sandbox is enabled but cannot run, commands the settings exclude from it now ask first; the unsandboxed fallback is refused there.

### New in v2.1.314
- **`permissions.blockWritesOutsideWorkingDirectories`** — Write, Edit and NotebookEdit refuse paths outside the working directories in every permission mode.
- **`/permissions` review tab is now "Recently blocked"** — the footer says what Esc will do with marked rows, and it refuses approving a call you can't read in full (including one the terminal is too short to show).

### New in v2.1.316
- **`autoMode.allow` without `"$defaults"` keeps the scheduled-task rule** — such a list no longer removes auto mode's built-in rule on scheduled-task prompts.

### New in v2.1.317
- **Account email check** — Claude Code asks before a web or shell tool call sends your account email address to the network.
- **Auto mode notice for subagents** — when auto mode's check has no answer for a subagent's tool call, a notice now appears in the main view.

### New in v2.1.319
- **`permissions.denyInsteadOfPrompting`** — a tool call that would wait on a permission prompt is denied and the turn continues, in terminal sessions, subagents and teammates.
- **Auto mode no longer falls back to the built-in classifier with telemetry or feature flags off** — including behind LLM gateways, calls the server can't check are asked about or denied; set `CLAUDE_CODE_AUTO_MODE_SERVER=0` to keep using the built-in classifier (Bedrock, Vertex and Foundry are unchanged). Behind a gateway, `CLAUDE_CODE_AUTO_MODE_SERVER=1` turns on the server-side check even with `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS` set; if managed settings set the latter, they must set the `1` too. See [[23-environment-variables]].
- **Projects and plugins can't re-enable auto mode's server-side check** — once you switch it off outside the project, a project's settings files or a plugin can no longer switch it back on.
- **A broader deny beats an exact ask** — a session's exact Bash or PowerShell ask rule is refused, not asked about, when a broader deny rule covers the command.
- **`which` with unusual flags asks** — the Bash tool asks for permission before running `which` with flags outside a lookup/display set.

### New in v2.1.321
- **`cp` and `mv` spelled by a path get the same checks** — commands such as `/bin/cp` and `/bin/mv` now get the same path checks as `cp` and `mv`.
- **Mods Claude writes turn on without asking in auto and bypass modes** — even with managed `allowUnsandboxedCommands: false` or `allowManagedDomainsOnly`; in `dontAsk` mode they don't load. See [[18-plugins]].
- **Mods' own tool calls raise no permission prompt** — a mod's `$.tool.call` and `$.mcp.call` don't prompt, even under your own ask rules or in `dontAsk` and `-p` runs; deny rules and organization policy still apply.

### New in v2.1.323
- **"Don't ask again" keeps secret-looking rules to the session** — an allow rule that looks like it holds a secret, or would be saved to a `settings.local.json` that git tracks, lasts for the session only and isn't saved.
- **Start-up warning for `*` in a variable's value** — Bash allow rules such as `Bash(PORT=* npm run dev)` now warn at start-up; a rule that names a variable with an attached wildcard, such as `Bash(NODE_ENV*)`, now asks.
- **Unavailable auto mode starts in Manual mode** — `--permission-mode auto` or a settings `defaultMode: auto` now starts in Manual mode, which asks first, when auto mode is unavailable.
- **Sandbox ignores writes granted through symlinks** — on macOS, Linux and WSL, write access granted through a symlink in a writable folder that leads elsewhere or to a missing path is ignored; grant the real path instead. On macOS and Linux, `git worktree add`, `move` and `remove` now fail read-only in the sandbox.

### New in v2.1.325
- **Sandboxed Bash commands follow the normal permission flow by default** — set `sandbox.autoAllowBashIfSandboxed: true` to keep running them without prompts; when managed settings turn the sandbox on, set it in your highest-ranking managed source.
- **Read-only git commands ask first outside the project** — in a repository that isn't the project's or one you trusted; name it with `--add-dir` (not the `additionalDirectories` setting) to run them without prompts.
- **Scheduled tasks and `/loop` ask before running a skill that declares `allowed-tools` or hooks** — add `Skill(name)` to `permissions.allow` to run it unattended.
- **"Always allow" in Desktop, IDE and SDK hosts** — a rule alone is offered only when saving it would allow that command again, so a scheduled task that relied on one can now wait for you.
- **Relative deny and ask rules** (e.g. `Read(./.env)`) keep covering the project after a `cd`, and now also apply in added directories.
- **Sandbox refuses writes to `.claude` settings, skills, agents, commands and hooks in added directories**, as it does in the launch folder.
- **Worktree isolation** — an isolated worktree session or agent is refused `git bisect run`, `git maintenance register|start` and `scalar`'s set-up commands, and is told what still works.

### New in v2.1.326
- **Sandboxed commands write to fewer folders** — on macOS, Linux and WSL they no longer write to some sensitive home folders by default; some can be allowed with `sandbox.filesystem.allowWrite` in user or managed settings.
- **Sign-in files are protected** — Claude's file tools refuse writes to Claude Code's sign-in files such as `.credentials.json`, and the Bash permission check asks before more commands reach them.
- **Bypass permissions mode asks for some tool calls** — or denies them where no one can be asked; the PowerShell tool also asks about some more commands even in bypass mode, and refuses some of them.
- **Auto mode and wildcard allow rules** — auto mode ignores wildcard shell allow rules that name no program or start with `$HOME`, so the safety check decides those commands; wildcard rules whose program is a Windows backslash path are now judged too (exact rules keep their allow).
- **Managed `autoMode.environment` without `"$defaults"`** now replaces every built-in entry in Claude Desktop and Agent SDK apps too — add `"$defaults"` or copy the sensitive-target entries.
- **Default mode when policy hasn't loaded** — terminal and VS Code sessions with no mode set start in auto mode, not Manual; sessions that start in auto by default take a server-managed `defaultMode` once settings load. Organizations with the Claude Code + Cowork HIPAA configuration also start in auto mode by default (`disableAutoMode` turns it off).
- **Approver rewrites stay sandboxed** — a command that a permission hook or SDK host rewrites while approving stays in the sandbox if the original was checked as sandboxed; the approver can add `dangerouslyDisableSandbox: true`.
- **Stricter shell checks** — some `cp` and `mv` commands ask first; commands with very long values the check can't finish ask, or are refused where a deny rule may apply or no one can answer.
- **Sandbox state** — the Bash sandbox keeps its state in some cases until you run `/sandbox` or `/cd`, and sets aside unexpected entries in a repository's `.git` folder after a command.

### New in v2.1.327
- **`ExitWorktree` asks before removing a worktree that may hold unsaved work** — refused in don't-ask mode or with nobody to answer, unless an allow rule, auto or bypass permissions mode allows it.
- **Permission prompts stop at No** — the arrow keys stop instead of wrapping around; a number past the last answer moves to No.
- **Stricter path checks** — some symbolic links are refused, and what counts as inside a working directory changed, so some paths now ask for permission.
- **`permissions.blockReadsOutsideWorkingDirectories` is stricter** — it asks about more Bash commands in bypass and auto modes (and denies some in auto mode), and refuses more Bash commands that name a path under a Read or Edit deny rule, where it used to ask.
- **Auto mode ignores more package-runner allow rules** — such as `Bash(pnpm dlx *)`, plus path or version forms of ones it already ignored (`/usr/bin/npm run:*`); the safety check decides those. Its notice about falling back to billed classifier requests now says an upcoming release removes the fallback.
- **Very long values are refused** — Bash commands whose variables expand to very long text are denied with a message to use shorter values or a file; WebFetch refuses a URL over 2,000 characters before any permission prompt.
- **PowerShell asks before one more command** — even under a rule naming it; if nothing answers, it's refused unless a whole-tool rule, auto mode or bypass permissions mode allows it.
- **Claude in Chrome refuses uploading some credential files** — attach those to the page yourself. See [[40-claude-in-chrome]].

### New in v2.1.328
- **Auto mode for Opus 4.6 and Sonnet 4.6 on third-party providers** — on Amazon Bedrock, Google Cloud's Agent Platform, Microsoft Foundry and Claude apps gateway; interactive sessions with no permission mode start in it. Plan mode and Bash prompts for these models use and offer auto mode, as on newer models; `disableAutoMode` turns both off.
- **A sandbox that can't start is reported on the next sandboxed Bash command** — unless `sandbox.failIfUnavailable` is set, that command is refused and says the sandbox is off for the session.
- **A `PermissionRequest` hook that rewrites a shell command to a sandbox-excluded command** now runs it outside the sandbox. See [[10-hooks]].
- **Warning for sessions that skip permission prompts** — a message from such a session may be held and dropped by a cloud session.

### New in v2.1.330
- **More `rm` commands ask for approval** — those aimed at the root, home, a top-level folder or the working folder; where nobody can answer, they're refused.

### New in v2.1.332
- **`/permissions` refuses a rule that would be skipped at the next start** — such as `rm -rf` with no tool name — and shows the reason.
- **Sonnet 5 / 5.5 sessions on Bedrock Mantle, Agent Platform and Foundry start in auto mode** — terminal and VS Code sessions moved to Sonnet 5 or 5.5 there start in auto mode if no mode is set; set `disableAutoMode` to `"disable"` to stop it.

### New in v2.1.335
- **Computer use approvals expire** — they end after 2 hours without computer use (30 minutes for the clipboard and system shortcuts), and always 24 hours after you approve.
- **Turning on computer use in `/mcp` on macOS asks first** — a dialog shows its warnings; people who already have it on aren't asked.

### New in v2.1.336
- **Auto mode reviews more Bash and PowerShell commands.**
- **Answer an in-process agent teammate's permission prompt from Remote Control.**

### New in v2.1.337
- **Headless runs fail when auto mode can't check an action** — `claude -p` and SDK runs end with `is_error: true` and exit 1; set `CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR=1` to opt out.
- **Enterprise Admin Console sign-in keeps the computer's managed allow rules and default mode** — and its status line and MCP server list, unless the console has its own.

### New in v2.1.339

- **Auto mode asks instead of refusing when its safety check can't run** — about actions, and about new hosts that sandboxed commands try to reach.
- **Removed: auto mode's one-time question before its first read outside the working directories** — `permissions.blockReadsOutsideWorkingDirectories` still blocks such reads.
- **Permission prompts wait while you have an unsent message** — send, clear or stash it (Ctrl+S) to answer.

### New in v2.1.340

- **Accept edits mode asks before every `mv`** — headless, background and scheduled runs in that mode now need an allow rule such as `Bash(mv *)`.
- **Auto mode blocks flagged browser and simulator actions from MCP servers** — such as Playwright clicks, when its safety check flags them, even if a rule allows them.

### New in v2.1.341

- **Sandboxed commands no longer read saved SSH, cloud and similar logins by default** — allow one with `sandbox.filesystem.allowRead`, or all with `sandbox.credentials.preset` set to `"none"`.
- **Auto mode tells Claude to stop only the programs it started** — unless you ask it to stop another.
- **Windows: Bash asks before writing, moving or deleting shortcuts (`.lnk`) and system files.**

### New in v2.1.345

- **`permissions.webFetchAllowRulesSkipAsk` (managed)** — Claude fetches the sites you allow without asking, even when a rule makes it ask about all others.
- **`sandbox.allowManagedExcludedCommandsOnly` (managed)** — only admins can exclude commands from the sandbox.
- **Auto mode ignores approvals from hooks of skills, commands and agents** — hooks in your settings and plugins can still approve.
- **Auto mode checks sandboxed Bash commands like any other** — `sandbox.autoAllowBashIfSandboxed` no longer approves them, and an ask rule on all of `Bash` asks for them too.
- **Sandbox runtime from your PATH** — the sandbox looks for `@anthropic-ai/sandbox-runtime` on your PATH; if Java tools lose the network, reinstall it with `--prefix ~/.npm-global`.
- **Invalid managed `sandbox` values are no longer ignored (breaking, since 2.1.283)** — they can restrict commands or stop startup; `claude doctor` lists most such values.

### New in v2.1.346

- **`sandbox.allowNewRepositories` (macOS)** — with it on, sandboxed commands can clone or create git repositories inside your project.
- **Auto mode checks Claude's edits to scripts that your `PreToolUse` and `PermissionRequest` hooks run.**
- **Claude Code's own program is read-only in the sandbox (macOS and Linux)** — if your project installs Claude Code or the Agent SDK, run `npm ci` or update that package outside the sandbox.
- **Linux: the sandbox starts your system's `bwrap` and `socat` (breaking)** — even if others come first on `PATH`; managed `sandbox.bwrapPath` and `sandbox.socatPath` pick others.

### New in v2.1.347

- **Prompt to allow an action that auto mode blocked** — shown when Claude stops without it. For a command in the terminal, press `ctrl+x y` to always allow it or `ctrl+x o` to allow it once.
- **Check that refuses to `rm` your home folder, the whole disk or a top-level system folder (macOS, Linux and WSL)** — even in a script; not on self-hosted runners or with a temporary config folder. Claude's `PATH` changed for this check: if Bazel 8 or earlier rebuilds as you and Claude take turns, set `--action_env=PATH=<your PATH>` and `--host_action_env=PATH=<your PATH>` in its config.
- **Bash allow rules no longer cover commands that `xargs` runs (breaking)** — rules such as `Bash(rm *)` and `Bash(sed *)` no longer cover those commands under `xargs`: they now ask, or are refused in `claude -p`.
- **Agent SDK apps and Claude Code GitHub Actions (breaking)** — read-only Bash commands with shell syntax, such as `$` or brackets, now need the app's permission or a `Bash` allow rule.
- **Plan mode asks you more often before it plans** — where what you want is unclear.

### New in v2.1.348

- **Commands with pipes or `&&` can be allowed for the session after auto mode blocks them** — not just once.
- **Windows: check that refuses an `rm` of your home folder** — when typed directly in a Git Bash command, though not in a script, `bash -c` or PowerShell.
- **`claude -p` and `dontAsk` mode run the program directly when a rule allows it but not through `xargs`** — instead of giving up.
- **Note field on permission prompts in screen reader mode** — select an option, then press Tab.

### New in v2.1.349

- **Sandbox network prompt comes after the turn** — a command to a site you haven't allowed now fails at once, and a card asks after the turn. `Ctrl+X O` allows the site for this session, `Ctrl+X Y` always, and Claude retries.
- **`git status`, `git diff` and `git log` ask first when you trust only a folder inside the repository** — except in auto mode. Trust the repository's top folder, or use `--add-dir ~` if that is your home folder.
- **Auto mode also asks you about a command it blocked in a subagent** — once the subagent has finished, when connected to Anthropic directly.
- **Sandboxed sessions ask before a Bash command that sets a variable runs outside the sandbox** — if your shell reads a startup file like `.zshenv` for every command; `claude -p` refuses it.
- **Sandbox paths that end in a space (macOS, Linux and WSL)** — `allowRead` and `allowWrite` open only that exact name, so remove stray spaces.
- **Windows: auto mode assumes you have uncommitted work when `git` comes from Cygwin or MSYS2** — to let it check, put Git for Windows first on `PATH`.

### New in v2.1.352

- **Deny and ask rules on one parameter of an MCP tool** — settings files accept rules such as `mcp__github__create_pull_request(repo:acme*)`.
- **`sandbox.network.allowLocalPorts`** — lets sandboxed commands on macOS connect to specific localhost ports.
- **Auto mode blocks a flagged recursive delete even if an ask rule covers it** — where you can allow a blocked command, the rule's prompt opens once you allow a retry.
- **Node's `fetch` and `https` in the sandbox (macOS and Linux)** — when they can't reach an allowed host, Claude is told to retry with `NODE_USE_ENV_PROXY=1`, which sandbox auto-allow now accepts.

### New in v2.1.353

- **`ctrl+x d` denies a blocked site or command** — and goes on to the next prompt.
- **Auto mode is shown your block rules** — Claude sees `permissions.deny`, `autoMode.soft_deny` and `autoMode.hard_deny` from your settings, on every provider, so it runs into them less often; the long notice the first time you switch to auto mode is removed.
- **Shorter folder trust dialog at launch** — shows only the folder or repository being trusted, one warning and a docs link, in place of lists of its rules, hooks and settings files.
- **Sandbox network prompts** — a blocked site shows as two short lines under the blocked call, with a green line confirming a site you allowed; a site's "always allow" ends as soon as you delete its rule in `/permissions`, with no restart, in foreground sessions; `/background` asks first when a running sandboxed command would lose its network access.
- **Approval for gateway-managed `sandbox.autoAllowBashIfSandboxed`** — Claude Code asks before a gateway's managed settings turn it on.
- **`find` with both `-prune` and `-delete` is refused** — in the Bash tool on macOS and Linux, since such commands could delete files in the pruned folder.

### New in v2.1.354

- **`sandbox.filesystem.ask`** — paths that sandboxed commands can't open until you allow them on a prompt.
- **@-mentions leave out some symlinks that lead outside the project** — to attach one, add a `Read` allow rule for the file it leads to.
- **"Sandbox blocked" line above the input removed** — blocked sites show under the command that was blocked, and the notice that a background command ended gives their number.
- **Clickable sandbox prompts in fullscreen** — click a choice to answer, as well as pressing its keys.
- **Auto mode for Bedrock sessions moved to Sonnet 5.6** — terminal and VS Code sessions start in auto mode if no mode is set; set `disableAutoMode` to `"disable"` to stop it.

### New in v2.1.358

- **Windows: auto mode checks an `rm` with an unclear target** — in Git Bash, when the target isn't written out, such as `cd out && rm -rf *`, auto mode now checks the command instead of asking or refusing.

### Rule Priority

1. **Deny** (highest) — always block
2. **Ask** — prompt before doing
3. **Allow** (lowest) — always allow

### Configure in settings.json

```json
{
  "permissions": {
    "defaultMode": "acceptEdits",
    "allow": ["Bash(npm run *)", "Bash(git *)"],
    "deny": ["Bash(rm -rf *)"],
    "ask": ["Bash"]
  }
}
```

### Protected Paths (always protected files/folders)

- `.git/`
- `.claude/` (except commands, agents, skills, worktrees)
- `.vscode/`, `.idea/`, `.husky/`
- `.gitconfig`, `.bashrc`, shell config files

⚠️ `--dangerously-skip-permissions` now also bypasses prompts for protected paths (`.claude/`, `.git/`, `.vscode/`, shell config files). Treat it as truly unrestricted.

---

---

## Navigation

- ⬅️ Previous: [[04-keyboard-shortcuts]]
- ➡️ Next: [[06-configuration]]
- 🏠 Index: [[README]]
- 🌐 Other language: [[../th/05-permissions]]
