---
title: "Configuration"
section: 6
lang: en
tags:
  - claude-code
  - configuration
  - settings
aliases:
  - "Configuration"
related:
  - "[[05-permissions]]"
  - "[[07-claude-md]]"
  - "[[23-environment-variables]]"
---

# Configuration

### Benefits and Use Cases

> **Why configure?**
>
> Configuration helps Claude Code **work the way you and your team work** without repeating yourself every session. Set it once, use it forever.

**Use Cases:**

| Scenario | Setting | Result |
|----------|---------|--------|
| **A team of 10 wants the same standard** | `.claude/settings.json` (committed with Git) | Everyone on the team uses the same permissions, hooks, and MCP — no per-user setup |
| **A solo dev who likes Vim mode** | `~/.claude/settings.json` | Personal settings that don't affect anyone else, applied to every project |
| **This project requires Node 20 specifically** | `.claude/settings.local.json` | Project-only settings, gitignored, never mixed with others |
| **An organization needs a locked policy** | Managed settings | IT sets it for everyone — no overrides allowed |
| **Want Claude to auto-run lint** | `hooks.PostEdit` | Every time Claude edits a file, lint runs automatically |
| **Want to connect to Slack/Notion** | `mcpServers` | Claude can reach Slack and Notion directly |
| **Want to use Opus on a critical project** | `model: "claude-opus-5"` | Lock the model per project |

### Settings Hierarchy (highest to lowest)

1. **Managed** — system level (deployed by IT), affects all users
2. **User** (`~/.claude/`) — personal, applies to all projects
3. **Project** (`.claude/`) — shared via Git with the team
4. **Local** (`.claude/settings.local.json`) — personal, project-specific (gitignored)

### Settings Files

| File | Scope |
|------|-------|
| `~/.claude/settings.json` | General personal settings |
| `.claude/settings.json` | Project settings (committed with the team) |
| `.claude/settings.local.json` | Personal project settings (gitignored) |

### Model Lineup

Set the `model` key to any of these (newest → cheapest):

- **Fable 5.2** (`claude-fable-5-2`) — the **new default Fable model** (since Claude Code **2.1.321**): **1M context**, **$8/$40 per Mtok** with **$0.20/Mtok cache reads** — the most capable model generally available. Best for the hardest reasoning, large-context, and agentic work.
- **Fable 5.1** (`claude-fable-5-1`) — the previous default Fable model (Claude Code 2.1.257–2.1.320); **1M context**, **$10/$50 per Mtok** with **$0.25/Mtok cache reads**. Saved Fable 5.1 picks move to `fable`; `/model claude-fable-5-1` switches back.
- **Fable 5** (`claude-fable-5`) — an earlier default **Mythos-class** Fable model; introduced in Claude Code **2.1.170**. Ships with a **1M-token context window by default**.
- **Opus 5.6** (`claude-opus-5-6`) — the **new default Opus model** on most plans and providers (since Claude Code **2.1.354**); **1M context**; **$4/$20 per Mtok**; effort starts at **medium**.
- **Opus 5.5** (`claude-opus-5-5`) — the previous default Opus model (Claude Code 2.1.280–2.1.353; still the default on Enterprise for now); **1M context**; **$4/$20 per Mtok** with **$0.20/Mtok cache reads**. Saved Opus 5.5 picks move to 5.6; `/model claude-opus-5-5` switches back.
- **Opus 5** (`claude-opus-5`) — the previous default Opus model (Claude Code 2.1.219–2.1.278); **1M context**; fast mode at **$10/$50 per Mtok**.
- **Opus 4.8** (`claude-opus-4-8`) — previous **Opus** flagship; top-tier coding and complex-bug analysis; defaults to **high effort** on demanding tasks.
- **Sonnet 5.6** (`claude-sonnet-5-6`) — the **new default Sonnet model** on most plans and providers (since Claude Code **2.1.354**); **1M context**; **$2/$10 per Mtok**; effort starts at **medium**.
- **Sonnet 5.5** (`claude-sonnet-5-5`) — the previous default Sonnet model (Claude Code 2.1.284–2.1.353); **1M context**; **$2/$10 per Mtok** with **$0.10/Mtok cache reads** (Claude Code's cost figures use this since 2.1.296; was $0.20).
- **Sonnet 5** (`claude-sonnet-5`) — the previous default Sonnet model (Claude Code 2.1.197–2.1.283); balanced and fast, with a **native 1M-token context window** ($2/$10 per Mtok — its standard list price since 2.1.243).
- **Haiku 5.5** (`claude-haiku-5-5`) — the **new default Haiku model** on the Anthropic API (since Claude Code 2.1.293); **1M context**; **$0.10/$0.50 per Mtok** ($0.50/$2.50 for prompts over 100K) — fastest, cheapest; for easy/boilerplate tasks.
- **Haiku 4.5** (`claude-haiku-4-5`) — the previous default Haiku model.
- Fast mode runs on **Opus 5 and Opus 4.8** (Opus 4.7 was removed from fast mode in 2.1.219). Fast mode for Opus 4.8 is deprecated as of October 30, 2026 and will be removed on November 30, 2026 — migrate to Opus 5.5. Since 2.1.354, Opus 5.6 also runs fast on Google Cloud's Agent Platform (Vertex) and Claude Models on Google Cloud (Anthropic managed).

### Example settings.json

```json
{
  "theme": "dark",
  "model": "claude-opus-5",
  "effort": "high",
  "autoMemoryEnabled": true,

  "permissions": {
    "defaultMode": "acceptEdits",
    "allow": [
      "Bash(npm run *)",
      "Bash(git *)",
      "Read",
      "Edit"
    ],
    "deny": [
      "Bash(rm -rf *)"
    ]
  },

  "mcpServers": {
    "puppeteer": {
      "command": "npx",
      "args": ["-y", "@anthropic-ai/puppeteer-mcp"]
    }
  },

  "env": {
    "NODE_ENV": "development"
  },

  "additionalDirectories": [
    "../shared-lib"
  ]
}
```

### Important Settings

| Key | Description |
|-----|-------------|
| `theme` | UI theme (light/dark) |
| `model` | Model to use |
| `effort` | Effort level |
| `autoMemoryEnabled` | Enable/disable Auto Memory |
| `permissions.defaultMode` | Default permission mode |
| `permissions.allow/ask/deny` | Tool permission rules |
| `mcpServers` | MCP server configuration |
| `hooks` | Hook configuration |
| `env` | Environment variables |
| `additionalDirectories` | Extra directories to access |
| `enabledPlugins` | Enabled plugins |
| `codeIntelligence` | Toggle Code Intelligence |
| `claudeMdExcludes` | Skip specific CLAUDE.md files |
| `fallbackModel` | Up to 3 fallback models tried in order when the primary is overloaded/unavailable |
| `availableModels` + `enforceAvailableModels` (managed) | Allowlist of selectable models; when enforced, even the Default falls back to the first allowed model and user/project settings can't widen it |
| `requiredMinimumVersion` / `requiredMaximumVersion` (managed) | Refuse to start outside an allowed Claude Code version range |
| `respondToBashCommands` | Whether `!` bash output is auto-answered (default true) |
| `language` | Pin the language used for generated session titles |
| `attribution.sessionUrl` | Omit the claude.ai session link from commits/PRs |
| `disableBundledSkills` | Hide bundled skills/workflows/built-in slash commands |
| `teammateMode: "iterm2"`, `footerLinksRegexes`, `wheelScrollAccelerationEnabled` | Terminal/UX options |
| `sandbox.credentials` | Block sandboxed commands from reading credential files / secret env vars |
| `sandbox.allowAppleEvents` | Opt-in to let sandboxed commands send Apple Events (macOS) |

### `/config` and `/model` Persistence

`/config` changes now persist to `~/.claude/settings.json` and participate in the project/local/policy override precedence. `/model` changes apply to the **current session only** (press `d` to set the default); the selection is remembered as the default for new sessions. The `/effort` slider is labelled **Faster / Smarter**.

### New in v2.1.198

- **Organization default models** — admins set an org-wide default in the console; it shows as "Org default" (or "Role default") in `/model` until you pick a model yourself.
- **Streaming idle watchdog on by default** — a response stream that produces no events for 5 minutes is aborted and retried automatically; set `CLAUDE_ENABLE_STREAM_WATCHDOG=0` to disable.

### New in v2.1.208

- `axScreenReader` — opt into screen reader mode (plain-text rendering); same as `claude --ax-screen-reader` or `CLAUDE_AX_SCREEN_READER=1`.
- `vimInsertModeRemaps` — map two-key insert-mode sequences (e.g. `jj`) to Escape in vim mode.

### New in v2.1.216

- `sandbox.filesystem.disabled` — skip filesystem isolation for sandboxed commands while keeping network egress control.

### New in v2.1.217

- `emojiCompletionEnabled` — emoji shortcode autocomplete in the prompt input: type `:heart:` to insert ❤️, or a partial like `:hea` for suggestions; set to `false` to disable.

### New in v2.1.218

- **Server-managed settings prompt less** — benign feature and cost toggles pushed by your organization no longer trigger the settings-approval prompt.

### New in v2.1.219

- **Claude Opus 5** (`claude-opus-5`) — the new **default Opus model**: 1M context, and fast mode at $10/$50 per Mtok. Fast mode now runs on Opus 5 and Opus 4.8 (Opus 4.7 was removed from fast mode).
- `sandbox.network.strictAllowlist` — deny non-allowlisted hosts for sandboxed commands outright instead of prompting.
- `workflowSizeGuideline` — set the advisory Dynamic-workflow size guideline from any settings file; the `/config` row is hidden while a settings file sets it.

### New in v2.1.221

- **`sandbox.credentials` gained `mode: "mask"`** (Linux and WSL) — instead of denying the read outright, a sandboxed command reads a **sentinel copy** of the credential file, and the sandbox proxy substitutes the real value on egress. Mask the whole file, or only the spans captured by an `extract` regex. On macOS, file masking falls back to `deny`.

### New in v2.1.222

- **Remote Control auto-start is user-scope only** — repo-local settings (`.claude/settings.json` and `.claude/settings.local.json`) can no longer turn Remote Control auto-start **on**; they can still turn it **off**. Enable it at user scope via `/config`.

### New in v2.1.223

- **Owner wildcards for marketplace policy** — the `strictKnownMarketplaces` and `blockedMarketplaces` managed settings accept `"owner/*"` entries, so one line allows or blocks every marketplace repo under a GitHub org.
- **`modelOverrides` ignores unknown keys** — keys that aren't Anthropic model IDs are no longer treated as the session's canonical model ID; they're ignored, as documented.
- **Admin `env` merges per key** — server-delivered managed settings no longer disable the `env` block of a machine-local `managed-settings.json` or MDM profile; the two merge key by key.

### New in v2.1.224

- **More sandbox credential-masking options** — `extract` plus `onExtractNoMatch` for structured env values, `decode: "jwt"` with `maskClaims` for JWT-aware masking, and `awsPairs` / `sigv4` for AWS SigV4 re-signing. All of these need `network.tlsTerminate`, and they are honored only from user settings, managed settings, or `--settings`.
- **`crossSessionInbound` and `dialogExpiry`** — cross-session messages sent **to** a session running with bypassed permissions are held for your approval; messages going **to other** sessions auto-deliver.
- **Managed-settings approval stops re-prompting** — the approval prompt no longer re-appears after re-login or an organization switch when the organization's settings are unchanged.

### New in v2.1.232

- **`/config` rows for "Dialog expiry" and "Messages from your other sessions"** — the `dialogExpiry` and `crossSessionInbound` settings are editable from `/config`; cross-session inbound can be set to accept, hold, or refuse.
- **`additionalMarketplaces` and `allowedMarketplaces`** — friendlier aliases accepted for `extraKnownMarketplaces` and `strictKnownMarketplaces`.
- **`blockedMarketplaces` url entries also block git clones** — an enterprise-policy url entry for a bare repo URL keeps blocking that URL when the CLI classifies it as a git clone.
- **The managed-settings approval dialog is clearer** — it shows endpoint URLs, words telemetry-only changes more plainly, skips routine OpenTelemetry options, and now requires approval for server-managed sandbox binary overrides (`sandbox.bwrapPath`, `sandbox.socatPath`, `sandbox.ripgrep`).

### New in v2.1.233

- **`modelOverrides` silences the unrecognized-model diagnostic** — print mode writes a `[claude-code:unrecognized_model]` line to stderr when a request goes out for a model ID Claude Code doesn't recognize; mapping that ID in `modelOverrides` stops the message.

### New in v2.1.234

- **"Continue automatically at usage limit"** — Claude Code now continues your session automatically when a claude.ai usage limit resets; turn it off with this `/config` row.
- **"Default teammate model" removed from `/config`** — agent-team teammates now use the leader's model unless the spawn names one. See [[13-agent-teams]].
- **GitLab merge request badge** — repos with a GitLab remote and an authenticated `glab` CLI show `MR !N` in the footer and statusline, with draft / pending / green states.

### New in v2.1.235

- **`spellcheck` setting** — an optional setting that underlines misspelled words in the prompt input as you type, using the `aspell`, `hunspell` or `ispell` you already have installed.

### New in v2.1.237

- **Built-in "Concise" output style** — a stock output style where Claude leads with results and skips preamble and narration, while doing the work just as thoroughly. Pick it under **Output style** in `/config`.

### New in v2.1.238

- **`keybindingFlavor` setting** — set it to `"readline"` to make `Ctrl+W` in the prompt delete back to the previous whitespace, as in Bash. The default, `"classic"`, is unchanged. See [[04-keyboard-shortcuts]].

### New in v2.1.243

- **`modelPicker` setting** — curate the `/model` picker with an ordered, labeled list of models (any id spelling, including Vertex/Bedrock ids), appended to or replacing the built-in lineup.
- **`promptCacheTtl` / `subagentPromptCacheTtl` settings** — let API-key and cloud-provider users keep a 1-hour prompt cache on the main conversation while subagents stay at 5 minutes.
- **`modelPricing` managed setting** — an organization's contracted per-model rates and discount multiplier are used for `/cost`, the status line, and telemetry cost figures instead of list price. See [[31-cost-management]].
- **Sonnet 5's $2/$10 per Mtok is now its standard list price** — the `/model` picker and the bundled `claude-api` skill no longer present it as a limited-time promo.

### New in v2.1.247

- **`feedbackDrafts` setting** — turn off Claude drafting feedback reports (via the `SendFeedback` tool) for you to review and send from `/feedback`. See [[03-slash-commands]].
- **`spinnerTipsOverride` gains richer entries** — `{id, text, cooldownSessions, priority}` entries, a `tipsFile` path, and a `label`, so organizations can rotate their own tips alongside the built-in ones.

### New in v2.1.248

- **`desktopSessionCleanupPeriodDays` setting** — transcript cleanup keeps desktop-written sessions while they are in the Claude Desktop app (unless org policy manages retention); this setting caps how long that exemption lasts.

### New in v2.1.251

- **Project `env` can no longer relocate config or temp dirs** — `CLAUDE_CONFIG_DIR`, `CLAUDE_CODE_TMPDIR`, and `TMPDIR`/`TMP`/`TEMP` set in a project-level `.claude/settings.json` `env` block are now ignored; set them in your shell, user, or managed settings instead.
- **Seat-based Enterprise defaults to Opus 5** — the default model for seat-based Enterprise subscriptions is now Opus 5, matching other premium plans.

### New in v2.1.257

- **Claude Fable 5.1** (`claude-fable-5-1`) — the new **default Fable model**: 1M context, **$10/$50 per Mtok** with **$0.25/Mtok cache reads**. Claude apps gateway sessions keep resolving the `fable`/`best` aliases to Fable 5 until gateways support 5.1 — pick Fable 5.1 in `/model` there.
- **`timeFormat` + `timeZone` settings** — 12-hour, 24-hour, 24-hour UTC, or a strftime pattern for the turn-end clock and transcript-view timestamps.

### New in v2.1.260

- **Managed CLAUDE.md skips the security approval dialog** — server-managed settings that provide a managed CLAUDE.md (`claudeMd`) apply without the dialog; hooks, shell-command, sandbox, and unsafe `env` settings still require approval.

### New in v2.1.261

- **`bashOutputMaxChars` + `taskOutputMaxChars` settings** — raise how much command and background-task output Claude receives inline before it is saved to a file, up to 128K characters.
- **`keybindingFlavor` no longer has any effect** — the prompt's word-editing keys now always match Bash. See [[04-keyboard-shortcuts]].

### New in v2.1.265

- **Tool results saved to disk are capped at 1 GB** — anything larger is truncated, and the in-conversation preview says when a saved file was truncated (`bashOutputMaxChars`/`taskOutputMaxChars` still govern the inline limit).
- **`forceLoginGatewayUrl` makes a machine a Claude apps gateway session from startup** — same as `forceLoginMethod: "gateway"`; a leftover claude.ai login or API key on the machine is not used.

### New in v2.1.267

- **`maxEffortLevel` setting** — caps the effort level on every provider, including Bedrock, Vertex and Foundry. Set it at the top level or per model under `modelSettings`; users can still pick a lower level.

### New in v2.1.268

- **`gatewayInternalNetworks` managed setting** — lets administrators allow `/login` to a Claude apps gateway on the organization's own public IPv4 block.
- **Gateway `pricing:` reaches signed-in clients** — with `pricing:` set in `gateway.yaml`, Claude Code clients receive the same rates through managed settings, so `/cost` and telemetry match the spend meter.
- **Gateways warn about open access control** — a startup warning appears when `access_control.allow_cidrs` is empty, plus a one-time warning the first time a request arrives from a public address.

### New in v2.1.269

- **`bashEditDiffEnabled` setting** — when the Bash tool handles a file edit, the tool result carries a diff of the files that command changed.

### New in v2.1.271

- **`multiplier` in `modelPricing` and the gateway `pricing` block** — the managed `modelPricing` setting and the Claude apps gateway `pricing` block accept a multiplier above 1, up to 10, for marked-up internal chargeback rates.

### New in v2.1.275

- **`syncClaudeAiSkills` / `syncClaudeAiPlugins`** — a terminal session signed in with a Claude account now syncs the skills and plugins enabled on that claude.ai account. Set either setting to `false` to opt out. See [[11-skills]] and [[18-plugins]].
- **A failing `otelHeadersHelper` warns at startup** — when the configured helper fails, the session says so on launch instead of silently exporting no telemetry. See [[23-environment-variables]].

### New in v2.1.277

- **`headers:` on a Claude apps gateway upstream** — an optional map of static headers sent with every request to that upstream, for a proxy you run in front of a provider.
- **"Project instructions" in `/config`** — picks the file a project's instructions come from. A project with no CLAUDE.md now reads `AGENTS.md` instead. Not available on Bedrock, Vertex or Foundry yet. See [[07-claude-md]].

### New in v2.1.280

- **Claude Opus 5.5** (`claude-opus-5-5`) — the new **default Opus model**: 1M context, **$4/$20 per Mtok** with **$0.20/Mtok cache reads**.
- **Pro and Team Standard default to Opus** — the default model on those plans changed from Sonnet to Opus, matching Max, Team Premium and Enterprise.
- **A saved effort level no longer follows new models** — an effort level saved before `/effort` became per-model no longer applies to newly released models such as Opus 5.5; they start at their own default until you pick a level. See [[03-slash-commands]].
- **Opus 4.7, Opus 4.8 and Fable 5 stop overriding your effort setting** — they no longer hold their launch-default effort over `/effort` in `-p` or the Agent SDK, over a project, managed or `--settings` `effortLevel`, or over a per-model level.

### New in v2.1.281

- **`"attribution": false`** in `settings.json` hides all commit and PR attribution. Older CLI versions skip a settings file that holds it, so keep the object form in files shared across versions.
- **Claude apps gateway additions** — `desktop` policy blocks accept newer Claude Desktop keys such as `blockReadsOutsideWorkingDirectories` and `disableBypassPermissionsMode`; Bedrock upstreams take `assume_role` (call Bedrock as an IAM role assumed through STS, in another AWS account if needed, optionally one session per developer) and `guardrail: {id, version}` (apply an Amazon Bedrock guardrail to every request — set it on all Bedrock upstreams or none); `telemetry.resource_attributes` puts fixed labels on the telemetry of Claude Desktop and `/login` sessions.

### New in v2.1.282

- **`maxProseWidth`** caps the width of Claude's prose in wide terminals; tables and code blocks keep the full width.
- **Project and local settings ignore telemetry-enabling OpenTelemetry variables** — variables that turn on export, set its endpoint or capture content (such as `CLAUDE_CODE_ENABLE_TELEMETRY` and `OTEL_LOG_*`) are ignored there. A startup notice, plus entries in `/status` and `claude doctor`, list telemetry variables in a project's settings files that were ignored or that turned telemetry off.
- **`allowClaudeInChromeWithManagedMcp`** (managed) lets `claude --chrome` run alongside an exclusive `managed-mcp.json`. See [[40-claude-in-chrome]].
- **Windows/WSL managed policy fails closed** — an admin policy (HKLM, `managed-settings.json`) that is present but invalid or unreadable now keeps user-writable HKCU and WSL `/etc/claude-code` from applying.
- **Claude apps gateway: `store.readiness_grace_seconds`** keeps `/readyz` ready through a short Postgres outage such as a database failover.

### New in v2.1.283

- **`availableModelsMatch`** (managed) — with `"exact"`, an `availableModels` entry allows only the model version it names, so new releases stay blocked until listed.
- **`deniedModels`** (managed) — blocks specific models, even when `availableModels` allows them.
- **Claude apps gateway additions** — an opt-in `load_test_mode` block builds and signs requests but doesn't send them upstream, returning a canned reply so a deployment can be load tested; a `mantle` upstream provider targets Amazon Bedrock's Mantle endpoint.
- **Default permission mode on third-party providers / telemetry off** — interactive sessions start in auto mode when no permission mode is configured; set `permissions.defaultMode` to override. See [[05-permissions]].

### New in v2.1.284

- **Claude Sonnet 5.5** (`claude-sonnet-5-5`) — the new **default Sonnet model** on the Anthropic API: 1M context, **$2/$10 per Mtok** with **$0.20/Mtok cache reads**.
- **Status line `rate_limits.spend_limit` gains `used_usd`, `limit_usd` and `period`** — and `/usage` plus the status line show the Claude apps gateway spend limit in dollars (for example "$271.40 / $500.00 spent this month") when the gateway runs this version or later.
- **Claude apps gateway additions** — startup warnings when a managed policy's `availableModels` is empty, or leaves out the model Claude Code starts on without setting `model` or `enforceAvailableModels`; `auth: { google: {} }` on `telemetry.forward_to` destinations exports telemetry straight to Google Cloud's OTLP endpoint using the gateway's Google Cloud credentials; certificate client authentication (`private_key_jwt`) between the gateway and its identity provider.
- **Safety model switches ignore a pinned Opus** — in sessions that pin an Opus model with `ANTHROPIC_DEFAULT_OPUS_MODEL` or `modelOverrides`, on the Anthropic API the API now picks the model to switch to for each kind of flag, not the pinned model.
- **Default permission mode is auto everywhere** — interactive terminal and VS Code sessions start in auto mode when no permission mode is configured, on every plan and provider; set `permissions.defaultMode` to override. See [[05-permissions]].

### New in v2.1.285

- **`allowedProviders`** (managed) — limits which API providers a machine may use: the Anthropic API, a custom endpoint, Bedrock, Mantle, Vertex AI, Foundry, Claude Platform on AWS, or a Cloud gateway.
- **Bedrock and Vertex AI fall back within the tier** — when an admin removes access to the default model, sessions switch to an older available model of the same tier instead of failing; session titles and summaries fall back with it.
- **`CLAUDE_CODE_DISABLE_WEB_FETCH`** and **`CLAUDE_CODE_NONSTREAMING_TIMEOUT_RETRIES`** — new environment variables. See [[23-environment-variables]].

### New in v2.1.286

- **One retry budget per model call** — one limit now covers a whole model call, so with the default retry settings a failing call sends at most 14 requests.
- **A refused model falls back once** — when the Anthropic API refuses the model your default or a model alias resolves to, Claude Code retries once on the previous model of the same tier instead of failing every turn.
- **Fallback notices mention the context window** — the model fallback notice and the autocompact-thrashing error say when a fallback dropped the context window from 1M to 200K tokens.

### New in v2.1.287

- **1M context by default on Bedrock, Vertex, Foundry and the Claude apps gateway** — Opus 4.7+ and Fable now use a 1M context window there by default, with no `[1m]` suffix; `CLAUDE_CODE_DISABLE_1M_CONTEXT=1` keeps 200K. See [[23-environment-variables]].
- **Automatic model switches keep your effort level** — after a flagged message, an automatic model switch keeps your current effort level instead of the new model's default.
- **OpenTelemetry `user_prompt` gains `prompt_text`** — a copy of `prompt` for backends that nest dotted keys; drop or mask it wherever you drop or mask `prompt`.

### New in v2.1.290

- **Managed settings warnings** — Claude Code warns when a managed settings file is a link to a file outside the managed settings folder, and `/status` and doctor warn when managed settings ignore user-configured sandbox `allowRead` paths or allowed domains.
- **WebSearch budget refills over time** — the interactive session's WebSearch budget now refills at 100 calls/hour instead of ending after 200 calls; `CLAUDE_CODE_WEB_SEARCH_REFILLS_PER_HOUR` sets the rate (`0` turns refilling off).
- **`CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` also skips the startup connection warm-up.** See [[23-environment-variables]].

### New in v2.1.293

- **Claude Haiku 5.5** (`claude-haiku-5-5`) — the new **default Haiku model** on the Anthropic API: 1M context, **$0.10/$0.50 per Mtok** ($0.50/$2.50 for prompts over 100K).
- **Faster startup for Team and Enterprise** — policy and managed settings are fetched earlier, and a stalled request is retried after 3 seconds.
- **OpenTelemetry `claude_code.at_mention` is capped** — at most 100 agent and 100 MCP-resource events each time a prompt is read.

### New in v2.1.295

- **Gateway login from your own user settings** — `forceLoginMethod: "gateway"` and `forceLoginGatewayUrl` now work in user settings on machines with no managed settings, so `/login` opens on that Claude apps gateway.
- **Program Status Protocol (OSC 7501)** — terminals that implement it can show whether Claude Code is working, waiting on you, or done.

### New in v2.1.296

- **`code` key in the Claude apps gateway's `managed.policies[]`** — takes the same settings as `cli` and also applies them in Claude Desktop's Code tab; beside `desktop`, it turns on Claude Desktop's gateway mode.
- **Sonnet 5.5 cache reads now priced at $0.10/Mtok** (was $0.20) in `/cost`, the status line, `--max-budget-usd` and the SDK's cost figures.

### New in v2.1.299

- **Idle compaction** — in the terminal, a 200K+ token conversation left idle for about 54 minutes is compacted before its one-hour prompt cache expires, so your next message doesn't reprocess it all. `"idleCompaction": false` in settings.json turns it off; `CLAUDE_CODE_IDLE_COMPACT_MIN_TOKENS` changes the 200K minimum (both need v2.1.290 or later).
- **`CLAUDE_CODE_DISABLE_FILE_MENTIONS`** — Claude gets the paths of `@` file mentions to read with its file tools, not the files' contents.
- **Attribution block behind a Claude apps gateway** — set `CLAUDE_CODE_ATTRIBUTION_HEADER=0` (in the `env` of the gateway's `code` policy for Claude Desktop's Code tab) to remove it. See [[23-environment-variables]].

### New in v2.1.300

- **Large API requests are gzip-compressed even with telemetry disabled** — applies to requests to api.anthropic.com; `CLAUDE_CODE_GZIP_REQUEST_BODIES=0` turns it off. See [[23-environment-variables]].
- **`CLAUDE_CODE_PROVIDER_MANAGED_BY_HOST` sessions ignore network variables in settings** — CA-bundle, tool-proxy, git TLS and git config variables such as `SSL_CERT_FILE` set in settings are ignored; under Claude Desktop, only those in project settings.

### New in v2.1.301

- **Switching to a model with a smaller context window** — a conversation too long for the new model is now summarized by the previous model first, and Claude Code asks before spending usage credits on that summary.
- **`fable` / `best` alias falls back** — on the Anthropic API, when the newest Fable model is not available to your organization, Claude Code retries once on the previous Fable model instead of erroring.

### New in v2.1.302

- **`Idle compaction` row in `/config`** — turn idle compaction off or back on from `/config`; the notices shown after an idle compaction now say how to turn it off.

### New in v2.1.305

- **`sandbox.allowNestedUserNamespaces`** — lets sandboxed commands on Linux create user namespaces (Chromium, rootless podman); be aware this lets them get around the sandbox's file protections. See [[05-permissions]].

### New in v2.1.307

- **`axScreenReader` / `CLAUDE_AX_SCREEN_READER` only from trusted settings** — the setting, and `CLAUDE_AX_SCREEN_READER` in a settings `env` block, now apply only from user, managed or `--settings` settings (since 2.1.305). See [[23-environment-variables]].
- **OpenTelemetry `claude_code.safety_event`** — a new event for each tool call that a permission rule, auto mode, a safety check, a hook or the sandbox stopped, prompted or sent back. See [[05-permissions]].

### New in v2.1.312

- **`claude_code.safety_event` no longer sent** — Claude Code stopped sending the `claude_code.safety_event` OpenTelemetry event.
- **OpenTelemetry `mcp_server.name` reports the real name** for fixed-URL remote MCP servers declared by plugins from the official Anthropic marketplace, instead of `custom`. See [[09-mcp-servers]].
- **Unrecognized model names on Bedrock, Vertex, Foundry and Mantle** — names Claude Code doesn't recognize (custom deployment names, inference profile ARNs) now use the shorter system prompt even when they front Sonnet or Haiku; set `CLAUDE_CODE_SIMPLE_SYSTEM_PROMPT=0` to keep the full prompt. Automatic model switches after a flagged message now cover these names too; `CLAUDE_CODE_DISABLE_REFUSAL_FALLBACK=1` turns them off. See [[23-environment-variables]].
- **"5-hour limit"** — usage limit messages now call the 5-hour window the "5-hour limit" instead of the "session limit".

### New in v2.1.314

- **Claude apps gateway upstream additions** — an optional `groups` list sends only developers in the listed IdP groups to that upstream (on failover too); Bedrock upstreams accept `guardrail_trace` to log which Amazon Bedrock guardrail filter fired on a request, without the matched text.
- **Idle compaction reaches VS Code and Claude Desktop's Code tab** — a 200K+ token conversation left idle is summarized, and the summary is used on your next message if the prompt cache has expired. It now also runs for subscribers with telemetry turned off, and on Bedrock, Vertex, Foundry and LLM gateways once the one-hour prompt cache is on.

### New in v2.1.316

- **Fast mode for Opus 4.8 is deprecated** (as of October 30, 2026) and will be removed on November 30, 2026 — after that, fast mode requests on Opus 4.8 return an error instead of falling back to standard Opus 4.8. Migrate to Opus 5.5 to keep the speedup.
- **Claude apps gateway additions** — pooled group budgets (one monthly budget a group's members share, on top of each member's own limit, set with `pooled_budget` on the spend limits admin API); `managed.policy_mode: layered` applies every policy that matches a developer, each merged over the ones listed below it, not only the first; `guardrail.input_tagging` on Bedrock upstreams wraps prompts in the input tags an Amazon Bedrock guardrail's prompt attacks filter needs (`all_messages_and_system` also tags the system prompt).
- **Server-managed settings for Team and Enterprise logins** — settings fetched from Anthropic's API now apply without an approval prompt, and a stored copy that doesn't verify is refused.
- **New env vars** — `CLAUDE_CODE_DISABLE_ULTRATHINK`, `CLAUDE_CODE_SUBAGENT_EFFORT` and `CLAUDE_CODE_DISABLE_LOOPED_CROSS_CERT_DROP`. See [[23-environment-variables]].

### New in v2.1.317

- **New OTel attributes** — `anthropic.plan`, `anthropic.seat_type`, `anthropic.provider` and `anthropic.custom_base_url` are added to OTel metrics, events and spans.
- **Subagent effort on a different model** — subagents and teammates on a different model from the main conversation use that model's saved effort level or its default, instead of the session's effort level.
- **Read no longer returns an "unchanged" stub** — reading an unchanged file again returns its content.
- **Claude apps gateway cost report** — `GET /v1/organizations/analytics/cost` on the admin API reads past spend over a date range in total, per developer, per day or per IdP group; gateways with `admin:` set keep a daily record of each developer's IdP groups for `admin.identity_retention_days`.
- **New env var** — `CLAUDE_CODE_DISABLE_NESTED_SESSION_ID`. See [[23-environment-variables]].

### New in v2.1.321

- **Claude Fable 5.2** (`claude-fable-5-2`) — the new **default Fable model**: 1M context, **$8/$40 per Mtok** with **$0.20/Mtok cache reads**.
- **Saved Fable 5.1 picks move to `fable`** — at once on Pro and Max plans, and on Team and Enterprise plans once your organization allows it; use `/model claude-fable-5-1` to switch back.
- **Fast mode labels name your model** — `/fast`, `/config` and `/model` now name your current model when it supports fast mode.
- **Managed `extraKnownMarketplaces` is stricter** — a declared marketplace name can't be added from another source, an entry from elsewhere is hidden, and plugins the declared marketplace lists are reinstalled from it. When a declared name takes over from an undeclared source, saved data is set aside for `cleanupPeriodDays`, and options and secrets until `claude plugin restore-set-aside`. See [[18-plugins]].

### New in v2.1.322

- **Fast mode on Vertex** — fast mode now works on Vertex AI in the `global`, `us` and `eu` regions; if Vertex refuses it, Claude Code falls back to standard speed. See [[21-special-features]].

### New in v2.1.323

- **Code Mode (experimental)** — an opt-in in which Claude writes JavaScript to call its tools; see https://code.claude.com/docs/en/code-mode to turn it on, or to turn it off for an organization.
- **Unknown model IDs assume a 1M context window** (was 200K) — use `/autocompact` to compact earlier, or `CLAUDE_CODE_DISABLE_1M_CONTEXT=1` to keep 200K. Sessions on other vendors' models with a smaller window can fail every turn once full until `/clear`, so set it before they fill. See [[23-environment-variables]].
- **`ALL_PROXY` no longer covers organization settings and policy requests** — set `HTTPS_PROXY` if your network needs a proxy for them.
- **Invalid `--settings` with a `sandbox` key stops start-up** — when the file isn't valid JSON and has a `sandbox` key, even one that turns the sandbox off.

### New in v2.1.325

- **`CLAUDE_CODE_MAX_CONTEXT_TOKENS` also covers unrecognized `claude-` model IDs** — it now sets the context window of unrecognized model IDs that start with `claude-`, such as a gateway's `claude-sonnet-latest`.
- **Mod model calls count toward cost** — `/cost`, `$.session.usage()`, `--max-budget-usd` and the cost and token metrics now count a mod's `$.model.complete` and `$.model.classify` calls.
- **`settings.local.json` allow rules need trust in mounted folders** — `-p` and SDK runs in a worktree or submodule mounted into a container apply `.claude/settings.local.json` allow rules only once the folder is trusted.
- **Cloud sessions start despite `sandbox.failIfUnavailable`** — Claude Code on the web, cloud scheduled tasks and Cowork cloud sessions; the hosted container has no command sandbox.
- **`promptSuggestionEnabled` in VS Code** — prompt suggestions now appear in the VS Code extension too (Tab accepts the suggested next prompt); `promptSuggestionEnabled: false` in settings.json turns them off.

### New in v2.1.326

- **`/status` says when features are off** — a row says when your provider or an environment variable such as `DISABLE_TELEMETRY` turns features off; commands that are off for those reasons now say why instead of "Unknown command".
- **Broken JSON errors give the line and column** — for a settings file or `.mcp.json`.
- **Plan-mode auto-compaction uses the answering model** — such as Opus with `opusplan`, so it can cost more.
- **`OTEL_RESOURCE_INCLUDE_HOST`** — includes `host.name` and `host.id` in OpenTelemetry resource attributes (off by default). See [[23-environment-variables]].
- **Self-hosted runners under `--trust-workspace false`** ignore more repository settings; set such values in user or managed settings.

### New in v2.1.327

- **`attributionProject`** — names a session's billing group, for Claude apps gateways that set `admin.billing_group_tag`.
- **Gateway hint headers add `x-claude-code-managed-settings-checksum`** — sent where managed settings set `CLAUDE_CODE_GATEWAY_HINT_HEADERS=1`.
- **Faster first Bash command** — shell start-up files may now run before the first command is approved, even if it's refused; `CLAUDE_CODE_DISABLE_SHELL_HEAD_START=1` turns this off. See [[23-environment-variables]].
- **Anthropic-hosted cloud sessions** ignore more of a repository's flag and plugin delivery settings; there `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` acts at most as `DISABLE_TELEMETRY`.

### New in v2.1.329

- **Code Mode works with OpenTelemetry events and metrics enabled** — each tool call the code makes sends its events; tracing still keeps Code Mode off.

### New in v2.1.330

- **Unrecognized model names containing "sonnet" or "haiku" use the shorter system prompt**, like other unrecognized names; `CLAUDE_CODE_SIMPLE_SYSTEM_PROMPT=0` gives every model the full one. See [[23-environment-variables]].

### New in v2.1.331

- **Code Mode in terminal sessions on more providers** — Amazon Bedrock, Google Cloud's Agent Platform, Microsoft Foundry and Claude Platform on AWS.
- **`gen_ai.*` attributes on `claude_code.llm_request` trace spans** — `gen_ai.usage.*`, `gen_ai.response.model` and `gen_ai.operation.name`; `gen_ai.usage.input_tokens` includes prompt cache tokens. See [[23-environment-variables]].

### New in v2.1.332

- **Cloud model aliases moved up** — `sonnet` on Google Cloud's Agent Platform and Microsoft Foundry now means Sonnet 5.5, and Foundry's `opus` means Opus 5.5; `sonnet` on Amazon Bedrock stays at Sonnet 4.5. `sonnet` and background requests on Agent Platform read `VERTEX_REGION_CLAUDE_5_5_SONNET`. See [[23-environment-variables]].
- **Microsoft Foundry's default model is Sonnet 5.5** — deploy `claude-sonnet-5-5`, or set `ANTHROPIC_DEFAULT_SONNET_MODEL` to a model you have deployed. Claude Sonnet 4, Opus 4 and Opus 4.1 now count as retired on Foundry: step-downs stop above them and a pin to one warns.
- **`--model default` / a Default pick steps down** to an older model when that model isn't available, instead of stopping with an error; in auto mode, only to a model auto mode accepts.
- **OpenTelemetry** — new `assistant_response` event for text Claude sends through SendUserMessage or Cowork's message tool, when response logging is on; `tool_input` for that text shows only its length unless `OTEL_LOG_ASSISTANT_RESPONSES=1`; desktop Code tab sessions default `service.name` to `claude-code-desktop` (update filters keyed on `claude-code`, or set `OTEL_SERVICE_NAME` to keep the old name).
- **`awsCredentialExport` times out after 10 minutes** instead of waiting forever.

### New in v2.1.333

- **OpenTelemetry** — any mod can send its own records to your collector as `claude_code.plugin_event`; Code Mode is now available in sessions with OpenTelemetry tracing on, and each tool call its code makes gets its own spans. See [[18-plugins]].
- **Compaction no longer re-attaches files** — uploaded files, downloads and saved tool results are not re-attached after compaction; Claude reads them again when it needs them.

### New in v2.1.334

- **New `modelPricing` keys** — `cacheWrite5m`, `cacheWrite1h` and, for Haiku 5.5, `longPrompt`; the gateway `pricing.overrides` block takes `cache_write_5m`, `cache_write_1h` and `long_prompt`. Old keys still work. See [[31-cost-management]].

### New in v2.1.335

- **`disableWindowsBashCommandSplit` managed setting (Windows)** — on Pro and Max, `true` keeps Bash commands in one argument for tools matching command lines; long ones may fail (v2.1.319 or later).
- **Managed settings approval dialog** — no longer shows when an organization only enables a plugin.

### New in v2.1.336

- **`allowedAdminConsoleOrgUUIDs` managed setting** — applies an Enterprise Admin Console organization's settings after sign-in and, unlike `forceLoginOrgUUID`, still allows API keys and tokens.
- **Enterprise Admin Console settings add hooks and a status line** — including hooks already saved in the console; Amazon Bedrock, Mantle, Google Cloud's Agent Platform and Microsoft Foundry connections there accept a base URL.
- **Windows Bash fixes on more plans** — 2.1.335's long-command, path-hint and working-folder Bash fixes now also apply on Team, Enterprise and API keys; `disableWindowsBashCommandSplit` turns off the command split.
- **Status line `used_percentage` / `remaining_percentage`** — now count against the auto-compact window, like `/context`; for the full window, use `total_input_tokens / context_window_size`.

### New in v2.1.339

- **Haiku 5.5 in `/model` on Bedrock, Vertex and Foundry.**
- **Remote Control asks in the terminal before it turns on by default** — admins can still turn it on with `remoteControlAtStartup` in MDM or `managed-settings.json`; to get Remote Control back where it is now off, remove `disableRemoteControl: true` from your settings files.

### New in v2.1.340

- **`lockedEffortLevel` managed setting** — lets admins lock the effort level for their organization.
- **Google sign-in in `/login` for Vertex AI** — for organizations managed in the Enterprise Admin Console; used instead of your own gcloud credentials.

### New in v2.1.341

- **`customHeadersHelper` setting** — a command that adds HTTP headers to model requests, for gateways that need a short-lived token.
- **Turning auto mode off in managed settings reaches running sessions** — soon after they next enter auto mode.

### New in v2.1.345

- **Fast mode draws from usage credits** — subscribers see a notice at startup when it's on, and in `/fast`.
- **Automatic model switching for messages flagged as cryptanalysis** — Fable 5.2 switches to Fable 5.1, and Opus 5.5 to Opus 5.
- **Workforce Identity (Vertex AI) and Microsoft Entra ID (Foundry) sign-in in `/login`** — for organizations managed in Anthropic's Enterprise Admin Console; replaces gcloud or az. Admins: register the redirect address ending in `/gateway-sign-in/callback` with your identity provider before people update.
- **`/model` on Bedrock and Vertex also lists versions older than one pinned with a setting such as `ANTHROPIC_DEFAULT_OPUS_MODEL`** — use `modelPicker` to set your own list.
- **Bedrock and Vertex warnings** — when your region settings don't fit your model, or when only some of your model settings have `[1m]`.
- **OpenTelemetry** — `canonical_model` names a model the same way on every provider; each request's cost and context window size; an event for plugins that don't load.
- **macOS managed preferences profiles** — `cleanupPeriodDays` and `desktopSessionCleanupPeriodDays` under `Settings` are ignored again, as before 2.1.341; set them outside `Settings`.

### New in v2.1.346

- **`OTEL_LOG_SYSTEM_PROMPTS`** — puts custom and appended system prompts on OpenTelemetry trace spans in terminal and SDK sessions; off by default. See [[23-environment-variables]].
- **OpenTelemetry spans carry `error.type`, request settings and tool names** — failed turns now have the status error, so check dashboards and alerts that count it; `OTEL_LOG_TOOL_DETAILS` also puts the names of the tools offered to the model on trace spans.
- **`cc_entrypoint` in `metadata.user_id`** — the name of the Claude Code app in use, in requests through an LLM gateway; `CLAUDE_CODE_ATTRIBUTION_HEADER=0` leaves it out.

### New in v2.1.347

- **Company sign-in through device management** — set `inferenceIdpOidc` and `ANTHROPIC_BASE_URL` in managed settings, and people sign in through your identity provider with no `apiKeyHelper` script.
- **`CLAUDE_CONFIG_DIR` stops loading `~/.claude` instructions (breaking)** — when it's set. To keep them, add `@~/.claude/CLAUDE.md` to its `CLAUDE.md` and link its `rules` to `~/.claude/rules`.
- **TLS refuses trusted root and intermediate certificates that aren't marked as a certificate authority (breaking)** — or that are limited to another use. Reissue them and remove old copies.
- **OpenTelemetry** — exports over HTTP retry when the collector can't be reached, and endpoints support IPv6 addresses and `user:password@`. On `claude_code.llm_request` spans, `gen_ai.request.model` drops the `[1m]` tag, and `gen_ai.response.id` is now the message ID, absent on failed requests.
- **One more beta header on Bedrock, Google Cloud and Claude apps gateway requests** — if a proxy refuses it, let it through, or drop them all with `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1`.
- **The wait for a first response ends at 5 minutes** — on custom base URLs, gateways, Bedrock, Vertex and Foundry (instead of 5 to 6). To wait longer, raise `CLAUDE_STREAM_IDLE_TIMEOUT_MS`.
- **Recovery from unexplained 400 errors behind gateways and on Bedrock, Vertex and Foundry** — Claude Code retries once, then turns off optional API features until `/clear`.
- **`/effort` and `ultrathink` on Bedrock, Google Cloud and the Claude apps gateway** — with newer models, changing effort keeps the prompt cache, and `ultrathink` runs its turn at xhigh.
- **Gateway hint headers** — teammates in tmux or iTerm2 panes now send `x-claude-code-request-class: subagent` instead of `main`.

### New in v2.1.348

- **OpenTelemetry names third-party plugins and their skills** — in cost, token and API request data, when you're signed in to Claude. To keep those names out, set `OTEL_LOG_TOOL_DETAILS=0`.
- **Signing out in a container that mounts `.credentials.json` also signs out the host** — and erases its saved plugin secrets.
- **Diff views show no content for files that the repository's own git filters change** — such as notebooks under `nbstripout`, in sandboxed, cloud and Remote Control sessions.
- **The Artifact tool publishes pages and files of up to 23 MiB** — up from 16 MiB for pages and text files and 15 MiB for others.

### New in v2.1.349

- **Choose the model for web searches** — `CLAUDE_CODE_WEB_SEARCH_MODEL` sets the model that runs web searches and summarizes the results.
- **Commands with a long `sleep` run instead of being blocked** — now on every provider; they move to the background at their timeout, or when you send a message.
- **Sandboxed sessions run shell startup files in an empty folder (macOS and Linux)** — project-only aliases and functions don't load, nor do variables in Claude Desktop (set `env` in settings instead).
- **OpenTelemetry `api_request`: one event per try** — `cost_usd` no longer includes earlier tries, so add up every event for a total; `request_status` marks a reply that ended early.
- **Fewer prompt suggestions while you're away** — in cloud sessions, the desktop app and VS Code they appear less often after 8 turns in a row started by background tasks.

### New in v2.1.352

- **`pluginRedirects` managed setting** — organizations can move users from a plugin to a vetted copy in a marketplace they manage, keeping its enabled state and non-secret options.
- **Fast mode (`/fast`) on Claude Models on Google Cloud (Anthropic managed)** — for Opus 5.5 and the newest Fable, except in Claude Desktop; it falls back to standard speed if refused.
- **`wheelScrollAccelerationEnabled` is off by default in Terminal.app, Ghostty and Rex** — set it to `true` to turn fullscreen scroll acceleration back on.
- **Proxy rules should match the `/v1/messages` prefix** — Pro, Max and Ultra sessions with custom certificate or TLS settings now send some model requests to paths under `/v1/messages/`; from January 5, 2027 or later, all paid subscriptions behind a proxy or custom CA will.
- **Claude apps gateway uses the newest Opus and Sonnet it offers** — `/model` shows the Opus, Sonnet and Haiku versions the gateway offers; to stay on an older one, set `ANTHROPIC_DEFAULT_OPUS_MODEL` or `ANTHROPIC_DEFAULT_SONNET_MODEL`.
- **Claude Desktop's Claude tab on third-party providers** — auto-compacts at a 500K window on Sonnet 5.5 and Haiku 5.5 (was 1M); admins can set `autoCompactWindow` to change it.
- **Startup warning when `CLAUDE_CONFIG_DIR` starts with `~`** — it isn't expanded, so each project gets its own config folder.

### New in v2.1.353

- **Claude Opus 4.1 retirement warnings** — it retires on Bedrock on January 8, 2027 and was retired on Vertex on September 14, 2026; use `/model` to switch.
- **User settings win for three keys** — `disableAllHooks`, `disableSkillShellExecution` and `"skipWebFetchPreflight": false` in user settings now win over a project's `.claude/settings.json`, but not over `settings.local.json`.
- **`x-api-key` with `ANTHROPIC_AUTH_TOKEN` and a custom `ANTHROPIC_BASE_URL`** — only `ANTHROPIC_API_KEY`, `apiKeyHelper` or a custom header sets it; set one if your proxy answers 401.
- **New `/config` toggles** — "Reduce motion" (most animations hold still when your Mac's Reduce Motion setting is on) and "Show previews in local notifications" (desktop notifications on most claude.ai accounts now show the session's name and the start of Claude's reply).
- **Fullscreen display (not on third-party providers)** — image thumbnails in the transcript in Ghostty and kitty (`CLAUDE_CODE_IMAGE_THUMBNAILS=0` turns them off), dialogs such as `/model` dim the transcript (`CLAUDE_CODE_DIM_BEHIND_DIALOGS=0`), and invisible characters show as `U+` codes that copied text includes (`CLAUDE_CODE_SHOW_HIDDEN_CHARACTERS=0`).

### New in v2.1.354

- **Claude Opus 5.6** (`claude-opus-5-6`) and **Claude Sonnet 5.6** (`claude-sonnet-5-6`) — the new **default Opus and Sonnet** on most plans and providers: 1M context, **$4/$20** and **$2/$10 per Mtok**; effort starts at medium.
- **Saved 5.5 picks move to 5.6** — Opus 5.5 and Sonnet 5.5 picks saved to your account move to 5.6 (on Enterprise, once an admin allows it); model IDs in settings stay. To go back, use `/model claude-opus-5-5`.
- **Enterprise** — Opus 5.6 and Sonnet 5.6 are off at first and an admin can turn them on; `opus`, `sonnet` and saved 5.5 picks then use them, but the default stays on Opus 5.5 for now.
- **Default Opus requires data retention** — unless your organization is confirmed for zero data retention with it; to stay on Opus 5.5, set `ANTHROPIC_DEFAULT_OPUS_MODEL`.
- **Fast mode** — Opus 5.6 runs fast on Google Cloud's Agent Platform (Vertex) and Claude Models on Google Cloud (Anthropic managed); new terminal and VS Code sessions with fast mode on stay on Opus 5.5 where Opus 5.6 can't run fast. `"fastMode": true` in `--settings` now runs Opus 5.6 fast on Agent Platform at double the price (`global`, `us` and `eu` regions).
- **Cloud providers** — Opus and Sonnet move to 5.6 on Agent Platform and most Bedrock regions (with no quota, requests fail or hang: set `ANTHROPIC_DEFAULT_OPUS_MODEL` and `ANTHROPIC_DEFAULT_SONNET_MODEL`); Microsoft Foundry defaults to Sonnet 5.6; Bedrock stays on an older Opus and Sonnet in the EU, Japan and Australia while they have no 5.6 profile (`ANTHROPIC_BEDROCK_REGION_PREFIX=global` moves all models to global profiles); 5.6 isn't on Bedrock's Mantle endpoint yet. Claude Platform on AWS, Claude Models on Google Cloud and Bedrock Mantle switch to an older Opus or Sonnet when your account lacks the new one.
- **`sonnet` and `opusplan` on Bedrock and Claude Platform on AWS** now mean Sonnet 5.6 (was 4.5 / 4.6), which turns the to-do list off; `CLAUDE_CODE_ENABLE_TODO_TOOLS=1` keeps it.
- **Skills and commands with `model: opus`, `sonnet` or `haiku`** on Bedrock, Agent Platform and Foundry use the session's version of that family.
- **Claude apps gateway stays on the 5.5 models** — `auto_include_builtin_models` leaves out Opus 5.6 and Sonnet 5.6; they are refused until an admin lists them under `models`.
- **`enforceAvailableModels`** keeps the previous default model when the list allows it but not the new one, instead of taking the first entry.
- **Breaking: `sonnet` with `CLAUDE_CODE_EXTRA_BODY`** — Sonnet 5.6 gives an error if it sets thinking to `disabled` or `between_tools`; drop that setting, or pin Sonnet 5.5, which accepts `between_tools`.
- **`forceLoginOrgUUID` with `forceRemoteSettingsRefresh`** — some sessions with a login from another organization no longer start; run `claude auth logout`, then `claude auth login`.

---

---

## Navigation

- ⬅️ Previous: [[05-permissions]]
- ➡️ Next: [[07-claude-md]]
- 🏠 Index: [[README]]
- 🌐 Other language: [[../th/06-configuration]]
