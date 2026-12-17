---
title: "Skills (Custom Commands)"
section: 11
lang: en
tags:
  - claude-code
  - skills
  - customization
aliases:
  - "Skills"
related:
  - "[[03-slash-commands]]"
  - "[[10-hooks]]"
  - "[[12-subagents]]"
---

# Skills (Custom Commands)

### Benefits and Use Cases

> **Why use skills?**
>
> Skills let you **teach Claude how to do repeated tasks consistently** — instead of typing long instructions every time, create the skill once and call it with `/skill-name` forever.

**Use Cases:**

| Skill | Scenario | Result |
|-------|----------|--------|
| **`/deploy`** | Deploying the app weekly | Type `/deploy staging` → Claude runs tests, builds, deploys, and runs health checks end to end — no missed steps |
| **`/new-component`** | Creating React components often | Type `/new-component UserCard` → Claude creates the component, style, test, and story files based on the team's template |
| **`/db-migrate`** | Creating database migrations | Type `/db-migrate add_email_to_users` → Claude creates a migration file, writes up/down, and runs it |
| **`/hotfix`** | Urgent production bug fixes | Type `/hotfix` → Claude branches from main, fixes the bug, runs tests, and creates a PR automatically |
| **`/api-endpoint`** | Creating new API endpoints | Type `/api-endpoint GET /users/:id` → Claude creates route, controller, service, validator, and tests in full |
| **`/changelog`** | Generating release notes | Type `/changelog v2.1.0` → Claude reads the Git log and produces a categorized changelog |
| **`/status`** | Quick project status | Type `/status` → see branch, latest commit, number of changed files, CI status |
| **`/translate`** | Translating files for i18n projects | Type `/translate th` → Claude translates all language files into Thai |

**Real-world example:**

```
Before the "/deploy" skill:
  1. npm run test           ← run yourself
  2. npm run build:prod     ← memorize the command
  3. aws s3 sync ...        ← memorize the bucket
  4. aws cloudfront ...     ← memorize the distribution ID
  5. curl health-check      ← memorize the URL
  → 5 steps, ~15 minutes, easy to mistake

After the "/deploy" skill:
  1. Type /deploy production
  → Claude does all 5 steps in 2 minutes, no mistakes
```

### What are Skills?

User-defined commands invoked with `/skill-name`, or that Claude can invoke automatically.

### Skill Storage Locations

| Location | Scope |
|----------|-------|
| `~/.claude/skills/<name>/SKILL.md` | Personal — works in every project |
| `.claude/skills/<name>/SKILL.md` | Project (committed with the team) |
| `<plugin>/skills/<name>/SKILL.md` | From a plugin |

### Creating a Basic Skill

**File `.claude/skills/deploy/SKILL.md`:**

```markdown
---
name: deploy
description: Deploy the application to production
disable-model-invocation: true
---

Follow these steps:

1. Run the test suite and make sure everything passes
2. Build the application
3. Deploy to production
4. Verify health checks
```

Usage: type `/deploy` in a session.

### Frontmatter Options

```yaml
---
name: skill-name                    # Command name
description: "what it does"         # When Claude should use it
when_to_use: "additional triggers"  # Extra trigger phrases
argument-hint: "[file] [action]"    # Argument hint
disable-model-invocation: true      # Only invokable by the user (Claude can't auto-call)
user-invocable: false               # Only Claude can call it
allowed-tools: "Read,Bash"          # Pre-approved tools
model: claude-opus-5                # Override the model
effort: high                        # Override the effort
context: fork                       # Run inside a subagent
agent: Explore                      # Agent type
paths:                              # Restrict to certain files
  - "src/**/*.ts"
---
```

### Skill with Arguments

```markdown
---
name: deploy
description: Deploy to the specified environment
---

Deploy to $ARGUMENTS:

1. Build the app
2. Deploy to $ARGUMENTS
3. Verify health checks

Environment used: $0
Additional options: $1
```

Usage: `/deploy staging --verbose` → `$0` = staging, `$1` = --verbose

### Shell Injection in Skills

```markdown
---
name: status
---

Current status:
- Branch: !`git rev-parse --abbrev-ref HEAD`
- Latest commit: !`git log -1 --oneline`
- Changed files: !`git status --short | wc -l`
```

The shell commands run before Claude sees the content.

### Supporting Files

```
my-skill/
├── SKILL.md          # Main file
├── template.md       # Template
├── examples.md       # Output examples
└── scripts/
    └── validate.sh   # Helper script
```

Reference inside SKILL.md: `See examples in [examples.md](examples.md)`

### New in v2.1.191

- Skills/plugins placed in `.claude/skills` are **auto-loaded** (no marketplace). Scaffold one with `claude plugin init <name>`.
- Nested `.claude/skills` load when you work on files there; on a name clash the nested skill appears as `<dir>:<name>` so both stay available.
- Frontmatter keys accept kebab-case, snake_case, OR camelCase (`display-name`, `default-enabled`, `fallback`, `metadata.*`).
- Use `\$` to include a literal `$` before a digit in a command body.
- Hide bundled skills with `disableBundledSkills` / `CLAUDE_CODE_DISABLE_BUNDLED_SKILLS`.

### New in v2.1.218

- **`context: fork` skills run in the background by default** — opt out per skill with `background: false` in the frontmatter.
- **Friendlier frontmatter booleans** — skill and plugin frontmatter booleans now accept `yes`/`no`/`on`/`off`/`1`/`0` (case-insensitive) alongside `true`/`false`.

### New in v2.1.221

- **`claude-api` skill gained a `prompt-audit` subcommand** — audits your prompts and tool descriptions for patterns written for older models.
- **A plugin's `skills` path can be `"."`** — point it at the plugin root; the root-level `SKILL.md` validation error now suggests exactly that.
- **Built-in-named skills work headlessly** — plugin- and org-delivered skills named after terminal-only built-ins (e.g. `/help`, `/feedback`) are invocable in non-interactive sessions again.

### New in v2.1.222

- **`disable-model-invocation` skills aren't reimplemented** — when Claude tries to invoke a skill marked `disable-model-invocation`, it is now told to ask you to run the skill instead of replicating its workflow on its own.

### New in v2.1.228

- **Skills synced from claude.ai are sandboxed** — they can no longer shadow your local commands or MCP prompts, their descriptions are sanitized and labeled as synced, and on your machine their bodies do **not** run `!` commands or expand `@` file references.

### New in v2.1.233

- **`claude plugin validate` checks a bare `.claude/skills` directory** — validation now covers skills that aren't wrapped in a plugin, reporting SKILL.md files whose frontmatter fails to parse.

### New in v2.1.261

- **`/skill-doctor`** — shows which loaded skills go unused and what they cost in context, so you can prune them. See [[03-slash-commands]].

### New in v2.1.275

- **Skills enabled on claude.ai sync to the terminal** — a session signed in with that Claude account picks up the skills turned on in your claude.ai account; opt out with `syncClaudeAiSkills: false`. See [[06-configuration]].

### New in v2.1.282

- **`anthropic-skills` and `claude-ai` namespaces are reserved for synced skills** — skill folders, command files and workflow commands in either namespace no longer load; a plugin with such a name still loads but yields name ties to the synced skills. MCP servers configured under these names list no skills or prompts (see [[09-mcp-servers]]).
- **`Skill(anthropic-skills:*)` and `Skill(claude-ai:*)` allow rules are narrower** — they now cover only skills synced from claude.ai, not plugins or other skills that merely use such a name. See [[05-permissions]].

### New in v2.1.283

- **The `claude-ai` reservation from v2.1.282 is reverted** — skills, commands, workflows and MCP servers' skills and prompts named `claude-ai` load again, and `Skill(claude-ai:*)` rules are ordinary prefix rules. The `anthropic-skills` reservation is unchanged.
- **Skill deny rules match more** — `Skill(anthropic-skills:<name>)` denies also block that skill when Claude Desktop delivers it as a plugin, and `Skill(skill:<name>)` denies match the skill's alias and display name. See [[05-permissions]].
- **`/doctor prompt-audit`** audits skills (plus CLAUDE.md files, agents and commands) for prompting patterns written for older models. See [[03-slash-commands]].
- **Skills from a plugin that failed to load** — Claude now tells you the plugin could not be loaded instead of calling the skill uninstalled.

### New in v2.1.286

- **A `verify` skill runs before commits** — when your project or user skills include one named `verify`, Claude is told to run it right before committing, except for docs-only and tests-only commits. See [[15-git-integration]].
- **Slash command suggestions match by word prefix** — suggestions stay responsive with many skills or plugin commands installed, and command descriptions now match by word prefix.

### New in v2.1.287

- **`/skill` names typed mid-message are recognized** — Claude is now told that a `/skill` name typed in the middle of a message is a skill, including skills with `disable-model-invocation`.

### New in v2.1.290

- **Skill listing shows both names** — when a skill's folder name differs from the `name` in its SKILL.md (for example a non-English folder name), the listing shows both, so the skill is found by either.
- **`!` shell commands with raw control characters are refused** — skills and custom commands refuse a `!` command containing control characters other than tab and newline, with a message showing where they are.

### New in v2.1.293

- **claude.ai skill sync checks less often while idle** — synced skills are checked for changes about every 40 minutes, instead of every 10, while no session is in use.

### New in v2.1.299

- **Suspicious skill names are refused** — a skill or command whose file or folder name has hidden, direction-changing or blank-like characters, `<` or `>` is no longer offered until renamed; such a `name:` is ignored.
- **Mod `skill.prompt` hooks get more context** — the skill's frontmatter, source, plugin name and file path.

### New in v2.1.301

- **`claude-api` skill covers OpenTelemetry tracing** — including setting up trace destinations with the `ant` CLI.
- **Argument names are capped when filled in** — for skills and commands, only the first 64 argument names, each up to 64 characters, are filled in.

### New in v2.1.304

- **Compaction re-sends the skill list** — after compaction Claude gets the skill list again; `/reload-skills` now sends only new or changed skills. See [[03-slash-commands]].
- **Skill hooks are capped per source** — the skills of one source (a repo, your own folder, or a plugin) can register at most 1,024 hooks and 16,384 matcher characters per session. See [[10-hooks]].
- **No `allowed-tools` when a skill's hooks are kept out** — under a policy that allows hooks from plugins only, a skill used in the main conversation whose hooks are kept out no longer gets its `allowed-tools`.

### New in v2.1.321

- **No nested skills from `~/.claude/plugins`** — `.claude/skills` folders inside `~/.claude/plugins` no longer load when Claude works on files there.
- **Headless sessions reload mods in `.claude/skills`** — when their files change; set `CLAUDE_CODE_PLUGIN_DIR_WATCH=0` to turn this off. See [[23-environment-variables]].

### New in v2.1.330

- **A skill's `model` setting no longer spreads** — for skills Claude runs with a `model` setting, other than `context: fork` skills, subagents, forks, compaction and `/recap` stay on the session's model. See [[12-subagents]].

### New in v2.1.332

- **Skills from MCP servers (beta)** — they show as `server:skill` in the `/` menu; other skills keep their names. See [[09-mcp-servers]].
- **`PreSkillShellCommand` hook** — can refuse a skill or command's inline shell commands as it loads. See [[10-hooks]].
- **`computer-use` is a reserved skill name** on Macs with computer use on — your own skill or command of that name stops loading, and a start-up notice says to rename it.

### New in v2.1.337

- **"Run in background" for a running skill** — in Desktop, cloud and Remote Control sessions (not on third-party providers); `background: false` in the skill's frontmatter keeps it in the conversation.

### New in v2.1.340

- **Frontmatter over 64 KB is not loaded** — skills, commands and agents from a project or plugin whose frontmatter is over 64 KB do not load; `/status` names the file.

### New in v2.1.347

- **`$N` is now one digit** — so prices such as `$20` in skills and commands are no longer overwritten by arguments; use `$ARGUMENTS[10]` for later ones.
- **A `$N` written after one or two capitals stays as written** — such as `ID$1`; use `$ARGUMENTS[1]` instead.

### New in v2.1.348

- **`claude -p` and piped runs leave some `!` shell lines for Claude to run** — those in skills and commands that use piped arguments, beyond one plain word. Pass arguments you trust in the prompt instead.

### New in v2.1.352

- **`/claude-api` skill supports Rust** — in Rust projects, Claude now uses the Anthropic SDK for Rust instead of suggesting cURL.

---

---

## Navigation

- ⬅️ Previous: [[10-hooks]]
- ➡️ Next: [[12-subagents]]
- 🏠 Index: [[README]]
- 🌐 Other language: [[../th/11-skills]]
