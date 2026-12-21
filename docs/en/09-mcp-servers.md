---
title: "MCP Servers (Model Context Protocol)"
section: 9
lang: en
tags:
  - claude-code
  - mcp
  - integrations
aliases:
  - "MCP Servers"
related:
  - "[[10-hooks]]"
  - "[[17-ide-integration]]"
---

# MCP Servers (Model Context Protocol)

### Benefits and Use Cases

> **Why use MCP?**
>
> MCP lets Claude Code **connect to external tools** — beyond reading and writing files in your project, it can access databases, send Slack messages, read documents from Google Drive, and control browsers.

**Use Cases:**

| MCP Server | Use Case | Real-World Example |
|------------|----------|--------------------|
| **Puppeteer** | Automated UI testing | "Open the login page, fill in email/password, click submit, then take a screenshot" — Claude does it all in a real browser |
| **Slack** | Team notifications | "Send a message to #dev-channel saying the deploy is done" — Claude sends the Slack message right away |
| **GitHub** | Manage PRs/Issues | "List the open issues in project X and summarize them" — Claude reads issues straight from GitHub |
| **Google Drive** | Read spec documents | "Read the Google Doc with the API spec and create endpoints to match" — Claude reads the doc and writes the code |
| **Linear/Jira** | Manage tasks | "Create a ticket in Linear for the bug we just found" — Claude creates the ticket with details |
| **Notion** | Read/write documents | "Update the meeting notes in Notion with the code review summary" — Claude writes to Notion |
| **Database MCP** | Query real data | "How many users registered today?" — Claude queries the database and answers |
| **Custom MCP** | Connect to internal tools | Build your own MCP server that connects to internal systems |

**Real-world example:**

```
Scenario: The team reports that the Submit button doesn't work on the login page

Without MCP:
  1. Open the browser yourself
  2. Go to the login page
  3. Test it yourself
  4. Take a screenshot
  5. Come back and tell Claude

With Puppeteer MCP:
  You: "Open the login page and test the submit button"
  Claude: (opens browser → fills form → clicks button → screenshots → analyzes error)
  Claude: "Found it — the submit button has an event handler that throws because..."
  → Claude does it all without leaving the terminal
```

### What is MCP?

A protocol that connects Claude Code to external tools and data sources such as databases, APIs, and cloud services.

### Available MCP Servers

- **Google Drive** — access documents
- **Slack** — read/write messages
- **GitHub** — access repos, PRs, issues
- **Linear** — project management
- **Jira** — issue tracking
- **Notion** — notes and databases
- **Puppeteer** — browser control
- And many more

### Configuring an MCP Server

**In settings.json:**
```json
{
  "mcpServers": {
    "my-server": {
      "command": "node",
      "args": ["path/to/server.js"]
    }
  }
}
```

**In .mcp.json (project level):**
```json
{
  "mcpServers": {
    "puppeteer": {
      "command": "npx",
      "args": ["-y", "@anthropic-ai/puppeteer-mcp"]
    }
  }
}
```

**Via the CLI:**
```bash
claude mcp add <server-name>
```

**Via a CLI flag:**
```bash
claude --mcp-config ./mcp.json
```

### Using MCP in a Session

- MCP tools appear as available commands
- Use the `mcp__<server>__<tool>` format to call them
- Use `/mcp` to see server status
- MCP permissions are configured under `permissions.allow/deny`

### Example: Configuring Puppeteer MCP

```json
{
  "mcpServers": {
    "puppeteer": {
      "command": "npx",
      "args": ["-y", "@anthropic-ai/puppeteer-mcp"],
      "env": {
        "HEADLESS": "true"
      }
    }
  }
}
```

Usage: Claude can open web pages, take screenshots, click buttons, etc.

### New in v2.1.198

- **Security hardening** — `claude mcp list`/`get` no longer auto-spawn `.mcp.json` servers that a repo self-approved via a committed `.claude/settings.json`; in untrusted workspaces they show as `⏸ Pending approval`.

### New in v2.1.212

- **Long MCP calls auto-background** — MCP tool calls running longer than 2 minutes now move to the background automatically so the session stays usable; configure the threshold or disable with `CLAUDE_CODE_MCP_AUTO_BACKGROUND_MS`.

### New in v2.1.218

- **Clearer connection errors** — `claude mcp list` and `/mcp` now show the HTTP status and error text when a server fails to connect, and warn about MCP config values with hidden leading or trailing whitespace.

### New in v2.1.219

- **`mcp_server_errors` in the headless init event** — the `stream-json` init event now lists `--mcp-config` entries that were skipped by config validation; terminal runs print a startup warning instead.
- **Managed `${VAR}` resolution changed** — managed MCP allowlist/denylist entries now resolve `${VAR}` from the startup environment and managed-settings `env`, no longer from settings-file `env`.

### New in v2.1.221

- **Tool search works on Google Vertex AI again** — it is re-enabled for Claude 4.5-generation and newer models, so deferred MCP tool schemas load on demand there too.
- **`--mcp-config` servers connect before the first turn in print mode** — in `claude -p`, MCP tools are ready up front instead of the model emitting tool calls as literal text.

### New in v2.1.259

- **`managedMcpServers` managed setting** — organizations can provide HTTP/SSE MCP servers to every user, using the same entry shape as `.mcp.json`; entries that name a command to run are skipped.
- **`allowedMcpServers` now governs only servers users add** — a managed server your allowlist used to filter out loads on upgrade; use `deniedMcpServers` to keep it off.

### New in v2.1.265

- **No OAuth client is registered until you actually sign in** — for remote MCP servers that need authentication, Claude Code waits for you to authenticate before registering an OAuth client with the server.

### New in v2.1.273

- **You're told when a server drops for good** — when an MCP server disconnects mid-session and automatic reconnection gives up, a notification says so and points you at `/mcp`.
- **An expired server sign-in says how to fix it** — when a server's authentication expires mid-session, the message now tells you to re-authenticate with `/mcp`.

### New in v2.1.274

- **Bound the first-turn wait for servers that are still connecting** — `CLAUDE_CODE_MCP_STARTUP_WAIT_MS` caps how long the first non-interactive turn waits for MCP servers that haven't finished connecting; `0` means don't wait at all. See [[23-environment-variables]].

### New in v2.1.280

- **Raise or lower the description cap** — `CLAUDE_CODE_MAX_MCP_DESCRIPTION_LENGTH` changes the 2,048-character cap on MCP tool descriptions and server instructions for every MCP server in the session. See [[23-environment-variables]].
- **A server re-added under the same name reconnects** — one added again after `claude mcp remove` no longer shows as needing authentication.
- **`/mcp` shows one warning icon** — the server list, the detail views and `/plugin` all use ⚠ for the same server.

### New in v2.1.281

- **URL-mode elicitation** — on 2026-07-28 protocol connections, servers can ask Claude Code to open a browser-based flow; no waiting dialog is left on screen when the server has no way to confirm completion.
- **MCP Apps UI resources are left out of resource lists** — the resource list tool and @-mention suggestions skip them; reading one by URI still works.
- **`claude plugin validate` checks plugin MCP servers** — it reports `.mcp.json` entries that would be silently dropped at load, undeclared `${user_config.*}` references, and insecure URLs. See [[18-plugins]].

### New in v2.1.282

- **Servers named `anthropic-skills` or `claude-ai` list no skills or prompts** — their tools still work; rename the server in your MCP configuration to list them again. These namespaces are reserved for skills synced from claude.ai. See [[11-skills]].

### New in v2.1.283

- **`claude-ai` reservation reverted** — MCP servers named `claude-ai` list their skills and prompts again. See [[11-skills]].
- **Images from MCP tools are also saved to a file** — so Bash, Read and other tools can open them.
- **`/context` counts MCP server instructions** as their own row, included in the total.
- **`/mcp` tool list** shows more tools at once, scrolls with page keys and the mouse, and marks tools your organization blocked with a warning icon.
- **OpenTelemetry `tool.output` covers MCP tools** — with `OTEL_LOG_TOOL_CONTENT=1`, MCP tool, WebFetch and WebSearch outputs are included in the `tool.output` span event. See [[23-environment-variables]].

### New in v2.1.284

- **`/mcp reconnect all`** — in the interactive terminal, retries every MCP server that failed to connect or needs authentication at once. See [[03-slash-commands]].
- **The non-interactive first turn still waits for servers you named** — MCP servers named by `--allowedTools` or an `mcp_tool` hook get up to 2s to connect even when `CLAUDE_CODE_MCP_STARTUP_WAIT_MS` is `0`. See [[23-environment-variables]].

### New in v2.1.287

- **URL prompts on the 2025-11-25 protocol** — MCP servers on the 2025-11-25 protocol can now show URL prompts, for example to sign in. If a server no longer connects after this update, add `"bareElicitationCapability": true` to its MCP config entry.
- **`alwaysLoad: false` defers the whole server** — setting it on an MCP server now defers all of that server's tools behind tool search.

### New in v2.1.288

- **Re-authenticate prompt for more OAuth scope** — when an MCP server asks for more OAuth scope during a tool call, Claude Code now prompts you to re-authenticate.
- **URL prompts wait for "I'm done, continue"** — for servers that can't report when you're done, the tool call now waits until you confirm, so you can finish in the browser first.

### New in v2.1.292

- **stdio servers negotiate protocol 2026-07-28 by default** — on every install, including Bedrock, Vertex and Foundry; set `MCP_PROTOCOL_NEGOTIATION=legacy` to opt out. See [[23-environment-variables]].
- **Slow stdio servers are remembered for 7 days** — a local server that ignores the newer protocol check is, after one slow connect, connected the older way without the wait.
- **`claude -p` and SDK sessions start faster** — the first turn no longer waits for HTTP and SSE MCP servers to answer `resources/list`.

### New in v2.1.295

- **claude.ai connectors negotiate protocol 2026-07-28 by default** — on installs that fetch no flags; `MCP_PROTOCOL_NEGOTIATION=legacy` opts out. See [[23-environment-variables]].
- **Longer tool descriptions through tool search** — MCP tool descriptions loaded through tool search are now cut at 16,384 characters instead of 2,048.
- **16 MiB message limit for WebSocket (`ws`) servers** — a larger message is no longer parsed and closes the connection, the limit the other transports already have.

### New in v2.1.296

- **Up-front MCP limits doubled** — the default limit on MCP tool descriptions sent up front and on MCP server instructions is now 4,096 characters (was 2,048).

### New in v2.1.299

- **Anthropic first-party MCP servers are not cut** — tool descriptions and server instructions from servers at `api.anthropic.com` reach Claude in full instead of being cut at 4,096 characters.
- **No HTTP redirects through Anthropic's MCP proxies** — requests to claude.ai's connector proxy, to Anthropic-hosted MCP servers, and through the MCP proxy of cloud and self-hosted runner sessions no longer follow redirects; redirects by a connector's own server are unaffected.
- **Cloud and Remote Control connectors negotiate protocol 2026-07-28** by default on installs that fetch no flags; `MCP_PROTOCOL_NEGOTIATION=legacy` opts out.

### New in v2.1.304

- **Tool search on by default behind a custom `ANTHROPIC_BASE_URL`** — a 400 or 422 from the gateway is retried without it. See [[23-environment-variables]].
- **Cloud sessions don't wait for plugins' local MCP servers** — a new conversation's first turn no longer waits for the local (stdio) MCP servers of plugins synced from claude.ai, unless a server sets `alwaysLoad: true`.

### New in v2.1.305

- **`allowedMcpServers` no longer filters `managed-mcp.json` stdio servers that use `${VAR}` only in `env`** — one your allowlist left out now loads on upgrade; use `deniedMcpServers` to keep it off.

### New in v2.1.318

- **`deniedMcpServers` URL entries reach further** — they now also block Anthropic-provided servers whose upstream URL matches, plus connectors in cloud sessions and on self-hosted runners (where the session gets the connector's own URL); otherwise deny a connector by name.
- **Early MCP tool calls return the schema** — a call made before the tool is loaded now returns its input schema in the error.

### New in v2.1.319

- **MCP tasks in the terminal** — when an MCP server runs a tool call as a task, Claude Code moves it to the background right away and tells Claude the result when it finishes. This works without feature-flag fetching (Bedrock, Vertex, Foundry, LLM gateways, `DISABLE_TELEMETRY`). Set `CLAUDE_CODE_DISABLE_MCP_TASK_BACKGROUND=1` to wait for the task inside its tool call instead, or `CLAUDE_CODE_DISABLE_MCP_TASKS=1` to turn MCP tasks off. See [[23-environment-variables]].

### New in v2.1.323

- **v1 MCP client removed** — `MCP_SDK_GENERATION=v1` now runs the v2 MCP client in a compatibility mode (earlier handshake, relaxed OAuth sign-in checks).
- **Project `.mcp.json` approvals match the exact server name** — an approval entry written in another spelling now asks again.
- **Finishing an MCP server sign-in asks you to confirm** — even in bypass and auto modes; where nobody can be asked, such as in `dontAsk` mode, use `/mcp`. See [[05-permissions]].
- **`/mcp` shows left-out tools** — how many of a server's tools were left out because the API would reject their input schema, and why.

### New in v2.1.326

- **`managed-mcp.json` added mid-session** — may apply at the next check; restart open sessions for it to apply in full. A message now explains why MCP servers stop loading when an administrator adds it during a session.
- **`claude mcp serve` ignores `sandbox.excludedCommands`.**

### New in v2.1.327

- **`claude mcp add-json <name> -`** reads the server's JSON from stdin, so tokens can stay off the command line (not available inside a Claude Code session).
- **`claude mcp add --scope project` stops instead of overwriting** when `.mcp.json` lists its servers at the top level with no `mcpServers` key.
- **MCP server logs are leaner** — they record the mode, action and field names of elicitation requests and hook answers, not their full contents.

### New in v2.1.328

- **`deniedMcpServers` entries of the form `claude.ai <name>`** now apply to that connector in cloud and self-hosted runner sessions too.

### New in v2.1.329

- **`/mcp` shows a "Server message" row** on a server's page with the JSON-RPC error message of a remote HTTP MCP server that refuses the connection.

### New in v2.1.330

- **`deniedMcpServers` name entries hide only the named claude.ai connector**, not others at its URL; to block them all, deny its exact URL.
- **`/mcp` groups servers by where they come from** — plugin servers stand under "Plugin MCPs", `--mcp-config` and built-in servers under "Other MCPs", and a server's page names its plugin. See [[18-plugins]].
- **`claude mcp remove` on a claude.ai connector** now says to turn it off in `/mcp` or remove it on claude.ai.

### New in v2.1.332

- **Skills from MCP servers (beta)** — they show as `server:skill` in the `/` menu; other skills keep their names. See [[11-skills]].

### New in v2.1.335

- **`claude mcp add --web`** — adds a remote MCP server as a claude.ai connector from your terminal, on paid plans.
- **`/mcp enable` and `/mcp disable` with no server name** — open the MCP screen in the terminal; type `all` to change every server.
- **"Allow local MCP servers" off now stops local servers** — in an organization managed in Anthropic's Enterprise Admin Console, local MCP servers stop when that option is off, unless an admin's allowlist names them.

### New in v2.1.337

- **`allowedMcpServers` no longer blocks Claude Code's own Artifacts server** — `deniedMcpServers` and your organization's Artifacts setting still do.

### New in v2.1.341

- **`--callback-port` for MCP sign-in** — MCP sign-in now picks its local port differently; if your provider accepts only one port, set it with `--callback-port`.
- **claude.ai connectors that your organization limits ask before every use** — for tools without a setting of their own.

### New in v2.1.346

- **`claude mcp get` hides secret header and environment values** — such as `Authorization` tokens; scripts that read them now get `[REDACTED]`.
- **Results of background MCP tools over 50,000 characters are saved to a file** — to use less context; a tool can raise this with `anthropic/maxResultSizeChars`.

### New in v2.1.347

- **Skills from MCP servers (beta) on Bedrock, Vertex, Foundry and other clouds** — though not in `claude -p`, if an admin sets `disableDirectMcpSkills` to `false` in managed settings.
- **MCP tasks in more places** — MCP tasks (long-running tool calls) now work in forks, in subagents in VS Code and Claude Desktop, and in both apps on Bedrock, Vertex and Foundry; `CLAUDE_CODE_DISABLE_MCP_TASKS=1` turns them off.
- **Logging out asks MCP servers to revoke recently used logins** — `/logout` and `claude auth logout` do this where possible (some servers also sign you out on your other computers), and warn with the names of the MCP server logins that could not be revoked.

### New in v2.1.349

- **Subscribe to events from MCP servers (opt-in beta)** — on Pro, Max and Ultra; see the [MCP docs](https://code.claude.com/docs/en/mcp).
- **Sign-in prompt during a tool call** — shown when an MCP server or a claude.ai connector asks for authentication.

### New in v2.1.352

- **Deny and ask rules on one MCP tool parameter** — for example `mcp__github__create_pull_request(repo:acme*)` in settings files.
- **`/mcp` lists a project's `.mcp.json` servers that are pending approval or were rejected** — with what to do about each.
- **Subscriptions to MCP server events no longer end after 30 minutes** — in Remote Control, VS Code and Claude Desktop sessions.
- **Experimental XAA sign-in removed** — `CLAUDE_CODE_ENABLE_XAA`, `claude mcp xaa`, `--xaa`, `oauth.xaa` and `xaaIdp` are gone; these servers now use normal OAuth sign-in in `/mcp`.
- **`OTEL_LOG_TOOL_NAMES`** — logs MCP, skill and plugin names, without tool inputs, in OpenTelemetry's tool, `skill_activated` and `plugin_loaded` events.

### New in v2.1.353

- **Skills from MCP servers are generally available.**
- **MCP sign-in from a link Claude gives you** — after you finish in your browser, Claude Code asks you to confirm, with No selected; sessions that can't ask are sent to `/mcp`.
- **`mcp_tool` hooks and lost connections** — in some cases they now block the action they guard when their server's connection or session is lost; set `"onFailure": "continue"` on the hook to let the action go ahead.

### New in v2.1.354

- **Send local files to connectors** that support it (terminal, VS Code, desktop app; not `-p`) — Claude asks before the first file to each one. On Team and Enterprise, an owner turns on File transfers.
- **Save files that connectors offer** — they go in `connector-downloads` under `~/.claude/projects` (same surfaces; File transfers on Team and Enterprise).
- **MCP sign-ins that Claude starts finish from your browser again** — without the second question in Claude Code that 2.1.353 added.
- **Connectors with a reserved name are skipped** — cloud and Remote Control sessions skip a connector named, for example, `workspace` when the connector list updates; rename the connector to use it.

---

---

## Navigation

- ⬅️ Previous: [[08-memory]]
- ➡️ Next: [[10-hooks]]
- 🏠 Index: [[README]]
- 🌐 Other language: [[../th/09-mcp-servers]]
