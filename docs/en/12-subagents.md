---
title: "Subagents (Specialized Helpers)"
section: 12
lang: en
tags:
  - claude-code
  - subagents
  - agents
aliases:
  - "Subagents"
related:
  - "[[13-agent-teams]]"
  - "[[11-skills]]"
---

# Subagents (Specialized Helpers)

### Benefits and Use Cases

> **Why use subagents?**
>
> Subagents are **AI specialists** with isolated context — when a task needs multiple specialties, the main Claude "delegates" to the right subagent, then aggregates the results, like a team lead with specialist team members.

**Use Cases:**

| Subagent | Use Case | Real-World Example |
|----------|----------|--------------------|
| **Explore Agent** | Surveying a large codebase | You ask "How does authentication work?" → Claude sends the Explore Agent to find relevant files, read multiple files, and report back — without burning the main Claude's context |
| **Plan Agent** | Planning complex work | You say "Migrate from REST to GraphQL" → the Plan Agent analyzes every endpoint and proposes a step-by-step plan with dependencies |
| **Security Reviewer** | Security review | Claude delegates to a Security Agent to scan code for OWASP vulnerabilities and report findings with severity |
| **Test Writer** | Specialized test writing | Claude delegates to a Test Agent that writes tests covering every edge case |
| **Performance Analyzer** | Performance analysis | The agent finds N+1 queries, memory leaks, and slow paths, and proposes fixes |
| **Documentation Writer** | Writing documentation | The agent reads the code and produces API docs, READMEs, and architecture docs |

**Real-world example:**

```
Scenario: You want to refactor a large project (500+ files)

Without a subagent:
  Claude reads all the files itself → context fills quickly → forgets earlier reads
  → Poor results

With subagents:
  1. Claude sends an Explore Agent → returns a project structure summary
  2. Claude sends a Plan Agent → returns a phased refactor plan
  3. Claude executes the plan → sends a Security Agent to verify
  → Better results because each agent has its own context
```

### What are Subagents?

AI assistants that work in a separate context window — ideal for tasks that need a specific specialty.

### Built-in Types

| Type | Description |
|------|-------------|
| `Explore` | Survey, search, read files only |
| `Plan` | Plan, analyze strategy |
| `general-purpose` | General agent (default) |

### Creating a Custom Subagent

**File `.claude/agents/security-reviewer/agent.md`:**

```markdown
---
description: "Specialized security code review"
model: claude-opus-5
tools:
  - Read
  - Grep
  - Glob
  - Bash(npm audit *)
---

You are a specialized Security Reviewer.

When reviewing code:
1. Look for OWASP Top 10 vulnerabilities
2. Check input validation
3. Look for hardcoded secrets
4. Check for SQL injection, XSS, CSRF
5. Report findings with severity ratings
```

### Frontmatter Options

```yaml
---
description: "..."              # When Claude should delegate to this agent
model: claude-sonnet-5          # Model to use
tools:                          # Allowed tools
  - Read
  - Bash
  - Edit
permissionMode: plan            # Override permission mode
skills:                         # Skills to load
  - my-skill
mcpServers:                     # MCP servers to load
  - puppeteer
preloadSkills: true             # Load skills at startup
---
```

### Usage

Claude delegates to the subagent automatically when a task matches its description. (The old `/agents` wizard was removed in v2.1.198 — ask Claude in plain language, e.g. "create a code-reviewer subagent", or edit files under `.claude/agents/` directly.)

### New in v2.1.191

Subagents can now spawn their **own** subagents, up to **5 levels deep** (foreground and background share the same depth cap; resumed/forked subagents count toward it).

### New in v2.1.198

- **`/agents` wizard removed** — create or manage subagents by asking Claude in plain language, or by editing `.claude/agents/` directly.
- **Explore agent upgraded** — it now inherits the main session's model (capped at Opus) instead of always running on Haiku.
- Subagents and context compaction now inherit the session's **extended thinking** configuration.

### New in v2.1.212

- **Per-session subagent cap** — subagent spawns are limited to 200 per session by default (override with `CLAUDE_CODE_MAX_SUBAGENTS_PER_SESSION`) to stop runaway delegation loops; `/clear` resets the budget.
- **Task tool `mode` parameter deprecated** (now ignored) — subagents inherit the parent session's permission mode by default.

### New in v2.1.214

- **Reasoning effort in `subagentStatusLine`** — the payload now includes each subagent's reasoning effort, so custom agent rows can render both model and effort.

### New in v2.1.217

- **Concurrency cap** — at most 20 subagents run at the same time (override with `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS`), so one message can't fan out unbounded background agents.
- **Nested spawning off by default** — subagents no longer spawn their own subagents; set `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH` to allow deeper nesting.

### New in v2.1.218

- **No `:` in agent names** — agent markdown files now reject agent names containing `:`, which is reserved for plugin namespacing.

### New in v2.1.219

- **Nested spawning on by default** — subagents can now spawn their own subagents up to depth 3; set `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH=1` to disable nesting.
- **Nested subagents in `stream-json`** — subagents spawned at depth 2+ now appear when `--forward-subagent-text` is set, keyed by the `tool_use` id of the Agent call that spawned them.

### New in v2.1.223

- **Warning when a requested subagent model is restricted** — workflow agents, forked skills, slash commands, and resumed background agents now warn you when the model they asked for is restricted and the parent model runs instead, so the substitution isn't silent.

### New in v2.1.224

- **Cross-session `SendMessage`** — Claude Code sessions can now message each other, including sessions on your other machines, and `ListAgents` discovers the ones you can reach (macOS and Linux).
- **The 200-subagent-per-session spawn cap is gone** — long-running sessions no longer refuse new agents. The concurrency cap (`CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS`) and the spawn-depth limit still apply.

### New in v2.1.226

- **`SendMessage` can open a conversation with a Remote Control session** — you can now message a Remote Control session on another machine **by name**, instead of only being able to reply after it messaged you first. `ListAgents` lists these as `name [ref]` *(v2.1.225)*.
- **A confirmed Remote Control recipient is never swapped** — once you have confirmed a Remote Control recipient, `SendMessage` will not silently substitute a same-named session on this machine when the local session list can't be checked *(v2.1.225)*.

### New in v2.1.229

- **`ListAgents` shows reachability** — disconnected Remote Control sessions are marked `offline`, and your cloud sessions are labeled `cloud`, so you can tell at a glance which ones you can actually message.

### New in v2.1.232

- **Subagent forking is on by default** — a `subagent_type: "fork"` subagent inherits the full conversation and the prompt cache, so it starts with everything the parent knows instead of a fresh context.
- **Non-teammate agents run in the background by default** — in interactive sessions, agent spawns that aren't teammates now go to the background, so you keep working while they run.

### New in v2.1.235

- **A missing `subagent_type` gives a clear error** — in sessions where the general-purpose agent isn't available, the Agent tool no longer advertises it as the default; omitting `subagent_type` there returns an error listing the agents you can actually use.

### New in v2.1.246

- **Subagents that stop at `maxTurns` return partial output** — the result now comes back marked as partial, with a hint to continue the subagent via `SendMessage`, instead of appearing finished.

### New in v2.1.248

- **`experimental.cacheTtl` in agent frontmatter** — set a per-agent prompt cache TTL (`"5m"` or `"1h"`), used when no subagent cache TTL setting (`subagentPromptCacheTtl`) is configured. See [[06-configuration]].

### New in v2.1.251

- **Foreground subagent activity streams to Remote Control** — a foreground subagent's tool calls and results now stream live to Remote Control clients; background subagents (the default) still show status only.
- **`CLAUDE_CODE_SUBAGENT_MODEL` is a default, not an override** — an agent definition's `model:` and an explicit per-spawn model now take precedence over it. See [[23-environment-variables]].

### New in v2.1.257

- **`CLAUDE_CODE_SUBAGENT_MODEL_FORCE`** — apply `CLAUDE_CODE_SUBAGENT_MODEL` (or the main model) to every subagent, ignoring per-spawn and agent-definition model overrides. See [[23-environment-variables]].

### New in v2.1.271

- **`omitClaudeMd` in agent frontmatter and `--agents` JSON** — a custom or plugin subagent runs without the user, project and local CLAUDE.md files; managed policy files still load. See [[07-claude-md]].
- **A subagent hands its result back through a reviewed call** — in auto mode the subagent reports to its caller through a dedicated hand-back call that the safety classifier reviews, instead of its last message being reviewed after the fact. See [[05-permissions]].

### New in v2.1.285

- **Fork subagents keep the parent's permission mode** — a fork now runs under its parent's permission mode (including plan mode and `dontAsk`) and cannot exit plan mode. See [[05-permissions]].
- **Auto-mode subagents stop after reporting** — a subagent's run ends as soon as it hands its report back to its caller, instead of taking extra turns that reach no one.

### New in v2.1.290

- **In-process teammate `agent_id`** — in Agent results, an in-process teammate's `agent_id` is now its agent ID; its `name@team` address stays in `teammate_id`.
- **`TeammateIdle` hooks no longer fire from a teammate's subagents or forks.** See [[10-hooks]].

### New in v2.1.292

- **`effort` parameter on the Agent tool** — Claude runs a sub-agent at the effort level you ask for.
- **Agent names are capped at 256 characters** — a longer one is rejected, and a skill's or a plugin file's `name` longer than that is ignored.

### New in v2.1.293

- **`agentType` in `subagentStatusLine`** — the payload now includes each agent's type, so scripts can tell custom subagent types apart.
- **Non-ASCII names sort last** — agent lists and the MCP servers announced to the model now put names with non-ASCII characters after ASCII names.

### New in v2.1.295

- **At most 32 preloaded skills** — a subagent now preloads at most 32 skills from its `skills` field, each once; a subagent with the Skill tool can still invoke the rest.

### New in v2.1.296

- **`autoCompactWindow` for subagents** — set it in subagent frontmatter or an `--agents` definition so that subagent auto-compacts earlier than the main conversation's window.
- **`CLAUDE_CODE_WORKFLOW_SUBAGENT_MODEL`** — runs every workflow agent on one model while other subagents keep theirs. See [[23-environment-variables]].

### New in v2.1.299

- **Agent `tools:` lists take only the named MCP server's tools** — list a server whose name contains `__` as `mcp__<whole name>__*`.

### New in v2.1.302

- **Fork subagents on by default everywhere** — `subagent_type: "fork"` is now on by default in `claude -p`, the Agent SDK, the desktop app and VS Code, as it already was in the terminal; `CLAUDE_CODE_FORK_SUBAGENT=0` turns it off, and `claude mcp serve` never offers it. See [[23-environment-variables]].
- **Desktop and VS Code always background the main conversation's subagents** — as the terminal does, rather than letting Claude choose; a subagent's own Agent calls in `claude -p`, the Agent SDK, the desktop app and VS Code now run in the foreground by default.

### New in v2.1.312

- **Subagent `autoCompactWindow` now lowers `CLAUDE_CODE_AUTO_COMPACT_WINDOW`** — a subagent's `autoCompactWindow` now lowers the window set by `CLAUDE_CODE_AUTO_COMPACT_WINDOW`, where it had no effect before; it still never raises that window. See [[23-environment-variables]].

### New in v2.1.318

- **Background subagents background long shell commands on all providers** — a shell command is moved to the background after 3 minutes, so the prompt cache doesn't expire while it runs.
- **Subagents stop instead of switching models** — when "Switch models when a message is flagged" is set to "Ask each time".
- **Progress summaries can wait on a cold cache** — on Bedrock, Vertex, Foundry, or with telemetry off, a subagent progress summary can now wait up to 5 minutes for the subagent's pending response.

### New in v2.1.323

- **`subagentStatusLine` setting removed** — subagent rows always use the default look; settings files that still hold the key load as before (the `subagentStatusLine` payload notes above are historical).
- **`CLAUDE_CODE_DISABLE_AGENT_PROGRESS_SUMMARIES=1`** turns off subagent progress summaries and the requests that write them (available since 2.1.318). See [[23-environment-variables]].

### New in v2.1.326

- **Worktree-isolated subagents refuse branch-rewriting git commands** — in any repository, some git commands in Bash that can rewrite branches shared with your checkout are refused; sessions are not affected.
- **`ExitWorktree` won't remove a busy worktree** — it refuses while a background subagent or shell command may still be running in it, unless Claude passes `discard_changes`.
- **Plan approval card has two choices** — "Yes, and switch to default (ask each time) for this session" and "No", chosen with the arrow keys and Enter (typed text moves to No).
- **Code Mode with agent teams** — Code Mode can now be turned on while agent teams are enabled; if you already turned it on, sessions with teams on start in Code Mode.
- **More than 20 subagents** — token counts of background agents whose transcript isn't open update every 5 seconds, to save CPU.

### New in v2.1.327

- **Subagents launched without a model stay on it when resumed** — they keep the model they started on, including after `/model`.
- **A subagent resumed by a sibling's message follows the session's permission settings** — it may now ask, or be refused where nobody can answer.
- **The first subagent on a model waits for that model's settings** — up to 1.5 seconds (10 in `claude -p`) instead of starting without them.
- **Restarted background subagents wait for plugins to load**, as do turns that start by themselves.
- **Cheaper progress summaries on Bedrock, Vertex AI and Foundry** — terminal sessions write them from short notes, not the whole conversation.

### New in v2.1.328

- **Subagents wait for their own subagents with `CLAUDE_CODE_FORK_SUBAGENT=0`** — by default in `claude -p`, the Agent SDK, desktop and VS Code.
- **One 10-minute wait in `claude -p`** — with `CLAUDE_CODE_FORK_SUBAGENT=0`, a background subagent and those it waits for count against a single 10-minute wait; raise `CLAUDE_CODE_PRINT_BG_WAIT_CEILING_MS` for longer chains. See [[23-environment-variables]].
- **Progress summaries on the Anthropic API** — in terminal sessions they are written by the default small fast model from short notes, also with telemetry off, using far fewer tokens.

### New in v2.1.330

- **A subagent's model fallback carries over** — agents with no model and forks it then starts run on the fallback, and the agents they start use its Bedrock region.
- **Progress summaries on a Claude apps gateway** — in terminal sessions signed in to a Claude apps gateway they are written from short notes instead of the whole conversation, using far fewer tokens.

### New in v2.1.345

- **Plan mode decides on Explore and Plan agents** — Claude now decides whether to use them, and suggests plan mode only when the right approach is unclear.

### New in v2.1.349

- **Up to 64 subagents run at once in a session** — the default limit was 20; it is 32 on machines with 4 GB of memory or less. Set `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS` to choose another.

### New in v2.1.352

- **Long commands move to the background when a subagent has a message** — commands over a minute old do this on Bedrock, Vertex and Foundry, or with telemetry off (not in `claude -p` or on self-hosted runners).
- **Auto mode's safety check of a subagent's actions reads your recent messages** — on Bedrock, Vertex, Foundry and gateways.

---

---

## Navigation

- ⬅️ Previous: [[11-skills]]
- ➡️ Next: [[13-agent-teams]]
- 🏠 Index: [[README]]
- 🌐 Other language: [[../th/12-subagents]]
