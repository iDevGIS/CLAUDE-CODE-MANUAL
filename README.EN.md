<div align="center">

# 📘 CLAUDE-CODE-MANUAL

### The most detailed **Claude Code** manual — from install to Agent Teams

From your first `claude` → to orchestrating your own **Agent Teams**<br/>
Covering **Hooks · Skills · MCP · Subagents · Plugins · Headless** and real workflows

<br/>

[![Made with Claude Code](https://img.shields.io/badge/Made_with-Claude_Code-7B61FF?style=for-the-badge)](https://docs.claude.com/claude-code)

[![Claude Code](https://img.shields.io/badge/Claude_Code-v2.1.358-7B61FF?style=flat-square)](https://docs.claude.com/claude-code)
[![Manual](https://img.shields.io/badge/Manual-v1.135.0-22C55E?style=flat-square)](./CHANGELOG.md)
[![Docs](https://img.shields.io/badge/docs-TH_%2B_EN-3B82F6?style=flat-square)](./README.md)
[![Obsidian Ready](https://img.shields.io/badge/Obsidian-Ready-7C3AED?style=flat-square&logo=obsidian&logoColor=white)](./docs/en/README.md)
[![Last commit](https://img.shields.io/github/last-commit/iDevGIS/CLAUDE-CODE-MANUAL?style=flat-square&color=orange)](https://github.com/iDevGIS/CLAUDE-CODE-MANUAL/commits)
[![Stars](https://img.shields.io/github/stars/iDevGIS/CLAUDE-CODE-MANUAL?style=flat-square)](https://github.com/iDevGIS/CLAUDE-CODE-MANUAL/stargazers)

<br/>

**📖 [Read the full guide](./Claude-Code-Guide-EN.md)** &nbsp;·&nbsp; **🧠 [Open in Obsidian](./docs/en/README.md)** &nbsp;·&nbsp; **🎯 [Example projects](./ProjectEx/README.md)** &nbsp;·&nbsp; **🇹🇭 [ภาษาไทย](./README.md)**

</div>

---

## 🔰 New to Claude Code?

Never used a command line? You can still follow along 👇
**[🙌 Zero to First Win](./docs/en/36-zero-to-first-win.md)** · **[📖 Plain-Language Glossary](./docs/en/35-glossary.md)** · **[❓ Beginner FAQ](./docs/en/37-beginner-faq.md)** · **[🪪 Pocket Cheat Sheet](./docs/en/38-cheat-sheet.md)**

---

## 🆕 What's new — synced to Claude Code `v2.1.358`

> This manual tracks the latest Claude Code release — it already covers these 👇

| 🔥 New | Details |
|---|---|
| 🚀 **Opus 5.6 model** | `claude-opus-5-6` — the **new default Opus** on most plans and providers (v2.1.354), 1M context, $4/$20 per Mtok, effort starts at medium (previously `claude-opus-5-5` since v2.1.280 — still the Enterprise default for now) |
| ✨ **Sonnet 5.6 model** | `claude-sonnet-5-6` — the **new default Sonnet** on most plans and providers (v2.1.354), 1M context, $2/$10 per Mtok, effort starts at medium (previously `claude-sonnet-5-5` since v2.1.284) |
| 🧠 **Fable 5 model** | `claude-fable-5` — Mythos-class, **1M** context by default — the first Fable of the family (see Fable 5.1 below) |
| ⚡ **Dynamic Workflows** | orchestrate tens–hundreds of agents from a script via the **`ultracode`** keyword |
| ⌨️ **New commands** | `/rewind` · `/cd` · `claude mcp login` · `claude plugin init` |
| 🚩 **New flags** | `--safe-mode` · `--agent` · `--bg` (background sessions) |
| 🛡️ **Auto mode** | runs on Bedrock/Vertex/Foundry + auto-blocks `git reset --hard` / `terraform destroy` |
| ⚙️ **Settings & Hooks** | `autoMode.classifyAllShell` · hooks return `additionalContext` · skills auto-load from `.claude/skills` |
| 🔐 **Sandbox credential mask** | `sandbox.credentials` `mode: "mask"` (v2.1.221) — sandboxed commands read a sentinel copy; the real value is substituted on egress |
| 🖥️ **Focus view (VS Code)** | hides tool activity behind an expandable per-turn summary — `Ctrl+Alt+F` (v2.1.221) |
| 🌿 **Background & `/fork`** | background sessions commit/push and open a draft PR only when needed · `/fork` gets its own worktree · `/status` shows `attached`/`unattended` (v2.1.221) |
| 🔒 **Remote Control auto-start** | user scope only, via `/config` — repo settings can turn it off but no longer on (v2.1.222) |
| 🛡️ **Auto mode screens `SendMessage`** | messages to other agent sessions go through the permission classifier before dispatch (v2.1.222) |
| 🗑️ **ultraplan removed** | the ultraplan feature (`/ultraplan`, "Refine with Ultraplan") is gone (v2.1.222) |
| 🔎 **`/review` = `/code-review`** | one command for the current diff or a PR (`/code-review <level> <pr#>`) · remembers your last effort level (v2.1.223) |
| 🧮 **Context-window enforcement** | `CLAUDE_CODE_DISABLE_1M_CONTEXT` holds every 1M model to 200K · auto-compact also bounds unknown model IDs (v2.1.223) |
| 🏬 **Marketplace wildcards** | `strictKnownMarketplaces` / `blockedMarketplaces` accept `"owner/*"` to cover a whole org in one line (v2.1.223) |
| 🖥️ **Self-hosted environments** | `claude self-hosted-runner` turns your own machines or containers into a place web/mobile/desktop sessions run — Team & Enterprise (v2.1.224) |
| 💬 **Cross-session `SendMessage`** | sessions can message each other across your machines · `ListAgents` discovers them · the 200-subagent cap is gone (macOS/Linux, v2.1.224) |
| 📦 **`archive` plugin source** | install a plugin from a zip over HTTPS — no git, no npm — with optional SHA-256 pinning (v2.1.224) |
| 💬 **`SendMessage` can start the conversation** | message a Remote Control session on another machine by name · `ListAgents` lists them as `name [ref]` (v2.1.225) |
| 🔐 **`claude agents` asks for trust** | starting it in an untrusted directory now shows the workspace trust prompt, like `claude` (v2.1.225) |
| 🔏 **claude.ai-synced skills sandboxed** | they can't shadow local commands or MCP prompts · their bodies don't run `!` or expand `@` on your machine (v2.1.228) |
| ✍️ **`Write` drops the read-first rule** | newer models can overwrite a file they haven't read, matching `Edit`'s rules (v2.1.228) |
| 🔌 **`command` marketplace source** | a local command (e.g. an IDE) prints the plugin directory · re-resolved each session with no restart · `mode: "link"` uses it in place (v2.1.229) |
| ↩️ **`claude remote-control --continue`** | resume the most recent Remote Control session (v2.1.229) |
| 🛑 **`/commit-push-pr` stops auto-approving risky flags** | `--force` · `--amend` · `--no-verify` and friends now need your approval (v2.1.229) |
| 🍴 **Subagent forking on by default** | `subagent_type: "fork"` inherits the full conversation and prompt cache · non-teammate agents run in the background by default (v2.1.232) |
| 💬 **Type `@` to mention another session** | mention a live session by name in the prompt and Claude reaches it with `SendMessage` · session names stay unique per machine (v2.1.232) |
| 🦊 **GitLab support** | marketplaces clone from bare `gitlab.com` URLs (nested subgroups included) · GitLab token families are redacted · `glab` gets `gh`-level protection (v2.1.232) |
| 🔀 **GitLab merge requests** | pass an MR URL to `--worktree` · the `claude agents` view shows merge requests as `!N` (v2.1.233) |
| 🗂️ **Todo/task tools off on newer models** | `TaskCreate`/`TaskGet`/`TaskUpdate`/`TaskList` and `TodoWrite` are gone on Opus 4.8 · Sonnet 5 · Fable 5 · Mythos 5 and newer — set `CLAUDE_CODE_ENABLE_TODO_TOOLS=1` to bring them back (v2.1.233) |
| 🧪 **New env vars** | `CLAUDE_CODE_TOOL_MEMORY_LIMIT` caps Bash tool memory via a Linux cgroup · `CLAUDE_CODE_WEBFETCH_CACHE_TTL_MS` tunes the WebFetch URL cache TTL (v2.1.233) |
| ⌨️ **Dialogs open mid-turn** | `/permissions` and `/add-dir` can be used while Claude is working · permission rule changes apply to the rest of the current turn (v2.1.234) |
| ⏳ **Auto-continue at usage limit** | Claude Code picks the session back up automatically when a claude.ai usage limit resets — turn it off in `/config` (v2.1.234) |
| 🧪 **Two more env vars** | `CLAUDE_CODE_PROJECT_DIR_NAME` names the per-project transcript directory · `CLAUDE_CODE_GOAL_CHECKIN_MINUTES` controls how long a `/goal` waits on background tasks (v2.1.234) |
| 🔤 **`spellcheck` setting** | underlines misspelled words in the prompt input as you type, using your installed `aspell` / `hunspell` / `ispell` (v2.1.235) |
| 🔐 **Permission dialogs match the grant** | display text and "don't ask again" always describe what approving covers · "don't ask again" is withheld when contents can't be fully displayed (v2.1.235) |
| 🧪 **`ANTHROPIC_DEFAULT_MODEL`** | sets the model new sessions start on — unlike `ANTHROPIC_MODEL`, a `/model` pick still overrides it and persists across restarts (v2.1.236) |
| 🔔 **`notify_when_idle` on `SendMessage`** | ask another session on this machine to send one notice when it next goes idle — opt-in, one-shot, no polling (macOS/Linux, v2.1.236) |
| 🔐 **Wildcard read-deny rules win** | `**/.env` takes precedence inside allowed read regions (macOS sandbox) · covers matched directories' contents · can't be bypassed by renaming (v2.1.236) |
| 🛡️ **Auto mode reviews `Monitor` like Bash** | `Monitor` allow rules are set aside while auto mode is active · the classifier uses Claude API defaults on Bedrock/Vertex/Foundry too (v2.1.236) |
| ✂️ **Built-in "Concise" output style** | a stock output style that leads with results and skips preamble and narration, while doing the work just as thoroughly — pick it under **Output style** in `/config` (v2.1.237) |
| ⌨️ **`keybindingFlavor` setting** | set it to `"readline"` and `Ctrl+W` deletes back to the previous whitespace, as in Bash — the `"classic"` default is unchanged · `Ctrl+L`/`Cmd+K` in fullscreen only repaint, the double-press `/clear` shortcut is gone (v2.1.238) |
| 🔑 **Marketplace `headersHelper`** | runs a command that mints HTTP headers (e.g. a short-lived token) for catalog and same-origin archive fetches · a catalog entry's helper runs only on install/update, after its command is shown — `claude plugin install/update` ask `[y/N]` (or pass `-y`) (v2.1.238) |
| 🖥️ **New self-hosted runner flags** | `--defer-shutdown-max-min` keeps serving attached sessions after `SIGTERM`, then parks the rest · `--proxy-authorization-command` / `--proxy-authorization-file` for proxies needing a fresh header per connection (v2.1.238) |
| 💰 **Cost estimates include the 1.1× premium** | `/cost` · status line · `--max-budget-usd` now include the 1.1× US-only-inference premium for data-residency workspaces (v2.1.239) |
| 🐍 **`/claude-api upgrade`** | migrates Python projects from the `anthropic` SDK 0.x to 1.x · the skill's Python reference is updated for 1.x (v2.1.239) |
| 🪟 **Cross-session messaging on Windows** | sessions across your machines message each other with `SendMessage` / find each other with `ListAgents`, as on macOS/Linux · `ListAgents` tells a session its own name and lists live teammates (v2.1.239) |
| 🔌 **claude.ai plugins as `name@synced`** | in cloud sessions they work with `claude plugin enable/disable <name>@synced` and never override a same-named plugin you installed yourself (v2.1.239) |
| ⚙️ **3 new settings** | `modelPicker` curates the `/model` picker with your own ordered, labeled model list · `promptCacheTtl`/`subagentPromptCacheTtl` keep a 1-hour prompt cache on the main conversation · `modelPricing` (managed) applies an org's contracted per-model rates to `/cost` and telemetry (v2.1.243) |
| 🔑 **Keyless Console sign-in** | `/login` → Anthropic Console now offers "Sign in with your Console account" — organizations that don't allow API keys can still sign in (v2.1.243) |
| 📊 **`/usage` Loops breakdown** | per-loop run count · total tokens · tokens per run · last run — runaway or chatty `/loop` tasks are easy to spot (v2.1.243) |
| 🌐 **Sandbox stops listing allowed hosts** | the sandboxed Bash prompt no longer lists allowed network hosts — Claude attempts requests (and you can approve new hosts) instead of assuming unlisted hosts are blocked (v2.1.243) |
| 💵 **Sonnet 5 at standard pricing** | $2/$10 per Mtok is now its standard list price, no longer a limited-time promo (v2.1.243) |
| 🛡️ **Auto mode tab in `/permissions`** | view/edit auto mode classifier rules from the dialog · startup warning for wildcard-before-subcommand Bash allow rules like `Bash(git * main)` (v2.1.246) |
| 📂 **`/cd` applies immediately** | the new directory's settings, hooks, `.mcp.json`, skills and agents take effect right after the move — no `--resume` needed (v2.1.246) |
| 📝 **Claude drafts feedback reports** | when something goes wrong in a session, Claude drafts a report with the `SendFeedback` tool for you to review and send from `/feedback` · turn off with the `feedbackDrafts` setting (v2.1.247) |
| 💸 **`/claude-api cost-optimize`** | profiles a project's Claude API spend and works through caching · token hygiene · batch · effort · model choice one measured change at a time · the skill also gains Admin API coverage (v2.1.247) |
| 🗜️ **Sonnet 5 auto-compacts at full 1M** | its default auto-compact window now covers the whole 1M window — sessions on the 1M window compact at ~967K tokens instead of ~934K (v2.1.247) |
| 🔒 **`--restricted` flag** | removes the built-in tools that run commands or code and `WebFetch` (unless named in `--tools`) · keeps file tools inside the working directory · refuses `bypassPermissions` · ignores user/project/local settings files — or set `CLAUDE_CODE_RESTRICTED=1` (v2.1.248) |
| 💳 **`/usage-credits`** | Enterprise members (AWS Marketplace · self-serve · trials) can request a higher usage limit from their admin (v2.1.248) |
| ⏱️ **Per-agent `experimental.cacheTtl`** | set a prompt-cache TTL in agent frontmatter (`"5m"`/`"1h"`), used when no `subagentPromptCacheTtl` setting is configured (v2.1.248) |
| 💬 **Cross-session messaging everywhere** | `SendMessage`/`ListAgents` on the same machine now work on Bedrock/Vertex/Foundry and with telemetry disabled · `/loop` self-paced mode too (v2.1.248) |
| 🪝 **Model-switch hooks** | new `PreModelSwitch`/`PostModelSwitch` events — block, confirm, or annotate a model switch · `SessionStart` resume hooks receive session staleness + estimated re-cache cost (v2.1.251) |
| 💰 **Richer `/usage` + `/cost`** | Spend limit bar in `/usage` (+ `rate_limits.spend_limit` field) · `/cost` shows per-session prompt-cache stats (hit ratio · misses · re-cached · warm/cold) + a `prompt_cache` status line object (v2.1.251) |
| 🖥️ **Background commands in `--help`** | `attach` · `logs` · `stop` · `respawn` · `rm` are now listed in `claude --help` · the `--resume` message names the exact `claude attach <id>` command (v2.1.251) |
| 🤖 **`CLAUDE_CODE_SUBAGENT_MODEL` is a default** | an agent definition's `model:` and an explicit per-spawn model take precedence · project `env` can no longer set `CLAUDE_CONFIG_DIR`/`CLAUDE_CODE_TMPDIR`/`TMPDIR` (v2.1.251) |
| 🎚️ **`/effort` per model · `/radio` everywhere** | `/effort` saves a default effort level per model · `/radio` now works on Bedrock/Vertex/Foundry/Claude Platform on AWS and with telemetry disabled (v2.1.251) |
| 🔐 **Approval for risky settings** | server-managed settings that touch sandbox TLS/proxy/credentials/isolation now require approval · so does `ANTHROPIC_CUSTOM_HEADERS` setting sensitive headers · all browser actions go through Claude Code's permission checks (v2.1.251) |
| 🧠 **Fable 5.1 model** | `claude-fable-5-1` — the **new default Fable**, 1M context, $10/$50 per Mtok + $0.25/Mtok cache reads — most capable in the lineup · gateways without 5.1 support still resolve `fable`/`best` to Fable 5 (v2.1.257) |
| 🕐 **`timeFormat` + `timeZone` settings** | 12-hour / 24-hour / 24-hour UTC / strftime pattern for the turn-end clock and transcript-view timestamps (v2.1.257) |
| 🛡️ **Containment Escape rule in auto mode** | cloud metadata-credential fetches · egress evasion · cross-tenant reach — no longer auto-approved unless your environment marks them expected (v2.1.257) |
| 📖 **Reads outside the working dirs** | auto mode asks once before the first file read outside the working directories + `permissions.blockReadsOutsideWorkingDirectories` setting (v2.1.257) |
| 🤖 **`CLAUDE_CODE_SUBAGENT_MODEL_FORCE`** | apply `CLAUDE_CODE_SUBAGENT_MODEL` (or the main model) to every subagent, ignoring per-spawn and agent-definition model overrides (v2.1.257) |
| 🎚️ **Session-scoped effort** | `s` in `/effort` sets the current session only, matching `/model` · `--effort` now lifts a new model's default-effort hold for that session only (v2.1.257) |
| ⚙️ **Several behavior changes** | project-level `defaultMode: "bypassPermissions"` is ignored · `--add-dir`/`additionalDirectories` refuse network paths · `claude --resume <id> --bg` continues the session itself · `/btw` history now on `Shift+←`/`Shift+→` (v2.1.257) |
| 🏢 **`managedMcpServers`** | organizations provide HTTP/SSE MCP servers to every user via managed settings · `allowedMcpServers` now governs only servers users add — use `deniedMcpServers` to keep a managed server off (v2.1.259) |
| 🤖 **`--permission-prompts none`** | for unattended headless hosts — anything that would show a permission prompt is denied automatically while the active permission mode keeps deciding the rest (v2.1.259) |
| 🧪 **`claude plugin validate --json`** | machine-readable plugin/skill validation report for scripts and CI (v2.1.259) |
| 🪞 **`/diff` panel** | in fullscreen mode, `/diff` opens a diff panel beside the conversation showing your uncommitted changes live as Claude edits (v2.1.260) |
| 💬 **`/advisor` text form + headless `/reload-plugins`** | `/advisor <model>` / `/advisor off` work in the desktop app/Remote Control/headless sessions · `/reload-plugins` appears in the Desktop and SDK command lists (v2.1.260) |
| 🧹 **Several behavior changes** | `/cost` explains prompt-cache misses · `Ctrl+L`/`Cmd+K` clear the fullscreen transcript · permission rules with trailing text are reported invalid · `!` bash-mode always runs unsandboxed · Chrome follows the org admin setting · subagent background commands lose the 1-hour cap (v2.1.260) |
| 🩺 **`/skill-doctor`** | shows which loaded skills go unused and what each costs in context, so you can prune them (v2.1.261) |
| 📏 **Output limits + file-based subagent prompt** | `bashOutputMaxChars` + `taskOutputMaxChars` settings raise the inline output Claude receives up to 128K characters · `--append-subagent-system-prompt-file` reads the subagent system prompt from a file (v2.1.261) |
| ⌨️ **Several behavior changes** | word-editing keys always match Bash (`keybindingFlavor` no longer has any effect) · auto mode treats diagram-renderer links as uploads · `/status`/`claude doctor` gain an "Organization policy" line · `/context` estimates tokens locally when the API is unavailable (v2.1.261) |
| 📦 **`--plugin-dir` takes a folder of plugins + 1 GB tool-result cap** | point `--plugin-dir` at a parent folder and every child with a manifest loads — children added or removed while running are picked up · tool results saved to disk are capped at 1 GB, and the preview says when a saved file was truncated (v2.1.265) |
| 🗂️ **Several behavior changes** | slash commands typed mid-prompt show a match list and find plugin skills by bare name · remote MCP servers get no OAuth client registered until you sign in · `forceLoginGatewayUrl` makes a machine a gateway session from startup · VS Code archives inactive sessions (14 days by default) · `--worktree` checks out in parallel (v2.1.265) |
| 🎚️ **`maxEffortLevel` + `--system-prompt-snapshot off`** | the `maxEffortLevel` setting caps the effort level on every provider including Bedrock/Vertex/Foundry (top level, or per model under `modelSettings`) · `--system-prompt-snapshot off` renders the system prompt fresh on every request instead of reusing the one recorded with the conversation (v2.1.267) |
| 🔌 **`--json` across `claude plugin` + a WebFetch deadline** | `install`/`uninstall`/`update`/`enable`/`disable` accept `--json`, and `plugin list --json` rows carry `errorDetails`/`noteDetails` · `CLAUDE_CODE_WEBFETCH_DEADLINE_MS` sets the WebFetch deadline (300 seconds by default) so a stalled server can't hang a fetch (v2.1.268) |
| 🛡️ **`WebFetch` rules no longer cover the Artifact tool + `gatewayInternalNetworks`** | use an `Artifact` rule (or `WebFetch(domain:claude.ai)`) to block or gate artifact reads and updates · the `gatewayInternalNetworks` managed setting allows `/login` to a gateway on the organization's own public IPv4 block · todo/task tools are offered only on Claude 3.x, Opus 4.0–4.7, Sonnet 4.0–4.6, Haiku 4.5 (v2.1.268) |
| 🧪 **`claude plugin eval` + `/output-style` outside interactive mode** | `claude plugin eval` runs a plugin's eval suite and returns scored, reproducible results (JSON + HTML report) · `/output-style [name]` lists and switches output styles over Remote Control and in cloud/headless sessions · `/ultrareview --post` posts the PR comment itself as soon as the findings arrive (v2.1.269) |
| 🔐 **`!` rules stay in their own settings source + `tee` hits the write-path check** | a deny or ask rule starting with `!` applies only within the settings file that wrote it (a bare `!` negation is ignored) · `Edit()` deny rules follow the file a `tee` writes, so `Bash(tee:*)` no longer covers destinations outside the working directories · the `bashEditDiffEnabled` setting adds a diff of the changed files to the Bash tool result (v2.1.269) |
| 🌐 **Per-command `allowed_domains` + `omitClaudeMd` subagents** | in auto mode with sandboxing, Bash/PowerShell/Monitor declare the hosts a command needs and get them opened for that command alone · `omitClaudeMd` in agent frontmatter and `--agents` JSON runs a subagent without user/project/local CLAUDE.md (managed policy files still load) (v2.1.271) |
| ⚡ **Fast mode in Remote sessions + `/desktop`** | `/fast` and the host's fast-mode setting now apply in Claude Code Remote sessions (cloud and self-hosted runners) where the organization allows it · `/desktop` offers to download the Claude desktop app (v2.1.271) |
| 🚩 **New flags** | `claude self-hosted-runner --drain-marker-file <path>` reports a SIGTERM exit as a host drain · `--host-config-snapshot disk\|memory` for hosts whose config directory exceeds 64 MiB · `--accept-command <sha256>` on `claude plugin install`/`update` accepts exactly the command a prior `--json` run showed, instead of `-y` (v2.1.271) |
| ⏱️ **Monitor watches always have a deadline** | the no-timeout `persistent` option is gone — a watch runs at most 30 minutes (10 in single-prompt `-p` runs) and notifies Claude to re-arm · sessions can watch up to 10 published artifacts at once, up from 5 (v2.1.271) |
| 🧮 **Workflow sizing + `modelPricing` multiplier** | dynamic workflows pause at a usage limit and continue when it resets instead of dropping agents · default workflow size is small on Pro plans and the medium guideline drops from 15 to 10 agents · `modelPricing` accepts a `multiplier` above 1 (up to 10) for marked-up internal chargeback rates (v2.1.271) |
| 🛡️ **Auto mode tightens shell and subagent review** | inline `!` shell commands in a skill or slash command follow default-mode permission rules instead of the classifier — one no rule decides runs as a reviewed tool call · a subagent reports back through a dedicated hand-back call the safety classifier reviews, instead of its last message being reviewed after the fact (v2.1.271) |
| 🌉 **Gateway hint headers + an auto-mode classifier switch** | `CLAUDE_CODE_GATEWAY_HINT_HEADERS=1` sends `x-claude-code-request-class`, `-agent-type`, `-prev-tool-durations`, `-compaction` and `-context-compacted` to an LLM gateway · auto mode on Bedrock/Vertex/Foundry now uses the local classifier by default, with `CLAUDE_CODE_AUTO_MODE_SERVER=1` for the platform's server-side one · `OTEL_LOG_TOOL_DETAILS=1` adds real agent/skill/plugin/MCP names to cost and token metrics (v2.1.273) |
| 🔌 **An MCP drop notice + forking a Remote Control session** | a server that disconnects mid-session and gives up reconnecting now says so and points at `/mcp` · a Remote Control session can be forked from the Claude app, and the fork runs as a background session on your computer · `/bug` and `/feedback` send only model-behavior params · signing in also requests access to your claude.ai plugins (v2.1.273) |
| ⏳ **A bound on the MCP startup wait + richer telemetry** | `CLAUDE_CODE_MCP_STARTUP_WAIT_MS` caps how long the first non-interactive turn waits for MCP servers that are still connecting (`0` = don't wait) · the `claude_code.llm_request` trace span carries an `effort` attribute · a new `claude_code.managed_settings_resolved` event reports managed-settings sources and policy helper state, with redacted values and digests under `OTEL_LOG_MANAGED_SETTINGS=1` · a visible warning when memory usage is critical, with steps to free memory or restart safely (v2.1.274) |
| ⌨️ **A send-now key + claude.ai skill/plugin sync** | `Ctrl+Enter` (or `Ctrl+X Ctrl+S`) interrupts the current turn and sends every queued message at once · a session signed in with a Claude account picks up the skills and plugins enabled on claude.ai, opt out with `syncClaudeAiSkills` / `syncClaudeAiPlugins: false` · `/plugin install <plugin> --marketplace <source>` offers to add the marketplace before installing · gateway sign-in confirms the account it names before saving the credential, and `/status` shows it (v2.1.275) |
| 📄 **`AGENTS.md` support + gateway upstream headers** | a project with no CLAUDE.md now reads `AGENTS.md` instead, switchable under "Project instructions" in `/config` (not yet on Bedrock/Vertex/Foundry) · a Claude apps gateway upstream accepts a `headers:` map of static headers · `CLAUDE_GATEWAY_PROXY_IS_EGRESS_BOUNDARY=1` makes a gateway whose only egress is a forward proxy hand the proxy each hostname instead of resolving it locally (v2.1.277) |
| 🧮 **Auto mode stops billing you for its own classifier** | auto mode now defaults to the server-side classifier for Claude API and Enterprise users and on Bedrock, Vertex, Foundry and gateways, which doesn't charge for classifier overhead · `CLAUDE_CODE_AUTO_MODE_SERVER=0` opts out on Bedrock/Vertex/Foundry/gateways · a fallback to the billed classifier now warns you, and `/status` has an "Auto mode server" row showing which one this session uses (v2.1.278) |
| 🚀 **Opus 5.5 becomes the default Opus, and Pro/Team Standard get Opus** | `claude-opus-5-5` is the **new default Opus** — 1M context, $4/$20 per Mtok with $0.20/Mtok cache reads · Pro and Team Standard plans switch their default model from Sonnet to Opus, matching Max, Team Premium and Enterprise · `CLAUDE_CODE_MAX_MCP_DESCRIPTION_LENGTH` changes the 2,048-character cap on MCP tool descriptions and server instructions · `PermissionRequest` hooks no longer accept an agent-type hook (v2.1.280) |
| 🛡️ **Tighter dangerous-`rm` guard + `"attribution": false`** | a recursive `rm` targeting only command-substitution output asks first even in auto mode / `--dangerously-skip-permissions` (`CLAUDE_CODE_DISABLE_SUBSTITUTION_RM_PROMPT=1` opts out) · the dangerous `rm` prompt denies after 2 minutes unanswered (`CLAUDE_CODE_DISABLE_DANGEROUS_RM_TIMEOUT=1`) · `"attribution": false` in settings hides all attribution · MCP URL-mode elicitation · `claude plugin validate` checks MCP servers · `--agents` takes a JSON file path · self-hosted runners need `--system-prompt-file` (v2.1.281) |
| 📐 **`maxProseWidth` + reserved `anthropic-skills`/`claude-ai` namespaces** | the `maxProseWidth` setting caps prose width in wide terminals (tables/code blocks stay full width) · project/local settings ignore telemetry-enabling OTel variables, with notices in `/status` and `claude doctor` · managed `allowClaudeInChromeWithManagedMcp` lets `--chrome` run alongside an exclusive `managed-mcp.json` · skills/commands in the `anthropic-skills`/`claude-ai` namespaces no longer load, and `Skill(anthropic-skills:*)` covers only claude.ai-synced skills · auto mode defaults to the server-side classifier with telemetry off (v2.1.282) |
| 🔒 **`deniedModels` + `/doctor prompt-audit`** | managed `deniedModels` blocks specific models even when `availableModels` allows them, and `availableModelsMatch: "exact"` keeps new model releases blocked until listed · `/doctor prompt-audit` audits CLAUDE.md, skills, agents and commands for prompting patterns written for older models · the `claude-ai` name reservation from v2.1.282 is reverted · third-party providers / telemetry off start in auto mode when no permission mode is set · `--system-prompt` combines with `--system-prompt-file` · gateway hint header `x-claude-code-prompt-id` (v2.1.283) |
| ✨ **Sonnet 5.5 becomes the default Sonnet, and auto mode everywhere** | `claude-sonnet-5-5` is the **new default Sonnet** on the Anthropic API — 1M context, $2/$10 per Mtok with $0.20/Mtok cache reads · interactive terminal and VS Code sessions start in auto mode on every plan and provider when no permission mode is set · Ultracode is its own toggle in `/effort` (Tab or `/effort ultracode [on\|off]`) and no longer forces xhigh · `/mcp reconnect all` · gateway spend limit in dollars in `/usage` and the status line (v2.1.284) |
| 🖥️ **`claude --desktop` + `allowedProviders`** | `claude --desktop` opens the Claude desktop app on the current directory or a session (`--continue`/`--resume <id>`) · `claude plugin configure` + `claude plugin install --config <server>.<key>=<value>` configure a bundled `.mcpb` MCP server at install time · managed `allowedProviders` limits which API providers a machine may use · `CLAUDE_CODE_DISABLE_WEB_FETCH` turns off WebFetch · fork subagents keep the parent's permission mode (v2.1.285) |
| 🪶 **Leaner `--bare` + `verify` skill before commits** | `--bare` connects only the MCP servers named on the command line, sends no system reminders and starts no background tasks · a skill named `verify` runs right before committing (except docs-only/tests-only commits) · stacked permission prompts show a "2 of 5" count · at most 14 requests per model call, and a refused model falls back to the previous model of the same tier · `/hooks` opens on one list grouped by event · VS Code Bookmarks (v2.1.286) |
| 🧩 **Claude Mods + the "You should know" mod** | plugins may now modify deeper behavior (Claude Mods) · the built-in "You should know" mod runs a side agent that flags things you or Claude might miss (`/plugin enable cc-plugin-you-should-know@builtin`) · Opus 4.7+ and Fable default to 1M context on Bedrock/Vertex/Foundry/gateway with no `[1m]` suffix · MCP URL prompts on the 2025-11-25 protocol (`bareElicitationCapability`) · `alwaysLoad: false` defers the whole server · `n:<text>` filter in the agents view · VS Code "Run in background" (v2.1.287) |
| 🧹 **`claude purge` + `/code-review --max-findings`** | `claude project purge` is renamed `claude purge` (old name still works) · `/code-review --max-findings <n>\|all` · `/autocompact` saved per model · a failed `PreToolUse`/`PermissionRequest` hook match now blocks the call · MCP re-authenticate prompt for more OAuth scope · `CLAUDE_CODE_DISABLE_STRUCTURED_OUTPUTS` · Ctrl+F / Alt+↑↓ in the agents view · the background command time limit applies only to unattended sessions · `$.ui.selection()` for mods (v2.1.288) |
| 🧩 **Mod API: `agent.spawn` + agent states** | mods can spawn teammates through `agent.spawn` · a plugin sees one agent id across all hook events · `$.agent.list()` reports `idle` / `waiting` states · the rest is bug fixes (permission rules under sandbox auto-allow, plugin/mod rendering, VS Code revert of the 2.1.288 `claude auth status` change) (v2.1.289) |
| 📡 **WebSearch refills + mod `tool.check` gets `agentId`/`ceiling`** | WebSearch budget refills at 100 calls/hour (`CLAUDE_CODE_WEB_SEARCH_REFILLS_PER_HOUR`) · `claude attach`/`logs <name>` take part of a session name · `/claude-api managed-agents-onboard` · `/code-review` at medium reports cleanup findings on Opus 5.5/Sonnet 5.5 · `pyright` and more `ps` forms now ask · repo settings can't turn on Chrome or set `CLAUDE_CODE_DISABLE_ATTACHMENTS` · mod API: `serverToolUses`, `ThemeKey`/`Color`, `gatingHooks` in `claude plugin validate` (v2.1.290–291) |
| 🎚️ **Agent tool takes `effort` + `plugin install --marketplace`** | `effort` parameter on the Agent tool · `claude plugin install --marketplace <source>` · stdio MCP servers negotiate protocol 2026-07-28 by default (`MCP_PROTOCOL_NEGOTIATION=legacy` opts out) · `CLAUDE_CODE_OVERLOADED_RETRY_BASE_DELAY_MS` · strict sandbox auto-allows `FOO=bar python3 ...` · agent names capped at 256 characters · mod API: `prompt.autocomplete`, prompt caching in `$.model.complete`, workflow agents in `agent.spawn` (v2.1.292) |
| 🐇 **Claude Haiku 5.5 is the default Haiku** | `claude-haiku-5-5` — 1M context, $0.10/$0.50 per Mtok · `agentType` in the `subagentStatusLine` payload · `claude purge` deletes the rest and exits 1 when something can't be deleted · claude.ai skill sync checks every ~40 min while idle · mod API: `isDeferred` in `$.tool.register`, `mock.session` in `claude plugin test` (v2.1.293) |
| 🧱 **Hook `onFailure: "block"` + subagent skill cap** | command/HTTP hooks that can't start, time out or exit unexpectedly can block the action · subagents preload at most 32 skills · `CLAUDE_CODE_RETRY_WATCHDOG_MAX_WAIT_MS` · claude.ai connectors negotiate MCP protocol 2026-07-28 · tool-search descriptions up to 16,384 characters · `forceLoginMethod: "gateway"` in user settings · OSC 7501 · Ctrl+C leaves a background session's `/loop` running (v2.1.294–295) |
| 🗜️ **Subagent `autoCompactWindow` + one model for every workflow agent** | subagents can set `autoCompactWindow` to compact earlier than the main conversation · `CLAUDE_CODE_WORKFLOW_SUBAGENT_MODEL` · `CLAUDE_CODE_OVERLOADED_RETRY_MAX_DELAY_MS` · `code` key in the gateway's `managed.policies[]` · MCP tool description / server instruction limit 4,096 characters · Sonnet 5.5 cache reads $0.10/Mtok · `←` stops work started while moving to the background (v2.1.296) |
| 💤 **Idle compaction + stricter MCP rules** | 200K+ conversations idle ~54 min are compacted before the cache expires (`idleCompaction` · `CLAUDE_CODE_IDLE_COMPACT_MIN_TOKENS`) · `CLAUDE_CODE_DISABLE_FILE_MENTIONS` · MCP allow rules and agent `tools:` reach only the named server · `UserPromptSubmit` runs before a skill expands · `/effort` `/fast` in agent view · `claude plugin eval --disallow-tools` (v2.1.299) |
| 🪝 **Hook `updatedInput` validated + more mod API** | `updatedInput` from `PreToolUse`/`PermissionRequest` is validated like Claude's own input · agent hooks honor their `model` · `/advisor` on Claude Platform on AWS (`CLAUDE_CODE_DISABLE_ADVISOR_TOOL`) · `CLAUDE_CODE_GZIP_REQUEST_BODIES` · `claude remote-control` drops `--sandbox`/`--no-sandbox` · mods: `virtualText`, `$.ui.view`, `prompt.change` hook · OTel `cache_creation_5m_tokens`/`cache_creation_1h_tokens` (v2.1.300) |
| 🔁 **Summarize-first switch to smaller-context models + vim `%`** | conversations too long for the new model are summarized by the previous model first · `fable`/`best` alias falls back to the previous Fable · `CLAUDE_CODE_RETRY_WATCHDOG_MAX_USAGE_LIMIT_WAIT_MS` · vim `%` motion · OTel `tool_decision` gains `classifier_verdict`/`permission_mode`/`classifier_category` · mods: `Input` `rows`, `.catch`, `$.env.set` · VS Code renders LaTeX (v2.1.301) |
| 🍴 **Fork subagents everywhere + pick the classifier model** | `subagent_type: "fork"` on by default in `claude -p`/SDK/desktop/VS Code (`CLAUDE_CODE_FORK_SUBAGENT=0` turns it off) · `CLAUDE_CODE_AUTO_MODE_MODEL` · `claude -p` on third-party providers starts in `default` · `Idle compaction` row in `/config` · prompt/agent hooks capped at 12 at a time per event (v2.1.302) |
| 🧭 **`/auto-mode-setup` + person-decided mod `tool.check`** | `/auto-mode-setup` teaches auto mode about your environment · `/claude-api managed-agents-secure` · mods: `decider: "person"`, `e.isReadOnly`, `settings.read` sees every layer · compaction re-sends the skill list (`/reload-skills` sends only changes) · tool search on behind `ANTHROPIC_BASE_URL` · `CLAUDE_CODE_AUTO_COMPACT_WINDOW` accepts `k`/`M` · costly-resume warning on Pro/Max (v2.1.304) |
| 🧰 **`sandbox.allowNestedUserNamespaces` + `/usage` fixes on `f`** | sandboxed commands on Linux can create user namespaces (Chromium, rootless podman) · `/usage` warnings are one-line fixes, `f` applies them (also VS Code/`/doctor`) · `CLAUDE_CODE_RETRY_WATCHDOG_USAGE_LIMIT_RECHECK_MS` · `allowedMcpServers` stops filtering `managed-mcp.json` stdio servers using `${VAR}` only in `env` · path-mounted Desktop plugins lose `allowed-tools` under `allowManagedPermissionRulesOnly` · `/artifacts` no longer answers to `y`/`n` (v2.1.305) |
| 🛡️ **`/claude-api api-version` + OTel `safety_event`** | `/claude-api api-version` moves Claude API code to API version `2026-10-21` · `claude_code.safety_event` for every tool call stopped, prompted or sent back · `axScreenReader` only from user/managed/`--settings` · self-hosted runner checkout hooks stop after 30 min (`--checkout-hook-timeout-min`) (v2.1.307) |
| 🔐 **`ultrareview` requires workspace trust + `sed -i` gets a real prompt** | `claude ultrareview` asks on a terminal, else refuses · scripts pass `--trust-workspace` or set `CLAUDE_CODE_DISABLE_ULTRAREVIEW_TRUST_CHECK=1` · `sed -i` gets the standard Bash prompt (not restored by `/rewind`) · dangerous `rm`/`rmdir` in bypass mode on Desktop/VS Code is denied at once with a rewrite hint · sandbox-excluded commands ask before writing to write-list paths when the sandbox can't run (v2.1.309) |
| 📡 **Monitor on Bedrock/Vertex/Foundry** | The Monitor tool and plugin monitors work on Bedrock/Vertex/Foundry and with telemetry/nonessential traffic disabled · long foreground sleeps are blocked there too (v2.1.310) |
| 🧠 **`ultrathink` = xhigh effort** | `ultrathink` in the terminal runs its turn at xhigh effort on Opus 5.5/Sonnet 5.5/Haiku 5.5/Fable 5.1 · runner flags `--hold-idle-file`/`--max-hold-min` · `[1m]` suffix dropped where it has no effect · `CLAUDE_CODE_MODEL_CATALOG=off` env var (v2.1.311) |
| 🪝 **Hook cap of 24 per session + OTel `safety_event` dropped** | Prompt/agent hooks run at most 24 at a time per session (+12 that waited past their timeout) · subagent `autoCompactWindow` lowers `CLAUDE_CODE_AUTO_COMPACT_WINDOW` · unrecognized model names on Bedrock/Vertex/Foundry/Mantle get the shorter prompt (`CLAUDE_CODE_SIMPLE_SYSTEM_PROMPT=0`) · `CLAUDE_CODE_DISABLE_REFUSAL_FALLBACK=1` · "5-hour limit" (v2.1.312) |
| 🛡️ **`blockWritesOutsideWorkingDirectories`** | `permissions.blockWritesOutsideWorkingDirectories` stops Write/Edit/NotebookEdit outside the working directories in every mode · `/permissions` "Recently blocked" tab · hook `if` conditions like `Monitor(tail *)` · PreCompact output cut at 10,000 characters · gateway `groups`/`guardrail_trace` · idle compaction in VS Code/Desktop · `FORCE_HYPERLINK=false` turns links off (v2.1.314) |
| ⏳ **Opus 4.8 fast mode deprecated** | removed November 30, 2026 → migrate to Opus 5.5 · env vars `CLAUDE_CODE_DISABLE_ULTRATHINK` / `CLAUDE_CODE_SUBAGENT_EFFORT` / `CLAUDE_CODE_DISABLE_LOOPED_CROSS_CERT_DROP` · gateway `pooled_budget` / `policy_mode: layered` / `guardrail.input_tagging` (v2.1.316) |
| 📧 **Asks before sending your account email out** | web/shell tool calls ask before sending your account email to the network · OTel attributes `anthropic.plan` / `seat_type` / `provider` / `custom_base_url` · subagents on another model use that model's effort · Read drops the "unchanged" stub · gateway cost report · env `CLAUDE_CODE_DISABLE_NESTED_SESSION_ID` (v2.1.317) |
| ⏳ **Sign-in expiry shown** | `claude auth status` reports `loginExpiresAt` · `claude -p` JSON has `credential_expires_at` + a stderr warning 10 days ahead · `deniedMcpServers` URL entries also block connectors · background subagents background shell commands after 3 minutes on all providers (v2.1.318) |
| 🚫 **Deny instead of prompting + MCP tasks in the background** | `permissions.denyInsteadOfPrompting` denies a tool call that would wait on a prompt and the turn continues · MCP tasks move to the background right away (`CLAUDE_CODE_DISABLE_MCP_TASK_BACKGROUND` / `CLAUDE_CODE_DISABLE_MCP_TASKS`) · auto mode no longer falls back to the built-in classifier with telemetry/feature flags off · self-paced `/loop` ends on its own (`CLAUDE_CODE_LOOP_KEEPALIVE=1`) · `/claude-api latency-optimize` (v2.1.319) |
| 🧠 **Fable 5.2 model** | `claude-fable-5-2` — the **new default Fable**, 1M context, $8/$40 per Mtok + $0.20/Mtok cache reads · saved Fable 5.1 picks move to `fable` · `claude remote-control --settings <file>` · mods Claude writes turn on by themselves in auto/bypass · `CLAUDE_CODE_PLUGIN_DIR_WATCH` (v2.1.321) |
| ⚡ **Fast mode on Vertex** | fast mode now works on Vertex AI in the `global`, `us` and `eu` regions, falling back to standard speed if Vertex refuses it (v2.1.322) |
| 🧪 **Code Mode + plugin `engines`** | Code Mode (experimental) lets Claude write JavaScript to call its tools · `engines["claude-code"]` in `plugin.json` · v1 MCP client and `subagentStatusLine` removed · unknown model IDs assume a 1M context · "Don't ask again" won't save secret-looking rules · `CLAUDE_CODE_DISABLE_AGENT_PROGRESS_SUMMARIES` (v2.1.323) |
| 🛡️ **Sandboxed Bash asks by default** | sandboxed Bash follows the normal permission flow — `sandbox.autoAllowBashIfSandboxed: true` keeps the old behavior · `/loop` and scheduled tasks ask before skills with `allowed-tools`/hooks (`Skill(name)` to allow) · `pluginDigests` deprecated · `.mcpb` bundles unpack under the plugins directory (v2.1.325) |
| 🔐 **Tighter sandbox & permissions** | sandbox stops writing sensitive home folders (`sandbox.filesystem.allowWrite`) · file tools refuse `.credentials.json` · bypass mode asks for some calls · auto mode ignores wildcard rules naming no program · hook `"decision": "block"` holds in more cases · `ExitWorktree` won't remove a busy worktree · `OTEL_RESOURCE_INCLUDE_HOST` (v2.1.326) |
| 🔌 **`claude mcp add-json` via stdin** | `claude mcp add-json <name> -` reads the server JSON from stdin so tokens stay off the command line · `attributionProject` setting · `/tui classic` · `/status` lists broken setup · `ExitWorktree` asks before removing a worktree · auto mode ignores `Bash(pnpm dlx *)` · `CLAUDE_CODE_DISABLE_SHELL_HEAD_START` (v2.1.327) |
| 🛡️ **Auto mode on Opus 4.6 / Sonnet 4.6 (3P)** | auto mode for Opus 4.6 and Sonnet 4.6 on Bedrock, Agent Platform, Foundry and Claude apps gateway · `/code-review` reports only bugs + CLAUDE.md violations (cleanups go to `/simplify`) · `mcp_tool` hooks support `"onFailure": "block"` · `deniedMcpServers` `claude.ai <name>` entries apply in cloud sessions · `CLAUDE_CODE_DISABLE_DEFERRED_TOOL_RESUME` (v2.1.328) |
| 📋 **Fuller `/tasks`** | `/tasks` lists scheduled tasks, `/loop` wakeups, the goal and forks (`x` stops one) · `/status` "Marketplace auto-update" row · `/mcp` "Server message" row · trust dialog shows where hooks are declared · Code Mode works with OTel events/metrics (v2.1.329) |
| 📊 **easel built-in charts** | the `easel` mod draws charts when asked and under MCP metrics results (off in `/config`) · sign-in to Enterprise Admin Console organizations · `/loop` and scheduled tasks run up to 30 days · `rm` aimed at root/home/working folder asks for approval · VS Code `/fork`, `/workflows` + 3 new settings · `CLAUDE_CODE_FULL_SIGN_IN_LINK` (v2.1.330) |
| 🧩 **Plugin `optionalDependencies`** | plugin manifests can list `optionalDependencies` (installed along, disabled/uninstalled on their own) · Code Mode on Bedrock, Agent Platform, Foundry and Claude Platform on AWS · `claude doctor` API connectivity section · `gen_ai.*` on `claude_code.llm_request` spans · managed marketplaces auto-update by default from Nov 30, 2026 · `CLAUDE_CODE_DISABLE_RESPONSE_COMPRESSION` (v2.1.331) |
| 🧠 **Skills from MCP servers (beta)** | MCP server skills show as `server:skill` in the `/` menu · `PreSkillShellCommand` hook event · `computer-use` reserved skill name on Macs · `sonnet` on Agent Platform/Foundry = Sonnet 5.5 and Foundry defaults to Sonnet 5.5 · `--model default` steps down instead of erroring · OTel `assistant_response` event · `/permissions` refuses rules that would be skipped · `VERTEX_REGION_CLAUDE_5_5_SONNET` (v2.1.332) |
| 🧩 **Big mod API drop + built-in plugins** | `/code-review` follows `REVIEW.md` · Built-in tab in `/plugin`, and `/stickers`/`/radio`/spinner tips moved into built-in plugins · `claude plugin validate` `Runs` list · new mod APIs (`$.session.load`, `ui.key`, `$.model.stream`, compare-and-set) · OTel `claude_code.plugin_event` · stop one workflow agent · `--allowedTools`/`--tools` take one value · `CLAUDE_CODE_STOP_HOOK_BLOCK_CAP` (v2.1.333) |
| 🔍 **`/model` search + auto-compact ~400K** | search box in `/model` past 25 models · Auto-compact window row in `/config` · auto-compact defaults near 400K on 1M models · `/code-review` follows folder-level `REVIEW.md` · `--desktop` on Windows Arm · `claude gateway --check config` · new `modelPricing` keys · mod pane `placement: "full"` (v2.1.334) |
| 🌐 **`claude mcp add --web` + `Interrupt` hook** | add a remote MCP server as a claude.ai connector from the terminal · Tab completion for `/model`, `/effort`, `/mcp` and more · `/access` · `/claude-api harness-audit` · click a file path to view it · `/desktop` on Linux · `Interrupt` hook event · computer use approvals expire · `disableWindowsBashCommandSplit` managed setting · mods call `on()` in `session.start` (v2.1.335) |
| 🏢 **`allowedAdminConsoleOrgUUIDs` + search in `/help`** | new managed setting applies an Enterprise Admin Console organization's settings while still allowing API keys · hooks and a status line from the Admin Console · search in `/help` · new `/status` rows · `/model` hides retired models · mod `$.process.open` · `claude plugin validate` warns about `bin/` files · `BASH_DEFAULT_BACKGROUND_TIMEOUT_MS` · `CLAUDE_CODE_WEBFETCH_SILENCE_MS` (v2.1.336) |
| 🔌 **`/plugin install <git address>` + skills in the background** | install a plugin from a `git@`, `https://` or `owner/repo` address · "Run in background" for a running skill (`background: false` opts out) · `built_in` in MCP server details for hooks · `claude -p` fails when auto mode can't check an action · `allowedMcpServers` no longer blocks the Artifacts server · mod picture cards and `overflowY="scroll"` · `CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR` · `CLAUDE_CODE_DISABLE_TERMINAL_TITLE` (v2.1.337) |
| 🔐 **Sandbox hides saved logins + `customHeadersHelper`** | sandboxed commands no longer read saved SSH/cloud logins by default (`sandbox.credentials.preset`) · `customHeadersHelper` setting for gateways · `lockedEffortLevel` managed setting · account-switch prompt + `--allow-account-switch` · `--callback-port` for MCP sign-in · accept edits asks before every `mv` · `/plugin install <name>@<marketplace>` installs right away · Haiku 5.5 on Bedrock/Vertex/Foundry · `CLAUDE_CODE_DISABLE_ACCOUNT_DIALOG`, `CLAUDE_CODE_GOOGLE_CREDENTIAL_HOSTS` (v2.1.341) |
| 🧭 **Resume workflows + `/changelog` + auto mode checks sandboxed Bash** | press `p` in `/workflows` to resume a failed or stopped workflow · `/release-notes` is now `/changelog` · `claude login` points to `claude auth login` · managed `permissions.webFetchAllowRulesSkipAsk`, `sandbox.allowManagedExcludedCommandsOnly`, `sandbox.allowNewRepositories` · `sandbox.autoAllowBashIfSandboxed` no longer approves in auto mode · Workforce Identity/Entra ID in `/login` · fast mode draws from usage credits · `model` + `context_window` in hook input · `claude mcp get` hides secrets · `OTEL_LOG_SYSTEM_PROMPTS`, `CLAUDE_CODE_ENABLE_FINE_GRAINED_TOOL_STREAMING` (v2.1.346) |
| 🧪 **`/eval-builder` + allow what auto mode blocked + `xargs` no longer covered by Bash rules** | `/eval-builder` (beta) tests `/code-review` on past pull requests · `ctrl+x y` / `ctrl+x o` allow an action auto mode blocked · check that refuses to `rm` your home folder, the whole disk or a system folder · `Bash(rm *)`-style rules no longer cover commands run by `xargs` (breaking) · `CLAUDE_CONFIG_DIR` stops loading `~/.claude` instructions (breaking) · TLS refuses non-CA certificates (breaking) · managed `inferenceIdpOidc` sign-in · MCP server skills on other clouds via `disableDirectMcpSkills` · `/remote-control <message>` · `/desktop` for API key/Console accounts · `$N` is one digit in skills · `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS`, `CLAUDE_STREAM_IDLE_TIMEOUT_MS` (v2.1.347) |
| 📎 **Hook `attachments` + config restore + sharper `/code-review`** | `attachments` in `UserPromptSubmit` hook input · `CLAUDE_CODE_RESTORE_CONFIG_FROM_BACKUP` restores a damaged `~/.claude.json` in `claude -p` · stderr warning when a managed hook fails · `/code-review` looks for missed bugs and hides minor findings (`--include-nits`, `--include-pre-existing`) · `Shift+Left` / `Ctrl+]` select text and open links in fullscreen · commands with pipes can be allowed for the session after an auto mode block · Windows check that refuses an `rm` of your home folder in Git Bash · `MEMORY.md` is no longer strict instructions · OpenTelemetry names third-party plugins (`OTEL_LOG_TOOL_DETAILS=0` to keep them out) · Artifacts up to 23 MiB (v2.1.348) |
| 🤖 **64 subagents at once + MCP server events + Claude Platform plugin** | up to 64 subagents run at once in a session (was 20; 32 with 4 GB of memory or less) · subscribe to events from MCP servers (opt-in beta) · Claude Platform plugin searches the Claude API docs · MCP sign-in prompt during a tool call · `CLAUDE_CODE_WEB_SEARCH_MODEL` picks the web search model · sandbox network prompt comes after the turn (`Ctrl+X O` / `Ctrl+X Y`) · long `sleep` commands are no longer blocked · `git status`/`diff`/`log` ask first when you trust only a folder inside the repository · uninstalled plugins in a project's `enabledPlugins` no longer load · OpenTelemetry `api_request` has one event per try (v2.1.349–350) |
| 🥞 **`/code-review --stack` + per-parameter MCP rules + `pluginRedirects`** | `/code-review --stack` reviews stacked branches in one run · deny/ask rules such as `mcp__github__create_pull_request(repo:acme*)` · `pluginRedirects` managed setting · `/diff` tabs per repository · `sandbox.network.allowLocalPorts` · fast mode on Claude Models on Google Cloud · `OTEL_LOG_TOOL_NAMES` · experimental MCP XAA sign-in removed (v2.1.352) |
| 🧩 **MCP server skills GA + `ctrl+x d` + `mcp_tool` hook `onFailure`** | Skills from MCP servers are generally available · `earlier_results` in `claude -p --output-format json` · `ctrl+x d` denies a blocked site or command · auto mode is shown your settings' block rules · `"onFailure": "continue"` on `mcp_tool` hooks · Mods `$.mcp.call` `{ asApp: true }` · Claude Opus 4.1 retirement warnings · `CLAUDE_CODE_IMAGE_THUMBNAILS` / `CLAUDE_CODE_DIM_BEHIND_DIALOGS` / `CLAUDE_CODE_SHOW_HIDDEN_CHARACTERS` (v2.1.353) |
| 🚀 **Opus 5.6 + Sonnet 5.6 by default + files to connectors** | `claude-opus-5-6` / `claude-sonnet-5-6` are the default Opus/Sonnet (effort starts at medium) · send local files to connectors and save files they offer in `connector-downloads` · `Shift+Up/Down` sets effort · `sandbox.filesystem.ask` · `/goal` takes up to 8,000 characters · `mcp_tool` hooks retry instead of blocking · `SubagentStop` structured-output blocking reverted · npm plugins need npm 7+ · `CLAUDE_CODE_HORIZONTAL_SCROLL` / `VERTEX_REGION_CLAUDE_5_6_OPUS` / `VERTEX_REGION_CLAUDE_5_6_SONNET` (v2.1.354) |
| 🪟 **Windows: auto mode checks an `rm` with an unclear target** | in Git Bash, an `rm` whose target is not written out is now checked by auto mode instead of being asked about or refused (v2.1.358) |

> 📋 Full per-version history in [`CHANGELOG.md`](./CHANGELOG.md) — manual references Claude Code `v2.1.358` (manual `v1.135.0`)

---

## ✨ Why this manual

<table>
<tr>
<td width="33%" align="center" valign="top">

### 🌐 Bilingual
Every topic in English and Thai — switch languages on any page

</td>
<td width="33%" align="center" valign="top">

### 📚 41 chapters
5,000+ lines, from install to Hooks · MCP · Agent Teams

</td>
<td width="33%" align="center" valign="top">

### 🔄 Always current
Tracks Claude Code **v2.1.358** + the Fable 5.2 / Opus 5.6 / Sonnet 5.6 / Haiku 5.5 lineup

</td>
</tr>
<tr>
<td align="center" valign="top">

### 🧠 Obsidian-ready
41 atomic notes + graph view — clone and open as a vault instantly

</td>
<td align="center" valign="top">

### 🎯 Real projects
ProjectEx + ProjectEx2 — runnable code + full feature config

</td>
<td align="center" valign="top">

### 🛠️ Hands-on
CLI examples, config snippets, and real end-to-end workflows

</td>
</tr>
</table>

---

## 📚 Documentation Modes

You can read the manual in two formats — pick whichever fits your style:

| Mode | Format | Best for | Start here |
|------|--------|----------|-----------|
| 📄 **Single-page** | One long file per language (3,300+ lines) | Sequential reading, search (Ctrl+F), single-link sharing | [`Claude-Code-Guide-EN.md`](./Claude-Code-Guide-EN.md) · [`Claude-Code-Guide-TH.md`](./Claude-Code-Guide-TH.md) |
| 🧠 **Atomic / Obsidian-friendly** | 41 small notes per language with frontmatter + wikilinks | Open in Obsidian for Graph View, focused topic reading | [`docs/en/README.md`](./docs/en/README.md) · [`docs/th/README.md`](./docs/th/README.md) |

> The `docs/` folder splits each topic into small notes with YAML frontmatter, tags, aliases, related, and wikilinks between topics — open the whole folder as an Obsidian vault to use Graph/Backlink features right away.

### 🪨 Open as an Obsidian Vault Instantly

This repo ships with `.obsidian/` config — clone and open as a vault without any setup:

```bash
git clone https://github.com/iDevGIS/CLAUDE-CODE-MANUAL.git
# Obsidian → Open folder as vault → choose the cloned folder
```

Included: **core plugins** that are needed (Graph, Backlinks, Outline, Tag pane, Properties, Bookmarks) + a **graph view** preconfigured for the manual's structure (linkDistance, repelStrength, scale).

`workspace.json` (your personal pane/tab/cursor state) is excluded via `.gitignore` — everyone gets their own.

---

## 📖 About

This repo is a **Thai and English manual** for [Claude Code](https://docs.claude.com/claude-code) — Anthropic's official CLI that helps developers write code, fix bugs, refactor, and manage projects with AI.

The total content spans **5,000+ lines** organized into **26 main topics + 15 bonus atomic notes** (Absolute-Beginners pack, 3 Deep Dives, 3-day Tutorial, Cookbook with 40+ recipes, Cost Management, Security, Use Cases, Tool Comparisons) with CLI examples, config snippets, and real working flows.

> **Claude Code Version:** `2.1.358`
> _The manual references this Claude Code version — some features/flags/commands may change in newer versions._

📕 **Read the full guides:**
- 🇬🇧 English → [`Claude-Code-Guide-EN.md`](./Claude-Code-Guide-EN.md)
- 🇹🇭 Thai → [`Claude-Code-Guide-TH.md`](./Claude-Code-Guide-TH.md)

---

## 🚀 Quick Start

```bash
# Install Claude Code (requires Node.js 18+)
npm install -g @anthropic-ai/claude-code

# Enter your project
cd your-project

# Start using it
claude
```

> On first run you'll be asked to log in via browser, or you can use an API Key from the [Anthropic Console](https://console.anthropic.com).

---

## 🎯 Example Project (ProjectEx)

Want to see Claude Code work end-to-end — from your first `claude` command to `git commit`? The [`ProjectEx/`](./ProjectEx/) folder has a complete example:

| Inside ProjectEx | Details |
|---|---|
| 🛠️ **Todo CLI App** | Runnable code, zero dependencies — `index.js` + `lib/todo.js` + 5 tests (`node:test`) |
| ⚙️ **Claude Config Pack** | Sample `CLAUDE.md`, `.claude/settings.json` (permissions + PostToolUse hook), slash command `/test-all`, `reviewer` subagent |
| 📊 **Walkthrough Decks** | 12-slide deck in TH + EN ([`TH.pptx`](./ProjectEx/ProjectEx-Walkthrough-TH.pptx) · [`EN.pptx`](./ProjectEx/ProjectEx-Walkthrough-EN.pptx)) |
| 🖼️ **Screenshots** | 7 mockup images for the slides (regenerable via Python) |
| 🔧 **Build Scripts** | `_build/make_screenshots.py` + `make_pptx.py` to rebuild assets |

**Try it in 30 seconds:**

```bash
cd ProjectEx/todo-app
node index.js add "buy milk"
node index.js list
npm test
```

> 📥 Full details in [`ProjectEx/README.md`](./ProjectEx/README.md)

---

## 🚀 Advanced Showcase (ProjectEx2)

Want to see Claude Code with **every feature** in a mid-sized project? The [`ProjectEx2/`](./ProjectEx2/) folder is the **advanced showcase**:

| Inside ProjectEx2 | Details |
|---|---|
| 🌊 **TaskFlow App** | CLI + HTTP API (Node.js, zero-deps) — 25 tests, 6 modules |
| 🧠 **CLAUDE.md hierarchy** | root + nested (`src/CLAUDE.md`) showing multi-level memory |
| 🪝 **Hooks across the full lifecycle** | 7 events: SessionStart / UserPromptSubmit / Pre-Post ToolUse / Notification / Stop / SubagentStop |
| ⚙️ **6 slash commands** | `/test` `/lint` `/review` `/security-scan` `/release` `/docs` |
| 🤖 **4 subagents** | reviewer, tester, security, docs-writer (with system prompt + tool list) |
| 🎨 **Skill + Output Style + Status Line** | commit-formatter / senior-engineer / custom bash statusline |
| 🔌 **MCP + Plugin** | `mcp.json` for 4 servers + standalone `plugin-example/` |
| 🤖 **Headless + Cron** | `claude -p` in CI + scheduled summary script |
| 📚 **12 Walkthroughs** | atomic notes covering every topic (Obsidian-friendly) |

**Feature → file map:** [`ProjectEx2/FEATURE-MATRIX.md`](./ProjectEx2/FEATURE-MATRIX.md)

```bash
cd ProjectEx2/taskflow
node src/cli/index.js add "try ProjectEx2" --priority high
npm test                # 25/25 pass
claude                  # see hooks + statusline + output style in action
```

> 📥 Full details: [`ProjectEx2/README.md`](./ProjectEx2/README.md)

---

## 📚 Table of Contents

<details>
<summary><b>📖 Browse all 41 chapters</b> — Beginners · Basics · Config · Advanced · Real-world · Deep Dives · Tutorial · Cookbook</summary>

<br/>

### 🔰 Absolute Beginners

| # | Topic (EN) | หัวข้อ (TH) |
|---|--------|--------|
| 35 | [Glossary — Plain-Language Terms](./docs/en/35-glossary.md) | [อภิธานศัพท์ฉบับบ้าน ๆ](./docs/th/35-glossary.md) |
| 36 | [Zero to First Win](./docs/en/36-zero-to-first-win.md) | [เริ่มจากศูนย์ จับมือทำ](./docs/th/36-zero-to-first-win.md) |
| 37 | [Beginner FAQ — Stuck? Start Here](./docs/en/37-beginner-faq.md) | [FAQ มือใหม่](./docs/th/37-beginner-faq.md) |
| 38 | [Pocket Cheat Sheet](./docs/en/38-cheat-sheet.md) | [การ์ดสรุปฉบับพกพา](./docs/th/38-cheat-sheet.md) |

### Basics
| # | Topic (EN) | หัวข้อ (TH) |
|---|--------|--------|
| 1 | [Installation and Getting Started](./Claude-Code-Guide-EN.md#1-installation-and-getting-started) | [การติดตั้งและเริ่มต้นใช้งาน](./Claude-Code-Guide-TH.md#1-การติดตั้งและเริ่มต้นใช้งาน) |
| 2 | [CLI Commands and Flags](./Claude-Code-Guide-EN.md#2-cli-commands-and-flags) | [คำสั่ง CLI และ Flags](./Claude-Code-Guide-TH.md#2-คำสั่ง-cli-และ-flags) |
| 3 | [Slash Commands](./Claude-Code-Guide-EN.md#3-slash-commands) | [Slash Commands](./Claude-Code-Guide-TH.md#3-slash-commands-คำสั่งลัด) |
| 4 | [Keyboard Shortcuts](./Claude-Code-Guide-EN.md#4-keyboard-shortcuts) | [คีย์ลัด (Keyboard Shortcuts)](./Claude-Code-Guide-TH.md#4-คีย์ลัด-keyboard-shortcuts) |

### Configuration
| # | Topic (EN) | หัวข้อ (TH) |
|---|--------|--------|
| 5 | [Permission System](./Claude-Code-Guide-EN.md#5-permission-system) | [ระบบ Permission](./Claude-Code-Guide-TH.md#5-ระบบ-permission-สิทธิ์การเข้าถึง) |
| 6 | [Configuration](./Claude-Code-Guide-EN.md#6-configuration) | [Configuration](./Claude-Code-Guide-TH.md#6-การตั้งค่า-configuration) |
| 7 | [CLAUDE.md - Persistent Project Instructions](./Claude-Code-Guide-EN.md#7-claudemd---persistent-project-instructions) | [CLAUDE.md - คำสั่งถาวรของโปรเจกต์](./Claude-Code-Guide-TH.md#7-claudemd---คำสั่งถาวรสำหรับโปรเจกต์) |
| 8 | [Memory System](./Claude-Code-Guide-EN.md#8-memory-system) | [ระบบ Memory](./Claude-Code-Guide-TH.md#8-ระบบ-memory-ความจำ) |

### Advanced Features
| # | Topic (EN) | หัวข้อ (TH) |
|---|--------|--------|
| 9 | [MCP Servers](./Claude-Code-Guide-EN.md#9-mcp-servers-model-context-protocol) | [MCP Servers](./Claude-Code-Guide-TH.md#9-mcp-servers-model-context-protocol) |
| 10 | [Hooks (Event Handler System)](./Claude-Code-Guide-EN.md#10-hooks-event-handler-system) | [Hooks (Event Handler)](./Claude-Code-Guide-TH.md#10-hooks-ระบบ-event-handler) |
| 11 | [Skills (Custom Commands)](./Claude-Code-Guide-EN.md#11-skills-custom-commands) | [Skills (คำสั่งที่สร้างเอง)](./Claude-Code-Guide-TH.md#11-skills-คำสั่งที่สร้างเอง) |
| 12 | [Subagents](./Claude-Code-Guide-EN.md#12-subagents-specialized-helpers) | [Subagents](./Claude-Code-Guide-TH.md#12-subagents-ตัวช่วยเฉพาะทาง) |
| 13 | [Agent Teams](./Claude-Code-Guide-EN.md#13-agent-teams) | [Agent Teams](./Claude-Code-Guide-TH.md#13-agent-teams-ทีม-ai) |
| 14 | [Context Management](./Claude-Code-Guide-EN.md#14-context-management) | [การจัดการ Context](./Claude-Code-Guide-TH.md#14-การจัดการ-context) |

### Real-World Usage
| # | Topic (EN) | หัวข้อ (TH) |
|---|--------|--------|
| 15 | [Git Integration](./Claude-Code-Guide-EN.md#15-git-integration) | [Git Integration](./Claude-Code-Guide-TH.md#15-git-integration) |
| 16 | [Headless Mode](./Claude-Code-Guide-EN.md#16-headless-mode) | [Headless Mode](./Claude-Code-Guide-TH.md#16-headless-mode-โหมดอัตโนมัติ) |
| 17 | [IDE Integration](./Claude-Code-Guide-EN.md#17-ide-integration) | [IDE Integration](./Claude-Code-Guide-TH.md#17-ide-integration) |
| 18 | [Plugins](./Claude-Code-Guide-EN.md#18-plugins) | [Plugins](./Claude-Code-Guide-TH.md#18-plugins-ปลั๊กอิน) |
| 19 | [Session Management](./Claude-Code-Guide-EN.md#19-session-management) | [Session Management](./Claude-Code-Guide-TH.md#19-session-management) |
| 20 | [Scheduled Tasks](./Claude-Code-Guide-EN.md#20-scheduled-tasks) | [Scheduled Tasks](./Claude-Code-Guide-TH.md#20-scheduled-tasks-งานตั้งเวลา) |

### Reference
| # | Topic (EN) | หัวข้อ (TH) |
|---|--------|--------|
| 21 | [Other Special Features](./Claude-Code-Guide-EN.md#21-other-special-features) | [ฟีเจอร์พิเศษอื่น ๆ](./Claude-Code-Guide-TH.md#21-ฟีเจอร์พิเศษอื่น-ๆ) |
| 22 | [Directory Structure](./Claude-Code-Guide-EN.md#22-directory-structure) | [โครงสร้างไดเรกทอรี](./Claude-Code-Guide-TH.md#22-โครงสร้างไดเรกทอรี) |
| 23 | [Environment Variables](./Claude-Code-Guide-EN.md#23-environment-variables) | [Environment Variables](./Claude-Code-Guide-TH.md#23-environment-variables) |
| 24 | [Basic Troubleshooting](./Claude-Code-Guide-EN.md#24-basic-troubleshooting) | [การแก้ปัญหาเบื้องต้น](./Claude-Code-Guide-TH.md#24-การแก้ปัญหาเบื้องต้น) |
| 25 | [Tips and Best Practices](./Claude-Code-Guide-EN.md#25-tips-and-best-practices) | [เคล็ดลับและแนวทางปฏิบัติที่ดี](./Claude-Code-Guide-TH.md#25-เคล็ดลับและแนวทางปฏิบัติที่ดี) |
| 26 | [Real-World Workflow Simulations](./Claude-Code-Guide-EN.md#26-real-world-workflow-simulations) | [จำลอง Flow การทำงานจริง](./Claude-Code-Guide-TH.md#26-จำลอง-flow-การทำงานจริง) |

> ⚠️ **Note:** EN anchor links are best-effort approximations from the headings produced by the translator sub-agent — if any links break after GitHub renders, open an issue and they'll be fixed.

### 🔎 Deep Dives

| # | Topic (EN) | หัวข้อ (TH) |
|---|--------|--------|
| 39 | [Dynamic Workflows & ultracode](./docs/en/39-dynamic-workflows.md) | [Dynamic Workflows & ultracode](./docs/th/39-dynamic-workflows.md) |
| 40 | [Claude in Chrome (Browser Automation)](./docs/en/40-claude-in-chrome.md) | [Claude in Chrome (สั่งงานเบราว์เซอร์)](./docs/th/40-claude-in-chrome.md) |
| 41 | [Background Sessions & claude agents](./docs/en/41-background-agents.md) | [Background Sessions & claude agents](./docs/th/41-background-agents.md) |

### 🎓 Tutorial (Zero to Hero)

| # | Topic (EN) | หัวข้อ (TH) |
|---|--------|--------|
| 27 | [Day 1: Hello World (First 30 Minutes)](./docs/en/27-tutorial-day1-hello-world.md) | [Day 1: Hello World (30 นาทีแรก)](./docs/th/27-tutorial-day1-hello-world.md) |
| 28 | [Day 2: Build a Todo App in 1 Hour](./docs/en/28-tutorial-day2-first-project.md) | [Day 2: สร้าง Todo App ใน 1 ชั่วโมง](./docs/th/28-tutorial-day2-first-project.md) |
| 29 | [Day 3: Power User Tricks](./docs/en/29-tutorial-day3-power-user.md) | [Day 3: Power User Tricks](./docs/th/29-tutorial-day3-power-user.md) |

### 📖 Cookbook & Use Cases

| # | Topic (EN) | หัวข้อ (TH) |
|---|--------|--------|
| 30 | [Cookbook (40+ Recipes)](./docs/en/30-cookbook-recipes.md) | [Cookbook (40+ Recipes)](./docs/th/30-cookbook-recipes.md) |
| 33 | [Use Cases & Easy-to-Understand Comparisons](./docs/en/33-use-cases-analogies.md) | [Use Cases & เปรียบเทียบเข้าใจง่าย](./docs/th/33-use-cases-analogies.md) |
| 34 | [Claude Code vs Cursor vs Copilot vs Aider](./docs/en/34-comparison-tools.md) | [Claude Code vs Cursor vs Copilot vs Aider](./docs/th/34-comparison-tools.md) |

### 🛡️ Production Ready

| # | Topic (EN) | หัวข้อ (TH) |
|---|--------|--------|
| 31 | [Cost & Token Management](./docs/en/31-cost-management.md) | [จัดการ Cost & Token](./docs/th/31-cost-management.md) |
| 32 | [Security & Privacy Best Practices](./docs/en/32-security-best-practices.md) | [Security & Privacy Best Practices](./docs/th/32-security-best-practices.md) |

> 💡 Topics 27-34 are exclusive to the Atomic Notes (Obsidian-friendly) format — open via [`docs/en/README.md`](./docs/en/README.md) or [`docs/th/README.md`](./docs/th/README.md) for the full graph view.

---

</details>

## 💡 Who is this for?

- 🆕 **Beginners** who want to start using Claude Code but can't find good documentation
- 👨‍💻 **Developers** who want to understand Hooks, Skills, MCP to tailor it to their workflow
- 🤖 **AI Engineers** building Agent Teams or specialized Subagents
- 🏢 **Dev teams** who want to standardize their project conventions via CLAUDE.md

---

## 🔗 Related Links

- 📘 [Claude Code Official Docs](https://docs.claude.com/claude-code)
- 💬 [Anthropic Console](https://console.anthropic.com)
- 🐛 [Claude Code Issues (GitHub)](https://github.com/anthropics/claude-code/issues)
- 📝 [Changelog](./CHANGELOG.md)

---

## 🤝 Contribute

Found a mistake or want to add content? Open an Issue or send a Pull Request — contributions are welcome.

---

## 📄 License

The content in this manual is published for educational use. You are free to use and adapt it.
