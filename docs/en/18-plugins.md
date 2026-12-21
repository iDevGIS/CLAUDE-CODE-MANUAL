---
title: "Plugins"
section: 18
lang: en
tags:
  - claude-code
  - plugins
  - extensibility
aliases:
  - "Plugins"
related:
  - "[[11-skills]]"
  - "[[09-mcp-servers]]"
---

# Plugins

### Benefits and Use Cases

> **Why use plugins?**
>
> Plugins let you **share custom tooling** (skills, agents, hooks, MCP) as a single package — easy to install, easy to distribute, easy to update from one place.

**Use Cases:**

| Plugin | Scenario | Result |
|--------|----------|--------|
| **Company standard plugin** | A 50-person team needs the same skills + hooks | Build a plugin bundling the deploy skill, lint hook, and security agent → everyone installs the same |
| **Framework plugin** | Use Next.js across all projects | Build a plugin with skills for creating pages, API routes, components → reuse in every project |
| **DevOps plugin** | Manage K8s, Docker, Terraform | A plugin with DevOps skills + agents → use across every project |
| **Community plugin** | Use a plugin someone else built | Install from the marketplace immediately |
| **Language-specific plugin** | A Go / Rust / Python team | Language-specific plugin bundling linter, test runner, code generator |

### Plugin Structure

```
my-plugin/
├── .claude-plugin/
│   └── plugin.json       # Manifest
├── skills/                # Plugin skills
│   └── skill-name/
│       └── SKILL.md
├── agents/                # Plugin agents
│   └── agent.md
├── hooks/                 # Plugin hooks
│   └── hooks.json
└── .mcp.json              # Plugin MCP config
```

### Plugin Manifest

```json
{
  "name": "my-plugin",
  "description": "A plugin for...",
  "version": "1.0.0",
  "author": { "name": "Author Name" },
  "homepage": "https://example.com",
  "repository": "https://github.com/user/repo"
}
```

### Loading a Plugin

```bash
# From a local directory (also accepts a .zip archive)
claude --plugin-dir ./my-plugin

# Straight from a URL
claude --plugin-url <url>

# Install from the marketplace
/plugins install <plugin-name>
```

### Managing Plugins

```
/plugins              # Browse and manage (the Discover tab suggests plugins matching the current directory)
/reload-plugins       # Reload plugins without restarting
```

```bash
claude plugin prune              # Remove orphaned auto-installed plugin dependencies
claude plugin uninstall --prune  # Uninstall and cascade-remove its orphaned deps
```

### New in v2.1.191

- `claude plugin init <name>` scaffolds a plugin under `.claude/skills`; plugins there auto-load (no marketplace).
- `/plugin list` lists installed plugins (`--enabled` / `--disabled`).

### New in v2.1.221

- **Installs activate immediately when safe** — a plugin installed from `/plugin` starts working right away instead of always waiting for `/reload-plugins`.
- **`/plugin install` retries on a stale catalog** — it refreshes the marketplace catalog and tries again before reporting a plugin as not found.
- **`skills` accepts `"."`** — point a plugin's `skills` path at the plugin root; the root-level `SKILL.md` validation error now suggests it too.
- **`claude plugin validate` warns about unusable names** — it flags a marketplace or plugin name that Claude Desktop's managed marketplace sync would reject.

### New in v2.1.224

- **`archive` plugin source** — install a plugin from a zip served over HTTPS, with no git and no npm involved; pin the download to an expected SHA-256 to verify what you install.

> **Manifest note:** a plugin manifest can declare `"defaultEnabled": false` to ship disabled by default.

### New in v2.1.229

- **`command` marketplace source** — a marketplace can point at a local command (for example an IDE) that prints the plugin directory. The path is re-resolved at the start of every session and applied without restarting Claude Code; with `mode: "link"` the directory is used in place instead of being copied.

### New in v2.1.232

- **GitLab marketplaces** — bare `gitlab.com` repo URLs, including nested subgroups, now clone the same way `github.com` URLs do, and a clone auth failure names your actual git host in the hint.
- **`additionalMarketplaces` / `allowedMarketplaces`** — friendlier aliases for the `extraKnownMarketplaces` and `strictKnownMarketplaces` settings.
- **`/plugin install plugin@marketplace` refreshes the marketplace first** — a plugin published after your last refresh installs without a manual marketplace update.

### New in v2.1.238

- **`headersHelper` on a url marketplace or a catalog entry** — it runs a command that mints HTTP headers (for example a short-lived token) used for catalog fetches and same-origin archive fetches.
- **A catalog entry's `headersHelper` runs only on install or update** — of that one plugin, and only after its command is shown to you; `claude plugin install` / `claude plugin update` ask `[y/N]` first (or pass `-y`). See [[02-cli-commands]].

### New in v2.1.239

- **Plugins synced from claude.ai show as `name@synced`** — in cloud sessions they work with `claude plugin enable/disable <name>@synced`, and never override a same-named plugin you installed yourself.

### New in v2.1.259

- **`--json` on `claude plugin validate`** — prints a machine-readable validation report, handy for scripts and CI. See [[02-cli-commands]].

### New in v2.1.260

- **`/reload-plugins` works in headless sessions** — it now appears in the Claude Code Desktop and SDK command lists. See [[16-headless-mode]].

### New in v2.1.265

- **`--plugin-dir` accepts a folder of plugins** — point it at a parent folder and every child folder with a manifest loads; children added or removed while Claude is running are picked up. See [[02-cli-commands]].

### New in v2.1.273

- **Signing in asks for your claude.ai plugins too** — signing in with a Claude account now also requests access to the plugins on your claude.ai account.

### New in v2.1.275

- **Plugins enabled on claude.ai sync to the terminal** — a session signed in with that Claude account picks up the plugins turned on in your claude.ai account; opt out with `syncClaudeAiPlugins: false`. See [[06-configuration]].
- **`/plugin install <plugin> --marketplace <source>`** — installs a plugin from a named marketplace, offering to add that marketplace first when it isn't added yet. See [[03-slash-commands]].

### New in v2.1.280

- **Marketplace names that imitate a reserved one are refused** — a marketplace whose name imitates a reserved marketplace name is rejected when added, and stops loading if it was already added.
- **A plugin's recorded commit survives an update** — updating a plugin from a GitHub repository or git URL that tracks a branch or tag no longer leaves `installed_plugins.json` pinned to the install-time commit, and `claude plugin update` no longer moves a plugin to version "unknown" when the official marketplace's snapshot file is a link or too large.
- **An off skill is no longer shown as broken** — a skill you switched off shows a dim ◯ in `/plugin` and `/skills`, instead of the red ✘ used for a plugin that failed to load. See [[11-skills]].

### New in v2.1.281

- **`claude plugin validate` checks MCP servers** — it reports `.mcp.json` entries that would be silently dropped at load, undeclared `${user_config.*}` references, and insecure URLs. See [[09-mcp-servers]].
- **Unquoted `${CLAUDE_PLUGIN_ROOT}` warning** — `claude plugin validate` warns when a shell-form hook leaves `${CLAUDE_PLUGIN_ROOT}` unquoted (it breaks on plugin paths with spaces), and plugin hook-failure errors now name the offending plugin.

### New in v2.1.285

- **`claude plugin configure <plugin>`** — shows a plugin's options and which are unset, or saves new values read from stdin with `--values-stdin`. See [[02-cli-commands]].
- **`claude plugin install --config <server>.<key>=<value>`** — sets a bundled `.mcpb` MCP server's own settings at install time, so it starts without visiting `/plugin` → Configure. See [[09-mcp-servers]].
- **Unconfigured `.mcpb` servers are no longer skipped silently** — `/plugin`, the install message and `claude plugin install` say when a bundled `.mcpb` MCP server still needs configuration and point to Configure.

### New in v2.1.286

- **Stricter npm plugin sources** — plugin installs refuse npm sources that are git repositories or folders, and install plugin dependencies only from registry packages.
- **Clearer errors for a refused marketplace** — plugin errors for a marketplace Claude Code refuses to load now say why and how to fix it instead of "not found".

### New in v2.1.287

- **Claude Mods** — plugins may now modify deeper behavior.
- **"You should know" built-in mod** — a side agent watches your back and flags things you or Claude might miss; turn it on with `/plugin enable cc-plugin-you-should-know@builtin` (first-party sessions with telemetry on).
- **Plugin listings note missing dependencies** — and updating a plugin now retries an install that did not finish; marketplace errors say in plain words why a marketplace was ignored or refused and what to do.

### New in v2.1.288

- **`$.ui.selection()` for mods** — returns the text you last selected in fullscreen mode and, when the selection lies within one transcript row, that row.
- **Plugin LSP `requestTimeout`** — LSP tool calls now time out after 60s instead of hanging when a language server uses dynamic capability registration or stops responding; set a per-server `requestTimeout` to change it.
- **GitHub-source installs fall back to HTTPS** — `claude plugin install` on macOS and Linux machines with no GitHub SSH key now clones over HTTPS and prints a notice.

### New in v2.1.289

- **`agent.spawn` for teammates** — a mod can now spawn teammates through `agent.spawn`.
- **One agent id across plugin hook events** — a plugin sees the same agent id for a given agent in every hook event, so it can correlate events instead of matching by name.
- **`idle` and `waiting` states in `$.agent.list()`** — the agent list now reports when an agent is idle or waiting, alongside the states it already returned.

### New in v2.1.290

- **`serverToolUses` in a mod's `turn.step` result** — the tool calls the API ran itself (the advisor), each with its id, name, input, start and end.
- **`agentId` on the plugin hooks `tool.check` event** — a hook can tell a subagent's permission check from the main session's.
- **`ceiling` in `tool.check`** — the question and verdict a mod's `tool.check` hook reads now name the approval an organization requires for a tool.
- **`ThemeKey` and `Color` types** in the plugin hooks typings, so an editor lists the theme colors a mod's drawing can name.
- **`claude plugin validate` lists gating hooks** — each hook a mod registers at a gating site is listed with whether it has a `.catch` (`gatingHooks` under `--json`).
- **Plugin hooks clip long text** — long text is now clipped and logged instead of being refused or dropped silently; a `$.process.spawn` denied by another mod after the child ran now says the call ran and a plugin withheld its result.

### New in v2.1.292

- **`claude plugin install --marketplace <source>`** — adds the marketplace if needed, under the same policy checks as `claude plugin marketplace add`, then installs the plugin from it.
- **`prompt.autocomplete` event** — a mod hooks it to add its own rows to the prompt box's autocomplete list.
- **Prompt caching in `$.model.complete`** — `prompt` and `system` take blocks of text, and `cache: true` on a block caches the request up to it.
- **Workflow agents in `agent.spawn`** — the mod hook now sees workflow agents, with their run and index, so a mod can refuse them.
- **`claude plugin test` no longer passes silently** — a failed `expect` inside a hook the test registered, or a stub answer the engine refuses, now fails the test.

### New in v2.1.293

- **`isDeferred` in `$.tool.register`** — `false` lists a mod tool's schema in the prompt from the start instead of behind tool search.
- **`mock.session` in `claude plugin test`** — tests for mods that call `$.session.append` can read the appended rows back.

### New in v2.1.299

- **`claude plugin eval --disallow-tools`** (and a `disallowed_tools` case field) keeps specific built-in tools, such as Agent, out of eval runs; a run that ends on an API error now scores 0 and makes the suite exit 1.
- **Managed-settings mods get more** — `$.prompt.media` lets a `prompt.submit` hook read an attached image or document's bytes; `$.session.identity()` says how the session is signed in.
- **Mod UI** — `Text` gains `size`, `weight`, `mono` and `tabular` (`bold` is deprecated in favor of `weight`); `Box` gains named spacing steps `xs` to `xl`.
- **`/plugin` and `claude plugin validate` name skipped mod hooks** where an organization manages Claude Code.

### New in v2.1.300

- **`virtualText` in a mod's prompt decorations** — text drawn in the prompt box that never enters the draft or the submitted prompt.
- **`$.ui.view({ agentId })`** — shows an agent's transcript in the main view when you ask; `$.ui.view({})` goes back.
- **`dir` prop on a mod's `Text`** — for right-to-left text: on Windows and in VS Code's terminal its rows read in that direction and sit flush right.
- **`agent.spawn` can rewrite workflow agents** — the hook can now change a workflow agent's `prompt` and `model`; before, it could only refuse them. See [[39-dynamic-workflows]].
- **`prompt.change` mod hook** — raised when the prompt box's text changes without a typed edit: a recalled history entry, a clear, an undo, or a plugin's fill.

### New in v2.1.301

- **`rows` on a mod's `Input`** — a multi-line text field in the terminal: Enter submits, Shift+Enter or a backslash before Enter starts a new line.
- **Richer trees above the question dialog** — in VS Code and the desktop and mobile apps a mod's tree can hold Markdown and up to 48 rows; the terminal keeps 12 plain rows.
- **A mod hook's `.catch` runs only when the hook throws or times out** — events raised beneath the hook's own calls now skip that hook without asking its `.catch`.
- **`$.env.set` resolves with a result** — `{}` once the variable is set or unset, or `{ deny }` saying why when the write is not made.

### New in v2.1.304

- **`decider: "person"` in a mod's `tool.check` answer** — only the permission dialog or a host's callback can approve the ask; where nobody can be asked it is refused with the mod's reason. See [[05-permissions]].
- **`e.isReadOnly` on the `tool.check` event** — set when the tool call is read-only.
- **`settings.read` hooks see each settings layer** — they receive every layer and rewrite the merged settings, so a managed mod can make an organization's setting a ceiling, including the `cleanupPeriodDays` the retention sweep uses. See [[06-configuration]].
- **Skipped mod hooks are named in the transcript** — when a plugin that runs first skips one of your mod's hooks, a transcript line names the event and the plugin.
- **`claude plugin validate` no longer predicts where a mod's hooks run** — those notes were removed.

### New in v2.1.305

- **Path-mounted Claude Desktop plugins lose `allowed-tools` under `allowManagedPermissionRulesOnly`** — when your organization's managed settings set it, plugins that Claude Desktop mounts by path no longer keep their `allowed-tools`. See [[05-permissions]].

### New in v2.1.323

- **`engines["claude-code"]` in `plugin.json`** — plugins outside their stated Claude Code version range are not installed, updated or loaded, and install and update pick the newest version that fits.
- **`claude plugin validate` type-checks a plugin's TypeScript hooks module** — each finding is a warning, and `--strict` fails on it. It also lists the `$` nouns a mod's `engine.create` hook adds, withholds or replaces.
- **Hook `engine.create` by name** — a `*`, namespace or negated hook on `engine.create` now only observes; to add or withhold a `$` noun, hook `engine.create` by name. `claude plugin validate` fails a mod whose `engine.create` hook isn't written in the one accepted form; installed mods keep loading.
- **`tool.list` hooks apply everywhere** — the tools they add or remove apply to the model and every agent.
- **`unsetOptionCount` in `claude plugin install --json`** — how many `userConfig` options are not yet set.
- **Plugin `agent` setting deprecated** — it still applies, and now warns at startup, in `claude plugin list` and in `claude plugin validate`.

### New in v2.1.325

- **Plugin MCP bundles (`.mcpb`, `.dxt`) unpack under the plugins directory** — not `.mcpb-cache` in the plugin's folder, so read-only plugin folders load; one fetched by URL downloads again once.
- **`pluginDigests` deprecated and ignored** — plugins of a remote marketplace that managed settings declare, enable and list in `prependPlugins` or `appendPlugins` now count as the organization's.
- **Unsafe paths and links** — plugin loading skips, and `claude plugin validate` reports, some unsafe paths and links in a plugin's folder.
- **Nested skills in `--plugin-dir` plugins** — `.claude/skills` folders in `--plugin-dir` plugins no longer load from a session started above them; start Claude Code in the plugin folder instead.
- **Marketplace `ref` accepts any full commit ID on a branch or tag** — clients before 2.1.325 can't clone such a pin, so a marketplace pinned this way stops loading there.
- **`ALL_PROXY`-only setups use a CONNECT tunnel** for plugin marketplace and plugin downloads; a proxy that refuses CONNECT now fails them.

### New in v2.1.326

- **Malformed `plugin.json` display fields no longer block a plugin** — enabled plugins that were refused for a malformed display field such as `author` or `homepage` now load, with their hooks and MCP servers; `/plugin` and `claude plugin list` note the ignored field. Administrators should check the plugins they deploy.
- **Uninstall deletes extracted MCP bundle files** (`.mcpb`, `.dxt`) unless another plugin uses the same bundle.
- **Some worktree sessions skip some plugin settings** — a notice names what was skipped.
- **`/plugin` uninstall, remove and switch questions are lists** answered with the arrow keys and Enter, or Esc to cancel; `y`, `n` and `u` no longer answer them.
- **Mod UI props** — `overflowX="scroll"` on a mod's `Box`, and `maxLines` and `wrap="clip"` on its `Text`.

### New in v2.1.330

- **easel, a built-in chart mod** — draws charts when asked and under MCP metrics results, on Pro, Max and, where available, Team and Enterprise, on macOS and Linux; turn automatic charts off in `/config`.
- **`commandPrinted` and `commandFailed` in `claude plugin install --json`** — `commandPrinted` is true when the plugin's install command wrote to stderr; `commandFailed` when it exited with an error, was killed or timed out.
- **Marketplace notices in cloud and self-hosted runner sessions** — when a plugin marketplace can't be fetched because its repository isn't one of the session's, and, on self-hosted runners, when Anthropic-managed git refuses a plugin's own repository (naming the plugin and what to do). See [[41-background-agents]].

### New in v2.1.331

- **`optionalDependencies` in plugin manifests** — plugins that install with the plugin listing them, but can be disabled or uninstalled on their own. The plugin auto-update notice names plugins it newly installs as dependencies, separately from updated ones.
- **Coming change: managed marketplaces auto-update by default** — in a future release, on or after November 30, 2026, plugin marketplaces in managed `extraKnownMarketplaces` will auto-update by default; set `"autoUpdate": false` on an entry to opt it out. See [[06-configuration]].

### New in v2.1.333

- **`claude plugin validate` shows more** — a `Runs` list of the commands and servers a plugin's or marketplace's own files name; `--json` adds the names a mod registers (marking calls that may register other names); it also lists mods whose `ui.key` hook may take Enter in the prompt box.
- **`/plugin` additions** — a Built-in tab listing built-in plugins by group (and the ones your organization's settings lock on or off), a `Used by` row listing the mods that call a noun a mod provides, and a warning naming the folders when two plugin skill folders get the same name. See [[03-slash-commands]].
- **Mod API additions (highlights)** — `$.session.load` plus a vetoable `session.load` event for `/resume`, `/clear`, `/branch` and `/rewind`; a `session.state` event (busy, waiting, idle); the `ui.key` event; `$.ui.render`; `$.model.stream`, and `schema`/`thinking` on `$.model.complete`; `$.http.stream`; `$.fs.remove`, `$.fs.rename`, `$.fs.copy` and compare-and-set (`ifVersion`) on `$.fs` and `$.store`; `lasts: "transcript"` on `$.state.set`; tool traits on `$.tool.register`; `dispose()` on register calls; `$.session.waitUntil` (up to 30 seconds at exit in `-p` and SDK runs); `wait: false` and `consent` on `$.prompt.submit`; `Ask` and `Placeholder` render sites; `promptCache` in `$.session.usage()`. Mods can also send records to OpenTelemetry as `claude_code.plugin_event` — see [[06-configuration]].
- **Mod behavior changes** — `/compact` output now reaches `session.append` by door `compaction`, which breaks mods matching it on door `command`; `next.origin` on a mod's own `$` calls adds `pluginId` (and `isOfficial`), so mod tests comparing that origin exactly need the new fields; `session.end` fires when Claude Code restarts itself and, with reason `unload`, when the mod's plugin is turned off or uninstalled.

### New in v2.1.334

- **Full-terminal mod panes** — `placement: "full"` lets a mod's pane fill the terminal in fullscreen mode until you press Esc, and `Client` `autoFocus` makes its `Client` take keys from the start.

### New in v2.1.335

- **Cloud sessions load plugins and mods from a repository's `.claude/skills`** — a hook that reaches out of its plugin's folder with `../` fails there and can block shell commands.
- **Mods can call `on()` inside their `session.start` hook** — so hooks can be registered based on a fetch or MCP call.
- **`session.stop` mod event adds `source` and `via`** — saying who sent the Stop and how it arrived.
- **`claude plugin list --json` adds `requiredByOrganization`** — for plugins your organization requires.
- **Plugins fetched during a headless first start** (`-p`, Agent SDK) may not load until a later start or an SDK reload. See [[16-headless-mode]].

### New in v2.1.336

- **Mod API: `$.process.open` and `view.isScrolledBack`** — hold a long-lived child process, and tell when the fullscreen transcript is scrolled away from the bottom.
- **`claude plugin validate` warns about files in a plugin's `bin/` folder** — claude.ai refuses such plugins; `--strict` now fails on them.

### New in v2.1.337

- **`/plugin install <git address>`** — in the terminal, type or paste a `git@`, `https://` or `owner/repo` address to install a plugin and use it right away.
- **Mod API highlights** — `overflowY="scroll"` for a pane, unbound chords in `ui.key`, a spinner for a running `Progress`, clickable file paths in a mod's Markdown, and picture cards (a `Button` can hold `Box` and `Image` elements as one control).
- **Plugins installed elsewhere load without `/reload-plugins`** — an open session picks up plugins installed by `claude plugin install` in another terminal or by a SessionStart hook.
- **Blocked plugins refuse options** — `claude plugin configure`, `claude plugin install --config` and `/plugin install` refuse options for a plugin your organization blocks.

### New in v2.1.339

- **`/plugin install <name>@<marketplace>`** — installs at user scope right away when you type it, instead of opening the details screen.
- **Open sessions load newly installed plugins on their own** — instead of asking or waiting for `/reload-plugins`.
- **Mod API** — `$.model.complete` and `$.model.stream` accept messages, tools and a `from` option (`from` continues a conversation from its cached prefix); a mod's own code now runs without a JIT.

### New in v2.1.340

- **Third-party marketplace listing edits** — most now reach you only with a new plugin version or a reinstall.

### New in v2.1.346

- **Warning when a plugin's saved options or secrets may not have been deleted** — from `claude plugin uninstall` and `/plugin`, with what to do next.
- **`claude plugin validate` reports files in a plugin's `bin/` folder as a note, not a warning** — so `--strict` no longer fails on them.

### New in v2.1.347

- **Warning when a plugin's saved options or secrets can't be deleted** — when removing a plugin marketplace or running `claude plugin prune`.
- **Mods keep routine lines out of the transcript** — such as loads and reloads; failures still show.

### New in v2.1.348

- **Marketplace updates keep your own unpushed changes** — changes in the marketplace's folder go to `~/.claude/plugins/.trash` for a while instead of being deleted.
- **Mods: `ui.offer` also fires before a prompt suggestion is generated** — so that a mod can decline it; match `place: "toast"` to hear only toasts.

### New in v2.1.349

- **Claude Platform, a built-in plugin** — searches the Claude API docs as you build, on Pro, Max and Ultra in interactive terminal sessions; turn it off in `/plugin`.
- **Interactive sessions no longer load uninstalled plugins from a project's `enabledPlugins`** — when its `extraKnownMarketplaces` are set up. Install them, or run `/reload-plugins`.
- **Startup no longer downloads some plugins from your own `enabledPlugins`** — when only the project declares the plugin's marketplace, or the project sets custom environment variables; run `claude plugin install`.

### New in v2.1.352

- **`pluginRedirects` managed setting** — organizations can move users from a plugin to a vetted copy in a marketplace they manage, keeping its enabled state and non-secret options.
- **`claude plugin list --json` shows `${user_config.*}` placeholders for a plugin's `.mcpb` or `.dxt` server** — as it does for other plugin servers.

### New in v2.1.353

- **Mods: `{ asApp: true }` option on `$.mcp.call`** — calls MCP tools marked app-only (`_meta.ui.visibility: ["app"]`), which stay hidden from the model.
- **`claude plugin disable --all` leaves default-on built-in plugins alone** — if an earlier run turned one off, run `claude plugin enable cc-plugin-<name>@builtin`.
- **VS Code: `/plugin install <plugin>@<marketplace>` and `/plugin install <plugin> --marketplace <source>`** — open that plugin's install step.

### New in v2.1.354

- **Plugins installed from npm need npm 7 or later** — a wrapper around `npm` has to pass on `NODE_OPTIONS` and stay in the same folder.

---

---

## Navigation

- ⬅️ Previous: [[17-ide-integration]]
- ➡️ Next: [[19-session-management]]
- 🏠 Index: [[README]]
- 🌐 Other language: [[../th/18-plugins]]
