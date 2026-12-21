---
title: "Environment Variables"
section: 23
lang: en
tags:
  - claude-code
  - environment-variables
  - reference
aliases:
  - "Environment Variables"
related:
  - "[[06-configuration]]"
  - "[[05-permissions]]"
---

# Environment Variables

### Benefits and Use Cases

> **Why know about environment variables?**
>
> Environment variables let you **control Claude Code via env vars** — useful in CI/CD, Docker, or any environment where editing a config file is awkward.

**Use Cases:**

| Variable | Use Case | Description |
|----------|----------|-------------|
| `ANTHROPIC_API_KEY` | Use in CI/CD | Set the API key in GitHub Secrets and Claude can use it directly in Actions |
| `CLAUDE_CODE_DISABLE_AUTO_MEMORY` | Use in shared environments | Disable memory when several people share one machine — prevents data mixing |
| `CLAUDE_CODE_SIMPLE` | Use in scripts | Auto-enable bare mode for clean output and no UI |
| `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS` | Try out agent teams | Enable the experimental agent teams feature |
| `CLAUDE_CONFIG_DIR` | Use multiple configs | Point at a different config directory — handy for testing |

### Important Environment Variables

| Variable | Description |
|----------|-------------|
| `ANTHROPIC_API_KEY` | API key for authentication |
| `CLAUDE_CONFIG_DIR` | Override the config directory |
| `CLAUDE_CODE_DEBUG_LOGS_DIR` | Directory for debug logs |
| `CLAUDE_CODE_SIMPLE` | Enable bare mode |
| `CLAUDE_CODE_DISABLE_AUTO_MEMORY` | Disable Auto Memory |
| `CLAUDE_CODE_DISABLE_BACKGROUND_TASKS` | Disable background tasks |
| `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS` | Enable agent teams |
| `CLAUDE_CODE_USE_POWERSHELL_TOOL` | Use PowerShell instead of Bash |
| `CLAUDE_SESSION_ID` | Specify a session ID |
| `CLAUDE_CODE_TASK_LIST_ID` | Name a task list |
| `CLAUDE_CODE_SAFE_MODE` | Start with all customizations disabled (= `--safe-mode`) |
| `CLAUDE_CODE_DISABLE_BUNDLED_SKILLS` | Hide bundled skills/workflows/built-in commands |
| `CLAUDE_CLIENT_PRESENCE_FILE` | Marker file to suppress mobile push while you're at the machine |
| `CLAUDE_CODE_ENABLE_AUTO_MODE` | Opt into Auto mode on Bedrock/Vertex/Foundry — not required since v2.1.207 (on by default; disable with the `disableAutoMode` setting) |
| `CLAUDE_CODE_RETRY_WATCHDOG` | Retry watchdog for unattended sessions — raises default retries for transient errors to 300 and lifts the 15-cap on `CLAUDE_CODE_MAX_RETRIES` *(v2.1.199)*; fails immediately on organization spend-limit and out-of-credits errors instead of waiting indefinitely for a reset *(v2.1.239)* |
| `CLAUDE_CODE_MCP_TOOL_IDLE_TIMEOUT` | Abort remote MCP tool calls that hang |
| `CLAUDE_CODE_DISABLE_MOUSE_CLICKS` | Disable mouse click/drag/hover in fullscreen mode (wheel scroll still works). *(v2.1.195)* |
| `CLAUDE_CODE_DISABLE_BG_SHELL_PRESSURE_REAP` | Disable auto-reaping of idle background shell commands under memory pressure. *(v2.1.193)* |
| `OTEL_LOG_ASSISTANT_RESPONSES` | Log the model's response text via OpenTelemetry (`=1` on, `=0` off; when unset, follows `OTEL_LOG_USER_PROMPTS`). *(v2.1.193)* |
| `CLAUDE_ENABLE_STREAM_WATCHDOG` | Streaming idle watchdog (on by default) — aborts & retries a stream with no events for 5 min; set `0` to disable. *(v2.1.198)* |
| `CLAUDE_AX_SCREEN_READER` | Screen reader mode — plain-text rendering (= `--ax-screen-reader` / the `axScreenReader` setting). *(v2.1.208)* |
| `CLAUDE_CODE_PROCESS_WRAPPER` | Corporate launcher wrapper — every Claude Code self-spawn (agent view, background service) runs through the required wrapper executable. *(v2.1.208)* |
| `CLAUDE_CODE_FORK_SUBAGENT` | Set `0` to turn off fork subagents (`subagent_type: "fork"`), which are on by default in the terminal, `claude -p`, the Agent SDK, the desktop app and VS Code since v2.1.302; `claude mcp serve` never offers them. See [[12-subagents]]. *(v2.1.302)* |
| `CLAUDE_CODE_FORWARD_SUBAGENT_TEXT` | Include subagent text and thinking in `stream-json` output (= `--forward-subagent-text`). *(v2.1.211)* |
| `CLAUDE_CODE_MAX_WEB_SEARCHES_PER_SESSION` | Session-wide limit on WebSearch tool calls (default 200) to stop runaway search loops. *(v2.1.212)* |
| `CLAUDE_CODE_MAX_SUBAGENTS_PER_SESSION` | Per-session cap on subagent spawns; `/clear` resets the budget. The default cap of 200 was removed in v2.1.224 — long sessions no longer refuse new agents (concurrency and depth limits still apply). *(v2.1.212, changed v2.1.224)* |
| `CLAUDE_CODE_MCP_AUTO_BACKGROUND_MS` | Threshold (ms) before a long-running MCP tool call moves to the background automatically (default 2 minutes); also disables the behavior. *(v2.1.212)* |
| `CLAUDE_CODE_OTEL_CONTENT_MAX_LENGTH` | Truncation limit (default 60 KB) for OpenTelemetry content attributes. *(v2.1.214)* |
| `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS` | Cap on concurrently-running subagents (default 64, or 32 with 4 GB of memory or less; 20 before v2.1.349), so one message can't fan out unbounded background agents. *(v2.1.217, changed v2.1.349)* |
| `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH` | Cap on nested-subagent spawn depth — default 3 since v2.1.219 (nesting was off by default in v2.1.217–218); set `1` to disable nesting. *(v2.1.217, changed v2.1.219)* |
| `FORCE_HYPERLINK` | Footer PR badge links render as clickable hyperlinks even when terminal support can't be detected (e.g. over ssh/tmux); set `0` to opt out. *(v2.1.217)* `false`, `no` and `off` now turn hyperlinks off instead of on. *(v2.1.314)* |
| `CLAUDE_CODE_RESUME_INTERRUPTED_TURN` | Auto-resume of an interrupted turn; set `0` to disable — falsy values are honored since v2.1.221. *(v2.1.221)* |
| `CLAUDE_CODE_DISABLE_1M_CONTEXT` | Holds **every** Claude model with a native 1M window to 200K via auto-compaction (previously only a fixed list of models); a startup warning appears when auto-compaction isn't holding the session to 200K. *(changed v2.1.223)* |
| `CLAUDE_CODE_DISABLE_UNKNOWN_MODEL_WINDOW_ENFORCEMENT` | Set `1` to let sessions on unrecognized model IDs grow past the assumed context window again — since v2.1.223 auto-compact keeps them inside it by default. *(v2.1.223)* |
| `ANTHROPIC_BEDROCK_REGION_PREFIX` | On Bedrock, prefer a specific cross-region inference profile instead of the one derived from `AWS_REGION`. *(v2.1.224)* |
| `CLAUDE_CODE_WORKFLOW_PREFIX_STAGGER_MS` | Stagger between sibling workflow agents that share a prompt prefix, so later agents hit the cached prefix; set `0` to disable. *(v2.1.229)* |
| `CLAUDE_CODE_TOOL_MEMORY_LIMIT` | Opt-in memory cgroup for Bash tool commands on Linux, so a runaway build can't stall the session. *(v2.1.233)* |
| `CLAUDE_CODE_WEBFETCH_CACHE_TTL_MS` | TTL of the WebFetch session URL cache (default unchanged: 15 minutes). *(v2.1.233)* |
| `CLAUDE_CODE_ENABLE_TODO_TOOLS` | Set `1` to restore the todo/task tools (`TaskCreate`, `TaskGet`, `TaskUpdate`, `TaskList`, `TodoWrite`). They are offered only on Claude 3.x, Opus 4.0–4.7, Sonnet 4.0–4.6 and Haiku 4.5 — set this var on any other model. *(v2.1.233, changed v2.1.268)* |
| `CLAUDE_CODE_PROJECT_DIR_NAME` | Optional short name for the per-project transcript directory — for hosts that give each session its own config directory. *(v2.1.234)* |
| `CLAUDE_CODE_GOAL_CHECKIN_MINUTES` | How long background tasks may keep a `/goal` waiting (30 minutes by default) before Claude checks in on them; set `0` to opt out. *(v2.1.234)* |
| `ANTHROPIC_DEFAULT_MODEL` | The model new sessions start on. Unlike `ANTHROPIC_MODEL`, a `/model` pick still overrides it and that pick persists across restarts. *(v2.1.236)* |
| `CLAUDE_CODE_RESTRICTED` | Restricted mode (= `--restricted`) — removes the built-in tools that run commands or code and `WebFetch` (unless named in `--tools`), keeps file tools inside the working directory, refuses `bypassPermissions`, and ignores user, project, and local settings files. *(v2.1.248)* |
| `SELF_HOSTED_RUNNER_CLIENT_LABEL` | The label `claude self-hosted-runner` registers with (= `--client-label`; default: the hostname). *(v2.1.248)* |
| `CLAUDE_CODE_SUBAGENT_MODEL` | Default model for subagents. It is a default, not an override — an agent definition's `model:` and an explicit per-spawn model take precedence over it. *(v2.1.251)* |
| `CLAUDE_CODE_SUBAGENT_MODEL_FORCE` | Set `1` to apply `CLAUDE_CODE_SUBAGENT_MODEL` (or the main model) to every subagent, ignoring per-spawn and agent-definition model overrides. *(v2.1.257)* |
| `ANTHROPIC_CUSTOM_HEADERS` | Extra headers on API requests. When set from managed or project settings it now requires approval if it sets a credential, org/tenant, routing, or API-behavior header (e.g. `Authorization`, `Host`). *(v2.1.251)* |
| `CLAUDE_CODE_WEBFETCH_DEADLINE_MS` | Deadline for a single WebFetch (default 300 seconds), so a server that keeps the response open without finishing can't hang the fetch; `0` turns the deadline off. *(v2.1.268)* |
| `OTEL_METRICS_INCLUDE_REPOSITORY` | Tags OpenTelemetry metrics and events with `vcs.*` repository attributes; commit events also carry `vcs.ref.head.*` when `OTEL_LOG_TOOL_DETAILS` is on. *(v2.1.269)* |
| `CLAUDE_CODE_GATEWAY_MODEL_DISCOVERY_TIMEOUT_MS` | Extends the LLM gateway `/v1/models` discovery timeout (default 3 seconds). *(v2.1.269)* |
| `CLAUDE_CODE_WORKFLOW_MAX_CONCURRENT_AGENTS` | Raises the Workflow tool's per-run concurrent agent limit (1–256), for fan-outs that are inference-bound rather than CPU-bound. See [[39-dynamic-workflows]]. *(v2.1.269)* |
| `CLAUDE_CODE_BG_TASKS_REPORT_RUNNING` | Set `0` to go back to remote and headless sessions reporting "waiting for your input" while background agents are still running. See [[41-background-agents]]. *(v2.1.269)* |
| `CLAUDE_CODE_RESUME_INTERRUPTED_TURN_MAX_AGE_MS` | Maximum age of an interrupted turn that `CLAUDE_CODE_RESUME_INTERRUPTED_TURN` will still re-run; 6 hours by default. *(v2.1.269)* |
| `CLAUDE_CODE_GATEWAY_HINT_HEADERS` | Set `1` to send routing-hint headers to an LLM gateway: `x-claude-code-request-class`, `x-claude-code-agent-type`, `x-claude-code-prev-tool-durations`, `x-claude-code-compaction` and `x-claude-code-context-compacted`. Since v2.1.283 it also sends `x-claude-code-prompt-id`, so gateways can group the requests that serve one user prompt. *(v2.1.273, changed v2.1.283)* |
| `CLAUDE_CODE_AUTO_MODE_MODEL` | Chooses the model the client-side auto mode classifier uses; it does not change the model for server-side auto mode. See [[05-permissions]]. *(v2.1.302)* |
| `CLAUDE_CODE_AUTO_COMPACT_WINDOW` | Sets the auto-compact window; accepts `k` and `M` suffixes like `--autocompact` (e.g. `200k`) and warns when a value is out of range or ignored. See [[14-context-management]]. *(v2.1.304)* |
| `CLAUDE_CODE_AUTO_MODE_SERVER` | Set `0` to opt out of the server-side auto mode classifier on Bedrock, Vertex, Foundry and gateways and judge locally instead. Since v2.1.278 these platforms — plus Claude API and Enterprise users — default to the server-side classifier, which doesn't charge for classifier overhead. Since v2.1.281 it also applies on a direct Anthropic API connection: `0` opts out (the local classifier then counts toward usage), `1` opts in. Since v2.1.282 the server-side classifier is the default there when telemetry is off. See [[05-permissions]]. *(v2.1.273, changed v2.1.278, v2.1.281, v2.1.282)* |
| `CLAUDE_CODE_MCP_STARTUP_WAIT_MS` | Bounds how long the first non-interactive turn waits for MCP servers that are still connecting; `0` = don't wait. See [[09-mcp-servers]]. *(v2.1.274)* |
| `OTEL_LOG_MANAGED_SETTINGS` | Set `1` to include redacted managed-settings values and their digests in the `claude_code.managed_settings_resolved` OpenTelemetry event. *(v2.1.274)* |
| `CLAUDE_GATEWAY_PROXY_IS_EGRESS_BOUNDARY` | Set `1` on a Claude apps gateway whose only egress is a forward proxy: every outbound request hands the proxy the hostname instead of resolving it locally. *(v2.1.277)* |
| `CLAUDE_CODE_MAX_MCP_DESCRIPTION_LENGTH` | Changes the 2,048-character cap on MCP tool descriptions and server instructions, for every MCP server in the session. See [[09-mcp-servers]]. *(v2.1.280)* |
| `CLAUDE_CODE_DISABLE_SUBSTITUTION_RM_PROMPT` | Set `1` to let a recursive `rm` whose only target is command-substitution output (e.g. `"$(pwd)"`) run without the prompt it now gets in auto mode and `--dangerously-skip-permissions`. See [[05-permissions]]. *(v2.1.281)* |
| `CLAUDE_CODE_DISABLE_DANGEROUS_RM_TIMEOUT` | Set `1` to turn off the 2-minute timeout on the dangerous `rm` prompt in `--dangerously-skip-permissions` and auto mode (by default it then denies the command with a rewrite hint). *(v2.1.281)* |
| `OTEL_LOG_TOOL_CONTENT` | Set `1` to include tool content in the `tool.output` OpenTelemetry span event; since v2.1.283 this also covers MCP tool, WebFetch and WebSearch outputs. See [[09-mcp-servers]]. *(changed v2.1.283)* |
| `OTEL_LOG_TOOL_NAMES` | Set to log MCP, skill and plugin names, without tool inputs, in OpenTelemetry's tool, `skill_activated` and `plugin_loaded` events. See [[09-mcp-servers]]. *(v2.1.352)* |
| `CLAUDE_CODE_IMAGE_THUMBNAILS` | Set to `0` to turn off image thumbnails in the fullscreen transcript (Ghostty and kitty; not on third-party providers). *(v2.1.353)* |
| `CLAUDE_CODE_DIM_BEHIND_DIALOGS` | Set to `0` to stop dialogs such as `/model` dimming the transcript in fullscreen (not on third-party providers). *(v2.1.353)* |
| `CLAUDE_CODE_SHOW_HIDDEN_CHARACTERS` | Set to `0` to stop invisible characters showing as `U+` codes, which copied text includes (not on third-party providers). *(v2.1.353)* |
| `CLAUDE_CODE_HORIZONTAL_SCROLL` | Set to `0` to wrap wide tables and code blocks in fullscreen instead of scrolling them horizontally with the mouse (not on third-party providers). *(v2.1.354)* |
| `CLAUDE_CODE_DISABLE_WEB_FETCH` | Set `1` to turn off the WebFetch tool. *(v2.1.285)* |
| `CLAUDE_CODE_NONSTREAMING_TIMEOUT_RETRIES` | Caps how many times a non-streaming fallback request that timed out is re-sent. *(v2.1.285)* |
| `CLAUDE_AX_PREPARK_MS` | Screen reader mode now writes new or changed lines without first pausing with the cursor at the start of the line; set `50` to restore the pause. *(v2.1.287)* |
| `CLAUDE_CODE_DISABLE_STRUCTURED_OUTPUTS` | Set `1` to turn structured outputs off — for Mantle or gateways that reject them, where session titles, memory recall and prompt hooks would otherwise fail. *(v2.1.288)* |
| `CLAUDE_CODE_OVERLOADED_RETRY_BASE_DELAY_MS` | Sets a longer base delay for the backoff when retrying an overloaded (529) request. *(v2.1.292)* |
| `MCP_PROTOCOL_NEGOTIATION` | Set `legacy` to opt out of local (stdio) MCP servers negotiating protocol version 2026-07-28, now the default on every install including Bedrock, Vertex and Foundry. *(v2.1.292)* Also opts claude.ai connectors out on installs that fetch no flags. *(v2.1.295)* |
| `CLAUDE_CODE_RETRY_WATCHDOG_MAX_WAIT_MS` | Limits how long unattended retry mode (`CLAUDE_CODE_RETRY_WATCHDOG`) waits out 429 and 529 errors. *(v2.1.295)* |
| `CLAUDE_CODE_OVERLOADED_RETRY_MAX_DELAY_MS` | Sets a longer maximum delay for the backoff when retrying an overloaded (529) request. *(v2.1.296)* Maximum raised from 64000 to 300000. *(v2.1.323)* |
| `CLAUDE_CODE_WORKFLOW_SUBAGENT_MODEL` | Runs every workflow agent on one model while other subagents keep theirs. See [[39-dynamic-workflows]]. *(v2.1.296)* |
| `CLAUDE_CODE_DISABLE_FILE_MENTIONS` | Claude gets the paths of `@` file mentions to read with its file tools, not the files' contents. *(v2.1.299)* |
| `CLAUDE_CODE_IDLE_COMPACT_MIN_TOKENS` | Changes idle compaction's 200K-token minimum (`"idleCompaction": false` in settings.json turns it off). See [[06-configuration]]. *(v2.1.299)* |
| `CLAUDE_CODE_STRICT_INLINE_SHELL_RM_PROMPT` | Set `1` to keep prompting for an rm built at run time in a shell `-c` script Claude Code can't read. *(v2.1.299)* |
| `CLAUDE_CODE_ATTRIBUTION_HEADER` | Set `0` to remove the attribution block in sessions behind a Claude apps gateway (in the `env` of the gateway's `code` policy for Claude Desktop's Code tab). *(v2.1.299)* |
| `CLAUDE_CODE_GZIP_REQUEST_BODIES` | Set `0` to stop gzip-compressing large requests to api.anthropic.com, which now happens even when telemetry is disabled. See [[06-configuration]]. *(v2.1.300)* |
| `CLAUDE_CODE_DISABLE_ADVISOR_TOOL` | Set `1` to turn off the advisor, including `/advisor` on Claude Platform on AWS. See [[03-slash-commands]]. *(v2.1.300)* |
| `CLAUDE_CODE_RETRY_WATCHDOG_MAX_USAGE_LIMIT_WAIT_MS` | Makes unattended retry mode (`CLAUDE_CODE_RETRY_WATCHDOG`) end a request at a usage limit that resets too far away instead of waiting. *(v2.1.301)* |
| `CLAUDE_CODE_RETRY_WATCHDOG_USAGE_LIMIT_RECHECK_MS` | Lets unattended retry mode (`CLAUDE_CODE_RETRY_WATCHDOG`) notice a usage limit that was lifted before its reset. *(v2.1.305)* |
| `CLAUDE_CODE_RETRY_WATCHDOG_MAX_SUBAGENT_MODEL_LIMIT_WAIT_MS` | Lets unattended retry mode (`CLAUDE_CODE_RETRY_WATCHDOG`) end a subagent's wait at some usage limits instead of sleeping until they reset. *(v2.1.336)* |
| `BASH_DEFAULT_BACKGROUND_TIMEOUT_MS` | Lengthens the default time limit of background shell commands in Agent SDK and cloud sessions, leaving foreground timeouts alone. *(v2.1.336)* |
| `CLAUDE_CODE_WEBFETCH_SILENCE_MS` | How long WebFetch waits with no data from a site before giving up (default 30 seconds; `0` turns it off). *(v2.1.336)* |
| `CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR` | Set to `1` so `claude -p` and SDK runs don't end with `is_error: true` and exit 1 when auto mode could not check an action. *(v2.1.337)* |
| `CLAUDE_CODE_DISABLE_TERMINAL_TITLE` | Stops Claude Code from setting terminal titles; with `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` set, each title takes a model request. *(v2.1.337)* |
| `CLAUDE_CODE_DISABLE_ACCOUNT_DIALOG` | Set to `1` to turn off the "This session belongs to another account" dialog; also lets `claude -p` continue a session from another account or API key. *(v2.1.339)* |
| `CLAUDE_CODE_GOOGLE_CREDENTIAL_HOSTS` | Host of your own token service, if Vertex requests are refused when your credential file names it. *(v2.1.341)* |
| `OTEL_LOG_SYSTEM_PROMPTS` | Puts custom and appended system prompts on OpenTelemetry trace spans in terminal and SDK sessions; off by default. See [[06-configuration]]. *(v2.1.346)* |
| `CLAUDE_CODE_ENABLE_FINE_GRAINED_TOOL_STREAMING` | Set `0` to stop long file writes from being shown as they're made on Bedrock in AWS GovCloud (where `ANTHROPIC_BEDROCK_BASE_URL` names its host). *(v2.1.346)* |
| `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS` | Set `1` to drop all beta headers from Bedrock, Google Cloud and Claude apps gateway requests, if a proxy refuses the one added in this version. *(v2.1.347)* |
| `CLAUDE_STREAM_IDLE_TIMEOUT_MS` | Raise it to wait longer than 5 minutes for a first response on custom base URLs, gateways, Bedrock, Vertex and Foundry. *(v2.1.347)* |
| `CLAUDE_CODE_RESTORE_CONFIG_FROM_BACKUP` | When set, `claude -p` restores a damaged `~/.claude.json` from its newest good backup instead of exiting. *(v2.1.348)* |
| `OTEL_LOG_TOOL_DETAILS` | Set `0` to keep the names of third-party plugins and their skills out of OpenTelemetry cost, token and API request data when you're signed in to Claude. *(v2.1.348)* |
| `CLAUDE_CODE_WEB_SEARCH_MODEL` | Model that runs web searches and summarizes the results. *(v2.1.349)* |
| `CLAUDE_CODE_DISABLE_ULTRAREVIEW_TRUST_CHECK` | Set `1` to let `claude ultrareview` run without the workspace trust check (same as passing `--trust-workspace`). See [[02-cli-commands]]. *(v2.1.309)* |
| `CLAUDE_CODE_MODEL_CATALOG` | On Bedrock, Mantle, Vertex and Foundry, Claude Code loads model settings from a signed file on downloads.claude.ai; set `off` to turn this off. *(v2.1.311)* |
| `CLAUDE_CODE_SIMPLE_SYSTEM_PROMPT` | On Bedrock, Vertex, Foundry and Mantle, model names Claude Code doesn't recognize (custom deployment names, inference profile ARNs) use the shorter system prompt even when they front Sonnet or Haiku; set `0` to keep the full prompt. *(v2.1.312)* |
| `CLAUDE_CODE_DISABLE_REFUSAL_FALLBACK` | Set `1` to turn off automatic model switches after a flagged message (these now also cover model names Claude Code doesn't recognize, such as custom deployment names). *(v2.1.312)* |
| `CLAUDE_CODE_DISABLE_ULTRATHINK` | Turns the `ultrathink` keyword off. *(v2.1.316)* |
| `CLAUDE_CODE_SUBAGENT_EFFORT` | Effort level subagents run at when nothing else names one, instead of inheriting the session's. *(v2.1.316)* |
| `CLAUDE_CODE_DISABLE_LOOPED_CROSS_CERT_DROP` | Keeps system cross-certificates that certify each other in a loop, for servers whose private CA needs one. *(v2.1.316)* |
| `CLAUDE_CODE_DISABLE_NESTED_SESSION_ID` | Set `1` on a self-hosted runner to have `claude -p` run inside a session use that session's ID and transcript, as in earlier versions. *(v2.1.317)* |
| `CLAUDE_CODE_DISABLE_MCP_TASK_BACKGROUND` | Makes Claude Code wait for an MCP task inside its tool call instead of moving it to the background right away. See [[09-mcp-servers]]. *(v2.1.319)* |
| `CLAUDE_CODE_DISABLE_MCP_TASKS` | Set `1` to turn MCP tasks off in the terminal. *(v2.1.319)* |
| `CLAUDE_CODE_DISABLE_FEATURE_FLAGS` | Stops feature-flag fetching without turning off telemetry; every flag then uses its built-in default. *(v2.1.319)* |
| `CLAUDE_CODE_LOOP_KEEPALIVE` | Set `1` to keep the old self-paced `/loop` behavior of scheduling a fallback wakeup when a turn finishes without rescheduling. See [[03-slash-commands]]. *(v2.1.319)* |
| `CLAUDE_CODE_PLUGIN_DIR_WATCH` | Set `0` to stop headless sessions from reloading mods in `.claude/skills` when their files change. See [[11-skills]]. *(v2.1.321)* |
| `CLAUDE_CODE_DISABLE_AGENT_PROGRESS_SUMMARIES` | Set `1` to turn off subagent progress summaries and the requests that write them (available since 2.1.318). See [[12-subagents]]. *(v2.1.323)* |
| `CLAUDE_CODE_RESUME_HINT_COMMAND` | Set by a program that starts Claude Code to have the exit hint name its own resume command. *(v2.1.323)* |
| `CLAUDE_CODE_AUTOMOUNT_ROOTS` | On Linux, names autofs map roots deeper than one folder below `/`; Claude Code no longer looks up files in an autofs `/home` itself. *(v2.1.323)* |
| `OTEL_RESOURCE_INCLUDE_HOST` | Set `1` to include `host.name` and `host.id` in OpenTelemetry resource attributes (off by default). See [[06-configuration]]. *(v2.1.326)* |
| `CLAUDE_CODE_DISABLE_SHELL_HEAD_START` | Set `1` to stop shell start-up files from running before the session's first Bash command is approved. See [[06-configuration]]. *(v2.1.327)* |
| `CLAUDE_CODE_DISABLE_DEFERRED_TOOL_RESUME` | Lets a host stop `claude -p --resume` and `--continue` from running a tool call that a hook deferred. See [[10-hooks]]. *(v2.1.328)* |
| `CLAUDE_CODE_PRINT_BG_WAIT_CEILING_MS` | Raises the single 10-minute wait that `claude -p` with `CLAUDE_CODE_FORK_SUBAGENT=0` gives a background subagent and those it waits for, for longer chains. See [[12-subagents]]. *(v2.1.328)* |
| `CLAUDE_CODE_FULL_SIGN_IN_LINK` | Set `1` to print the full sign-in link, if the short one shows an error or a script reads values from it. See [[02-cli-commands]]. *(v2.1.330)* |
| `SELF_HOSTED_RUNNER_START_DIR` | Has Claude start its work in a folder of a repository on a self-hosted runner, while settings and hooks load as without it (= `--start-dir`). See [[02-cli-commands]]. *(v2.1.330)* |
| `CLAUDE_CODE_DISABLE_RESPONSE_COMPRESSION` | Asks for uncompressed model responses, for use behind a proxy that cuts compressed ones off; not advised yet for self-hosted runners or Remote Control. *(v2.1.331)* |
| `CLAUDE_GATEWAY_IDP_CONNECT_BY_HOSTNAME` | Set `1` on a Claude apps gateway with `oidc.use_proxy: true`: sign-in requests hand the proxy an `https` IdP's hostname even with `NO_PROXY` set. *(v2.1.331)* |
| `VERTEX_REGION_CLAUDE_5_5_SONNET` | Region that `sonnet` and background requests on Google Cloud's Agent Platform read; with only the `4_5` variable set they go to `CLOUD_ML_REGION` or `us-east5`. See [[06-configuration]]. *(v2.1.332)* |
| `VERTEX_REGION_CLAUDE_5_6_OPUS` / `VERTEX_REGION_CLAUDE_5_6_SONNET` | Region for Opus 5.6 / Sonnet 5.6 on Google Cloud's Agent Platform. Unset, the 5.6 models use the region set for 5.5 (and 5.5 stays if that region lacks them). *(v2.1.354)* |
| `CLAUDE_CODE_DISABLE_POWERSHELL_PARSER_OVERLAP` | Set `1` to stop a slow PowerShell parser before its retry starts, so the two don't run together. *(v2.1.333)* |
| `CLAUDE_CODE_STOP_HOOK_BLOCK_CAP` | Changes how many times in a row an `asyncRewake` hook that keeps exiting with code 2 may wake Claude before wakes stop (default 8). See [[10-hooks]]. *(v2.1.333)* |

> Project-level `.claude/settings.json` `env` can no longer set `CLAUDE_CONFIG_DIR`, `CLAUDE_CODE_TMPDIR`, or `TMPDIR`/`TMP`/`TEMP` — set them in your shell, user, or managed settings instead. *(v2.1.251)*

> Integer-valued env vars (timeouts, token budgets, retry counts) also accept scientific notation and digit separators, e.g. `1e6` or `64_000`. *(v2.1.211)*

> OpenTelemetry log events now carry `message.uuid`, `client_request_id`, and `tool_source` attributes for message-level correlation and tool provenance. *(v2.1.214)*

> Claude apps gateway sessions export OpenTelemetry straight to the collector their gateway's managed settings name in `OTEL_EXPORTER_OTLP_ENDPOINT`, instead of through the gateway's relay; sessions with no collector named still go through the relay. *(v2.1.265)*

> `OTEL_LOG_TOOL_DETAILS=1` also puts the real agent, skill, plugin and MCP server names on cost and token metrics. *(v2.1.273)*

> The `hook_execution_complete` OpenTelemetry event now carries hook output sizes and the number of oversized outputs saved to a file. See [[10-hooks]]. *(v2.1.280)*

> The `claude_code.llm_request` OpenTelemetry trace span carries an `effort` attribute, matching the `api_request` event; a new `claude_code.managed_settings_resolved` event reports which managed-settings sources were used and the policy helper's state. *(v2.1.274)*

> Telemetry that Claude Desktop and Cowork send through a Claude apps gateway includes `enduser.sub`, the IdP subject. *(v2.1.274)*

> The OpenTelemetry `api_request` event splits cache writes by lifetime with `cache_creation_5m_tokens` and `cache_creation_1h_tokens`; trace spans carry GenAI semantic-convention attributes such as `gen_ai.provider.name`, `gen_ai.conversation.id`, `gen_ai.tool.name` and `error.type`. *(v2.1.300)*

> OpenTelemetry `tool_decision` events carry `classifier_verdict` and `permission_mode`, so auto mode classifier decisions can be told apart from permission rules; with `OTEL_LOG_TOOL_DETAILS=1` they also carry `classifier_category`, naming the built-in rule a classifier block matched. See [[05-permissions]]. *(v2.1.301)*

### Configure in settings.json

```json
{
  "env": {
    "NODE_ENV": "development",
    "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1"
  }
}
```

---

---

## Navigation

- ⬅️ Previous: [[22-directory-structure]]
- ➡️ Next: [[24-troubleshooting]]
- 🏠 Index: [[README]]
- 🌐 Other language: [[../th/23-environment-variables]]
