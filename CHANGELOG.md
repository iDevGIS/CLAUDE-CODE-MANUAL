# Changelog

บันทึกการเปลี่ยนแปลงทั้งหมดของ **CLAUDE-CODE-MANUAL** จะถูก track ที่ไฟล์นี้

รูปแบบยึดตาม [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
และ versioning ใช้ [Semantic Versioning](https://semver.org/spec/v2.0.0.html)

> **Versioning Policy**
> - **MAJOR** — ปรับโครงสร้างใหญ่ / เปลี่ยนชื่อไฟล์หลัก / breaking ของผู้อ่าน (link เก่าใช้ไม่ได้)
> - **MINOR** — เพิ่มหัวข้อใหม่ / เพิ่มไฟล์ guide / เพิ่ม feature ใหม่ของคู่มือ
> - **PATCH** — แก้ typo / ปรับสำนวน / อัปเดตตัวอย่างเล็กน้อย / fix link

---

## [Unreleased]

### Planned
- ใส่ภาพประกอบ / diagram สำหรับ Hooks lifecycle และ Agent Team flow
- Sync เนื้อหา TH ↔ EN เมื่อมี Claude Code version ใหม่
- เพิ่ม CI/CD integration recipes (GitHub Actions, GitLab CI)
- ขยายหัวข้ออื่น ๆ ให้อธิบายระดับเดียวกับ chapter 02 (per-flag deep-dive + examples + pitfalls)
- ถ่าย screenshot ของ Claude session จริงเพื่อแทน mockup ใน ProjectEx
- ProjectEx2: ทำ walkthrough deck (.pptx) เหมือน ProjectEx + ถ่าย screenshot จริงของ session
- ตัวอย่าง MCP server ใน slash command (เช่น `/docs` ใช้ `mcp__github__get_pull_request`)

---

## [1.135.0] — 2026-12-24

### Compatibility
- **Claude Code:** `v2.1.358+`

### Added
- **ch.05 Permissions** — section "New in v2.1.358": บน Windows auto mode ตรวจ `rm` ใน Git Bash ที่ไม่ได้เขียนเป้าหมายไว้ตรง ๆ แทนการถามหรือปฏิเสธ
- แถว What's new ของ v2.1.358 ใน README.md + README.EN.md

### Changed
- Version strings bump `2.1.357` → `2.1.358` (welcome banner, npm pin, ตัวอย่างใน tutorial, compatibility ของ ProjectEx2, badge/version ใน README.md + README.EN.md) — heading "New in" และ version stamp ประวัติคงไว้ตามเดิม

### Why
- Claude Code `v2.1.358` มีการเปลี่ยนแปลงข้อเดียวตาม changelog ทางการ คือพฤติกรรมของ auto mode บน Windows — ไม่มี model/คำสั่ง/flag/setting/env var ใหม่

---

## [1.134.0] — 2026-12-23

### Compatibility
- **Claude Code:** `v2.1.357+`

### Changed
- Version strings bump `2.1.356` → `2.1.357` (welcome banner, npm pin, ตัวอย่างใน tutorial, compatibility ของ ProjectEx2, badge/version ใน README.md + README.EN.md) — heading "New in" และ version stamp ประวัติคงไว้ตามเดิม

### Why
- Claude Code `v2.1.357` มีแค่ "Bug fixes and reliability improvements" ตาม changelog ทางการ — ไม่มี model/คำสั่ง/flag/setting/env var ใหม่ จึงไม่มี section "New in" เพิ่ม แค่ sync เลขเวอร์ชันให้ตรงกับ npm latest

---

## [1.133.0] — 2026-12-23

### Compatibility
- **Claude Code:** `v2.1.356+`

### Changed
- Version strings bump `2.1.355` → `2.1.356` (welcome banner, npm pin, ตัวอย่างใน tutorial, compatibility ของ ProjectEx2, badge/version ใน README.md + README.EN.md) — heading "New in" และ version stamp ประวัติคงไว้ตามเดิม

### Why
- Claude Code `v2.1.356` มีแค่ "Bug fixes and reliability improvements" ตาม changelog ทางการ — ไม่มี model/คำสั่ง/flag/setting/env var ใหม่ จึงไม่มี section "New in" เพิ่ม แค่ sync เลขเวอร์ชันให้ตรงกับ npm latest

---

## [1.132.0] — 2026-12-22

### Compatibility
- **Claude Code:** `v2.1.355+`

### Changed
- Version strings bump `2.1.354` → `2.1.355` (welcome banner, npm pin, ตัวอย่างใน tutorial, compatibility ของ ProjectEx2, badge/version ใน README.md + README.EN.md) — heading "New in" และ version stamp ประวัติคงไว้ตามเดิม

### Why
- Claude Code `v2.1.355` มีแค่ "Bug fixes and reliability improvements" ตาม changelog ทางการ — ไม่มี model/คำสั่ง/flag/setting/env var ใหม่ จึงไม่มี section "New in" เพิ่ม แค่ sync เลขเวอร์ชันให้ตรงกับ npm latest

---

## [1.131.0] — 2026-12-22

### Compatibility
- **Claude Code:** `v2.1.354+`

### Added
- **ch.03 Slash Commands** — section "New in v2.1.354": `Shift+Up/Down` ปรับ effort · effort เริ่มที่ medium บน Opus 5.6 / Sonnet 5.6 (ค่าเดิมของ 5.5 ไม่ตามมา) · `/goal` รับได้ 8,000 ตัวอักษร · `/rewind` คง permission mode · `/fast` บน Agent Platform สลับไป Opus 5.6 · `/doctor prompt-audit` ตรวจ memory · `/status` เตือน `MEMORY.md` เกิน 200 บรรทัด / 25KB
- **ch.05 Permissions** — section "New in v2.1.354": `sandbox.filesystem.ask` · @-mention ไม่รวม symlink ที่ชี้ออกนอกโปรเจกต์ (เพิ่มกฎ `Read` allow) · ถอดบรรทัด "Sandbox blocked" · prompt sandbox คลิกได้ใน fullscreen · session Bedrock ที่ย้ายไป Sonnet 5.6 เริ่มใน auto mode (`disableAutoMode`)
- **ch.06 Configuration** — section "New in v2.1.354": Opus 5.6 / Sonnet 5.6 เป็น default · ค่า 5.5 ที่บันทึกไว้ย้ายไป 5.6 · Enterprise เปิดผ่าน admin (default ยังเป็น Opus 5.5) · default Opus ต้องมี data retention · fast mode Opus 5.6 บน Google Cloud + `"fastMode": true` ใน `--settings` · default บน Agent Platform / Bedrock / Foundry / Mantle · `sonnet`/`opusplan` บน Bedrock = Sonnet 5.6 (to-do list ปิด) · `model: opus|sonnet|haiku` ของ skill บน cloud · gateway `auto_include_builtin_models` คงที่ 5.5 · `enforceAvailableModels` · (breaking) `CLAUDE_CODE_EXTRA_BODY` thinking `disabled`/`between_tools` กับ Sonnet 5.6 · `forceLoginOrgUUID` + `forceRemoteSettingsRefresh`
- **ch.09 MCP** — section "New in v2.1.354": ส่งไฟล์ในเครื่องให้ connector + บันทึกไฟล์จาก connector ลง `connector-downloads` (File transfers) · sign-in MCP จบจาก browser อีกครั้ง · ข้าม connector ที่ใช้ชื่อสงวน
- **ch.10 Hooks** — section "New in v2.1.354": `mcp_tool` hook retry แทนบล็อก (`"onFailure": "block"`) · managed `PostToolUse` เปลี่ยน error เป็นสำเร็จไม่ได้ · revert `SubagentStop` บล็อก structured output ของ 2.1.353
- **ch.18 Plugins** — section "New in v2.1.354": plugin จาก npm ต้องใช้ npm 7+
- **ch.23 Environment Variables** — แถวใหม่ `CLAUDE_CODE_HORIZONTAL_SCROLL`, `VERTEX_REGION_CLAUDE_5_6_OPUS` / `VERTEX_REGION_CLAUDE_5_6_SONNET`
- README / README.EN — แถว What's-new (v2.1.354)

### Changed
- **Model lineup** — Claude Opus 5.6 (`claude-opus-5-6`) และ Claude Sonnet 5.6 (`claude-sonnet-5-6`) เป็น default Opus / Sonnet ตัวใหม่: เพิ่มแถวใน lineup ของ ch.06 (atomic) โดย Opus 5.5 = "default ตัวก่อน 2.1.280–2.1.353" และ Sonnet 5.5 = "default ตัวก่อน 2.1.284–2.1.353" · แก้ตัวอย่าง `--model opus` / `--model sonnet` ใน ch.02 · ตารางเลือกโมเดลใน ch.25 · "Applies to" ใน ch.26 · แถว lineup + บรรทัด lineup ใน README / README.EN · หมายเหตุ fast mode ใน ch.06 / ch.21 (section "New in" เก่าของ Opus 5.5 / Sonnet 5.5 คงไว้เป็นประวัติ)
- Version strings bump `2.1.353` → `2.1.354` (welcome banner, npm pin, ตัวอย่างใน tutorial, compatibility ของ ProjectEx2, badge/version ใน README.md + README.EN.md) — heading "New in" และ version stamp ประวัติคงไว้ตามเดิม

### Why
- Claude Code `v2.1.354` เปลี่ยน default Opus / Sonnet เป็นรุ่น 5.6 พร้อมเปลี่ยนพฤติกรรมฝั่ง cloud provider, effort และ fast mode หลายจุด และเพิ่มการส่ง/บันทึกไฟล์ผ่าน connector, `sandbox.filesystem.ask`, env var ใหม่ — ข้าม bug fix, UI polish, รายการเฉพาะ VS Code / Remote Control / Code Review / self-hosted runner

---

## [1.130.0] — 2026-12-19

### Compatibility
- **Claude Code:** `v2.1.353+`

### Added
- **ch.02 CLI** — section "New in v2.1.353": `earlier_results` ใน `claude -p --output-format json` · `claude doctor` มีส่วน Claude in Chrome + warning path sandbox แบบ Windows / managed `sandbox.enabled: false` · `claude plugin disable --all` ไม่แตะ built-in plugin ที่เปิดเป็นค่าเริ่มต้น · native install ไม่ถอยตาม release channel (ตั้งแต่ 6 ม.ค. 2027) · self-hosted runner: `claude self-hosted-agent-proxy`, `--hide-token-from-sandbox`, (breaking) git read บน split index / submodule
- **ch.05 Permissions** — section "New in v2.1.353": `ctrl+x d` · auto mode เห็นกฎ `permissions.deny` / `autoMode.soft_deny` / `autoMode.hard_deny` · dialog folder trust สั้นลง · คำถาม network ของ sandbox แบบใหม่ + "always allow" จบทันทีเมื่อลบ rule · ขออนุมัติเมื่อ gateway เปิด `sandbox.autoAllowBashIfSandboxed` · ปฏิเสธ `find` ที่มีทั้ง `-prune` และ `-delete`
- **ch.06 Configuration** — section "New in v2.1.353": คำเตือนปลดระวาง Claude Opus 4.1 · user settings ชนะ project settings สำหรับ `disableAllHooks` / `disableSkillShellExecution` / `skipWebFetchPreflight` · `x-api-key` กับ `ANTHROPIC_AUTH_TOKEN` · toggle "Reduce motion" และ "Show previews in local notifications" ใน `/config` · thumbnail / dim dialog / รหัส `U+` ใน fullscreen
- **ch.09 MCP** — section "New in v2.1.353": Skills จาก MCP server เป็น GA · ยืนยัน sign-in MCP จากลิงก์ · `mcp_tool` hook กับ `"onFailure": "continue"`
- **ch.10 Hooks** — section "New in v2.1.353": `mcp_tool` hook บล็อกเมื่อ server หลุด (`onFailure`) · `SubagentStop` บล็อก `SubagentHandback` ได้ · `disableAllHooks` ใน user settings ชนะ project settings
- **ch.18 Plugins** — section "New in v2.1.353": Mods `$.mcp.call` option `{ asApp: true }` · `claude plugin disable --all` · VS Code `/plugin install <plugin>@<marketplace>`
- **ch.39 Dynamic Workflows (atomic)** — section "New in v2.1.353": workflow ไปต่อเองหลัง restart ใน cloud / Remote Control
- **ch.23 Environment Variables** — แถวใหม่ `CLAUDE_CODE_IMAGE_THUMBNAILS`, `CLAUDE_CODE_DIM_BEHIND_DIALOGS`, `CLAUDE_CODE_SHOW_HIDDEN_CHARACTERS`
- README / README.EN — แถว What's-new (v2.1.353)

### Changed
- Version strings bump `2.1.352` → `2.1.353` (welcome banner, npm pin, ตัวอย่างใน tutorial, compatibility ของ ProjectEx2, badge/version ใน README.md + README.EN.md) — heading "New in" และ version stamp ประวัติคงไว้ตามเดิม

### Why
- Claude Code `v2.1.353` ทำให้ Skills จาก MCP server เป็น GA และเพิ่ม/เปลี่ยน flag, setting, env var หลายตัว (`earlier_results`, `ctrl+x d`, `onFailure` ของ `mcp_tool` hook, `$.mcp.call` `asApp`, env var แสดงผล fullscreen 3 ตัว) — ข้าม bug fix, UI polish, รายการเฉพาะ web / Code Review

---

## [1.129.0] — 2026-12-18

### Compatibility
- **Claude Code:** `v2.1.352+`

### Added
- **ch.02 CLI** — section "New in v2.1.352": คำถาม folder trust ของ `claude remote-control` / `claude ultrareview` เป็นเมนูเริ่มที่ No · self-hosted runner (breaking): ข้อความ log ใหม่ (`NOT delivered` / `never acked`), `EnterWorktree` ปฏิเสธ submodule หรือ repo ที่ไม่ได้เริ่มด้วย, log warning ใหม่ของ managed config
- **ch.03 Slash Commands** — section "New in v2.1.352": `/code-review --stack` · `/code-review` ใน `claude -p` และ VS Code ซ่อน finding เล็ก (`--include-nits` / `--include-pre-existing`) · `/diff` แยกแท็บตาม repository · `/mcp` แสดง server ใน `.mcp.json` ที่รออนุมัติ/ถูกปฏิเสธ · warning ใหม่ของ `/doctor`
- **ch.05 Permissions** — section "New in v2.1.352": กฎ deny/ask ระดับ parameter ของ MCP tool · `sandbox.network.allowLocalPorts` · auto mode บล็อก recursive delete ที่ติดธงแม้มี ask rule · `NODE_USE_ENV_PROXY=1` ใน sandbox
- **ch.06 Configuration** — section "New in v2.1.352": managed setting `pluginRedirects` · fast mode บน Claude Models on Google Cloud · `wheelScrollAccelerationEnabled` ปิดเป็นค่าเริ่มต้นใน Terminal.app/Ghostty/Rex · proxy ควร match prefix `/v1/messages` · default ของ Claude apps gateway · auto-compact 500K ใน Claude Desktop บน third-party provider · warning `CLAUDE_CONFIG_DIR` ที่ขึ้นต้นด้วย `~`
- **ch.09 MCP** — section "New in v2.1.352": กฎระดับ parameter · `/mcp` แสดง server ที่รออนุมัติ · subscribe event ไม่หมดอายุหลัง 30 นาที · ถอด XAA sign-in · `OTEL_LOG_TOOL_NAMES`
- **ch.10 Hooks** — section "New in v2.1.352": `PostToolUse` เห็นผลสำเร็จว่างสำหรับคำสั่งที่ถูกย้ายไปเบื้องหลัง
- **ch.11 Skills** — section "New in v2.1.352": `/claude-api` รองรับ Rust
- **ch.12 Subagents + ch.41 Background Agents (atomic)** — section "New in v2.1.352": คำสั่งที่รันเกินหนึ่งนาทีย้ายไปเบื้องหลังเมื่อ subagent มีข้อความ · safety check ของ auto mode อ่านข้อความล่าสุด (เฉพาะ ch.12)
- **ch.18 Plugins** — section "New in v2.1.352": `pluginRedirects` · `claude plugin list --json` แสดง placeholder `${user_config.*}` ของ server `.mcpb` / `.dxt`
- **ch.23 Environment Variables** — แถวใหม่ `OTEL_LOG_TOOL_NAMES`
- README / README.EN — แถว What's-new (v2.1.352)

### Changed
- Version strings bump `2.1.351` → `2.1.352` (welcome banner, npm pin, ตัวอย่างใน tutorial, compatibility ของ ProjectEx2, badge/version ใน README.md + README.EN.md) — heading "New in" และ version stamp ประวัติคงไว้ตามเดิม

### Why
- Claude Code `v2.1.352` เพิ่มคำสั่ง/flag/setting/env var หลายตัว (`/code-review --stack`, กฎ MCP ระดับ parameter, `pluginRedirects`, `sandbox.network.allowLocalPorts`, `OTEL_LOG_TOOL_NAMES`) และถอด XAA sign-in ของ MCP — ข้าม bug fix, UI polish, รายการเฉพาะ VS Code / web / Claude Tag / Code Review

---

## [1.128.0] — 2026-12-17

### Compatibility
- **Claude Code:** `v2.1.351+`

### Changed
- Version strings bump `2.1.350` → `2.1.351` (welcome banner, npm pin, ตัวอย่างใน tutorial, compatibility ของ ProjectEx2, badge/version ใน README.md + README.EN.md) — heading "New in" และ version stamp ประวัติคงไว้ตามเดิม

### Why
- Claude Code `v2.1.351` มีแค่ "Bug fixes and reliability improvements" ตาม changelog ทางการ — ไม่มี model/คำสั่ง/flag/setting/env var ใหม่ จึงไม่มี section "New in" เพิ่ม แค่ sync เลขเวอร์ชันให้ตรงกับ npm latest

---

## [1.127.0] — 2026-12-17

### Compatibility
- **Claude Code:** `v2.1.350+` (ครอบคลุม delta ของ 2.1.349 และ 2.1.350 — 2.1.350 มีแต่ bug fix)

### Added
- **ch.02 CLI** — section "New in v2.1.349": Claude รอหรือทำงาน background ที่ครบขีดจำกัดสองชั่วโมงต่อได้ใน cloud / `claude -p` / Agent SDK · self-hosted runner เมิน agent ที่ชื่อซ้ำกับ agent ที่มากับระบบเมื่อไม่มี workspace trust (breaking) · `--release-idle-session-min` ครอบคลุม permission prompt ของ subagent ที่ซ้อนอยู่
- **ch.05 Permissions** — section "New in v2.1.349": sandbox ถามเรื่อง network หลังจบ turn · `git status` / `diff` / `log` ถามก่อนเมื่อ trust แค่โฟลเดอร์ย่อยของ repository · auto mode ถามเรื่องคำสั่งที่บล็อกใน subagent · คำสั่งที่ตั้งตัวแปรนอก sandbox · path ของ sandbox ที่ลงท้ายด้วยช่องว่าง · `git` จาก Cygwin/MSYS2 บน Windows
- **ch.06 Configuration** — section "New in v2.1.349": `CLAUDE_CODE_WEB_SEARCH_MODEL` · คำสั่ง `sleep` นาน ๆ ไม่ถูกบล็อก · ไฟล์ startup ของ shell รันในโฟลเดอร์ว่างใน sandbox · OpenTelemetry `api_request` หนึ่ง event ต่อการลองหนึ่งครั้ง · prompt suggestion น้อยลงระหว่าง background task
- **ch.09 MCP** — section "New in v2.1.349": subscribe event จาก MCP server (beta แบบ opt-in) · prompt ให้ sign in ระหว่าง tool call
- **ch.10 Hooks** — section "New in v2.1.349": `PostToolUse` ได้ output น้อยมากหรือไม่ได้เลยจากคำสั่ง `sleep` ที่ย้ายไป background
- **ch.12 Subagents** — section "New in v2.1.349": จำนวน subagent ที่รันพร้อมกันเพิ่มจาก 20 เป็น 64 (32 เมื่อมีหน่วยความจำไม่เกิน 4 GB)
- **ch.17 IDE Integration** — section "New in v2.1.349": ตัวเลือก `full` ของ `claudeCode.transcriptWidth` · Claude in Chrome ทำตาม permission mode ของ session ใน VS Code (มีใน atomic ch.40 ด้วย)
- **ch.18 Plugins** — section "New in v2.1.349": plugin Claude Platform · การโหลดและดาวน์โหลด plugin จาก `enabledPlugins` ที่เปลี่ยนไป
- **ch.23 Environment Variables** — แถวใหม่ `CLAUDE_CODE_WEB_SEARCH_MODEL`
- README / README.EN — แถว What's-new (v2.1.349–350)

### Changed
- **ch.23 Environment Variables** — ค่า default ของ `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS` จาก 20 เป็น 64 (หรือ 32)
- Version strings `2.1.348` → `2.1.350` (welcome banner, npm pin, badges, tutorial, ProjectEx2 compatibility)

### Why
- Sync กับ Claude Code `v2.1.350` — เพดาน subagent ใหม่, event จาก MCP server, พฤติกรรมใหม่ของ sandbox และการโหลด plugin (ส่วนที่เหลือเป็น bug fix / UI polish · การถอด `/design-login`, `/design consent`, `/design revoke` และการเปลี่ยน `/design-sync` ไม่กระทบคู่มือเพราะไม่ได้เขียนถึงไว้)

---

## [1.126.0] — 2026-12-16

### Compatibility
- **Claude Code:** `v2.1.348+` (ครอบคลุม delta ของ 2.1.348)

### Added
- **ch.02 CLI** — section "New in v2.1.348": `CLAUDE_CODE_RESTORE_CONFIG_FROM_BACKUP` กู้ `~/.claude.json` ที่เสียหายใน `claude -p` · คำเตือนบน stderr เมื่อ managed hook ล้มเหลว · `claude -p` / VS Code หยุดก่อนบทสนทนาของ Claude plan จะทำต่อด้วย Console API key (`--fork-session`, `--allow-account-switch`, `/fork`)
- **ch.03 Slash Commands** — section "New in v2.1.348": `/code-review` มองหา bug ที่หลุดรอดและซ่อน finding เล็กน้อย (`--include-nits`, `--include-pre-existing`)
- **ch.04 Keyboard Shortcuts** — section "New in v2.1.348": `Shift+Left` เลือกข้อความ และ `Ctrl+]` เปิด link ใน fullscreen
- **ch.05 Permissions** — section "New in v2.1.348": คำสั่งที่มี pipe หรือ `&&` อนุญาตทั้ง session ได้หลัง auto mode บล็อก · ตัวตรวจบน Windows ที่ปฏิเสธการ `rm` โฟลเดอร์ home ใน Git Bash · `claude -p` / `dontAsk` รันโปรแกรมโดยตรงเมื่อ rule ไม่ครอบคลุม `xargs` · ช่อง note ใน permission prompt ของ screen reader
- **ch.06 Configuration** — section "New in v2.1.348": OpenTelemetry ระบุชื่อ plugin ของ third-party และ skill (`OTEL_LOG_TOOL_DETAILS=0` เพื่อไม่ให้มีชื่อ) · sign out ใน container ที่ mount `.credentials.json` มีผลกับ host ด้วย · diff view ไม่แสดงเนื้อหาไฟล์ที่ git filter เปลี่ยน · Artifact ได้ถึง 23 MiB
- **ch.08 Memory** — section "New in v2.1.348": `MEMORY.md` ไม่ใช่คำสั่งที่ต้องทำตามเป๊ะ ๆ แล้ว — กฎเคร่งครัดให้ใส่ใน `CLAUDE.md`
- **ch.10 Hooks** — section "New in v2.1.348": `attachments` ใน input ของ hook `UserPromptSubmit` · คำเตือนบน stderr เมื่อ managed hook ล้มเหลวใน `claude -p`
- **ch.11 Skills** — section "New in v2.1.348": `claude -p` และการรันแบบ pipe ปล่อยบรรทัด shell `!` ที่ใช้ argument จาก pipe ให้ Claude เป็นคนรัน
- **ch.18 Plugins** — section "New in v2.1.348": การอัปเดต marketplace ย้ายงานที่ยังไม่ได้ push ไป `~/.claude/plugins/.trash` แทนการลบ · mod `ui.offer` ทำงานก่อนสร้าง prompt suggestion ด้วย
- **ch.23 Environment Variables** — 2 แถวใหม่: `CLAUDE_CODE_RESTORE_CONFIG_FROM_BACKUP`, `OTEL_LOG_TOOL_DETAILS`
- README / README.EN — แถว What's-new (v2.1.348)

### Changed
- Version strings `2.1.347` → `2.1.348` (welcome banner, npm pin, badges, tutorial, ProjectEx2 compatibility)

### Why
- Sync กับ Claude Code `v2.1.348` — `attachments` ใน hook, การกู้คืน config, พฤติกรรมใหม่ของ `/code-review`, คีย์ลัดใน fullscreen, การเปลี่ยนแปลงของ auto memory และ OpenTelemetry (ส่วนที่เหลือเป็น bug fix / UI polish / VS Code / web / self-hosted runner)

---

## [1.125.0] — 2026-12-15

### Compatibility
- **Claude Code:** `v2.1.347+` (ครอบคลุม delta ของ 2.1.347)

### Added
- **ch.02 CLI** — section "New in v2.1.347": `claude --desktop` สำหรับบัญชี API key/Console · `claude auth status` แสดงวันหมดอายุ sign-in ของ Enterprise Admin Console (เตือน 7 วันสุดท้าย) · `claude auth logout` ขอให้ MCP server เพิกถอน login · `--rewind-files` จบด้วย exit 1 เมื่อไม่มีอะไรถูกกู้คืน · prompt ก่อนทำบทสนทนาต่อบนบัญชี/องค์กรอื่นใน VS Code และ background session
- **ch.03 Slash Commands** — section "New in v2.1.347": `/eval-builder` (beta) · `/desktop` สำหรับ API key/Console · `/remote-control <message>` เปิด Remote Control แล้วส่งข้อความ (`/remote-control off` ปิด, ตั้งชื่อด้วย `/rename`) · `/code-review` ไม่ระบุ target review เฉพาะ branch ปัจจุบันของ stack Graphite/git-town · finding มี label (ไม่มี "Important" แล้ว) · `/logout` เพิกถอน MCP login
- **ch.05 Permissions** — section "New in v2.1.347": prompt ให้อนุญาต action ที่ auto mode บล็อก (`ctrl+x y` / `ctrl+x o`) · ตัวตรวจที่ปฏิเสธการ `rm` โฟลเดอร์ home/ทั้งดิสก์/โฟลเดอร์ระบบ (macOS, Linux, WSL) + หมายเหตุ Bazel `--action_env=PATH` · Bash allow rule ไม่ครอบคลุมคำสั่งที่ `xargs` รัน (breaking) · Agent SDK/GitHub Actions: read-only Bash ที่มี shell syntax ต้องได้ permission (breaking) · plan mode ถามบ่อยขึ้นก่อนวางแผน
- **ch.06 Configuration** — section "New in v2.1.347": managed `inferenceIdpOidc` (sign-in ผ่าน identity provider ไม่ต้องมี `apiKeyHelper`) · `CLAUDE_CONFIG_DIR` ทำให้ instruction ใน `~/.claude` ไม่โหลด (breaking) · TLS ปฏิเสธ certificate ที่ไม่ได้ระบุเป็น CA (breaking) · OTel HTTP export retry + IPv6/`user:password@` + span `gen_ai.request.model`/`gen_ai.response.id` เปลี่ยน · beta header เพิ่ม 1 ตัว (`CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1`) · รอ response แรก 5 นาที (`CLAUDE_STREAM_IDLE_TIMEOUT_MS`) · การกู้คืนจาก error 400 · `/effort`/`ultrathink` บน Bedrock/Google Cloud/gateway · gateway hint header ของ teammate เป็น `subagent`
- **ch.09 MCP** — section "New in v2.1.347": skill จาก MCP server (beta) บน Bedrock/Vertex/Foundry ผ่าน managed `disableDirectMcpSkills` · MCP tasks ใน fork, subagent บน VS Code/Claude Desktop และบน Bedrock/Vertex/Foundry · logout ขอให้ MCP server เพิกถอน login
- **ch.11 Skills** — section "New in v2.1.347": `$N` เป็นเลขหลักเดียว (ใช้ `$ARGUMENTS[10]` สำหรับลำดับถัดไป) · `$N` หลังตัวพิมพ์ใหญ่ 1–2 ตัว (เช่น `ID$1`) คงไว้ตามที่เขียน
- **ch.18 Plugins** — section "New in v2.1.347": คำเตือนเมื่อลบ option/secret ของ plugin ไม่ได้ ตอนลบ marketplace หรือรัน `claude plugin prune` · mod ไม่แสดงบรรทัด routine ใน transcript
- **ch.23 Environment Variables** — 2 แถวใหม่: `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS`, `CLAUDE_STREAM_IDLE_TIMEOUT_MS`
- README / README.EN — แถว What's-new (v2.1.347)

### Changed
- Version strings `2.1.346` → `2.1.347` (welcome banner, npm pin, badges, tutorial, ProjectEx2 compatibility)

### Why
- Sync กับ Claude Code `v2.1.347` — `/eval-builder`, prompt อนุญาต action ที่ auto mode บล็อก, ตัวตรวจ `rm` โฟลเดอร์สำคัญ, breaking change ของ Bash allow rule กับ `xargs` / `CLAUDE_CONFIG_DIR` / TLS certificate, sign-in องค์กรผ่าน `inferenceIdpOidc`, skill จาก MCP server บน cloud อื่น, `$N` หลักเดียวใน skill และ env var ใหม่ 2 ตัว (ส่วนที่เหลือเป็น bug fix / UI polish / VS Code / web / self-hosted runner)

---

## [1.124.0] — 2026-12-12

### Compatibility
- **Claude Code:** `v2.1.346+` (ครอบคลุม delta ของ 2.1.345 และ 2.1.346 — upstream ข้าม 2.1.342–344)

### Added
- **ch.02 CLI** — section "New in v2.1.345": `claude login` / `claude logout` ชี้ไป `claude auth login` / `claude auth logout` · "New in v2.1.346": `claude -p` จบด้วย exit 1 เมื่อ skill/custom command สร้าง prompt ไม่ได้
- **ch.03 Slash Commands** — section "New in v2.1.345": `/release-notes` เปลี่ยนชื่อเป็น `/changelog` (ค้นหาได้ ชื่อเดิมยังใช้ได้)
- **ch.05 Permissions** — section "New in v2.1.345": managed `permissions.webFetchAllowRulesSkipAsk` · managed `sandbox.allowManagedExcludedCommandsOnly` · auto mode ไม่รับการอนุมัติจาก hook ของ skill/command/agent · auto mode ตรวจ Bash ใน sandbox ทุกคำสั่ง (`sandbox.autoAllowBashIfSandboxed` ไม่อนุมัติแล้ว) · sandbox หา `@anthropic-ai/sandbox-runtime` บน PATH · ค่า managed `sandbox` ที่ไม่ถูกต้องไม่ถูกเมิน (breaking) · "New in v2.1.346": `sandbox.allowNewRepositories` (macOS) · auto mode ตรวจการแก้ script ของ `PreToolUse`/`PermissionRequest` hook · โปรแกรม Claude Code read-only ใน sandbox · Linux ใช้ `bwrap`/`socat` ของระบบ (`sandbox.bwrapPath`, `sandbox.socatPath`)
- **ch.06 Configuration** — section "New in v2.1.345": fast mode ใช้ usage credit · สลับโมเดลอัตโนมัติเมื่อถูก flag เป็น cryptanalysis (Fable 5.2→5.1, Opus 5.5→Opus 5) · Workforce Identity/Entra ID ใน `/login` · `/model` บน Bedrock/Vertex แสดง version เก่ากว่าที่ pin (`modelPicker`) · คำเตือน region/`[1m]` · OTel `canonical_model` + cost + context window + plugin-load event · macOS managed preferences `cleanupPeriodDays` ใต้ `Settings` ถูกเมินอีกครั้ง · "New in v2.1.346": `OTEL_LOG_SYSTEM_PROMPTS` · span มี `error.type`/request setting/ชื่อ tool, turn ล้มเหลว = status error · `cc_entrypoint` ใน `metadata.user_id`
- **ch.09 MCP** — section "New in v2.1.346": `claude mcp get` ซ่อน secret (`[REDACTED]`) · ผล background MCP tool เกิน 50,000 ตัวอักษรบันทึกลงไฟล์ (`anthropic/maxResultSizeChars`)
- **ch.10 Hooks** — section "New in v2.1.345": `model` และ `context_window.context_window_size` ใน hook input · "New in v2.1.346": auto mode ตรวจการแก้ script ที่ hook รัน
- **ch.12 Subagents** — section "New in v2.1.345": plan mode ให้ Claude ตัดสินใจเรื่อง Explore/Plan agent เอง
- **ch.18 Plugins** — section "New in v2.1.346": คำเตือน option/secret ที่อาจยังไม่ถูกลบตอน uninstall · `claude plugin validate` รายงาน `bin/` เป็น note
- **ch.39 Dynamic Workflows** (atomic) — section "New in v2.1.345": กด `p` ใน `/workflows` เพื่อรัน workflow ที่ล้มเหลว/หยุดต่อ
- **ch.23 Environment Variables** — 2 แถวใหม่: `OTEL_LOG_SYSTEM_PROMPTS`, `CLAUDE_CODE_ENABLE_FINE_GRAINED_TOOL_STREAMING`
- README / README.EN — แถว What's-new (v2.1.346)

### Changed
- Version strings `2.1.341` → `2.1.346` (welcome banner, npm pin, badges, tutorial, ProjectEx2 compatibility)

### Why
- Sync กับ Claude Code `v2.1.346` — resume workflow, `/changelog`, auto mode ตรวจ Bash ใน sandbox และ hook script, managed sandbox/webfetch settings ใหม่, Workforce Identity/Entra ID sign-in, OTel ละเอียดขึ้น, `claude mcp get` ซ่อน secret และ env var ใหม่ 2 ตัว (ส่วนที่เหลือของ 2 release เป็น bug fix / UI polish / VS Code / web / self-hosted runner)

---

## [1.123.0] — 2026-12-11

### Compatibility
- **Claude Code:** `v2.1.341+` (ครอบคลุม delta ของ 2.1.339, 2.1.340 และ 2.1.341 — upstream ข้าม 2.1.338)

### Added
- **ch.02 CLI** — section "New in v2.1.339": prompt ก่อนทำบทสนทนาต่อบนบัญชี/องค์กรอื่น ("don't ask again" + `CLAUDE_CODE_DISABLE_ACCOUNT_DIALOG=1`) · "New in v2.1.341": `--allow-account-switch` (`claude -p` หยุดก่อนทำ session ของบัญชี/API key อื่นต่อ) · `--callback-port` สำหรับ MCP sign-in
- **ch.05 Permissions** — section "New in v2.1.339": auto mode ถามแทนปฏิเสธเมื่อ safety check รันไม่ได้ · ถอดคำถามครั้งเดียวก่อนอ่านนอก working directory · permission prompt รอข้อความที่ยังไม่ส่ง (Ctrl+S stash) · "New in v2.1.340": accept edits ถามก่อนทุก `mv` (headless ต้องมี `Bash(mv *)`) · auto mode บล็อก action browser/simulator จาก MCP ที่ถูกตั้งธง · "New in v2.1.341": sandbox ไม่อ่าน login ที่บันทึกไว้ตาม default (`sandbox.filesystem.allowRead`, `sandbox.credentials.preset`) · auto mode หยุดเฉพาะโปรแกรมที่ตัวเองเริ่ม · Windows Bash ถามก่อนแตะ `.lnk`/ไฟล์ระบบ
- **ch.06 Configuration** — section "New in v2.1.339": Haiku 5.5 ใน `/model` บน Bedrock/Vertex/Foundry · Remote Control ถามก่อนเปิดเป็น default (`remoteControlAtStartup`, การอ่าน `disableRemoteControl` เปลี่ยน) · "New in v2.1.340": managed setting `lockedEffortLevel` · Google sign-in ใน `/login` สำหรับ Vertex AI · "New in v2.1.341": setting `customHeadersHelper` · ปิด auto mode ใน managed settings มีผลกับ session ที่รันอยู่
- **ch.09 MCP** — section "New in v2.1.341": `--callback-port` · claude.ai connector ที่องค์กรจำกัดถามก่อนใช้ทุกครั้ง
- **ch.10 Hooks** — section "New in v2.1.339": HTTP hook หลัง proxy + Bash sandbox ต้องใส่ host ใน `sandbox.network.allowedDomains` · "New in v2.1.340": Windows Bash จัดการ backslash แบบ Git Bash · "New in v2.1.341": Windows Bash ปฏิเสธคำสั่งที่ `PreToolUse` hook เบิ้ล backslash
- **ch.11 Skills** — section "New in v2.1.340": frontmatter เกิน 64 KB ไม่ถูกโหลด (`/status` บอกชื่อไฟล์)
- **ch.18 Plugins** — section "New in v2.1.339": `/plugin install <name>@<marketplace>` ติดตั้ง user scope ทันที · session ที่เปิดอยู่โหลด plugin ใหม่เอง · mod API `$.model.complete`/`$.model.stream` รับ messages, tools, `from` · โค้ด mod รันแบบไม่มี JIT · "New in v2.1.340": การแก้ listing ของ third-party marketplace มาถึงเมื่อมี version ใหม่/ติดตั้งใหม่
- **ch.41 Background Agents** (atomic) — section "New in v2.1.341": background session และ `IS_DEMO` ถาม folder trust (`hasTrustDialogAccepted`) · agents view เก็บ agent ที่เสร็จแล้วได้ถึง 4 ชั่วโมง
- **ch.23 Environment Variables** — 2 แถวใหม่: `CLAUDE_CODE_DISABLE_ACCOUNT_DIALOG`, `CLAUDE_CODE_GOOGLE_CREDENTIAL_HOSTS`
- README / README.EN — แถว What's-new (v2.1.341)

### Changed
- Version strings `2.1.337` → `2.1.341` (welcome banner, npm pin, badges, tutorial, ProjectEx2 compatibility)

### Why
- Sync กับ Claude Code `v2.1.341` — sandbox ซ่อน login ที่บันทึกไว้, `customHeadersHelper`, `lockedEffortLevel`, prompt/flag เรื่องสลับบัญชี, `--callback-port`, accept edits ถามก่อน `mv`, `/plugin install` แบบทันที และ env var ใหม่ 2 ตัว (ส่วนที่เหลือของ 3 release เป็น bug fix / UI polish / VS Code / web / self-hosted runner)

---

## [1.122.0] — 2026-12-05

### Compatibility
- **Claude Code:** `v2.1.337+`

### Added
- **ch.05 Permissions** — section "New in v2.1.337": `claude -p` และ SDK run จบด้วย `is_error: true` + exit 1 เมื่อ auto mode ตรวจ action ไม่ได้ (opt out ด้วย `CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR=1`) · sign-in Enterprise Admin Console คง managed allow rule และ default mode ของเครื่อง
- **ch.09 MCP** — section "New in v2.1.337": `allowedMcpServers` ไม่บล็อก Artifacts server ของ Claude Code เอง (`deniedMcpServers` และการตั้งค่า Artifacts ขององค์กรยังบล็อกได้)
- **ch.10 Hooks** — section "New in v2.1.337": field `built_in` ในรายละเอียด MCP server ที่ hook ได้รับ
- **ch.11 Skills** — section "New in v2.1.337": "Run in background" สำหรับ skill ที่กำลังรัน (Desktop/cloud/Remote Control) · frontmatter `background: false`
- **ch.18 Plugins** — section "New in v2.1.337": `/plugin install <git address>` · ไฮไลต์ mod API (`overflowY="scroll"`, unbound chord ใน `ui.key`, spinner ของ `Progress`, file path คลิกได้ใน Markdown, picture card) · plugin ที่ติดตั้งจากที่อื่นโหลดได้โดยไม่ต้อง `/reload-plugins` · plugin ที่องค์กรบล็อกไม่รับ option
- **ch.23 Environment Variables** — 2 แถวใหม่: `CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR`, `CLAUDE_CODE_DISABLE_TERMINAL_TITLE`
- README / README.EN — แถว What's-new (v2.1.337)

### Changed
- Version strings `2.1.336` → `2.1.337` (welcome banner, npm pin, badges, tutorial, ProjectEx2 compatibility)

### Why
- Sync กับ Claude Code `v2.1.337` — `/plugin install` จาก git address, "Run in background" ของ skill, `built_in` ใน hook, headless run fail เมื่อ auto mode ตรวจไม่ได้ และ env var ใหม่ 2 ตัว (ส่วนที่เหลือของ release เป็น bug fix / UI polish / VS Code)

---

## [1.121.0] — 2026-12-04

### Compatibility
- **Claude Code:** `v2.1.336+`

### Added
- **ch.02 CLI** — section "New in v2.1.336": ตอบ No ที่ trust prompt ของ `--add-dir` ตอนเริ่ม → เริ่ม session โดยไม่มีโฟลเดอร์นั้น (Esc ยังออก)
- **ch.03 Slash Commands** — section "New in v2.1.336": ค้นหาใน `/help` (ช่องค้นหาเป็นบรรทัดเดียว) · แถวใหม่ใน `/status` สำหรับองค์กร Enterprise Admin Console (AWS profile, ความสัมพันธ์กับ `ANTHROPIC_BASE_URL`) · `/model` ไม่แสดง model ที่ปลดระวาง · sign in Amazon Bedrock proxy ผ่าน `/login`
- **ch.05 Permissions** — section "New in v2.1.336": auto mode ตรวจคำสั่ง Bash/PowerShell มากขึ้น · ตอบ permission prompt ของ in-process teammate จาก Remote Control
- **ch.06 Configuration** — section "New in v2.1.336": managed setting `allowedAdminConsoleOrgUUIDs` · hook และ status line จาก Enterprise Admin Console + base URL สำหรับ Bedrock/Mantle/Agent Platform/Foundry · fix Bash บน Windows ของ 2.1.335 ครอบคลุม Team/Enterprise/API key · `used_percentage`/`remaining_percentage` ของ status line นับเทียบหน้าต่าง auto-compact
- **ch.18 Plugins** — section "New in v2.1.336": mod API `$.process.open` และ `view.isScrolledBack` · `claude plugin validate` เตือนไฟล์ใน `bin/` (`--strict` fail)
- **ch.23 Environment Variables** — 3 แถวใหม่: `CLAUDE_CODE_RETRY_WATCHDOG_MAX_SUBAGENT_MODEL_LIMIT_WAIT_MS`, `BASH_DEFAULT_BACKGROUND_TIMEOUT_MS`, `CLAUDE_CODE_WEBFETCH_SILENCE_MS`
- README / README.EN — แถว What's-new (v2.1.336)

### Changed
- Version strings `2.1.335` → `2.1.336` (welcome banner, npm pin, badges, tutorial, ProjectEx2 compatibility)

### Why
- Sync กับ Claude Code `v2.1.336` — managed setting `allowedAdminConsoleOrgUUIDs`, hook/status line จาก Enterprise Admin Console, ค้นหาใน `/help`, mod `$.process.open` และ env var ใหม่ 3 ตัว (ส่วนที่เหลือของ release เป็น bug fix / UI polish / VS Code)

---

## [1.120.0] — 2026-12-03

### Compatibility
- **Claude Code:** `v2.1.335+`

### Added
- **ch.02 CLI** — section "New in v2.1.335": `claude --desktop` / `/desktop` บน Linux · `claude mcp add --web` เพิ่ม remote MCP server เป็น claude.ai connector (plan แบบเสียเงิน)
- **ch.03 Slash Commands** — section "New in v2.1.335": Tab completion สำหรับ argument ของ `/model`, `/effort`, `/mcp`, `/advisor`, `/tui`, `/color` (Enter รันสิ่งที่พิมพ์ รวมถึงเมนู `/plugin`/`/config`) · `/access` · `/claude-api harness-audit` · sign in gateway ผ่าน identity provider จาก `/login` (SSH / Linux ไม่มี display) · `/mcp enable`/`disable` ไม่ระบุชื่อเปิดหน้าจอ MCP · คลิก path เพื่อดูไฟล์ข้างแชต
- **ch.05 Permissions** — section "New in v2.1.335": การอนุมัติ computer use หมดอายุ (2 ชม. ไม่ใช้ / 30 นาทีสำหรับ clipboard-system shortcut / 24 ชม. เสมอ) · เปิด computer use ใน `/mcp` บน macOS ต้องผ่าน dialog
- **ch.06 Configuration** — section "New in v2.1.335": managed setting `disableWindowsBashCommandSplit` (Windows, Pro/Max) · dialog อนุมัติ managed settings ไม่แสดงเมื่อองค์กรแค่เปิด plugin
- **ch.09 MCP** — section "New in v2.1.335": `claude mcp add --web` · `/mcp enable`/`disable` ไม่ระบุชื่อ + `all` · ปิด "Allow local MCP servers" ใน Enterprise Admin Console หยุด local MCP server (ยกเว้น allowlist)
- **ch.10 Hooks** — section "New in v2.1.335": hook event `Interrupt` · ภาพหน้า PDF จาก Read ต้องอ่านระหว่าง call / `PostToolUse` hook
- **ch.18 Plugins** — section "New in v2.1.335": cloud session โหลด plugin/mod จาก `.claude/skills` · mod `on()` ใน `session.start` · `session.stop` มี `source`/`via` · `requiredByOrganization` ใน `claude plugin list --json` · plugin ที่ fetch ตอน headless first start อาจโหลดครั้งถัดไป
- README / README.EN — แถว What's-new (v2.1.335)

### Changed
- Version strings `2.1.334` → `2.1.335` (welcome banner, npm pin, badges, tutorial, ProjectEx2 compatibility)

### Why
- Sync กับ Claude Code `v2.1.335` — เพิ่ม `claude mcp add --web`, Tab completion, hook `Interrupt`, `/access`, `harness-audit` และปรับการอนุมัติ computer use (ส่วนที่เหลือของ release เป็น bug fix / UI polish / VS Code)

---

## [1.119.0] — 2026-12-02

### Compatibility
- **Claude Code:** `v2.1.334+`

### Added
- **ch.02 CLI** — section "New in v2.1.334": `claude --desktop` / `/desktop` บน Windows Arm · `--system-prompt` dynamic boundary ได้ cache breakpoint ของตัวเองบน Bedrock, Agent Platform, Foundry, gateway หรือเมื่อปิด experimental beta · `claude gateway --config <file> --check config` ตรวจ config โดยไม่สตาร์ต
- **ch.03 Slash Commands** — section "New in v2.1.334": ช่องค้นหาใน `/model` (เกิน 25 model) · แถว Auto-compact window ใน `/config` · auto-compact ค่าเริ่มต้นราว 400K บน model 1M (กำลังทยอยเปิด) · `/code-review` ทำตาม `REVIEW.md` ระดับโฟลเดอร์
- **ch.06 Configuration** — section "New in v2.1.334": key ใหม่ `cacheWrite5m`, `cacheWrite1h`, `longPrompt` (Haiku 5.5) ใน `modelPricing` และ `cache_write_5m`, `cache_write_1h`, `long_prompt` ใน gateway `pricing.overrides`
- **ch.10 Hooks** — section "New in v2.1.334": managed `PostToolUse` rewrite ที่ tool ใช้ไม่ได้จะส่ง error ให้ Claude
- **ch.18 Plugins** — section "New in v2.1.334": mod pane `placement: "full"` + `Client` `autoFocus`
- README / README.EN — แถว What's-new (v2.1.334)

### Changed
- Version strings `2.1.333` → `2.1.334` (welcome banner, npm pin, badges, tutorial, ProjectEx2 compatibility)

### Why
- Sync กับ Claude Code `v2.1.334` — เพิ่มการค้นหาใน `/model`, ปรับ auto-compact, ขยาย `/code-review` และ `modelPricing` (ส่วนที่เหลือของ release เป็น bug fix / UI polish / VS Code / web / Claude Tag)

---

## [1.118.0] — 2026-12-01

### Compatibility
- **Claude Code:** `v2.1.333+`

### Added
- **ch.02 CLI** — section "New in v2.1.333": `--allowedTools` / `--tools` ต้องใส่รายการเป็นค่าเดียว (เช่น `--allowedTools "Read,Edit,Write"`) · SDK session ปิด background command/monitor/wakeup เมื่อ host หายไปและไม่มี subagent รัน (`CLAUDE_CODE_PRINT_BG_WAIT_CEILING_MS=0` ปิดพฤติกรรมนี้, stream-json มีบรรทัด `keep_alive`)
- **ch.03 Slash Commands** — section "New in v2.1.333": `/code-review` ทำตาม `REVIEW.md` ที่ root ของ default branch · แท็บ Built-in ใน `/plugin` + สวิตช์ "Example prompts" · `/stickers`, `/radio`, spinner tip, example prompt, progress bar และเครื่องหมาย busy บน tab title ย้ายเป็น built-in plugin ที่ปิดได้
- **ch.06 Configuration** — section "New in v2.1.333": OTel `claude_code.plugin_event` จาก mod · Code Mode ใช้ได้เมื่อเปิด OTel tracing (span ต่อ tool call) · compaction ไม่แนบไฟล์ที่อัปโหลด/ดาวน์โหลด/ผล tool ที่บันทึกไว้กลับเข้ามา
- **ch.18 Plugins** — section "New in v2.1.333": `claude plugin validate` มี `Runs` list, ชื่อที่ mod register ใน `--json` และแสดง mod ที่ `ui.key` อาจกิน Enter · `/plugin` แท็บ Built-in + แถว `Used by` + คำเตือน skill folder ชื่อซ้ำ · mod API ใหม่ (ไฮไลต์) · พฤติกรรม mod ที่เปลี่ยน (`/compact` → door `compaction`, `next.origin` เพิ่ม `pluginId`, `session.end` reason `unload`)
- **ch.39 Dynamic Workflows** (atomic) — section "New in v2.1.333": Claude หยุด agent ตัวเดียวของ workflow ได้ขณะที่ตัวอื่นยังรันต่อ
- **ch.23 Environment Variables** — แถว `CLAUDE_CODE_DISABLE_POWERSHELL_PARSER_OVERLAP`, `CLAUDE_CODE_STOP_HOOK_BLOCK_CAP`
- README / README.EN — แถว What's-new (v2.1.333)

### Changed
- Version strings `2.1.332` → `2.1.333` (welcome banner, npm pin, badges, tutorial, ProjectEx2 compatibility)

### Why
- Sync กับ Claude Code `v2.1.333` — release ใหญ่ที่เน้น mod API, ย้ายของเสริมใน UI เป็น built-in plugin, `/code-review` อ่าน `REVIEW.md`, และเปลี่ยนพฤติกรรม SDK/CLI (ส่วนที่เหลือของ release เป็น bug fix / UI polish / VS Code)

---

## [1.117.0] — 2026-11-25

### Compatibility
- **Claude Code:** `v2.1.332+`

### Added
- **ch.05 Permissions** — section "New in v2.1.332": `/permissions` ปฏิเสธ rule ที่จะถูกข้ามตอนเริ่มครั้งถัดไป (พร้อมเหตุผล) · session ที่ถูกย้ายไป Sonnet 5/5.5 บน Bedrock Mantle, Agent Platform และ Foundry เริ่มใน auto mode ถ้ายังไม่ได้ตั้ง mode (ปิดด้วย `disableAutoMode: "disable"`)
- **ch.06 Configuration** — section "New in v2.1.332": alias `sonnet` บน Agent Platform/Foundry = Sonnet 5.5 และ `opus` บน Foundry = Opus 5.5 (Bedrock `sonnet` ยังเป็น Sonnet 4.5) · default บน Foundry เป็น Sonnet 5.5 และ Sonnet 4/Opus 4/Opus 4.1 นับว่า retired · `--model default` step down ไปโมเดลเก่ากว่าแทน error · OTel event `assistant_response`, `tool_input` แสดงแค่ความยาว, `service.name` ของ desktop Code tab = `claude-code-desktop` · `awsCredentialExport` timeout 10 นาที
- **ch.09 MCP** — section "New in v2.1.332": skill จาก MCP server (beta) แสดงเป็น `server:skill`
- **ch.10 Hooks** — section "New in v2.1.332": hook event `PreSkillShellCommand`
- **ch.11 Skills** — section "New in v2.1.332": skill จาก MCP server · `PreSkillShellCommand` · `computer-use` เป็นชื่อ skill สงวนบน Mac ที่เปิด computer use
- **ch.23 Environment Variables** — แถว `VERTEX_REGION_CLAUDE_5_5_SONNET`
- README / README.EN — แถว What's-new (v2.1.332)

### Changed
- Version strings `2.1.331` → `2.1.332` (welcome banner, npm pin, badges, tutorial, ProjectEx2 compatibility)

### Why
- Sync กับ Claude Code `v2.1.332` — MCP server ส่ง skill ได้ (beta), hook ใหม่คุม inline shell ของ skill, alias/default โมเดลบน cloud ขยับไป Sonnet 5.5 / Opus 5.5 และการเปลี่ยนแปลง OTel (ส่วนที่เหลือของ release เป็น bug fix / UI polish)

---

## [1.116.0] — 2026-11-24

### Compatibility
- **Claude Code:** `v2.1.331+`

### Added
- **ch.02 CLI** — section "New in v2.1.331": `claude doctor` มีส่วน API connectivity (เชื่อมต่อ API ได้ไหม พร้อม HTTP status/error หรือเหตุผลที่ไม่ได้ทดสอบ)
- **ch.06 Configuration** — section "New in v2.1.331": Code Mode ใน terminal session บน Amazon Bedrock, Google Cloud's Agent Platform, Microsoft Foundry และ Claude Platform on AWS · attribute `gen_ai.usage.*`, `gen_ai.response.model`, `gen_ai.operation.name` ใน trace span `claude_code.llm_request`
- **ch.10 Hooks** — section "New in v2.1.331": ข้อความของ `retry: true` ใน hook `PermissionDenied` บอกให้เรียกซ้ำเฉพาะ call ที่ผู้ใช้ขอ
- **ch.18 Plugins** — section "New in v2.1.331": `optionalDependencies` ใน plugin manifest · ประกาศล่วงหน้า: marketplace ใน managed `extraKnownMarketplaces` จะ auto-update โดย default ตั้งแต่ 30 พ.ย. 2026 (opt out ด้วย `"autoUpdate": false`)
- **ch.23 Environment Variables** — แถว `CLAUDE_CODE_DISABLE_RESPONSE_COMPRESSION`, `CLAUDE_GATEWAY_IDP_CONNECT_BY_HOSTNAME`
- README / README.EN — แถว What's-new (v2.1.331)

### Changed
- Version strings `2.1.330` → `2.1.331` (welcome banner, npm pin, badges, tutorial, ProjectEx2 compatibility)

### Why
- Sync กับ Claude Code `v2.1.331` — Code Mode ขยายไปยัง provider 3P, plugin ได้ `optionalDependencies`, `claude doctor` ตรวจการเชื่อมต่อ API, OTel span ได้ attribute มาตรฐาน `gen_ai.*` และ env var ใหม่สำหรับ proxy/gateway (ส่วนที่เหลือของ release เป็น bug fix)

---

## [1.115.0] — 2026-11-21

### Compatibility
- **Claude Code:** `v2.1.330+`

### Added
- **ch.02 CLI** — section "New in v2.1.330": sign in เข้าองค์กรที่จัดการผ่าน Enterprise Admin Console หลัง `claude auth login` · ลิงก์ sign-in สั้นลง (`CLAUDE_CODE_FULL_SIGN_IN_LINK=1` พิมพ์ลิงก์เต็ม) · `claude --teleport` อาจพิมพ์คำสั่ง git แทนการรัน · self-hosted runner `--start-dir` / `SELF_HOSTED_RUNNER_START_DIR`, `--hook-concurrency`, checkout hook exit 108, metric `order_to_registered_seconds` / `order_to_first_session_seconds`
- **ch.03 Slash Commands** — section "New in v2.1.330": scheduled task แบบวนซ้ำและ `/loop` รันได้ถึง 30 วัน (เดิม 7)
- **ch.05 Permissions** — section "New in v2.1.330": คำสั่ง `rm` ที่เล็ง root, home, โฟลเดอร์ระดับบนสุด หรือโฟลเดอร์งาน ขอ approval มากขึ้น (ไม่มีใครตอบ = ปฏิเสธ)
- **ch.06 Configuration** — section "New in v2.1.330": ชื่อโมเดลที่ไม่รู้จักซึ่งมี "sonnet"/"haiku" ใช้ system prompt แบบสั้น
- **ch.09 MCP** — section "New in v2.1.330": `deniedMcpServers` แบบชื่อซ่อนแค่ connector ตัวนั้น · `/mcp` แบ่งกลุ่ม "Plugin MCPs" / "Other MCPs" · `claude mcp remove` กับ claude.ai connector บอกทางไปต่อ
- **ch.10 Hooks** — section "New in v2.1.330": prompt hook รับ model alias (`haiku`, `sonnet`)
- **ch.11 Skills** — section "New in v2.1.330": setting `model` ของ skill (ที่ไม่ใช่ `context: fork`) ไม่ลามไป subagent, fork, compaction และ `/recap`
- **ch.12 Subagents** — section "New in v2.1.330": model fallback ของ subagent ส่งต่อลงไป · progress summary บน Claude apps gateway เขียนจากโน้ตสั้น
- **ch.17 IDE Integration** — section "New in v2.1.330": VS Code `/fork`, `/workflows`, setting `claudeCode.escapeStopsClaude` / `claudeCode.pinPrompt` / `claudeCode.contextUsageThreshold`, argument `prompt` ของ "Open in Side Bar", Move up/down ใน session group
- **ch.18 Plugins** — section "New in v2.1.330": mod วาดกราฟในตัว `easel` · `commandPrinted` / `commandFailed` ใน `claude plugin install --json` · notice เรื่อง marketplace ใน cloud/self-hosted runner session
- **ch.23 Environment Variables** — แถว `CLAUDE_CODE_FULL_SIGN_IN_LINK`, `SELF_HOSTED_RUNNER_START_DIR`
- README / README.EN — แถว What's-new (v2.1.330)

### Changed
- Version strings `2.1.329` → `2.1.330` (welcome banner, npm pin, badges, tutorial, ProjectEx2 compatibility)

### Why
- Sync กับ Claude Code `v2.1.330` — release ใหญ่: mod วาดกราฟ `easel`, sign-in ผ่าน Enterprise Admin Console, `/loop` อยู่ได้ 30 วัน, `rm` อันตรายขอ approval มากขึ้น, VS Code ได้ `/fork`/`/workflows` และ setting ใหม่ พร้อมปรับพฤติกรรม model ของ skill/subagent และ self-hosted runner

---

## [1.114.0] — 2026-11-20

### Compatibility
- **Claude Code:** `v2.1.329+`

### Added
- **ch.03 Slash Commands** — section "New in v2.1.329": `/tasks` แสดง scheduled task, wakeup ของ `/loop`, goal และ fork ของบทสนทนา (กด `x` หยุดหลังถามยืนยัน) · `/status` มีแถว "Marketplace auto-update"
- **ch.06 Configuration** — section "New in v2.1.329": Code Mode เปิดได้แม้เปิด OpenTelemetry events และ metrics (tracing ยังปิด Code Mode)
- **ch.09 MCP** — section "New in v2.1.329": `/mcp` มีแถว "Server message" แสดง JSON-RPC error ของ remote HTTP MCP server ที่ปฏิเสธการเชื่อมต่อ
- **ch.10 Hooks** — section "New in v2.1.329": trust dialog บอกว่า hook ของโฟลเดอร์ประกาศไว้ที่ไหน · เตือนในบทสนทนาเมื่อ hook ใน managed settings โหลดไม่ขึ้น (Claude Desktop และ host non-interactive)
- README / README.EN — แถว What's-new (v2.1.329)

### Changed
- Version strings `2.1.328` → `2.1.329` (welcome banner, npm pin, badges, tutorial, ProjectEx2 compatibility)

### Why
- Sync กับ Claude Code `v2.1.329` — release ที่ส่วนใหญ่เป็น bug fix พร้อมของใหม่ฝั่ง visibility: `/tasks` ครอบคลุม scheduled task/`/loop`/fork, แถวใหม่ใน `/status` และ `/mcp`, คำเตือนเรื่องที่มาของ hook และ Code Mode ที่ใช้คู่ OpenTelemetry ได้

---

## [1.113.0] — 2026-11-19

### Compatibility
- **Claude Code:** `v2.1.328+`

### Added
- **ch.02 CLI** — section "New in v2.1.328": self-hosted runner `--repository-folder` · `orchestrator --hook-label` + `claude --environment --metadata key=value` สำหรับ hook `spawn-runner` · metric ใหม่ 2 ตัวของ orchestrator · `gh api` ในตัวปิดเป็นค่าเริ่มต้นเมื่อ settings คุม GitHub tool (`--use-anthropic-gh true`) · `CLAUDE_RUNNER_SESSION_UUID` + `CLAUDE_CODE_REMOTE_SESSION_UUID`
- **ch.03 Slash Commands** — section "New in v2.1.328": `/code-review` รายงานเฉพาะ bug + การละเมิด CLAUDE.md พร้อมป้าย Important/Pre-existing/Nit (cleanup ใช้ `/simplify`) · `/bug` ถาม Yes/No · `/list-agents` แสดงให้เราคนเดียว · `/status` + `claude doctor` เตือน OTel exporter ไม่มี endpoint · `/chrome` บอกว่าถามก่อนทำบนเว็บ
- **ch.05 Permissions** — section "New in v2.1.328": auto mode สำหรับ Opus 4.6 / Sonnet 4.6 บน Bedrock, Agent Platform, Foundry, Claude apps gateway (`disableAutoMode` ปิด) · sandbox ที่เริ่มไม่ได้ถูกแจ้งตอนคำสั่งถัดไป (`sandbox.failIfUnavailable`) · `PermissionRequest` rewrite ไปคำสั่งที่ exclude จาก sandbox รันนอก sandbox · เตือนข้อความจาก session ที่ข้าม permission prompt
- **ch.09 MCP** — section "New in v2.1.328": `deniedMcpServers` แบบ `claude.ai <name>` มีผลใน cloud และ self-hosted runner session
- **ch.10 Hooks** — section "New in v2.1.328": `"onFailure": "block"` สำหรับ `mcp_tool` hook · managed `PostToolUse` ไม่ทำงานกับ call ที่ถูกปฏิเสธก่อนรัน · Code Mode ไม่รัน `UserPromptSubmit` กับ output สคริปต์ (ใช้ `PostToolUse` + `updatedToolOutput`) · `CLAUDE_CODE_DISABLE_DEFERRED_TOOL_RESUME`
- **ch.12 Subagents** — section "New in v2.1.328": subagent รอ subagent ของตัวเองเมื่อ `CLAUDE_CODE_FORK_SUBAGENT=0` · `claude -p` รอรวม 10 นาที (`CLAUDE_CODE_PRINT_BG_WAIT_CEILING_MS`) · progress summary บน Anthropic API เขียนโดย small fast model
- **ch.23 Environment Variables** — แถว `CLAUDE_CODE_DISABLE_DEFERRED_TOOL_RESUME` และ `CLAUDE_CODE_PRINT_BG_WAIT_CEILING_MS`
- README / README.EN — แถว What's-new (v2.1.328)

### Changed
- Version strings `2.1.327` → `2.1.328` (welcome banner, npm pin, badges, tutorial, ProjectEx2 compatibility)

### Why
- Sync กับ Claude Code `v2.1.328` — release ใหญ่ที่เปิด auto mode ให้ Opus 4.6 / Sonnet 4.6 บน third-party provider, ปรับ `/code-review` ให้โฟกัส bug, เพิ่ม `onFailure: "block"` ให้ `mcp_tool` hook และเพิ่ม flag/metric ของ self-hosted runner

---

## [1.112.0] — 2026-11-18

### Compatibility
- **Claude Code:** `v2.1.327+`

### Added
- **ch.03 Slash Commands** — section "New in v2.1.327": `/tui classic` (ชื่อใหม่ของ renderer แบบไม่เต็มจอ) · `/status` แสดงรายการ setup ที่พัง · `/config` บอกแถวที่ถูก override · `/install-github-app` ขอยืนยัน · `/export` ถามก่อนเขียนทับ
- **ch.05 Permissions** — section "New in v2.1.327": `ExitWorktree` ถามก่อนลบ worktree · permission prompt หยุดที่ No · เช็ก symlink/working directory เข้มขึ้น · `permissions.blockReadsOutsideWorkingDirectories` เข้มขึ้น · auto mode เมิน allow rule แบบ `Bash(pnpm dlx *)` + แจ้งว่าจะถอด fallback classifier แบบคิดเงิน · ค่ายาวมากถูก deny (WebFetch URL > 2,000 ตัวอักษร) · PowerShell ถามเพิ่ม · Claude in Chrome ไม่อัปโหลดไฟล์ credential
- **ch.06 Configuration** — section "New in v2.1.327": setting `attributionProject` · header `x-claude-code-managed-settings-checksum` · คำสั่ง Bash แรกเร็วขึ้น (`CLAUDE_CODE_DISABLE_SHELL_HEAD_START`) · cloud session ที่ Anthropic host เมิน settings ของ repo มากขึ้น
- **ch.09 MCP** — section "New in v2.1.327": `claude mcp add-json <name> -` อ่าน JSON จาก stdin · `claude mcp add --scope project` หยุดแทนเขียนทับ `.mcp.json` ที่ไม่มี `mcpServers` · log ของ MCP server ไม่เก็บเนื้อหาเต็ม
- **ch.12 Subagents** — section "New in v2.1.327": subagent ไม่ระบุ model คง model เดิมเมื่อ resume · subagent ที่ถูก sibling resume ทำตาม permission settings · subagent ตัวแรกรอ settings ของ model · background subagent ที่ restart รอ plugin · progress summary บน Bedrock/Vertex/Foundry ประหยัดขึ้น
- **ch.23 Environment Variables** — แถว `CLAUDE_CODE_DISABLE_SHELL_HEAD_START`
- README / README.EN — แถว What's-new (v2.1.327)

### Changed
- Version strings `2.1.326` → `2.1.327` (welcome banner, npm pin, badges, tutorial, ProjectEx2 compatibility)

### Why
- Sync กับ Claude Code `v2.1.327` — release ใหญ่ที่เพิ่ม `claude mcp add-json` ผ่าน stdin, `attributionProject`, `/tui classic` และขันความเข้มของ permission/path check อีกรอบ

---

## [1.111.0] — 2026-11-17

### Compatibility
- **Claude Code:** `v2.1.326+`

### Added
- **ch.02 CLI** — section "New in v2.1.326": คำเตือนตอนเริ่มเมื่อ `--allowedTools`/`--disallowedTools`/`--tools` มี rule ไม่ครบ · `--add-dir`/`/add-dir` ขึ้น trust prompt (`claude --bg` ปฏิเสธโฟลเดอร์ที่ยังไม่ trust) · `--await-initialize` ใช้คู่ `--bg`/`--worktree --tmux` ไม่ได้ · `claude --bare --bg` กับ API key ที่ยังไม่อนุมัติ · Ctrl+O แสดง startup notice ที่ซ่อนอยู่
- **ch.05 Permissions** — section "New in v2.1.326": sandbox ไม่เขียนโฟลเดอร์ sensitive ใน home (`sandbox.filesystem.allowWrite`) · ป้องกันไฟล์ sign-in (`.credentials.json`) · bypass mode ถามบาง tool call · auto mode กับ wildcard allow rule · managed `autoMode.environment` ไม่มี `"$defaults"` · mode เริ่มต้นเมื่อ policy ยังไม่โหลด (+ HIPAA config, `disableAutoMode`) · คำสั่งที่ approver rewrite ยังอยู่ใน sandbox (`dangerouslyDisableSandbox`) · `cp`/`mv` และค่ายาวมากถามก่อน · state ของ sandbox
- **ch.06 Configuration** — section "New in v2.1.326": `/status` บอกเมื่อฟีเจอร์ถูกปิด · error JSON บอกบรรทัด/คอลัมน์ · auto-compaction ใน plan mode ใช้ model ที่ตอบ (`opusplan`) · `OTEL_RESOURCE_INCLUDE_HOST` · self-hosted runner ภายใต้ `--trust-workspace false`
- **ch.09 MCP** — section "New in v2.1.326": `managed-mcp.json` ที่เพิ่มกลาง session · `claude mcp serve` เมิน `sandbox.excludedCommands`
- **ch.10 Hooks** — section "New in v2.1.326": `"decision": "block"` มีผลมากขึ้น · `updatedInput` เมื่อหลาย hook ตอบ · exit 127 · HTTP hook เมิน `Content-Length`/`Transfer-Encoding` · สีผล hook ใน transcript
- **ch.12 Subagents** — section "New in v2.1.326": subagent ใน worktree ปฏิเสธ git ที่ rewrite branch · `ExitWorktree` + `discard_changes` · card อนุมัติ plan 2 ตัวเลือก · Code Mode กับ agent teams · token count เมื่อมี subagent > 20 ตัว
- **ch.18 Plugins** — section "New in v2.1.326": field แสดงผลใน `plugin.json` ผิดรูปไม่บล็อก plugin · uninstall ลบไฟล์ MCP bundle · worktree session ข้าม plugin settings บางตัว · คำถาม `/plugin` เป็นรายการ · prop ใหม่ของ mod UI (`overflowX`, `maxLines`, `wrap="clip"`)
- **ch.23 Environment Variables** — แถว `OTEL_RESOURCE_INCLUDE_HOST`
- README / README.EN — แถว What's-new (v2.1.326)

### Changed
- Version strings `2.1.325` → `2.1.326` (welcome banner, npm pin, badges, tutorial, ProjectEx2 compatibility)

### Why
- Sync กับ Claude Code `v2.1.326` — release ใหญ่ที่เน้นความเข้มของ sandbox/permission, พฤติกรรม hook, worktree subagent และการโหลด plugin

---

## [1.110.0] — 2026-11-14

### Compatibility
- **Claude Code:** `v2.1.325+`

### Added
- **ch.05 Permissions** — section "New in v2.1.325": คำสั่ง Bash ใน sandbox เข้า permission flow ปกติ (`sandbox.autoAllowBashIfSandboxed: true` เพื่อคงแบบเดิม) · git อ่านอย่างเดียวนอกโปรเจกต์ถามก่อน (`--add-dir`) · `/loop`/scheduled tasks ถามก่อนรัน skill ที่มี `allowed-tools`/hooks (`Skill(name)`) · "Always allow" ใน Desktop/IDE/SDK · relative deny/ask rule มีผลใน added directories · sandbox กัน `.claude` ใน added directories · worktree isolation ปฏิเสธ `git bisect run`/`git maintenance`/`scalar`
- **ch.06 Configuration** — section "New in v2.1.325": `CLAUDE_CODE_MAX_CONTEXT_TOKENS` ครอบคลุม model ID `claude-` ที่ไม่รู้จัก · `/cost` และ `--max-budget-usd` นับการเรียก model ของ mod · allow rule ใน `settings.local.json` ต้อง trust ก่อนในโฟลเดอร์ที่ mount · cloud session เริ่มได้แม้ `sandbox.failIfUnavailable` · `promptSuggestionEnabled` ใน VS Code
- **ch.18 Plugins** — section "New in v2.1.325": `.mcpb`/`.dxt` แตกไฟล์ใต้ plugins directory · deprecate `pluginDigests` · ข้าม path/link ที่ไม่ปลอดภัย · skill ซ้อนใน `--plugin-dir` · marketplace `ref` รับ full commit ID · `ALL_PROXY` ใช้ CONNECT tunnel
- README / README.EN — แถว What's-new (v2.1.325)

### Changed
- Version strings `2.1.323` → `2.1.325` (welcome banner, npm pin, badges, tutorial, ProjectEx2 compatibility)

### Why
- Sync กับ Claude Code `v2.1.325` (upstream ข้าม 2.1.324) — sandboxed Bash ถามก่อนเป็นค่าเริ่มต้น, กฎ permission ของ scheduled tasks/skills, ปรับการโหลด plugin

---

## [1.109.0] — 2026-11-13

### Compatibility
- **Claude Code:** `v2.1.323+`

### Added
- **ch.03 Slash Commands** — section "New in v2.1.323": `/security-review` ถามก่อนรัน · คำสั่ง git แบบ inline ใน skill หยุดใน bare-repository worktree จนกว่าจะอนุญาต
- **ch.05 Permissions** — section "New in v2.1.323": "Don't ask again" ไม่บันทึกกฎที่ดูเหมือนมี secret · เตือนตอนเริ่มเมื่อมี `*` ในค่าตัวแปร (`Bash(PORT=* npm run dev)`) · auto mode ใช้ไม่ได้ → เริ่มใน Manual mode · sandbox ไม่นับสิทธิ์เขียนผ่าน symlink + `git worktree add/move/remove` read-only
- **ch.06 Configuration** — section "New in v2.1.323": Code Mode (experimental) · model ID ที่ไม่รู้จักถือว่า context 1M (เดิม 200K) · `ALL_PROXY` ไม่ครอบคลุม request ของ org settings/policy · `--settings` ไม่ใช่ JSON ที่ถูกต้องและมี `sandbox` หยุดการเริ่ม
- **ch.09 MCP** — section "New in v2.1.323": ถอด MCP client v1 (`MCP_SDK_GENERATION=v1` = โหมด compatibility) · approval ใน `.mcp.json` ต้องตรงชื่อ · ยืนยันการ sign-in MCP แม้ใน bypass/auto · `/mcp` บอก tool ที่ถูกตัด
- **ch.10 Hooks** — section "New in v2.1.323": permission check ล้มหลัง `PreToolUse` "allow" / `PermissionRequest` rewrite · heartbeat 30 วินาทีระหว่าง hook รันนานใน `-p`/SDK
- **ch.12 Subagents** — section "New in v2.1.323": ถอด `subagentStatusLine` · `CLAUDE_CODE_DISABLE_AGENT_PROGRESS_SUMMARIES`
- **ch.18 Plugins** — section "New in v2.1.323": `engines["claude-code"]` ใน `plugin.json` · `claude plugin validate` ตรวจ type ของ TypeScript hooks (`--strict`) · `engine.create` ต้อง hook ด้วยชื่อ · `tool.list` มีผลทุก agent · `unsetOptionCount` · deprecate setting `agent` ของ plugin
- **ch.23 Environment Variables** — แถวใหม่ `CLAUDE_CODE_DISABLE_AGENT_PROGRESS_SUMMARIES`, `CLAUDE_CODE_RESUME_HINT_COMMAND`, `CLAUDE_CODE_AUTOMOUNT_ROOTS`
- **ch.41 Background Agents** (atomic) — section "New in v2.1.323": `claude rm` เอาออกจากรายการไม่ได้ลบ · `/logout` ใน background session ใช้ได้
- README / README.EN — แถว What's-new (v2.1.323)

### Changed
- ch.23: `CLAUDE_CODE_OVERLOADED_RETRY_MAX_DELAY_MS` ค่าสูงสุดเพิ่มจาก 64000 เป็น 300000 *(v2.1.323)*
- Version strings `2.1.322` → `2.1.323` (welcome banner, npm pin, badges, tutorial, ProjectEx2 compatibility)

### Removed
- `subagentStatusLine` ถูกถอดใน upstream — หมายเหตุ payload เดิมในบท 12 คงไว้เป็นประวัติ พร้อมหมายเหตุการถอดใน New-in

### Why
- Sync กับ Claude Code `v2.1.323` — Code Mode, plugin `engines`, ถอด MCP client v1 และ `subagentStatusLine`, ปรับ permission/sandbox หลายจุด

---

## [1.108.0] — 2026-11-10

### Compatibility
- **Claude Code:** `v2.1.322+`

### Added
- **ch.06 Configuration** — section "New in v2.1.322": fast mode ใช้บน Vertex AI ได้ใน region `global`, `us` และ `eu` · ถ้า Vertex ปฏิเสธจะ fallback กลับไปความเร็วปกติ
- **ch.21 Special Features** — หมายเหตุ Fast Mode บน Vertex *(v2.1.322)*
- README / README.EN — แถว What's-new (v2.1.322)

### Changed
- Version strings `2.1.321` → `2.1.322` (welcome banner, npm pin, badges, tutorial, ProjectEx2 compatibility)

### Why
- Sync กับ Claude Code `v2.1.322` — fast mode รองรับ Vertex AI

---

## [1.107.0] — 2026-11-10

### Compatibility
- **Claude Code:** `v2.1.321+`

### Added
- **ch.02 CLI** — section "New in v2.1.321": `claude remote-control --settings <file>` (ใช้ settings file กับทุก session ที่เปิด), session ของ Remote Control อยู่ในโฟลเดอร์ที่เริ่มไว้ตลอด
- **ch.05 Permissions** — section "New in v2.1.321": `cp`/`mv` ที่เรียกผ่าน path (`/bin/cp`) ถูกตรวจ path เหมือนกัน, mod ที่ Claude เขียนเปิดเองใน auto/bypass mode และไม่โหลดใน `dontAsk`, tool call ของ mod (`$.tool.call`/`$.mcp.call`) ไม่ขึ้น permission prompt (deny/policy ยังมีผล)
- **ch.06 Configuration** — section "New in v2.1.321": **Claude Fable 5.2** (`claude-fable-5-2`) default Fable ตัวใหม่ 1M context $8/$40 ต่อ Mtok + cache read $0.20, ค่าที่เลือก Fable 5.1 ไว้ย้ายไป `fable`, ป้าย fast mode บอกชื่อโมเดล, managed `extraKnownMarketplaces` เข้มขึ้น + `claude plugin restore-set-aside`
- **ch.11 Skills** — section "New in v2.1.321": ไม่โหลด nested `.claude/skills` ใน `~/.claude/plugins`, session แบบ headless โหลด mod ใน `.claude/skills` ใหม่เมื่อไฟล์เปลี่ยน
- **ch.23 Environment Variables** — แถวใหม่ `CLAUDE_CODE_PLUGIN_DIR_WATCH`
- **ch.41 Background Agents** (atomic) — section "New in v2.1.321": notification ของคำสั่ง background และผล TaskStop ย่อคำสั่งที่ยาวเกิน 1,000 ตัวอักษร
- README / README.EN — แถว What's-new (v2.1.321)

### Changed
- Model lineup: Fable 5.2 เป็น default Fable แทน Fable 5.1 — ตัวอย่าง `--model` ใน ch.02, ตาราง/รายการโมเดลใน ch.06 (Fable 5.1 = default ตัวก่อน 2.1.257–2.1.320), ตาราง ch.25, บรรทัด "Applies to" ch.26, lineup ใน README
- Version strings `2.1.319` → `2.1.321` (welcome banner, npm pin, badges, tutorial, ProjectEx2 compatibility)

### Why
- Sync กับ Claude Code `v2.1.321` (upstream ข้าม 2.1.320) — โมเดล Fable 5.2, flag ใหม่ของ `claude remote-control`, behavior change ของ mods/permissions/skills และ env var ใหม่

---

## [1.106.0] — 2026-11-07

### Compatibility
- **Claude Code:** `v2.1.319+`

### Added
- **ch.03 Slash Commands** — section "New in v2.1.319": `/claude-api latency-optimize`, แถว "Earlier in this session" ใน `/tasks`, `/loop` แบบ self-paced จบเองเมื่อไม่ได้นัดรอบถัดไป (`CLAUDE_CODE_LOOP_KEEPALIVE=1` คงพฤติกรรมเดิม), `/model` รวมรุ่นเก่าไว้ใต้ "More models"
- **ch.05 Permissions** — section "New in v2.1.319": setting `permissions.denyInsteadOfPrompting`, auto mode เลิกถอยไปใช้ classifier ในตัวเมื่อปิด telemetry/feature flag (รวมหลัง LLM gateway), `CLAUDE_CODE_AUTO_MODE_SERVER=1` หลัง gateway ใช้ได้แม้ตั้ง `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS`, โปรเจกต์/plugin เปิดการตรวจฝั่ง server กลับไม่ได้, deny ที่กว้างกว่าชนะ ask แบบ exact, `which` ที่มี flag แปลกต้องขออนุญาต
- **ch.09 MCP** — section "New in v2.1.319": MCP task ใน terminal ย้ายไป background ทันทีและแจ้งผลเมื่อเสร็จ ใช้ได้โดยไม่ต้องดึง feature flag
- **ch.23 Environment Variables** — แถวใหม่ `CLAUDE_CODE_DISABLE_MCP_TASK_BACKGROUND`, `CLAUDE_CODE_DISABLE_MCP_TASKS`, `CLAUDE_CODE_DISABLE_FEATURE_FLAGS`, `CLAUDE_CODE_LOOP_KEEPALIVE`
- README / README.EN — แถว What's-new (v2.1.319)

### Changed
- Version strings `2.1.318` → `2.1.319` (welcome banner, npm pin, badges, tutorial, ProjectEx2 compatibility)

### Why
- Sync กับ Claude Code `v2.1.319` — setting permission ใหม่, MCP task แบบ background, behavior change ของ auto mode และ `/loop`

---

## [1.105.0] — 2026-11-04

### Compatibility
- **Claude Code:** `v2.1.318+`

### Added
- **ch.02 CLI** — section "New in v2.1.318": วันหมดอายุ sign-in ใน `claude auth status` (`loginExpiresAt`) และ JSON ของ `claude -p` (`credential_expires_at`), คำเตือน stderr 10 วันก่อนหมดอายุใน text output ของ `claude -p`
- **ch.09 MCP** — section "New in v2.1.318": รายการ URL ใน `deniedMcpServers` บล็อก server ที่ Anthropic จัดให้และ connector ใน cloud session / self-hosted runner ด้วย, MCP tool ที่ถูกเรียกก่อนโหลดคืน input schema
- **ch.12 Subagents** — section "New in v2.1.318": background subagent ย้าย shell command ไป background หลัง 3 นาทีทุก provider, subagent หยุดแทนการสลับโมเดลเมื่อตั้ง "Ask each time", progress summary รอได้สูงสุด 5 นาทีบน cache เย็น
- README / README.EN — แถว What's-new (v2.1.318)

### Changed
- Version strings `2.1.317` → `2.1.318` (welcome banner, npm pin, badges, tutorial, ProjectEx2 compatibility)

### Why
- Sync กับ Claude Code `v2.1.318` — ของใหม่ด้าน sign-in expiry สำหรับงาน headless, การ deny MCP connector และ behavior change ของ subagent

---

## [1.104.0] — 2026-11-03

### Compatibility
- **Claude Code:** `v2.1.317+`

### Added
- **ch.05 Permissions** — section "New in v2.1.317": account email check (web/shell tool calls ask before sending your account email to the network) และ notice ของ auto mode เมื่อไม่มีคำตอบให้ tool call ของ subagent
- **ch.06 Configuration** — section "New in v2.1.317": OTel attributes `anthropic.plan` / `anthropic.seat_type` / `anthropic.provider` / `anthropic.custom_base_url`, subagent/teammate ที่ใช้โมเดลต่างจากบทสนทนาหลักใช้ effort ของโมเดลนั้น, Read เลิกคืน stub "unchanged", Claude apps gateway cost report (`GET /v1/organizations/analytics/cost`) + `admin.identity_retention_days`
- **ch.23 Environment Variables** — แถว `CLAUDE_CODE_DISABLE_NESTED_SESSION_ID`
- README / README.EN — แถว What's-new (v2.1.317)

### Changed
- Version strings `2.1.316` → `2.1.317` (welcome banner, npm pin, badges, tutorial, ProjectEx2 compatibility)

### Why
- Sync กับ Claude Code `v2.1.317` — ของใหม่ด้าน privacy (email check), observability (OTel attributes) และ behavior change ของ subagent effort / Read tool

---

## [1.103.0] — 2026-10-31

### Compatibility
- **Claude Code:** `v2.1.316+`

### Added
- **New in v2.1.316** ในบท 05 Permissions EN+TH (guide หน้าเดียว + atomic note): `autoMode.allow` ที่ไม่มี `"$defaults"` ไม่ถอดกฎ built-in ของ auto mode สำหรับ prompt ของ scheduled task อีกต่อไป
- **New in v2.1.316** ในบท 06 Configuration EN+TH:
  - Fast mode ของ Opus 4.8 ถูก deprecate (ตั้งแต่ 30 ต.ค. 2026) และจะถูกถอด 30 พ.ย. 2026 — หลังจากนั้นได้ error แทนการ fallback · ย้ายไป Opus 5.5
  - Claude apps gateway: pooled group budget (`pooled_budget` ใน spend limits admin API) · `managed.policy_mode: layered` · `guardrail.input_tagging` บน Bedrock upstream (`all_messages_and_system` tag system prompt ด้วย)
  - Server-managed settings ของ Team/Enterprise มีผลโดยไม่ต้องกดอนุมัติ และสำเนาที่ verify ไม่ผ่านถูกปฏิเสธ
- **แถว env var ใหม่ 3 ตัว** ในบท 23 (guide + atomic, EN+TH): `CLAUDE_CODE_DISABLE_ULTRATHINK`, `CLAUDE_CODE_SUBAGENT_EFFORT`, `CLAUDE_CODE_DISABLE_LOOPED_CROSS_CERT_DROP`
- **แถว What's-new ของ `v2.1.316`** ใน README.md + README.EN.md

### Changed
- **หมายเหตุ lineup fast mode** ในบท 06 (atomic EN+TH) และบท 21 Special Features (guide + atomic, EN+TH) — เติมกำหนดถอด fast mode ของ Opus 4.8 และให้ย้ายไป Opus 5.5
- **Version strings** bumped `2.1.314` → `2.1.316` (welcome banner, npm pin, ตัวอย่างใน tutorial, compatibility ของ ProjectEx2, badge/version ใน README.md + README.EN.md) — heading "New in" และ version stamp ประวัติคงไว้ตามเดิม

### Why
- Upstream `2.1.316` (ข้าม `2.1.315` ใน changelog ทางการ) deprecate fast mode ของ Opus 4.8, เพิ่ม env var 3 ตัว (ปิด `ultrathink`, effort ของ subagent, cross-cert แบบวน), เพิ่ม option ของ Claude apps gateway, เปลี่ยนพฤติกรรม server-managed settings และ `autoMode.allow` · ที่เหลือ (bug fix, UI polish และของฝั่ง VS Code/Cloud sessions/Claude Tag/Code Review/self-hosted runner) ข้ามไว้

---

## [1.102.0] — 2026-10-30

### Compatibility
- **Claude Code:** `v2.1.314+`

### Added
- **New in v2.1.314** ในบท 05 Permissions EN+TH (guide หน้าเดียว + atomic note):
  - `permissions.blockWritesOutsideWorkingDirectories` — Write/Edit/NotebookEdit ปฏิเสธ path นอก working directories ในทุก permission mode
  - แท็บ review ของ `/permissions` เปลี่ยนชื่อเป็น "Recently blocked" — footer บอกผลของ Esc และไม่ยอมให้อนุมัติ call ที่อ่านไม่ครบ
- **New in v2.1.314** ในบท 06 Configuration EN+TH:
  - Claude apps gateway upstream: list `groups` (ส่งเฉพาะ developer ใน IdP group ที่ระบุ รวมตอน failover) และ `guardrail_trace` บน Bedrock upstream (log guardrail filter ที่ทำงาน โดยไม่เก็บข้อความที่ match)
  - Idle compaction ใน VS Code และแท็บ Code ของ Claude Desktop · ทำงานกับ subscriber ที่ปิด telemetry และบน Bedrock/Vertex/Foundry/LLM gateway เมื่อเปิด prompt cache หนึ่งชั่วโมง
- **New in v2.1.314** ในบท 10 Hooks EN+TH: เงื่อนไข `if` แบบ `Monitor(tail *)` match shell command ของ Monitor tool · hook ที่ match Bash รันกับคำสั่งที่ Monitor สั่งด้วย (block/ask ได้ แต่ approve/rewrite ไม่ได้) · output ของ PreCompact hook ถูกตัดที่ 10,000 ตัวอักษรต่อ hook
- **แถว What's-new ของ `v2.1.314`** ใน README.md + README.EN.md

### Changed
- **แถว env var `FORCE_HYPERLINK`** ในบท 23 (guide + atomic, EN+TH) — เติมว่าค่า `false`/`no`/`off` ตอนนี้ปิด hyperlink แทนที่จะเปิด
- **Version strings** bumped `2.1.312` → `2.1.314` (welcome banner, npm pin, ตัวอย่างใน tutorial, compatibility ของ ProjectEx2, badge/version ใน README.md + README.EN.md) — heading "New in" และ version stamp ประวัติคงไว้ตามเดิม

### Why
- Upstream `2.1.314` (ข้าม `2.1.313` ใน changelog ทางการ) เพิ่ม setting กันการเขียนนอก working directories, ขยาย idle compaction ไป VS Code/Desktop, เพิ่ม option ของ apps gateway upstream, ให้ hook ครอบคลุมคำสั่งของ Monitor และเปลี่ยนความหมายของ `FORCE_HYPERLINK=false` · ที่เหลือ (bug fix, UI polish, skill bundled, และของฝั่ง VS Code/Cloud sessions/Remote Control/Claude Tag/self-hosted runner) ข้ามไว้

---

## [1.101.0] — 2026-10-28

### Compatibility
- **Claude Code:** `v2.1.312+`

### Added
- **New in v2.1.312** ในบท 06 Configuration EN+TH (guide หน้าเดียว + atomic note):
  - เลิกส่ง OpenTelemetry event `claude_code.safety_event`
  - OpenTelemetry `mcp_server.name` รายงานชื่อจริงของ remote MCP server แบบ URL ตายตัวที่มาจาก plugin ใน official Anthropic marketplace แทน `custom`
  - Bedrock/Vertex/Foundry/Mantle: ชื่อโมเดลที่ไม่รู้จัก (custom deployment, inference profile ARN) ใช้ system prompt แบบสั้น (`CLAUDE_CODE_SIMPLE_SYSTEM_PROMPT=0` คง prompt เต็ม) และการสลับโมเดลหลังข้อความถูก flag ครอบคลุมชื่อเหล่านี้ (`CLAUDE_CODE_DISABLE_REFUSAL_FALLBACK=1` ปิด)
  - ข้อความ usage limit เรียกหน้าต่าง 5 ชั่วโมงว่า "5-hour limit" แทน "session limit"
- **New in v2.1.312** ในบท 10 Hooks EN+TH: prompt/agent hook รันพร้อมกันได้สูงสุด 24 ตัวต่อ session (รวม sub-agent) + อีกไม่เกิน 12 ตัวที่รอเกิน timeout · `timeout` ต่ำกว่า 1 วินาทีนับเป็น 1 วินาที
- **New in v2.1.312** ในบท 12 Subagents EN+TH: `autoCompactWindow` ของ subagent ลด window ของ `CLAUDE_CODE_AUTO_COMPACT_WINDOW` ได้แล้ว (แต่ไม่เพิ่ม)
- **แถวตาราง env var** `CLAUDE_CODE_SIMPLE_SYSTEM_PROMPT` และ `CLAUDE_CODE_DISABLE_REFUSAL_FALLBACK` ในบท 23 (guide + atomic, EN+TH)
- **แถว What's-new ของ `v2.1.312`** ใน README.md + README.EN.md

### Changed
- **Version strings** bumped `2.1.311` → `2.1.312` (welcome banner, npm pin, ตัวอย่างใน tutorial, compatibility ของ ProjectEx2, badge/version ใน README.md + README.EN.md) — heading "New in" และ version stamp ประวัติคงไว้ตามเดิม

### Why
- Upstream `2.1.312` เปลี่ยนเพดาน concurrency ของ prompt/agent hook, ให้ `autoCompactWindow` ของ subagent มีผลกับ `CLAUDE_CODE_AUTO_COMPACT_WINDOW`, ปรับ system prompt/refusal fallback สำหรับชื่อโมเดลที่ไม่รู้จักบน cloud providers, ถอด OTel `safety_event` และเปลี่ยนชื่อ "session limit" เป็น "5-hour limit" · ที่เหลือ (`oidc.user_id_claim` ของ apps gateway, click to send, bug fix, UI polish และของฝั่ง VS Code/Cloud sessions/Remote Control/Claude Tag/Code Review) ข้ามไว้

---

## [1.100.0] — 2026-10-27

### Compatibility
- **Claude Code:** `v2.1.311+`

### Added
- **New in v2.1.311** ในบท 02 CLI Commands EN+TH (guide หน้าเดียว + atomic note):
  - `claude self-hosted-runner --hold-idle-file` / `--max-hold-min` — คง session ที่ idle ไว้ระหว่างที่ host รายงานว่ามี process ที่ session ทิ้งไว้รันอยู่
  - `ultrathink` ใน terminal แบบ interactive รัน turn ที่ effort xhigh บน Opus 5.5, Sonnet 5.5, Haiku 5.5 และ Fable 5.1 ผ่าน API ของ Anthropic (พิมพ์ระหว่างทำงานจะยก effort ส่วนที่เหลือของ turn) · ไฮไลต์สีรุ้งขึ้นเฉพาะจุดที่ยก effort ได้
  - ชื่อ/ID โมเดลไม่แสดง suffix `[1m]` บนโมเดลที่ suffix ไม่มีผล (ยังพิมพ์ได้)
  - `--output-format json` / `stream-json` เขียน DEL, C1 control และ Unicode format character ใน string เป็น `\uXXXX` (ค่าหลัง parse เหมือนเดิม)
- **แถวตาราง env var** `CLAUDE_CODE_MODEL_CATALOG` ในบท 23 (guide + atomic, EN+TH)
- **แถว What's-new ของ `v2.1.311`** ใน README.md + README.EN.md

### Changed
- **Version strings** bumped `2.1.310` → `2.1.311` (welcome banner, npm pin, ตัวอย่างใน tutorial, compatibility ของ ProjectEx2, badge/version ใน README.md + README.EN.md) — heading "New in" และ version stamp ประวัติคงไว้ตามเดิม

### Why
- Upstream `2.1.311` เพิ่ม runner flags, เปลี่ยน `ultrathink` ให้ยก effort เป็น xhigh, ตัด suffix `[1m]` ที่ไม่มีผล, เปลี่ยนการ escape ของ JSON output และเพิ่ม `CLAUDE_CODE_MODEL_CATALOG` สำหรับ Bedrock/Mantle/Vertex/Foundry · ที่เหลือเป็น bug fix, UI polish และของฝั่ง VS Code/Cloud sessions/Claude Tag/Code Review ซึ่งข้ามไว้

---

## [1.99.0] — 2026-10-24

### Compatibility
- **Claude Code:** `v2.1.310+`

### Added
- **New in v2.1.310** ในบท 41 Background Agents EN+TH (atomic note — guide หน้าเดียวไม่มีบท 41):
  - Monitor tool และ plugin monitor ใช้ได้บน Bedrock, Vertex และ Foundry รวมถึงตอนปิด telemetry หรือ nonessential traffic · foreground sleep นาน ๆ ถูกบล็อกบนสภาพแวดล้อมเหล่านี้ด้วย
- **แถว What's-new ของ `v2.1.310`** ใน README.md + README.EN.md

### Changed
- **Version strings** bumped `2.1.309` → `2.1.310` (welcome banner, npm pin, ตัวอย่างใน tutorial, compatibility ของ ProjectEx2, badge/version ใน README.md + README.EN.md) — heading "New in" และ version stamp ประวัติคงไว้ตามเดิม

### Why
- Upstream `2.1.310` เปิด Monitor tool / plugin monitor ให้ Bedrock/Vertex/Foundry และ session ที่ปิด telemetry/nonessential traffic (พร้อมบล็อก foreground sleep นาน ๆ) · ที่เหลือเป็น bug fix, UI polish และของฝั่ง VS Code/Cloud sessions/Claude Tag/Code Review ซึ่งข้ามไว้

---

## [1.98.0] — 2026-10-23

### Compatibility
- **Claude Code:** `v2.1.309+`

### Added
- **New in v2.1.309** ใน 2 บท EN+TH (guide หน้าเดียว + atomic note):
  - บท 02 CLI Commands — `claude ultrareview` ต้องผ่าน workspace trust (ถามบน terminal ไม่งั้นปฏิเสธ) · สคริปต์ใส่ `--trust-workspace` (ไม่รับค่า — ใส่เลข PR/base branch ไว้ก่อน) หรือตั้ง `CLAUDE_CODE_DISABLE_ULTRAREVIEW_TRUST_CHECK=1`
  - บท 05 Permissions — `sed -i` ได้ Bash prompt มาตรฐานและรันตามที่เขียน (ไม่ใช่ preview จำลอง, `/rewind` ไม่กู้ให้) · `rm`/`rmdir` อันตรายใน bypass mode บน Desktop app และ VS Code ถูก deny ทันทีพร้อม rewrite hint · คำสั่งที่ settings ยกเว้นจาก sandbox ถามก่อนเขียนลง path ใน write-list เมื่อ sandbox เปิดแต่รันไม่ได้ (fallback แบบไม่ sandbox ถูกปฏิเสธ)
- **แถวตาราง env var** `CLAUDE_CODE_DISABLE_ULTRAREVIEW_TRUST_CHECK` ในบท 23 (guide + atomic, EN+TH)
- **ตัวอย่าง `--trust-workspace`** ในโค้ด `claude ultrareview` สำหรับ CI ของบท 16 Headless Mode (guide + atomic, EN+TH)
- **แถว What's-new ของ `v2.1.309`** ใน README.md + README.EN.md

### Changed
- **Version strings** bumped `2.1.308` → `2.1.309` (welcome banner, npm pin, ตัวอย่างใน tutorial, compatibility ของ ProjectEx2, badge/version ใน README.md + README.EN.md) — heading "New in" และ version stamp ประวัติคงไว้ตามเดิม

### Why
- Upstream `2.1.309` บังคับ workspace trust ให้ `claude ultrareview` (กระทบตัวอย่าง CI เดิมในคู่มือ), เปลี่ยน `sed -i` ให้ผ่าน Bash prompt จริง, deny `rm`/`rmdir` อันตรายใน bypass mode บน Desktop/VS Code ทันที และให้คำสั่งที่ยกเว้นจาก sandbox ถามก่อนเขียนเมื่อ sandbox รันไม่ได้ · ที่เหลือเป็น bug fix, UI polish และของฝั่ง VS Code/Cloud sessions/Claude Tag/Code Review ซึ่งข้ามไว้

---

## [1.97.0] — 2026-10-22

### Compatibility
- **Claude Code:** `v2.1.308+`

### Changed
- Version strings bump `2.1.307` → `2.1.308` (welcome banner, npm pin, ตัวอย่างใน tutorial, compatibility ของ ProjectEx2, badge/version ใน README.md + README.EN.md) — heading "New in" และ version stamp ประวัติคงไว้ตามเดิม

### Why
- Claude Code `v2.1.308` มีแค่ "Bug fixes and reliability improvements" ตาม changelog ทางการ — ไม่มี model/คำสั่ง/flag/setting/env var ใหม่ จึงไม่มี section "New in" เพิ่ม แค่ sync เลขเวอร์ชันให้ตรงกับ npm latest

---

## [1.96.0] — 2026-10-22

### Compatibility
- **Claude Code:** `v2.1.307+`

### Added
- **New in v2.1.307** ใน 3 บท EN+TH (guide หน้าเดียว + atomic note):
  - บท 02 CLI Commands — checkout hook ของ self-hosted runner ถูกหยุดที่ 30 นาทีเป็นค่า default (setup ของ session ล้มเหลว) · ขยายด้วย `--checkout-hook-timeout-min` หรือตั้ง `0`
  - บท 03 Slash Commands — `/claude-api api-version` ย้ายโค้ด Claude API ไปใช้ API version `2026-10-21`
  - บท 06 Configuration — `axScreenReader` และ `CLAUDE_AX_SCREEN_READER` ในบล็อก `env` มีผลเฉพาะจาก user/managed/`--settings` (ตั้งแต่ 2.1.305) · OpenTelemetry event ใหม่ `claude_code.safety_event` สำหรับทุก tool call ที่ permission rule/auto mode/safety check/hook/sandbox หยุด ถามยืนยัน หรือตีกลับ
- **แถว What's-new ของ `v2.1.307`** ใน README.md + README.EN.md

### Changed
- **Version strings** bumped `2.1.306` → `2.1.307` (welcome banner, npm pin, ตัวอย่างใน tutorial, compatibility ของ ProjectEx2, badge/version ใน README.md + README.EN.md) — heading "New in" และ version stamp ประวัติคงไว้ตามเดิม

### Why
- Upstream `2.1.307` เพิ่ม `/claude-api api-version`, OTel event `claude_code.safety_event`, จำกัดที่มาของ `axScreenReader`/`CLAUDE_AX_SCREEN_READER` และตั้ง timeout 30 นาทีให้ checkout hook ของ self-hosted runner · ที่เหลือเป็น bug fix, UI polish และของฝั่ง VS Code/Cloud sessions/Code Review (`@claude review stop` — คู่มือยังไม่ครอบคลุม Code Review) ซึ่งข้ามไว้

---

## [1.95.0] — 2026-10-21

### Compatibility
- **Claude Code:** `v2.1.306+`

### Changed
- Version strings bump `2.1.305` → `2.1.306` (welcome banner, npm pin, ตัวอย่างใน tutorial, compatibility ของ ProjectEx2, badge/version ใน README.md + README.EN.md) — heading "New in" และ version stamp ประวัติคงไว้ตามเดิม

### Why
- Claude Code `v2.1.306` มีแค่ bug fixes ตาม changelog ทางการ (`claude -p` ใน cloud session ขึ้น "Not logged in", API error ถูกแทนด้วย "prompt is too long" ใน session ที่มี MCP tools เยอะ) — ไม่มี model/คำสั่ง/flag/setting/env var ใหม่ จึงไม่มี section "New in" เพิ่ม แค่ sync เลขเวอร์ชันให้ตรงกับ npm latest

---

## [1.94.0] — 2026-10-21

### Compatibility
- **Claude Code:** `v2.1.305+`

### Added
- **New in v2.1.305** ใน 4 บท EN+TH (guide หน้าเดียว + atomic note):
  - บท 03 Slash Commands — คำเตือนใน `/usage` เป็นวิธีแก้บรรทัดเดียวที่บอกที่มา กด `f` เพื่อ apply (ชุดเดียวกันใน VS Code และ `/doctor`) · ยืนยันการลบใน `/artifacts` ไม่รับ `y`/`n` แล้ว (1/Enter เก็บ · 2 ลบ · Esc ยกเลิก)
  - บท 06 Configuration — `sandbox.allowNestedUserNamespaces` ให้คำสั่งใน sandbox บน Linux สร้าง user namespace ได้ (Chromium, rootless podman) พร้อมข้อควรระวังว่าเลี่ยงการป้องกันไฟล์ของ sandbox ได้
  - บท 09 MCP Servers — `allowedMcpServers` เลิกกรอง stdio server ใน `managed-mcp.json` ที่ใช้ `${VAR}` เฉพาะใน `env` (กลับมาโหลดเมื่ออัปเกรด · ใช้ `deniedMcpServers` กัน)
  - บท 18 Plugins — plugin ที่ Claude Desktop mount ตาม path ไม่คง `allowed-tools` ภายใต้ `allowManagedPermissionRulesOnly`
- **บท 23 Environment Variables** — แถว `CLAUDE_CODE_RETRY_WATCHDOG_USAGE_LIMIT_RECHECK_MS` (ให้โหมด retry แบบ unattended สังเกตเห็น usage limit ที่ถูกปลดก่อน reset)
- **แถว What's-new ของ `v2.1.305`** ใน README.md + README.EN.md

### Changed
- **Version strings** bumped `2.1.304` → `2.1.305` (welcome banner, npm pin, ตัวอย่างใน tutorial, compatibility ของ ProjectEx2, badge/version ใน README.md + README.EN.md) — heading "New in" และ version stamp ประวัติคงไว้ตามเดิม

### Why
- Upstream `2.1.305` เพิ่ม setting `sandbox.allowNestedUserNamespaces` และ env var `CLAUDE_CODE_RETRY_WATCHDOG_USAGE_LIMIT_RECHECK_MS`, เปลี่ยนพฤติกรรม `allowedMcpServers` กับ stdio server ที่ใช้ `${VAR}` ใน `env`, ตัด `allowed-tools` ของ plugin ที่ Desktop mount ตาม path ภายใต้ policy องค์กร, ปรับ `/usage` ให้กด `f` แก้ได้ และเปลี่ยนปุ่มยืนยันลบใน `/artifacts` · ที่เหลือเป็น bug fix (รวม regression tool search บน Vertex/Bedrock จาก 2.1.304), UI polish ของ mod/Remote Control และของฝั่ง Claude Tag/Code Review/Cloud sessions ซึ่งข้ามไว้

---

## [1.93.0] — 2026-10-20

### Compatibility
- **Claude Code:** `v2.1.304+`

### Added
- **New in v2.1.304** ใน 6 บท EN+TH (guide หน้าเดียว + atomic note):
  - บท 03 Slash Commands — `/auto-mode-setup` (ตัวช่วยตั้งค่า auto mode ใช้ได้บน Bedrock/Vertex/Foundry/Claude apps gateway/ปิด telemetry) · `/claude-api managed-agents-secure` · `/reload-skills` ส่งเฉพาะ skill ใหม่/ที่เปลี่ยน · ยืนยันการลบใน `/artifacts` เป็นตัวเลือกมีเลข · `/fast` บน Opus 5.5 ไม่มีป้าย "(research preview)"
  - บท 09 MCP Servers — tool search เปิดเป็นค่า default หลัง `ANTHROPIC_BASE_URL` แบบกำหนดเอง (400/422 ส่งซ้ำโดยไม่ใช้) · cloud session ไม่รอ stdio MCP server ของ plugin ที่ sync จาก claude.ai (ยกเว้น `alwaysLoad: true`)
  - บท 11 Skills — compaction ส่งรายการ skill ใหม่ให้เอง · จำกัด hook ของ skill ต่อแหล่งที่ 1,024 hook / matcher 16,384 ตัวอักษรต่อ session · skill ที่ hook ถูกกันไว้ภายใต้ policy plugin-only ไม่ได้ `allowed-tools`
  - บท 17 IDE Integration — background sub-agent ใน VS Code แสดงเป็นบรรทัดสถานะเดียวใต้การ์ด Agent · mod วาดใน chat panel ได้บน Bedrock/Vertex/Foundry/gateway/ปิด telemetry
  - บท 18 Plugins — `decider: "person"` ในคำตอบ `tool.check` · `e.isReadOnly` · hook `settings.read` ได้รับทุก settings layer (ทำเพดานขององค์กรได้ รวม `cleanupPeriodDays`) · บรรทัด transcript เมื่อ plugin ข้าม mod hook · `claude plugin validate` เลิกทำนายตำแหน่งรัน hook ของ mod
  - บท 19 Session Management — คำเตือนก่อน resume บทสนทนาเก่าที่จะกินโควตา 5 ชั่วโมงบน Pro/Max
- **บท 23 Environment Variables** — แถว `CLAUDE_CODE_AUTO_COMPACT_WINDOW` (รับ suffix `k`/`M` เหมือน `--autocompact` และเตือนเมื่อค่าเกินช่วง)
- **แถว What's-new ของ `v2.1.304`** ใน README.md + README.EN.md

### Changed
- **Version strings** bumped `2.1.303` → `2.1.304` (welcome banner, npm pin, ตัวอย่างใน tutorial, compatibility ของ ProjectEx2, badge/version ใน README.md + README.EN.md) — heading "New in" และ version stamp ประวัติคงไว้ตามเดิม

### Why
- Upstream `2.1.304` เพิ่ม slash command `/auto-mode-setup` และ `/claude-api managed-agents-secure`, ขยาย mod API (`decider`, `isReadOnly`, `settings.read` แบบ layer), เปลี่ยนพฤติกรรม skill list หลัง compaction / `/reload-skills`, จำกัด hook ของ skill, เปิด tool search หลัง gateway และเพิ่มคำเตือน resume บน Pro/Max · ที่เหลือเป็น bug fix, UI polish และของฝั่ง Claude Tag/Code Review/Cloud sessions ซึ่งข้ามไว้

---

## [1.92.0] — 2026-10-19

### Compatibility
- **Claude Code:** `v2.1.303+`

### Changed
- Version strings bump `2.1.302` → `2.1.303` (welcome banner, npm pin, ตัวอย่างใน tutorial, compatibility ของ ProjectEx2, badge/version ใน README.md + README.EN.md) — heading "New in" และ version stamp ประวัติคงไว้ตามเดิม

### Why
- Claude Code `v2.1.303` มีแค่ bug fixes and reliability improvements ตาม changelog ทางการ — ไม่มี model/คำสั่ง/flag/setting/env var ใหม่ จึงไม่มี section "New in" เพิ่ม แค่ sync เลขเวอร์ชันให้ตรงกับ npm latest

---

## [1.91.0] — 2026-10-17

### Compatibility
- **Claude Code:** `v2.1.302+`

### Added
- **New in v2.1.302** ใน 4 บท EN+TH (guide หน้าเดียว + atomic note):
  - บท 05 Permissions — `claude -p` และ Agent SDK ที่ไม่ได้ระบุ permission mode เริ่มที่ `default` บน third-party provider (ปิด telemetry หรือติดตั้งใหม่) · server-side auto mode compact บทสนทนาที่ยาวเกิน safety check แทนการ deny · `CLAUDE_CODE_AUTO_MODE_MODEL`
  - บท 06 Configuration — แถว `Idle compaction` ใน `/config` สำหรับปิด/เปิด idle compaction
  - บท 10 Hooks — prompt hook และ agent hook รันพร้อมกันได้สูงสุด 12 ตัวต่อ event ที่เหลือรอคิว
  - บท 12 Subagents — fork subagent (`subagent_type: "fork"`) เปิดเป็นค่าเริ่มต้นใน `claude -p`, Agent SDK, desktop app และ VS Code · desktop/VS Code รัน subagent ของบทสนทนาหลักใน background เสมอ ส่วน Agent call ของ subagent เองรัน foreground
  - บท 23 Environment Variables — `CLAUDE_CODE_AUTO_MODE_MODEL` · `CLAUDE_CODE_FORK_SUBAGENT`
- **แถว What's-new ของ `v2.1.302`** ใน README.md + README.EN.md

### Changed
- **Version strings** bumped `2.1.301` → `2.1.302` (current-version references only; historical sections kept)

### Why
- Upstream `2.1.302` เพิ่ม env var 1 ตัว (`CLAUDE_CODE_AUTO_MODE_MODEL`), แถวใหม่ใน `/config`, เปลี่ยน default ของ fork subagent / การรัน subagent แบบ background / permission mode ของ `claude -p` บน third-party provider และจำกัด concurrency ของ prompt/agent hook · ที่เหลือเป็น bug fix, UI polish, ของฝั่ง Cloud sessions/Claude Tag/Code Review และ notice ปิด Claude Design แบบ standalone (คู่มือไม่ได้ครอบคลุม `/design-sync`) ซึ่งข้ามไว้

---

## [1.90.0] — 2026-10-16

### Compatibility
- **Claude Code:** `v2.1.301+`

### Added
- **New in v2.1.301** ใน 6 บท EN+TH (guide หน้าเดียว + atomic note):
  - บท 04 Keyboard Shortcuts — vim motion `%` (กระโดดไปวงเล็บคู่ ใช้ร่วม `d`/`c`/`y` ได้) · ช่องพิมพ์อิสระของ AskUserQuestion รองรับ vim NORMAL mode
  - บท 06 Configuration — สลับไปโมเดลที่ context เล็กกว่า: บทสนทนาที่ยาวเกินถูกสรุปด้วยโมเดลเดิมก่อน · alias `fable`/`best` retry ด้วย Fable ตัวก่อนหน้าเมื่อองค์กรยังใช้ตัวใหม่สุดไม่ได้
  - บท 11 Skills — skill `claude-api` มีคำแนะนำ OpenTelemetry tracing (`ant` CLI) · เติมชื่อ argument ได้สูงสุด 64 ชื่อ ชื่อละไม่เกิน 64 ตัวอักษร
  - บท 17 IDE Integration — VS Code render สูตร LaTeX · ลิงก์ "Get more usage" บนแบนเนอร์ usage limit (VS Code/JetBrains)
  - บท 18 Plugins — `rows` ใน `Input` ของ mod · tree เหนือ dialog คำถามใส่ Markdown ได้ถึง 48 แถว (นอก terminal) · `.catch` ของ mod hook ทำงานเฉพาะตอน throw/timeout · `$.env.set` resolve เป็น `{}` / `{ deny }`
  - บท 23 Environment Variables — `CLAUDE_CODE_RETRY_WATCHDOG_MAX_USAGE_LIMIT_WAIT_MS` + โน้ต OpenTelemetry `tool_decision` (`classifier_verdict`, `permission_mode`, `classifier_category`)
- **แถว What's-new ของ `v2.1.301`** ใน README.md + README.EN.md

### Changed
- **Version strings** bumped `2.1.300` → `2.1.301` (current-version references only; historical sections kept)

### Why
- Upstream `2.1.301` เพิ่ม env var 1 ตัว, field ใหม่ใน OpenTelemetry `tool_decision`, vim motion `%`, ปรับพฤติกรรมการสลับโมเดลที่ context เล็กกว่า และขยาย/เปลี่ยน mod API · ที่เหลือเป็น bug fix, UI polish และของฝั่ง Self-hosted runner ซึ่งข้ามไว้

---

## [1.89.0] — 2026-10-15

### Compatibility
- **Claude Code:** `v2.1.300+`

### Added
- **New in v2.1.300** ใน 8 บท EN+TH (guide หน้าเดียว + atomic note):
  - บท 02 CLI — `claude remote-control` ถอด `--sandbox`/`--no-sandbox` (ใส่แล้ว exit พร้อม error · ใช้ `sandbox.enabled` แทน) · ตอนออก force-kill background command ที่ค้างเกิน 1.5 วินาที
  - บท 03 Slash Commands — `/advisor` บน Claude Platform on AWS (ไม่มี advisor จนกว่าจะเลือก) · ตัวเลือก `/sandbox` เปลี่ยนชื่อเป็น "Sandbox commands"
  - บท 06 Configuration — request ใหญ่ไป api.anthropic.com บีบ gzip แม้ปิด telemetry (`CLAUDE_CODE_GZIP_REQUEST_BODIES=0`) · session `CLAUDE_CODE_PROVIDER_MANAGED_BY_HOST` เมินตัวแปร CA bundle/proxy/git TLS ใน settings
  - บท 10 Hooks — `updatedInput` ถูกตรวจแบบ input ของ Claude · agent hook ใช้ `model` ของตัวเองจริง · Cowork cloud เมิน `setMode` ใน allow ของ `PermissionRequest`
  - บท 17 IDE Integration — setting `claudeCode.attachSelection` (VS Code)
  - บท 18 Plugins — `virtualText` · `$.ui.view({ agentId })` · prop `dir` ของ `Text` · `agent.spawn` แก้ `prompt`/`model` ของ workflow agent ได้ · hook `prompt.change`
  - บท 19 Session Management — transcript บันทึก system prompt/tools/parameter ของทุก request · background session resume workflow ผ่านการอนุมัติของ Workflow tool
  - บท 23 Environment Variables — `CLAUDE_CODE_GZIP_REQUEST_BODIES`, `CLAUDE_CODE_DISABLE_ADVISOR_TOOL` + โน้ต OpenTelemetry (`cache_creation_5m_tokens`/`cache_creation_1h_tokens`, attribute GenAI semantic convention)
- **แถว What's-new ของ `v2.1.300`** ใน README.md + README.EN.md

### Changed
- **Version strings** bumped `2.1.299` → `2.1.300` (current-version references only; historical sections kept)

### Removed
- ไม่มีเนื้อหาเดิมในคู่มือที่อ้าง `claude remote-control --sandbox`/`--no-sandbox` จึงบันทึกการถอดไว้เป็น New-in ของบท 02 เท่านั้น

### Why
- Upstream `2.1.300` เปลี่ยนพฤติกรรมด้าน hook ที่กระทบ guard/rewrite hook (`updatedInput` ถูก validate, `model` ของ agent hook), ถอด flag ของ `remote-control`, เพิ่ม env var 2 ตัว และขยาย mod API · ที่เหลือเป็น bug fix, UI polish และของฝั่ง VS Code / Cloud sessions / Claude Tag / Code Review ซึ่งข้ามไว้

---

## [1.88.0] — 2026-10-14

### Compatibility
- **Claude Code:** `v2.1.299+`

### Added
- **New in v2.1.299** ใน 9 บท EN+TH (guide หน้าเดียว + atomic note):
  - บท 02 CLI — คำสั่ง resume ที่พิมพ์ตอนออกอ้าง session ด้วย ID (worktree ใช้ `-w`/`-r`) · `--shutdown-drain-sec` ของ `claude self-hosted-runner orchestrator`
  - บท 03 Slash Commands — `/effort` และ `/fast` ใน agent view · `/usage` เตือน max effort/workflow/always-on context/tool result ใหญ่ · `/reload-skills` ส่งรายการ skill ใหม่หลัง compaction
  - บท 05 Permissions — allow rule ของ MCP ครอบเฉพาะ server ที่ระบุชื่อ · plan mode ไม่รัน write ที่ hook อนุญาต + โน้ตเรื่อง bypass permissions · rm prompt บนสคริปต์ `-c` (`CLAUDE_CODE_STRICT_INLINE_SHELL_RM_PROMPT`)
  - บท 06 Configuration — idle compaction (`idleCompaction`, `CLAUDE_CODE_IDLE_COMPACT_MIN_TOKENS`) · `CLAUDE_CODE_DISABLE_FILE_MENTIONS` · `CLAUDE_CODE_ATTRIBUTION_HEADER=0` หลัง Claude apps gateway
  - บท 09 MCP — MCP server ของ Anthropic ไม่ถูกตัดที่ 4,096 ตัวอักษร · ไม่ follow redirect ผ่าน MCP proxy ของ Anthropic · connector ของ cloud/Remote Control negotiate protocol 2026-07-28
  - บท 10 Hooks — `UserPromptSubmit` รันก่อน skill/custom command ขยาย · guard hook บน Windows fail แบบปิด · plugin hook ปฏิเสธ action ที่ตรวจไม่ได้
  - บท 11 Skills — ชื่อ skill ที่มีตัวอักษรซ่อน/`<` `>` ถูกปฏิเสธ · hook `skill.prompt` ของ mod ได้ข้อมูลเพิ่ม
  - บท 12 Subagents — `tools:` ของ agent รับเฉพาะ tool ของ MCP server ที่ระบุชื่อ
  - บท 18 Plugins — `claude plugin eval --disallow-tools` / `disallowed_tools` · `$.prompt.media` · `$.session.identity()` · `Text`/`Box` ของ mod · `/plugin` บอก hook ของ mod ที่ถูกข้าม
  - บท 23 Environment Variables — `CLAUDE_CODE_DISABLE_FILE_MENTIONS`, `CLAUDE_CODE_IDLE_COMPACT_MIN_TOKENS`, `CLAUDE_CODE_STRICT_INLINE_SHELL_RM_PROMPT`, `CLAUDE_CODE_ATTRIBUTION_HEADER`
- **แถว What's-new ของ `v2.1.299`** ใน README.md + README.EN.md

### Changed
- **ราคา cache read ของ Sonnet 5.5** ในตาราง What's-new ของ README.md + README.EN.md → $0.10/Mtok (ตกค้างจาก v1.87.0)
- **README บรรทัดอ้างอิง CHANGELOG** → Claude Code `v2.1.299` (เดิมค้างที่ `v2.1.295`)
- **Version strings** bumped `2.1.296` → `2.1.299` (current-version references only; historical sections kept)

### Why
- Upstream `2.1.299` (ข้าม 2.1.297–2.1.298 บน npm) เพิ่ม idle compaction, env var 4 ตัว และเปลี่ยนพฤติกรรมด้าน security ที่ผู้ใช้ต้องรู้ (การจับคู่ชื่อ MCP server ใน allow rule / `tools:`, ลำดับ `UserPromptSubmit`, plan mode กับ hook) · ที่เหลือเป็น bug fix, UI polish และของฝั่ง VS Code / Cloud sessions / Claude Tag / Code Review ซึ่งข้ามไว้

---

## [1.87.0] — 2026-10-10

### Compatibility
- **Claude Code:** `v2.1.296+`

### Added
- **New in v2.1.296** ใน 6 บท EN+TH (guide หน้าเดียว + atomic note; บท 39 และ 41 มีเฉพาะ atomic note):
  - บท 06 Configuration — key `code` ใน `managed.policies[]` ของ Claude apps gateway (settings แบบ `cli` + ใช้ใน Code tab ของ Claude Desktop) · cache read ของ Sonnet 5.5 คิด $0.10/Mtok
  - บท 09 MCP — เพดานคำอธิบาย MCP tool ที่ส่งไปตั้งแต่ต้นและ MCP server instructions เป็น 4,096 ตัวอักษร (จาก 2,048)
  - บท 12 Subagents — `autoCompactWindow` ใน frontmatter / `--agents` · `CLAUDE_CODE_WORKFLOW_SUBAGENT_MODEL`
  - บท 23 Environment Variables — `CLAUDE_CODE_OVERLOADED_RETRY_MAX_DELAY_MS` + `CLAUDE_CODE_WORKFLOW_SUBAGENT_MODEL`
  - บท 39 Dynamic workflows — `CLAUDE_CODE_WORKFLOW_SUBAGENT_MODEL`
  - บท 41 Background agents — `←` หยุด turn หรือคำสั่ง `!` ที่เริ่มระหว่างย้ายไป background
- **แถว What's-new ของ `v2.1.296`** ใน README.md + README.EN.md

### Changed
- **ราคา cache read ของ Sonnet 5.5** ในตาราง lineup ของ atomic note บท 06 (EN+TH) → $0.10/Mtok (section New-in v2.1.284 เดิมคงไว้เป็นประวัติ)
- **Version strings** bumped `2.1.295` → `2.1.296` (current-version references only; historical sections kept)

### Why
- Upstream `2.1.296` เพิ่ม frontmatter field ของ subagent, env var 2 ตัว, key ใหม่ของ gateway policy, ขยายเพดาน MCP และเปลี่ยนราคา cache read ของ Sonnet 5.5 ที่ผู้ใช้ต้องรู้ · ที่เหลือเป็น bug fix, UI polish, ของฝั่ง VS Code / Claude Tag / Code Review / cloud admin และ Read tool option ภายใน (`allow_large`) ซึ่งข้ามไว้

---

## [1.86.0] — 2026-10-09

### Compatibility
- **Claude Code:** `v2.1.295+`

### Added
- **New in v2.1.295** ใน 7 บท EN+TH (guide หน้าเดียว + atomic note; บท 41 มีเฉพาะ atomic note):
  - บท 02 CLI — `claude -p` เขียนบรรทัดบน stderr บอกว่ากำลังรออะไร เมื่อ run ค้างหลัง turn สุดท้าย
  - บท 06 Configuration — `forceLoginMethod: "gateway"` + `forceLoginGatewayUrl` ใช้ใน user settings ได้บนเครื่องที่ไม่มี managed settings · Program Status Protocol (OSC 7501)
  - บท 09 MCP — claude.ai connector negotiate protocol 2026-07-28 เป็น default · คำอธิบาย tool ผ่าน tool search ตัดที่ 16,384 ตัวอักษร (จาก 2,048) · WebSocket server เพดานข้อความ 16 MiB
  - บท 10 Hooks — `onFailure: "block"` สำหรับ command และ HTTP hook
  - บท 12 Subagents — preload skill จาก field `skills` ได้ไม่เกิน 32 ตัว
  - บท 23 Environment Variables — `CLAUDE_CODE_RETRY_WATCHDOG_MAX_WAIT_MS` + `MCP_PROTOCOL_NEGOTIATION=legacy` ครอบคลุม claude.ai connector
  - บท 41 Background agents — Ctrl+C ที่ idle prompt ไม่หยุด `/loop` wakeup ที่รออยู่ · หยุด `claude agents` พร้อม background service แล้ว session หยุดในราว 1 นาที
- **แถว What's-new ของ `v2.1.294–295`** ใน README.md + README.EN.md

### Changed
- **Version strings** bumped `2.1.293` → `2.1.295` (current-version references only; historical sections kept)

### Why
- Upstream `2.1.294` เป็น bug fix ของ `prompt`/`agent` hook ล้วน (ข้ามตามกติกา) · `2.1.295` เพิ่ม hook option, env var, ข้อจำกัด MCP/subagent และ behavior ของ background session ที่ผู้ใช้ต้องรู้ · ที่เหลือเป็น bug fix, ของฝั่ง Claude apps gateway admin, mod API และ UI polish ซึ่งข้ามไว้

---

## [1.85.0] — 2026-10-08

### Compatibility
- **Claude Code:** `v2.1.293+`

### Added
- **New in v2.1.293** ใน 5 บท EN+TH (guide หน้าเดียว + atomic note):
  - บท 02 CLI — `claude purge` ลบที่เหลือต่อ แสดงรายการที่ลบไม่ได้ และ exit 1
  - บท 06 Configuration — **Claude Haiku 5.5** (`claude-haiku-5-5`) เป็น default Haiku บน Anthropic API (1M context, $0.10/$0.50 ต่อ Mtok; $0.50/$2.50 สำหรับ prompt เกิน 100K) · Team/Enterprise ดึง managed settings เร็วขึ้น · เพดาน event OpenTelemetry `claude_code.at_mention`
  - บท 11 Skills — sync skill จาก claude.ai เช็กทุก ~40 นาที (จากเดิม 10) ตอนไม่มี session ใช้งาน
  - บท 12 Subagents — `agentType` ใน payload ของ `subagentStatusLine` · ชื่อที่ไม่ใช่ ASCII เรียงไว้ท้ายรายการ agent/MCP server
  - บท 18 Plugins — `isDeferred` ใน `$.tool.register` · `mock.session` ใน `claude plugin test`
- **แถว What's-new ของ `v2.1.293`** ใน README.md + README.EN.md

### Changed
- **Model lineup** — Haiku 5.5 แทน Haiku 4.5 ในจุดที่อ้างอิง Haiku ปัจจุบัน (alias `--model haiku`, ตาราง model ในบท 06, ตารางเลือกโมเดลในบท 25/31, บรรทัด "Applies to" บท 26, README tagline) · Haiku 4.5 เก็บไว้เป็น "default Haiku ตัวก่อน" และคงข้อความประวัติ (todo/task tools) ไว้
- **Version strings** bumped `2.1.292` → `2.1.293` (current-version references only; historical sections kept)

### Why
- Upstream `2.1.293` เพิ่มโมเดล Haiku 5.5 เป็น default Haiku → ต้องอัปเดต model lineup · ที่เหลือส่วนมากเป็น bug fix (vim mode, `←` backgrounding, Remote Control, Claude Tag, `/ultrareview`) ซึ่งข้ามตามกติกา · มี 2 revert (ข้อความ denial ของ auto mode จาก 2.1.281 และ fix cloud session `/loop` wakeup จาก 2.1.290) ซึ่งคู่มือไม่ได้เขียนไว้ จึงไม่มีอะไรต้องถอด

---

## [1.84.0] — 2026-10-07

### Compatibility
- **Claude Code:** `v2.1.292+`

### Added
- **New in v2.1.292** ใน 6 บท EN+TH (guide หน้าเดียว + atomic note):
  - บท 02 CLI — `claude plugin install --marketplace <source>`
  - บท 05 Permissions — strict sandbox อนุญาตคำสั่ง interpreter ที่มี env var prefix (เช่น `FOO=bar python3 app.py`) อัตโนมัติ
  - บท 09 MCP — stdio server negotiate protocol 2026-07-28 เป็น default (`MCP_PROTOCOL_NEGOTIATION=legacy` เพื่อ opt out) · จำ stdio server ที่ต่อช้าไว้ 7 วัน · `claude -p`/SDK turn แรกไม่รอ `resources/list`
  - บท 10 Hooks — tag `<system-reminder>` ใน output ของ hook ถูก escape
  - บท 12 Subagents — พารามิเตอร์ `effort` ใน Agent tool · ชื่อ agent ไม่เกิน 256 ตัวอักษร
  - บท 18 Plugins — `claude plugin install --marketplace` · event `prompt.autocomplete` · prompt caching ใน `$.model.complete` · workflow agent ใน `agent.spawn` · `claude plugin test` fail เมื่อ `expect` ใน hook fail
- **บท 23 Environment Variables** — แถว `CLAUDE_CODE_OVERLOADED_RETRY_BASE_DELAY_MS` และ `MCP_PROTOCOL_NEGOTIATION` (guide + atomic, EN+TH)
- **แถว What's-new ของ `v2.1.292`** ใน README.md + README.EN.md

### Changed
- **Version strings** bumped `2.1.291` → `2.1.292` (current-version references only; historical sections kept)

### Why
- Upstream `2.1.292` เป็น release ใหญ่ที่ส่วนมากเป็น bug fix (sandbox/permission, plugin hooks worker, vim mode, cloud sessions, Claude Tag, Code Review) ซึ่งข้ามตามกติกา · ไม่มี model lineup เปลี่ยน ไม่มีอะไรถูก rename/ถอดจากที่คู่มือเขียนไว้ · ของที่คัดมาคือ flag/param/env var ใหม่, default MCP protocol ที่เปลี่ยน และ mod API ใหม่

---

## [1.83.0] — 2026-10-06

### Compatibility
- **Claude Code:** `v2.1.291+`

### Added
- **New in v2.1.290** ใน 9 บท EN+TH (guide หน้าเดียวและ/หรือ atomic note):
  - บท 02 CLI — `claude attach <name>` / `claude logs <name>` ใช้ชื่อ session บางส่วนแทน id
  - บท 03 Slash — `/code-review` ระดับ medium รายงาน cleanup + CLAUDE.md conventions บน Opus 5.5/Sonnet 5.5 · `/claude-api managed-agents-onboard <url>|<quickstart-name>`
  - บท 05 Permissions — `pyright` และ `ps` บางรูปแบบต้องขออนุญาต · settings ของ repo เปิด Claude in Chrome / ตั้ง `CLAUDE_CODE_DISABLE_ATTACHMENTS` ไม่ได้
  - บท 06 Configuration — คำเตือน managed settings (link นอกโฟลเดอร์, `/status`+doctor เตือน sandbox `allowRead`/domain ถูกเมิน) · WebSearch เติมโควตา 100 ครั้ง/ชม. (`CLAUDE_CODE_WEB_SEARCH_REFILLS_PER_HOUR`) · `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` ข้าม warm-up
  - บท 11 Skills — รายการ skill แสดงทั้งชื่อโฟลเดอร์และ `name` · คำสั่ง `!` ที่มี control character ดิบถูกปฏิเสธ
  - บท 12 Subagents — `agent_id` ของ in-process teammate (address ย้ายไป `teammate_id`) · `TeammateIdle` ไม่ยิงจาก subagent/fork ของ teammate
  - บท 18 Plugins — `serverToolUses` ใน `turn.step`, `agentId` + `ceiling` ใน `tool.check`, type `ThemeKey`/`Color`, `gatingHooks` ใน `claude plugin validate`, plugin hooks ตัดข้อความยาว
  - บท 40 Chrome (atomic) — settings ของโปรเจกต์เปิด Chrome ไม่ได้ · `browser_batch` timeout 90 วินาที
  - บท 41 Background (atomic) — `/model`/`/effort`/`/rename` จาก `claude agents` มีผลทันที · session ที่รอ `/loop` wakeup ไม่ถูก restart ระหว่างอัปเดต · session ที่ scheduled task หายย้ายไป Completed
- **แถว What's-new ของ `v2.1.290–291`** ใน README.md + README.EN.md

### Changed
- **Version strings** bumped `2.1.289` → `2.1.291` (current-version references only; historical sections kept)

### Why
- Upstream `2.1.290` เป็น release ใหญ่ที่ส่วนมากเป็น bug fix (permission/sandbox, `/ultrareview` upload, agents view, scheduled tasks, Claude apps gateway, VS Code, Claude Tag) ซึ่งข้ามตามกติกา · `2.1.291` เป็น regression fix ล้วน · ไม่มี model lineup เปลี่ยน ไม่มีอะไรถูก rename/ถอดจากที่คู่มือเขียนไว้

---

## [1.82.0] — 2026-10-04

### Compatibility
- **Claude Code:** `v2.1.289+`

### Added
- **`agent.spawn` สำหรับ teammate ใน mod** + **agent id เดียวกันทุก hook event ของ plugin** + **สถานะ `idle` / `waiting` ใน `$.agent.list()`** — บท 18 (Plugins) EN+TH ทั้ง guide หน้าเดียวและ atomic note
- **แถว What's-new ของ `v2.1.289`** ใน README.md + README.EN.md

### Changed
- **Version strings** bumped `2.1.288` → `2.1.289` (current-version references only; historical sections kept)

### Why
- Upstream `2.1.289` เป็น bug fix เกือบทั้งหมด (permission deny/ask rule ใต้ sandbox auto-allow, Read deny ผ่าน symlink, plugin/mod rendering และ `claude plugin validate`, terminal freeze, VS Code revert การเปลี่ยน `claude auth status` ของ 2.1.288 ซึ่งคู่มือไม่เคยบันทึกไว้) ซึ่งข้ามตามกติกา · ไม่มี model lineup เปลี่ยน · ของที่คัดมาคือ mod/plugin API ใหม่ชุดเดียว

---

## [1.81.0] — 2026-10-03

### Compatibility
- **Claude Code:** `v2.1.288+`

### Added
- **`claude project purge` → `claude purge`** + **เวลาจำกัดของ background command ใช้เฉพาะ session ที่ไม่มีคนเฝ้า** + **กด Up เรียก prompt ที่ล้างด้วย Ctrl+C กลับมา** — บท 02 (CLI) EN+TH
- **`/code-review --max-findings <n>|all`** + **`/autocompact` บันทึกแยกตามโมเดล** — บท 03 (Slash commands) EN+TH
- **auto mode compact แทนการล้มเมื่อบทสนทนายาวเกิน classifier** + **classifier ข้าม pin `ANTHROPIC_DEFAULT_SONNET_MODEL` ที่เป็น Sonnet 5.5/Opus 5.5 แล้วใช้ Sonnet 5** + **คำสั่งลบอันตรายใน `bash -c`/`sh -c` ถามก่อน** — บท 05 (Permissions) EN+TH
- **prompt ให้ re-authenticate เมื่อ MCP server ขอ OAuth scope เพิ่ม** + **URL prompt รอ "I'm done, continue"** — บท 09 (MCP) EN+TH
- **match hook `PreToolUse`/`PermissionRequest` ไม่ได้ = block** + **`InstructionsLoaded` มี `agent_id`/`agent_type`/effort** + **`idle_prompt` รอ background agent** — บท 10 (Hooks) EN+TH
- **`$.ui.selection()` สำหรับ mod** + **`requestTimeout` ของ plugin LSP (ค่าเริ่มต้น 60s)** + **`claude plugin install` จาก GitHub fallback เป็น HTTPS** — บท 18 (Plugins) EN+TH
- **Ctrl+F / Alt+↑↓ ในหน้า agents (rebind ได้)** + **Enter เปิดตัวที่ match ที่สุด** — บท 41 (Background agents) + บท 12 ใน guide EN+TH
- **`CLAUDE_CODE_DISABLE_STRUCTURED_OUTPUTS`** — แถวใหม่ในตาราง env var บท 23 EN+TH
- **แถว What's-new ของ `v2.1.288`** ใน README.md + README.EN.md

### Changed
- **`claude project purge`** ในตารางคำสั่ง CLI (guide + บท 02) เปลี่ยนเป็น `claude purge` พร้อมหมายเหตุชื่อเดิม (คง note ประวัติ v2.1.191 ไว้)
- **Version strings** bumped `2.1.287` → `2.1.288` (current-version references only; historical sections kept)

### Why
- Upstream `2.1.288` ส่วนใหญ่เป็น bug fix (resume/compaction, auto mode บน Bedrock/Mantle, plugin, cloud sessions, VS Code, Claude Tag, screen reader) ซึ่งข้ามตามกติกา · ไม่มี model lineup เปลี่ยน · ของที่คัดมาคือ rename `claude purge`, flag ใหม่ของ `/code-review`, env var ใหม่, การเปลี่ยนพฤติกรรมของ hook/auto mode/background command และ keybinding ใหม่ในหน้า agents

---

## [1.80.0] — 2026-10-02

### Compatibility
- **Claude Code:** `v2.1.287+`

### Added
- **allow rule แบบทั้ง tool ของ `Bash` / hook ที่อนุญาต ถามก่อนเขียนไฟล์ต้องห้าม** + **เขียนผ่าน symlink ที่ commit ไว้บอกปลายทางและรอคน** + **prompt ที่รอเรียงจากเก่าสุด** + **Windows เตือนเมื่อ deny Bash แล้ว PowerShell ปิดตาม** — บท 05 (Permissions) EN+TH
- **Opus 4.7+ และ Fable ใช้ context 1M เป็นค่าเริ่มต้นบน Bedrock/Vertex/Foundry/Claude apps gateway ไม่ต้องมี `[1m]`** + **สลับโมเดลอัตโนมัติคง effort level** + **OpenTelemetry `user_prompt` มี `prompt_text`** — บท 06 (Configuration) EN+TH
- **MCP URL prompt บน protocol 2025-11-25 + `bareElicitationCapability`** + **`alwaysLoad: false` defer tool ทั้ง server** — บท 09 (MCP) EN+TH
- **ชื่อ `/skill` ที่พิมพ์กลางข้อความถูกบอกว่าเป็น skill (รวม `disable-model-invocation`)** — บท 11 (Skills) EN+TH
- **filter `n:<text>` ในหน้า agents** + **คำตอบจาก `claude agents` มาเป็น queued message / slash command ยกเว้น `/stop` รันเมื่อ turn จบ** — บท 41 (Background agents) + บท 12 ใน guide EN+TH
- **VS Code: "Run in background", output ของ background shell/Monitor ใน agent map, สวิตช์ Claude in Chrome "Enabled by default" ครอบ session ของ editor** — บท 17 (IDE) EN+TH
- **Claude Mods** + **mod ในตัว "You should know" (`/plugin enable cc-plugin-you-should-know@builtin`)** + **รายการ plugin บอก dependency ที่ยังไม่ติดตั้ง** — บท 18 (Plugins) EN+TH
- **`CLAUDE_AX_PREPARK_MS`** — แถวใหม่ในตาราง env var บท 23 EN+TH
- **แถว What's-new ของ `v2.1.287`** ใน README.md + README.EN.md

### Changed
- **Version strings** bumped `2.1.286` → `2.1.287` (current-version references only; historical sections kept)

### Why
- Upstream `2.1.287` ส่วนใหญ่เป็น bug fix (screen reader mode, Remote Control, cloud sessions, MCP, VS Code, Claude Tag, Code Review) และ UI polish (`/config`, `/memory`, prompt border, permission prompt) ซึ่งข้ามตามกติกา · ไม่มี model lineup เปลี่ยน · ของที่คัดมาคือ Claude Mods + mod "You should know", ค่าเริ่มต้น context 1M บน cloud provider, การเปลี่ยนพฤติกรรม permission ของ shell write, MCP URL prompt/`alwaysLoad`, agents view และฟีเจอร์ใหม่ของ VS Code

---

## [1.79.0] — 2026-10-01

### Compatibility
- **Claude Code:** `v2.1.286+`

### Added
- **`--bare` เชื่อมเฉพาะ MCP server ที่ระบุใน command line / ไม่ส่ง system reminder / ไม่เริ่ม background task** + **`claude auth status` รายงาน `api_key` สำหรับ Console sign-in** + **`/ultrareview` ไม่แสดงลิงก์เบราว์เซอร์** — บท 02 (CLI) EN+TH
- **prompt permission ที่ซ้อนกันมีตัวนับ "2 of 5"** + **ลิงก์ artifact ของ claude.ai ใน WebFetch ถามแบบ Artifact tool** — บท 05 (Permissions) EN+TH
- **retry โควตาเดียวต่อการเรียกโมเดล (มากสุด 14 request)** + **โมเดลที่ API ปฏิเสธถอยไปรุ่นก่อนใน tier เดียวกันหนึ่งครั้ง** + **ข้อความ fallback บอกเมื่อ context ลดจาก 1M เหลือ 200K** — บท 06 (Configuration) EN+TH
- **`/hooks` เปิดเป็นรายการเดียวจัดกลุ่มตาม event** — บท 10 (Hooks) EN+TH
- **skill ชื่อ `verify` ถูกรันก่อน commit** + **slash command suggestion match ด้วย prefix ของคำ** — บท 11 (Skills) EN+TH
- **send now (ctrl+enter) ย้ายคำสั่งที่รันอยู่ไปเบื้องหลัง** + **`/compact`/`/clear`/`/rewind` ถามก่อนในหน้าจอของ agent** + **คำตอบ background agent ไม่มี recap** — บท 41 (Background agents) + บท 12 ใน guide EN+TH
- **VS Code: Bookmarks, Stop/Escape หยุดแค่ turn ปัจจุบัน, แถว Questions, status bar ทุกหน้าต่าง** — บท 17 (IDE) EN+TH
- **npm plugin source ห้ามเป็น git repo/โฟลเดอร์ + dependency จาก registry เท่านั้น** + **error marketplace ที่ถูกปฏิเสธบอกเหตุผล** — บท 18 (Plugins) EN+TH
- **แถว What's-new ของ `v2.1.286`** ใน README.md + README.EN.md

### Changed
- **Version strings** bumped `2.1.285` → `2.1.286` (current-version references only; historical sections kept)

### Why
- Upstream `2.1.286` ส่วนใหญ่เป็น bug fix (resume หลัง crash, redaction ของ secret, MCP handshake, Remote Control, Claude Tag, cloud sessions) และ UI polish (permission prompt, list screen, theme/output-style picker) ซึ่งข้ามตามกติกา · ไม่มี model lineup เปลี่ยน · ของที่คัดมาคือการเปลี่ยนพฤติกรรมของ `--bare`, retry/fallback ของโมเดล, `verify` skill, `/hooks`, send-now, ความปลอดภัยของ npm plugin source และฟีเจอร์ใหม่ของ VS Code

---

## [1.78.0] — 2026-09-30

### Compatibility
- **Claude Code:** `v2.1.285+`

### Added
- **`claude --desktop`** (เปิดแอป Claude desktop ที่โฟลเดอร์ปัจจุบันหรือ session เดิมด้วย `--continue`/`--resume <id>`) + **`claude plugin configure <plugin>`** (`--values-stdin`) + **`claude plugin install --config <server>.<key>=<value>`** — บท 02 (CLI) EN+TH
- **managed `allowedProviders`** จำกัด API provider ต่อเครื่อง + **Bedrock/Vertex AI ถอยไปโมเดลรุ่นเก่าใน tier เดียวกันเมื่อ admin ถอดสิทธิ์โมเดลเริ่มต้น** + ชี้ไป env var ใหม่ — บท 06 (Configuration) EN+TH
- **fork subagent ใช้ permission mode ของตัวแม่ (รวม plan/`dontAsk`) และออกจาก plan mode ไม่ได้** + **subagent ใน auto mode จบทันทีหลังส่งรายงาน** — บท 12 (Subagents) EN+TH
- **`claude plugin configure`** + **`--config <server>.<key>=<value>`** + **แจ้งเมื่อ MCP server แบบ `.mcpb` ยังไม่ได้ตั้งค่า** — บท 18 (Plugins) EN+TH
- **`CLAUDE_CODE_DISABLE_WEB_FETCH`** + **`CLAUDE_CODE_NONSTREAMING_TIMEOUT_RETRIES`** แถวใหม่ในตาราง — บท 23 EN+TH
- **แถว What's-new ของ `v2.1.285`** ใน README.md + README.EN.md

### Changed
- **Version strings** bumped `2.1.284` → `2.1.285` (current-version references only; historical sections kept)

### Why
- Upstream `2.1.285` ส่วนใหญ่เป็น bug fix (Artifact tool, `/ultrareview` upload, Remote Control, plugin install/SSH, MCP list/get, hooks ค้าง, retry budget) และ improvement เล็ก ๆ ซึ่งข้ามตามกติกา · ไม่มี model lineup เปลี่ยน · ของที่คัดมาคือ flag/คำสั่งใหม่ (`--desktop`, `plugin configure`, `--config <server>.<key>`), managed setting `allowedProviders`, env var ใหม่ 2 ตัว และการเปลี่ยนพฤติกรรมของ subagent/fork กับ fallback โมเดลบน Bedrock/Vertex

---

## [1.77.0] — 2026-09-29

### Compatibility
- **Claude Code:** `v2.1.284+`

### Added
- **Claude Sonnet 5.5 (`claude-sonnet-5-5`) เป็น default Sonnet ตัวใหม่บน Anthropic API** (1M context, $2/$10 ต่อ Mtok + cache read $0.20/Mtok) + **`rate_limits.spend_limit` ได้ `used_usd`/`limit_usd`/`period`** + **Claude apps gateway: เตือนเรื่อง `availableModels`, `auth: { google: {} }` ใน `telemetry.forward_to`, `private_key_jwt`** + **safety model switch ไม่ยึด Opus ที่ pin ไว้** + **auto mode เป็นโหมดเริ่มต้นทุก plan/provider** — บท 06 (Configuration) EN+TH
- **Ultracode แยกเป็น toggle ใน `/effort` (`/effort ultracode [on|off]`)** + **keybinding action `effortSlider:decreaseEffort`/`increaseEffort`/`toggleUltracode`** + **`/mcp reconnect all`** + **`/rate-limit-options` ใน `/help`** + **`/usage` แสดง spend ของ gateway เป็นดอลลาร์** + **`/recap` ปฏิเสธคำขอที่ relay มา** — บท 03 (Slash Commands) EN+TH
- **auto mode เป็นโหมดเริ่มต้นใน terminal และ VS Code ทุก plan/provider** + **ตัวเลือก "Yes, but ask again next time" ก่อนอ่านนอก working directory** — บท 05 (Permissions) EN+TH
- **`/mcp reconnect all`** + **turn แรกแบบ non-interactive รอ server ที่ระบุใน `--allowedTools`/`mcp_tool` hook สูงสุด 2 วินาทีแม้ `CLAUDE_CODE_MCP_STARTUP_WAIT_MS=0`** — บท 09 (MCP) EN+TH
- **แถว What's-new ของ `v2.1.284`** ใน README.md + README.EN.md

### Changed
- **Model lineup:** Sonnet 5.5 แทน Sonnet 5 ในฐานะ default Sonnet — Sonnet 5 ลดเป็น "default Sonnet ตัวก่อน (2.1.197–2.1.283)" ในบท 06 · อัปเดต `claude --model sonnet` (บท 02 + guide), ตารางเลือกโมเดล (บท 25), บรรทัด "Applies to" (บท 26), แถว Sonnet และบรรทัด lineup ใน README ทั้ง 2 ภาษา · section ประวัติที่อ้าง Sonnet 5 คงไว้
- **`/effort ultracode`** — บท 39 EN+TH: ไม่ใช่ "effort tier สูงสุด" อีกต่อไป เป็น toggle แยกที่ไม่บังคับ xhigh
- **Version strings** bumped `2.1.283` → `2.1.284` (current-version references only; historical sections kept)

### Why
- Upstream `2.1.284` เปลี่ยน model lineup (Sonnet 5.5 เป็น default Sonnet) และพฤติกรรมหลักสองจุด (auto mode เป็นค่าเริ่มต้นทุกที่, Ultracode แยกออกจาก effort) จึงต้องแก้จุดเดิมในคู่มือด้วย · ส่วนที่เหลือเป็น bug fix (response stream, compaction, MCP resume, plugin, vim mode, fullscreen, gateway 431) และ UI polish ซึ่งข้ามตามกติกา · ข้าม VS Code-only items และ fix ด้านความปลอดภัยของ plugin `allowed-tools` เพราะเป็น bug fix

---

## [1.76.0] — 2026-09-26

### Compatibility
- **Claude Code:** `v2.1.283+`

### Added
- **managed `availableModelsMatch` (`"exact"`) + `deniedModels`** + **Claude apps gateway `load_test_mode` และ upstream provider `mantle`** + **third-party provider / ปิด telemetry เริ่มด้วย auto mode ถ้าไม่ได้ตั้ง permission mode** — บท 06 (Configuration) EN+TH
- **`/doctor prompt-audit`** (หรือ `/checkup prompt-audit`) + **`/context` นับ MCP server instructions** + **`/ultrareview` เตือนเรื่องอัปโหลด** + **`/model` ตัด "(1M context)"** + **`/rewind`/`/diff` ใช้ `select:*`** — บท 03 (Slash Commands) EN+TH
- **`--system-prompt`/`--append-system-prompt` ใช้คู่แบบ `-file` ได้ (ไฟล์มาก่อน)** + **`path` ใน `plugin_errors` ของ `--plugin-dir`** + **`claude -p` ไม่โหลด UI interactive** — บท 02 (CLI) EN+TH
- **auto mode เป็นโหมดเริ่มต้นบน third-party provider / ปิด telemetry, deny rule ของ `Skill(...)` ครอบกว้างขึ้น, ยกเลิกสงวน `claude-ai` สำหรับ `Skill(claude-ai:*)`, managed `sandbox` ที่มีค่าผิด fail closed เฉพาะค่านั้น** — บท 05 (Permissions) EN+TH
- **ยกเลิกสงวน `claude-ai` ฝั่ง MCP server, รูปจาก MCP tool ถูกเซฟเป็นไฟล์, `/mcp` tool list, `OTEL_LOG_TOOL_CONTENT` ครอบ MCP/WebFetch/WebSearch** — บท 09 (MCP) EN+TH
- **ยกเลิกการสงวนชื่อ `claude-ai` (ย้อน v2.1.282; `anthropic-skills` ยังสงวน), skill deny rule match alias/display name, `/doctor prompt-audit`, ข้อความเมื่อ plugin ของ skill โหลดไม่ขึ้น** — บท 11 (Skills) EN+TH
- **`OTEL_LOG_TOOL_CONTENT`** แถวใหม่ในตาราง — บท 23 EN+TH
- **แถว What's-new ของ `v2.1.283`** ใน README.md + README.EN.md

### Changed
- **`CLAUDE_CODE_GATEWAY_HINT_HEADERS`** — บท 23 EN+TH: ส่ง `x-claude-code-prompt-id` เพิ่ม · stamp เป็น *(v2.1.273, changed v2.1.283)*
- **Version strings** bumped `2.1.282` → `2.1.283` (current-version references only; historical sections kept — section "New in v2.1.282" เรื่องสงวน `claude-ai` คงไว้เป็นประวัติ และมี section v2.1.283 บอกว่ายกเลิกแล้ว)

### Why
- Upstream `2.1.283` ส่วนใหญ่เป็น bug fix (SDK sessions, MCP, plugin validate/uninstall, vim mode, keybindings, VS Code, Claude Tag, Code Review) และ UI polish (list paging/mouse, compaction spinner, MCP sign-in page) ซึ่งข้ามตามกติกา · ไม่มี model lineup เปลี่ยน · ของที่คัดมาคือ managed setting ใหม่ด้านการคุมโมเดล (`availableModelsMatch`, `deniedModels`), คำสั่ง `/doctor prompt-audit`, การเปลี่ยนพฤติกรรม permission/auto mode/Skill deny, และการย้อนการสงวนชื่อ `claude-ai` ที่คู่มือบันทึกไว้ใน v1.75.0

---

## [1.75.0] — 2026-09-25

### Compatibility
- **Claude Code:** `v2.1.282+`

### Added
- **`maxProseWidth`** + **project/local settings เมินตัวแปร OTel ที่เปิด telemetry** (มี notice ตอนเริ่ม + รายการใน `/status` และ `claude doctor`) + **managed `allowClaudeInChromeWithManagedMcp`** + **managed policy บน Windows/WSL ที่พังกัน HKCU/WSL ไม่ให้มีผล** + **Claude apps gateway `store.readiness_grace_seconds`** — บท 06 (Configuration) EN+TH
- **`allowClaudeInChromeWithManagedMcp`** — บท 40 (Claude in Chrome) EN+TH
- **namespace `anthropic-skills` / `claude-ai` สงวนไว้ให้ skill ที่ sync จาก claude.ai** (skill folder/command/workflow command ในชื่อนี้ไม่โหลด, plugin ชื่อชนยอมให้ skill ที่ sync) — บท 11 (Skills) EN+TH
- **MCP server ชื่อ `anthropic-skills` / `claude-ai` ไม่ลิสต์ skill หรือ prompt** (tool ยังใช้ได้) — บท 09 (MCP) EN+TH
- **auto mode ใช้ server-side classifier เป็นค่าเริ่มต้นเมื่อปิด telemetry, `sandbox.excludedCommands` จาก project/local ถูกเมินใต้ managed lockdown, Bash rule ที่มี `:*` กลาง pattern ใช้ได้จากทุกแหล่ง, `Skill(anthropic-skills:*)` / `Skill(claude-ai:*)` แคบลง** — บท 05 (Permissions) EN+TH
- **แถว What's-new ของ `v2.1.282`** ใน README.md + README.EN.md

### Changed
- **`CLAUDE_CODE_AUTO_MODE_SERVER`** — บท 23 EN+TH: บน Anthropic API ตรงที่ปิด telemetry ใช้ server-side classifier เป็นค่าเริ่มต้น · stamp เป็น *(v2.1.273, changed v2.1.278, v2.1.281, v2.1.282)*
- **Version strings** bumped `2.1.281` → `2.1.282` (current-version references only; historical sections kept)

### Why
- Upstream `2.1.282` ส่วนใหญ่เป็น bug fix (thinking/resume, managed settings validation, vim mode, plugin uninstall, Claude Tag, VS Code, cloud sessions) และ UI polish (ultracode visuals, Clawd) ซึ่งข้ามตามกติกา · ไม่มี model lineup เปลี่ยน · ของที่คัดมาคือ setting ใหม่ (`maxProseWidth`, `allowClaudeInChromeWithManagedMcp`, gateway `store.readiness_grace_seconds`) และพฤติกรรมที่เปลี่ยนด้าน telemetry, permission/sandbox, managed policy และ namespace ของ skill ที่อาจทำให้ของเดิมเลิกโหลดหรือเลิกถูก allow

---

## [1.74.0] — 2026-09-24

### Compatibility
- **Claude Code:** `v2.1.281+`

### Added
- **กัน `rm` อันตรายแน่นขึ้น** — บท 05 (Permissions) EN+TH: `rm` แบบ recursive ที่เป้าหมายมีแค่ผลของ command substitution (เช่น `"$(pwd)"`) ต้องถามก่อนแม้ใน auto mode, `--dangerously-skip-permissions` และใต้ Bash allow rule · prompt `rm` อันตรายในโหมดไม่มีคนเฝ้ารอ 2 นาทีแล้วปฏิเสธพร้อมคำแนะนำให้เขียนใหม่ · ตัวตรวจจับเป้าหมายแบบตัวแปร shell + ไดเรกทอรีบนสุด, ตัวแปรจาก working directory และเป้าหมายที่มีแต่ backslash · permission rule ที่มี NUL byte ไม่ match อะไรเลย
- **auto mode ฝั่ง server ตรวจคำสั่ง read-only และคำสั่งใน sandbox** — บท 05 EN+TH
- **`CLAUDE_CODE_DISABLE_SUBSTITUTION_RM_PROMPT` + `CLAUDE_CODE_DISABLE_DANGEROUS_RM_TIMEOUT`** — บท 23 (Environment Variables) EN+TH
- **`"attribution": false`** + **ของใหม่ของ Claude apps gateway** (`desktop` policy key ใหม่, `assume_role` และ `guardrail` บน Bedrock upstream, `telemetry.resource_attributes`) — บท 06 (Configuration) EN+TH
- **`--agents` รับ path ไฟล์ JSON, `claude --bg` ถาม workspace trust ก่อน, self-hosted runner ส่ง system prompt เป็นไฟล์** (wrapper/hook ต้องย้ายไป `--system-prompt-file` / `--append-system-prompt-file`) — บท 02 (CLI) EN+TH
- **`/insights` แนะนำ auto mode, ปุ่ม artifact ที่ footer เปิด `/artifacts`, `/batch` ใช้กับ WorktreeCreate hook, send now ย้ายเครื่องมือที่รันอยู่ไปเบื้องหลัง, `/tasks` ถามก่อนหยุด `/ultrareview`** — บท 03 (Slash Commands) EN+TH
- **MCP URL-mode elicitation และการข้าม resource ของ MCP Apps UI** — บท 09 (MCP) EN+TH
- **`claude plugin validate` ตรวจ MCP server และเตือน `${CLAUDE_PLUGIN_ROOT}` ที่ไม่ครอบ quote** — บท 18 (Plugins) + บท 09 EN+TH
- **แถว What's-new ของ `v2.1.281`** ใน README.md + README.EN.md

### Changed
- **`CLAUDE_CODE_AUTO_MODE_SERVER`** — บท 23 + บท 05 EN+TH: ใช้กับการต่อ Anthropic API ตรงได้แล้ว (`0` = ไม่ใช้ server-side classifier ซึ่งทำให้ classifier ในเครื่องนับเป็น usage, `1` = ใช้) · stamp ในตารางเป็น *(v2.1.273, changed v2.1.278, v2.1.281)*
- **Removed (upstream):** รายการ "(removed)" ของ `/agents` ที่ค้างในเมนูคำสั่งและ `/help` — บันทึกไว้ในบท 03
- **Version strings** bumped `2.1.280` → `2.1.281` (current-version references only; historical sections kept)

### Why
- Upstream `2.1.281` ยาวมากแต่เกือบทั้งหมดเป็น bug fix และ UI polish (resume/prompt cache, proxy stream, vim mode, list/dialog ต่าง ๆ, Claude Tag, VS Code) ซึ่งข้ามตามกติกา · ไม่มี model lineup เปลี่ยน · ของที่คัดมาคือ setting ใหม่ (`attribution: false`), env var ใหม่ 2 ตัว, พฤติกรรม permission/auto mode ที่เปลี่ยน, CLI behavior ที่อาจกระทบ wrapper ของ self-hosted runner และ capability ใหม่ฝั่ง MCP/plugin/gateway

---

## [1.73.0] — 2026-09-23

### Compatibility
- **Claude Code:** `v2.1.280+`

### Added
- **Claude Opus 5.5 (`claude-opus-5-5`)** — บท 06 (Configuration) EN+TH: default Opus ตัวใหม่ · context 1M · ราคา `$4/$20` ต่อ Mtok พร้อม cache read `$0.20`/Mtok · เพิ่มเข้า model lineup ทั้งลิสต์ EN และตาราง TH
- **แผน Pro และ Team Standard ใช้ Opus เป็น default** — บท 06 (Configuration) EN+TH: เปลี่ยนจาก Sonnet เท่าเทียมกับ Max, Team Premium และ Enterprise
- **`CLAUDE_CODE_MAX_MCP_DESCRIPTION_LENGTH`** — บท 23 (Environment Variables) + บท 09 (MCP) EN+TH: ปรับเพดาน 2,048 ตัวอักษรของ description ของ MCP tool และ instructions ของ server ทั้ง session
- **`PermissionRequest` ไม่รับ hook ชนิด agent** — บท 10 (Hooks) EN+TH: ขึ้น error พร้อมชี้ไป hook ชนิด `command` / `http` แทน · พร้อม telemetry `hook_execution_complete` ที่แนบขนาด output และจำนวน output ที่ล้นจนต้องเซฟลงไฟล์
- **พฤติกรรม `/effort` แบบ per-model** — บท 03 (Slash Commands) EN+TH: ค่าที่บันทึกไว้ก่อนแยกตามโมเดลไม่ตามไปใช้กับโมเดลใหม่อย่าง Opus 5.5 · Opus 4.7/4.8 และ Fable 5 เลิก override ค่า effort ที่ตั้งผ่าน `-p`, Agent SDK, `effortLevel` และค่าแยกรายโมเดล
- **ปุ่ม `y`/`n` ไม่ตอบ dialog แล้ว** — บท 04 (Keyboard Shortcuts) EN+TH: ใช้ Enter/Esc แทน · bind `confirm:yes` / `confirm:no` ใน `keybindings.json` ได้ถ้าอยากได้ของเดิมคืน · พร้อม Home/End ใน `/config`, ล้อเมาส์ใน `/skills`, Ctrl+C/Ctrl+D สองครั้งปิด dialog
- **marketplace ชื่อเลียนแบบชื่อสงวนถูกปฏิเสธ** — บท 18 (Plugins) EN+TH: พร้อม commit ของ plugin ที่ไม่หายตอนอัปเดต และ skill ที่ปิดไว้แสดง ◯ แทน ✘
- **ชุด dialog และ slash command ใหม่ของ VS Code** — บท 17 (IDE Integration) EN+TH: `/status`, `/sandbox`, `/chrome`, `/export`, `/skills`, `/plan` พิมพ์ในช่องแชทได้ · dialog Slash commands แสดงที่มา/token/สถานะของ skill · paste ยาวถูกทำเครื่องหมายและล้างอักขระที่มองไม่เห็น
- **แถว What's-new ของ `v2.1.280`** ใน README.md + README.EN.md

### Changed
- **`Ctrl+L` / `Cmd+K` ในโหมด fullscreen** — บท 04 (Keyboard Shortcuts) EN+TH: upstream revert พฤติกรรมเคลียร์ transcript ที่เพิ่มใน `v2.1.260` กลับไปเป็นวาดหน้าจอใหม่ · คง section ประวัติของ `v2.1.260` ไว้และบันทึกการ revert ไว้ใน section ใหม่
- **Model lineup** — บท 02/06/25/26 EN+TH + README ทั้งสองภาษา: Opus 5.5 ขึ้นเป็น default Opus แทน Opus 5 (Opus 5 ถูกเลื่อนเป็น "default ตัวก่อน `2.1.219–2.1.278`") · คอมเมนต์ `--model opus`, ตารางเลือกโมเดล และบรรทัด "Applies to / ใช้กับ" อัปเดตตาม
- **Version strings** bumped `2.1.278` → `2.1.280` (current-version references only; historical sections kept)

### Why
- Upstream `2.1.280` เป็น delta ใหญ่ที่สุดในรอบนี้ — มี model lineup เปลี่ยนจริง (Opus 5.5 ขึ้นเป็น default Opus) ซึ่งกระทบทุกจุดที่คู่มือเขียนว่า "Opus 5 คือ default Opus" จึงต้อง grep แก้ให้ตรงทั้งชุดแทนที่จะเติม section อย่างเดียว · ไม่มี `2.1.279` บน upstream changelog — `2.1.280` ต่อจาก `2.1.278` ตรงๆ · ของที่เหลือคัดเฉพาะ documentable: env var ใหม่ 1 ตัว, ข้อจำกัดใหม่ของ `PermissionRequest` hook, พฤติกรรม `/effort` per-model, การเปลี่ยนปุ่มยืนยัน dialog ที่มี knob ใน `keybindings.json`, กติกาชื่อ marketplace และชุด dialog/slash command ใหม่ของ VS Code · bug fix และ UI polish ที่เหลือ (ยาวเป็นร้อยบรรทัด) ข้ามทั้งหมดตามกติกา

---

## [1.72.0] — 2026-09-19

### Compatibility
- **Claude Code:** `v2.1.278+`

### Added
- **auto mode ใช้ server-side classifier เป็นค่าเริ่มต้น** — บท 05 (Permissions) EN+TH: ผู้ใช้ Claude API และ Enterprise รวมถึงบน Bedrock, Vertex, Foundry และ gateway ให้ server-side classifier ตัดสิน auto mode แล้ว ซึ่งไม่คิดเงินค่า overhead ของตัว classifier เอง · กลับทางจากค่าเริ่มต้นของ `v2.1.273` บน Bedrock/Vertex/Foundry · ถ้าถอยไปใช้ classifier ที่คิดเงินจะมีคำเตือน
- **แถว "Auto mode server" ใน `/status`** — บท 03 (Slash Commands) EN+TH: บอกว่า classifier ของ auto mode ใน session นี้ทำงานฝั่ง server หรือในเครื่อง
- **แถว What's-new ของ `v2.1.278`** ใน README.md + README.EN.md

### Changed
- **`CLAUDE_CODE_AUTO_MODE_SERVER`** — บท 23 (Environment Variables) EN+TH: เดิมตั้ง `1` เพื่อเปิด server-side classifier บน Bedrock/Vertex/Foundry · ตอนนี้ค่าเริ่มต้นคือ server-side แล้ว จึงเปลี่ยนคำอธิบายเป็นตั้ง `0` เพื่อ opt out (ครอบคลุม gateway ด้วย) พร้อม stamp `(v2.1.273, changed v2.1.278)`
- **Version strings** bumped `2.1.277` → `2.1.278` (current-version references only; historical sections kept)

### Why
- Upstream `2.1.278` มีของใหม่แค่ 2 ชิ้นและเกี่ยวกันทั้งคู่ — การเปลี่ยนค่าเริ่มต้นของ classifier ใน auto mode (มีผลกับบิล) และแถวใหม่ใน `/status` ที่ไว้ดูว่า session นี้ใช้ตัวไหน · ชิ้นแรกทำให้บรรทัด env var ของ `v2.1.273` ล้าสมัย จึงต้องแก้คำอธิบายในตารางบท 23 ให้ตรงแทนที่จะเติมอย่างเดียว โดยคง section ประวัติของ `v2.1.273` ไว้เหมือนเดิม · นอกนั้นใน `2.1.278` ไม่มีอย่างอื่น

---

## [1.71.0] — 2026-09-19

### Compatibility
- **Claude Code:** `v2.1.277+`

### Added
- **`AGENTS.md` fallback** — บท 07 (CLAUDE.md) EN+TH: โปรเจกต์ที่ไม่มี CLAUDE.md จะถูกอ่านจาก `AGENTS.md` แทน · `AGENTS.md` ถูกอ่านเฉพาะเมื่อไม่มี CLAUDE.md · ยังไม่รองรับบน Bedrock, Vertex, Foundry
- **`/config` → "Project instructions"** — บท 03 (Slash Commands) EN+TH: ตั้งค่าที่เลือกว่าโปรเจกต์ใช้ไฟล์คำสั่งตัวไหน
- **`headers:` ใน upstream ของ Claude apps gateway** — บท 06 (Configuration) EN+TH: map ของ static header ที่ส่งไปกับทุก request ของ upstream นั้น สำหรับ proxy ที่เราวางคั่นหน้า provider พร้อมสรุป "Project instructions" ในบทเดียวกัน
- **`CLAUDE_GATEWAY_PROXY_IS_EGRESS_BOUNDARY`** — บท 23 (Environment Variables) EN+TH: ตั้ง `1` บน gateway ที่ออกเน็ตผ่าน forward proxy อย่างเดียว ทุก request ขาออกจะส่งชื่อ host ให้ proxy แทนการ resolve เอง
- **แถว What's-new ของ `v2.1.277`** ใน README.md + README.EN.md

### Changed
- **Version strings** bumped `2.1.276` → `2.1.277` (current-version references only; historical sections kept)

### Why
- Upstream `2.1.277` มีของใหม่ที่ต้องเขียนถึง 3 ชิ้น — ตัวเด่นคือ `AGENTS.md` support ซึ่งกระทบวิธีที่ Claude Code หาคำสั่งของโปรเจกต์โดยตรง จึงลงบท 07 เป็นหลักแล้วโยงจากบท 03/06 · อีก 2 ชิ้นเป็นของฝั่ง Claude apps gateway (setting `headers:` และ env var ขา egress) · นอกนั้นใน `2.1.277` เป็น bug fix และ UI polish ล้วน จึงไม่ถูกนำมาเขียน

---

## [1.70.0] — 2026-09-18

### Compatibility
- **Claude Code:** `v2.1.276+`

### Changed
- **Version strings** bumped `2.1.275` → `2.1.276` (current-version references only; historical sections kept)

### Why
- Upstream `2.1.276` เป็น hotfix เดี่ยว — แก้อาการทุก request พังด้วย `400 … Input tag 'advisor_20260301'` เมื่อ `ANTHROPIC_BASE_URL` ชี้ไปที่ proxy หรือ gateway (regression จาก `2.1.275`) · ไม่มี model, flag, slash command, setting, env var หรือการเปลี่ยนพฤติกรรมที่ต้องเขียนถึงตามกติกา รอบนี้จึงขยับเลขเวอร์ชันอ้างอิงตาม upstream อย่างเดียว เนื้อหาทุกบทยังตรงกับ `2.1.276` ครบ

---

## [1.69.0] — 2026-09-18

### Compatibility
- **Claude Code:** `v2.1.275+`

### Added
- **04. Keyboard Shortcuts** — ปุ่ม send-now `Ctrl+Enter` (หรือ `Ctrl+X Ctrl+S`) ขัดจังหวะเทิร์นที่กำลังรันแล้วส่งข้อความที่ต่อคิวไว้ทั้งหมดพร้อมกัน; ข้อความที่ส่งแล้วและที่รอคิวแสดงเป็นสีเทาจนกว่าโมเดลจะได้รับ
- **06. Configuration / 11. Skills / 18. Plugins** — `syncClaudeAiSkills` / `syncClaudeAiPlugins` — session ในเทอร์มินัลที่ sign in ด้วยบัญชี Claude จะ sync skill และ plugin ที่เปิดใช้อยู่บน claude.ai มาให้ ตั้งเป็น `false` เพื่อปิด
- **03. Slash Commands / 18. Plugins** — `/plugin install <plugin> --marketplace <source>` ติดตั้ง plugin จาก marketplace ที่ระบุ และเสนอให้เพิ่ม marketplace นั้นก่อนถ้ายังไม่ได้เพิ่มไว้
- **03. Slash Commands** — การ sign in ผ่าน Claude apps gateway ที่ระบุบัญชีมาให้ ต้องยืนยันบัญชีนั้นก่อน credential จะถูกบันทึก แล้ว `/status` จะแสดงบัญชีที่ใช้อยู่
- **06. Configuration** — คำเตือนตอนเริ่ม session เมื่อ `otelHeadersHelper` ที่ตั้งไว้ทำงานล้มเหลว จะได้ไม่เงียบแล้วไม่ export telemetry เลย

### Changed
- **Version strings** bumped `2.1.274` → `2.1.275` (current-version references only; historical sections kept)

### Why
- Upstream `2.1.275` มีของใหม่ฝั่ง UX และการเชื่อมบัญชีเป็นหลัก จึงคัดมา 5 ชิ้นที่ documentable: ปุ่ม send-now, การ sync skill/plugin จาก claude.ai พร้อม setting ปิด, `--marketplace` ของ `/plugin install`, การยืนยันบัญชีตอน sign in ผ่าน gateway (+ `/status`) และคำเตือน `otelHeadersHelper` ที่พัง · ส่วนที่เหลือของ release เป็น bug fix ล้วน (transcript/session ที่พังแล้วกู้ได้, fullscreen scroll, vim mode, `/rewind` backup, plugin marketplace update, การ redact token ใน URL ฯลฯ) จึงไม่นำมาเขียนตามกติกา

---

## [1.68.0] — 2026-09-17

### Compatibility
- **Claude Code:** `v2.1.274+`

### Added
- **09. MCP Servers / 23. Environment Variables** — `CLAUDE_CODE_MCP_STARTUP_WAIT_MS` จำกัดเวลาที่เทิร์นแรกของ session แบบ non-interactive จะรอ MCP server ที่ยังเชื่อมต่อไม่เสร็จ (ตั้ง `0` = ไม่รอเลย)
- **23. Environment Variables** — `OTEL_LOG_MANAGED_SETTINGS=1` ใส่ค่าของ managed settings แบบ redact แล้วพร้อม digest ลงใน OpenTelemetry event ใหม่ `claude_code.managed_settings_resolved` (ซึ่งรายงานแหล่งของ managed settings และสถานะของ policy helper)
- **23. Environment Variables** — trace span `claude_code.llm_request` มี attribute `effort` ตรงกับ event `api_request` · telemetry ที่ Claude Desktop และ Cowork ส่งผ่าน Claude apps gateway มี `enduser.sub` (subject จาก IdP) ติดไปด้วย
- **24. Troubleshooting** — คำเตือนตอนหน่วยความจำเหลือน้อยขั้นวิกฤต พร้อมขั้นตอนคืนหน่วยความจำหรือ restart session อย่างปลอดภัย

### Changed
- **Version strings** bumped `2.1.273` → `2.1.274` (current-version references only; historical sections kept)

### Why
- Upstream `2.1.274` เป็น release ที่เนื้อหาส่วนใหญ่เป็น bug fix (transcript ที่พังซ่อมตัวเอง, MCP over legacy HTTP+SSE, timeout ของ Streamable HTTP, `/goal` ตอน resume, flag ของ `claude agents` หลัง auto-update ฯลฯ) จึงคัดเฉพาะของที่ documentable จริง: env var ใหม่ 2 ตัว (`CLAUDE_CODE_MCP_STARTUP_WAIT_MS`, `OTEL_LOG_MANAGED_SETTINGS`), attribute/event ฝั่ง OpenTelemetry ที่เพิ่มเข้ามา และคำเตือนเรื่องหน่วยความจำ · ส่วน config ของ Claude apps gateway (`store.connect_timeout_seconds`, เพดาน 256 request ต่อ replica) เป็นการตั้งค่าฝั่ง server ที่อยู่นอกขอบเขตคู่มือ จึงไม่นำมาเขียน

---

## [1.67.0] — 2026-09-16

### Compatibility
- **Claude Code:** `v2.1.273+`

### Added
- **05. Permissions / 23. Environment Variables** — `CLAUDE_CODE_AUTO_MODE_SERVER=1` ให้ auto mode บน Bedrock / Vertex / Foundry ใช้ server-side classifier ของแพลตฟอร์ม
- **23. Environment Variables** — `CLAUDE_CODE_GATEWAY_HINT_HEADERS=1` ส่ง header ใบ้เส้นทางให้ LLM gateway: `x-claude-code-request-class`, `x-claude-code-agent-type`, `x-claude-code-prev-tool-durations`, `x-claude-code-compaction`, `x-claude-code-context-compacted`
- **09. MCP Servers** — notification เมื่อ MCP server หลุดกลาง session แล้ว reconnect อัตโนมัติยอมแพ้ (ชี้ไปที่ `/mcp`) และข้อความบอกวิธี re-authenticate เมื่อ sign-in ของ server หมดอายุ
- **19. Session Management / 41. Background Agents** — fork session ที่เปิดด้วย `claude --remote-control` หรือ `/remote-control` จาก Claude app ได้ โดยตัวที่ fork รันเป็น background session บนเครื่องผู้ใช้

### Changed
- **03. Slash Commands** — `/bug` และ `/feedback` ส่งเฉพาะพารามิเตอร์ที่มีผลต่อพฤติกรรมโมเดล (model, system prompt, tools) จาก API request ล่าสุด ตัด metadata ของ request และฟิลด์จาก `CLAUDE_CODE_EXTRA_BODY` ออก
- **05. Permissions** — auto mode บน Bedrock / Vertex / Foundry ใช้ local classifier เป็นค่าเริ่มต้น · ย้อนการเปลี่ยนของ `2.1.268` ที่เอา deny rule ของ Read/Edit ไปตรวจบรรทัด Bash ที่ตัวตรวจอ่านไม่ออก (`eval`, `env -C`) — คำสั่งอย่าง `time -p make build` กลับมาถามก่อนแทนการถูกปฏิเสธ
- **18. Plugins** — การ sign in ด้วยบัญชี Claude ขอสิทธิ์เข้าถึง plugin บน claude.ai เพิ่มด้วย
- **23. Environment Variables** — `OTEL_LOG_TOOL_DETAILS=1` ใส่ชื่อจริงของ agent, skill, plugin และ MCP server ลงใน metric ด้าน cost และ token
- **Version strings** bumped `2.1.272` → `2.1.273` (current-version references only; historical sections kept)

### Why
- Upstream `2.1.273` มีของที่ต้องเขียนถึงชัดเจน: env var ใหม่ 2 ตัวฝั่ง gateway/auto mode, การแจ้งเตือนเมื่อ MCP หลุดถาวร, การ fork session แบบ Remote Control จาก Claude app และการเปลี่ยนพฤติกรรมของ `/bug` / `/feedback`, OTEL tool details กับ scope ตอน sign in ส่วน entry ที่เหลือเป็น bug fix และงานขัดผิว UI จึงไม่ถูกนำมาเขียน

---

## [1.66.0] — 2026-09-15

### Compatibility
- **Claude Code:** `v2.1.272+`

### Added
- **02. CLI Commands** — `--accept-command <sha256>` บน `claude plugin install` / `claude plugin update` (ยอมรับเฉพาะคำสั่งที่ `--json` รอบก่อนแสดงไว้ แทน `-y`), `claude self-hosted-runner --drain-marker-file <path>` (รายงาน exit ตอน SIGTERM ว่าเป็น host drain — telemetry เท่านั้น), `claude self-hosted-runner --host-config-snapshot disk|memory` (สำหรับ host ที่ config directory เกิน 64 MiB)
- **03. Slash Commands** — `/desktop` เสนอดาวน์โหลด Claude desktop app, `/fast` ใช้ได้ใน session แบบ Claude Code Remote (cloud + self-hosted runner)
- **05. Permissions** — `allowed_domains` ระดับคำสั่งสำหรับ Bash / PowerShell / Monitor ใน auto mode ที่เปิด sandbox
- **06. Configuration** — `multiplier` (มากกว่า 1 ได้ถึง 10) ใน managed setting `modelPricing` และบล็อก `pricing` ของ Claude apps gateway
- **12. Subagents** — `omitClaudeMd` ใน agent frontmatter และ JSON ของ `--agents`

### Changed
- **05. Permissions / 12. Subagents** — auto mode: คำสั่ง shell แบบ inline `!` ใน skill/slash command ใช้กฎ permission แบบ default mode แทน classifier · subagent ส่งผลกลับผ่าน hand-back call ที่ safety classifier ตรวจ แทนการรีวิวข้อความสุดท้ายย้อนหลัง
- **39. Dynamic Workflows** — ชน usage limit แล้วพักและไปต่อเองเมื่อรีเซ็ต แทนการทิ้ง agent · default size เป็น small บนแพลน Pro และไกด์ไลน์ medium ลดจาก 15 เหลือ 10 agent
- **41. Background Agents** — Monitor watch มีเส้นตายเสมอ (ไม่เกิน 30 นาที / 10 นาทีใน `-p`) แทนตัวเลือก `persistent` ที่ถูกถอด · watch artifact ได้ 10 ชิ้นต่อ session จากเดิม 5
- **Version strings** bumped `2.1.270` → `2.1.272` (current-version references only; historical sections kept)

### Why
- Upstream `2.1.271` เป็นตัวที่มีของจริง: flag ใหม่ 3 ตัว, slash command `/desktop`, `omitClaudeMd`, `allowed_domains` ระดับคำสั่ง, `modelPricing` multiplier พร้อมการเปลี่ยนพฤติกรรมฝั่ง auto mode / Monitor / dynamic workflows ส่วน `2.1.272` เป็น "Bug fixes and reliability improvements" ล้วน ไม่มีของที่ต้องเขียนถึง — รอบนี้จึงเขียนเนื้อหาของ `2.1.271` ให้ครบทุกบทที่เกี่ยวข้อง แล้วขยับเลขเวอร์ชันอ้างอิงไปที่ `2.1.272` ตาม upstream

---

## [1.65.0] — 2026-09-13

### Compatibility
- **Claude Code:** `v2.1.270+`

### Changed
- **Version strings** bumped `2.1.269` → `2.1.270` (current-version references only; historical sections kept)

### Why
- Upstream `2.1.270` ออกมาเป็น hotfix ตัวเดียว: แก้อาการที่คำสั่ง git แบบ read-only ใน Bash tool กลับมาถาม permission หลัง session รันไปสักพัก (regression จาก `2.1.269`) — เป็น bug fix ล้วน ไม่มีคำสั่ง/flag/setting/env var/behavior ใหม่ที่ต้องเขียนถึง คู่มือรอบนี้จึงขยับเฉพาะเลขเวอร์ชันอ้างอิงให้ตรงกับ upstream

---

## [1.64.0] — 2026-09-12

### Compatibility
- **Claude Code:** `v2.1.269+`

### Added
- **บท 02 (CLI Commands and Flags)** — คำสั่ง `claude plugin eval` รัน eval suite ของ plugin กับ Claude Code แล้วคืนผลแบบให้คะแนนและทำซ้ำได้เป็น JSON พร้อมรายงาน HTML (ดู `claude plugin eval --help`)
- **บท 03 (Slash Commands)** — `/output-style [name]` แสดงรายการ output style และสลับไปใช้ตัวที่ระบุ ใช้ได้ผ่าน Remote Control และใน session แบบ cloud/headless ด้วย
- **บท 05 (Permissions)** — กฎ deny/ask ที่ขึ้นต้นด้วย `!` มีผลเฉพาะใน settings source ที่เขียนมัน และการ negate ด้วย `!` เปล่า ๆ ถูกเมิน · deny rule ของ `Edit()` และการตรวจ write path ตามไปถึงไฟล์ปลายทางที่ `tee` เขียน ทำให้ allow rule `Bash(tee:*)` ไม่ครอบปลายทางนอก working directory
- **บท 06 (Configuration)** — setting `bashEditDiffEnabled` แนบ diff ของไฟล์ที่คำสั่งเปลี่ยนมากับผลลัพธ์ของ Bash tool เมื่อ Bash tool เป็นตัวจัดการการแก้ไฟล์
- **บท 19 (Session Management)** — env var `CLAUDE_CODE_RESUME_INTERRUPTED_TURN_MAX_AGE_MS` จำกัดอายุของ turn ที่ถูกขัดจังหวะซึ่งจะถูกรันซ้ำตอน resume (ค่าเริ่มต้น 6 ชั่วโมง)
- **บท 23 (Environment Variables)** — เพิ่ม 5 ตัว: `OTEL_METRICS_INCLUDE_REPOSITORY`, `CLAUDE_CODE_GATEWAY_MODEL_DISCOVERY_TIMEOUT_MS`, `CLAUDE_CODE_WORKFLOW_MAX_CONCURRENT_AGENTS`, `CLAUDE_CODE_BG_TASKS_REPORT_RUNNING`, `CLAUDE_CODE_RESUME_INTERRUPTED_TURN_MAX_AGE_MS`
- **บท 39 (Dynamic Workflows)** — `CLAUDE_CODE_WORKFLOW_MAX_CONCURRENT_AGENTS` ดันเพดาน agent ที่รันพร้อมกันต่อหนึ่ง run ได้ถึง 1–256 สำหรับ fan-out ที่คอขวดอยู่ที่ inference
- **บท 41 (Background Agents)** — session แบบ remote/headless เลิกรายงาน "waiting for your input" ขณะ background agent ยังทำงาน (`CLAUDE_CODE_BG_TASKS_REPORT_RUNNING=0` เพื่อกลับพฤติกรรมเดิม) · task notification ไม่ปนเปื้อน escape code/ข้อความยาวเกินจากไฟล์บันทึกของ task อีกแล้ว

### Changed
- **บท 03 (Slash Commands)** — `/ultrareview --post` โพสต์คอมเมนต์ลง PR เองทันทีที่ผลรีวิวมาถึงแล้วพิมพ์ลิงก์ให้ แทนการเปิด cloud session อีกตัวมาโพสต์
- **Version strings** bumped `2.1.268` → `2.1.269` (current-version references only; historical sections kept)
- **README.md / README.EN.md** — เพิ่มแถว What's-new สำหรับ `claude plugin eval` + `/output-style` และกฎ `!`/`tee` + `bashEditDiffEnabled`

### Why
- Upstream `2.1.269` มีของที่กระทบวิธีใช้จริงหลายจุด: กฎ permission ที่ขึ้นต้นด้วย `!` เคยรั่วข้าม settings source และ `Bash(tee:*)` เคยเป็นช่องเขียนไฟล์นอก working directory — ทั้งสองอย่างนี้คนที่วางกฎไว้ต้องรู้ว่าพฤติกรรมเปลี่ยนแล้ว · `/output-style` ใช้ได้ในโหมด headless/cloud ทำให้สคริปต์สลับสไตล์ได้ · `claude plugin eval` เป็นคำสั่งใหม่สำหรับคนทำ plugin · env var ใหม่ 5 ตัวคุม OTel, gateway discovery, เพดาน concurrency ของ workflow, การรายงานสถานะ background และอายุ turn ที่ resume ซ้ำ ส่วนที่เหลือของรอบนี้เป็น bug fix ด้าน terminal/prompt-cache และงาน polish ซึ่งไม่กระทบเนื้อหาคู่มือ

---

## [1.63.0] — 2026-09-11

### Compatibility
- **Claude Code:** `v2.1.268+`

### Added
- **บท 02 (CLI Commands and Flags)** — `--json` ใช้ได้กับ `claude plugin install`/`uninstall`/`update`/`enable`/`disable` และทุกแถวของ `claude plugin list --json` มี `errorDetails`/`noteDetails` · flag `claude self-hosted-runner --remove-session-state` (ปิดเป็นค่าเริ่มต้น) ลบไดเรกทอรีของแต่ละ session ใต้ `<base-dir>/_sessions/` เมื่อ session จบ · `claude auth status --json` เพิ่มฟิลด์ `configDirectory`
- **บท 05 (Permissions)** — กฎ `WebFetch` เปล่า ๆ ไม่ครอบการอ่าน/อัปเดตผ่าน Artifact tool อีกแล้ว ต้องใช้กฎ `Artifact` (หรือ `WebFetch(domain:claude.ai)`) แทน · local Cowork session ที่ตั้งให้ข้ามการอนุมัติทั้งหมด Artifact tool จะปฏิเสธไฟล์นอกโฟลเดอร์ของ session หรือไฟล์หลัง symlink
- **บท 06 (Configuration)** — managed setting `gatewayInternalNetworks` อนุญาต `/login` เข้า Claude apps gateway จากบล็อก public IPv4 ขององค์กร · `pricing:` ใน `gateway.yaml` ส่งเรตเดียวกันถึง client ผ่าน managed settings ทำให้ `/cost` และ telemetry ตรงกับมิเตอร์ · gateway เตือนเมื่อ `access_control.allow_cidrs` ว่าง
- **บท 23 (Environment Variables)** — env var `CLAUDE_CODE_WEBFETCH_DEADLINE_MS` ตั้งเพดานเวลาของ WebFetch หนึ่งครั้ง (ค่าเริ่มต้น 300 วินาที, `0` = ปิด)

### Changed
- **บท 10 + บท 23** — ปรับรายชื่อโมเดลที่มี todo/task tools ให้ตรงกับ v2.1.268: ให้เฉพาะ Claude 3.x, Opus 4.0–4.7, Sonnet 4.0–4.6 และ Haiku 4.5 โมเดลอื่นต้องตั้ง `CLAUDE_CODE_ENABLE_TODO_TOOLS=1`
- **Version strings** bumped `2.1.267` → `2.1.268` (current-version references only; historical sections kept)
- **README.md / README.EN.md** — เพิ่มแถว What's-new สำหรับ `--json` ของ `claude plugin` + `CLAUDE_CODE_WEBFETCH_DEADLINE_MS` และกฎ `Artifact` + `gatewayInternalNetworks`

### Why
- Upstream `2.1.268` มีของ documentable หลายอย่างที่กระทบวิธีใช้จริง: กฎ permission ของ artifact แยกออกจาก `WebFetch` แล้ว (คนที่เคยบล็อกด้วย `WebFetch` ต้องเขียนกฎใหม่), WebFetch มี deadline กัน hang พร้อม env var ให้ปรับ, ชุดคำสั่ง `claude plugin` ใช้ในสคริปต์ได้ด้วย `--json` และเพดานโมเดลของ todo/task tools ถูกระบุชัดเป็นรายชื่อรุ่นที่ "มี" แทนรายชื่อรุ่นที่ "ไม่มี" ส่วนที่เหลือของรอบนี้เป็น bug fix (CPU busy loop, MCP secrets, compact/resume) และงาน polish ของ VS Code/Slack ซึ่งไม่กระทบเนื้อหาคู่มือ

---

## [1.62.0] — 2026-09-10

### Compatibility
- **Claude Code:** `v2.1.267+`

### Added
- **บท 06 (Configuration)** — setting `maxEffortLevel` จำกัดเพดาน effort level กับทุก provider รวมถึง Bedrock, Vertex และ Foundry ตั้งได้ทั้งระดับบนสุดของ settings หรือแยกรายโมเดลใต้ `modelSettings` ผู้ใช้ยังเลือกระดับที่ต่ำกว่าเพดานได้อยู่
- **บท 02 (CLI Commands and Flags)** — flag `--system-prompt-snapshot off` สร้าง system prompt ขึ้นใหม่ทุก request แทนการใช้ prompt ที่บันทึกไว้กับบทสนทนา เหมาะกับตอนไล่ปรับข้อความ prompt

### Changed
- **Version strings** bumped `2.1.266` → `2.1.267` (current-version references only; historical sections kept)
- **README.md / README.EN.md** — เพิ่มแถว What's-new สำหรับ `maxEffortLevel` + `--system-prompt-snapshot off`

### Why
- Upstream `2.1.267` เพิ่มของ documentable สองอย่าง: `maxEffortLevel` ให้องค์กรและผู้ใช้กำหนดเพดาน effort ได้ในที่เดียวข้ามทุก provider และ `--system-prompt-snapshot off` สำหรับคนที่กำลังแก้ข้อความ system prompt แล้วอยากให้ผลมีผลทันทีทุก request ส่วนที่เหลือของรอบนี้เป็น bug fix (prompt-cache/resume, Remote Control, artifact publish) และงาน polish ซึ่งไม่กระทบเนื้อหาคู่มือ

---

## [1.61.0] — 2026-09-09

### Compatibility
- **Claude Code:** `v2.1.266+`

### Changed
- **Version strings** bumped `2.1.265` → `2.1.266` (current-version references only; historical sections kept)

### Why
- Upstream `2.1.266` ships a single regression fix — the undocumented `CLAUDE_CODE_USE_GATEWAY` environment variable is ignored on its own again, as it was before `2.1.265`, so LLM-gateway and proxy setups that pair it with an API key, `apiKeyHelper` or custom auth headers work without any configuration change. No new documentable features, so this release is a compatibility bump keeping the manual's version references current

---

## [1.60.0] — 2026-09-09

### Compatibility
- **Claude Code:** `v2.1.265+`

### Added
- **`--plugin-dir` accepts a folder of plugins** — point it at a parent folder and every child folder with a manifest loads; children added or removed while Claude is running are picked up (`v2.1.265`) — chapters 18, 02
- **1 GB cap on tool results saved to disk** — anything larger is truncated, and the in-conversation preview says when a saved file was truncated (`v2.1.265`) — chapter 06
- **"Archive inactive sessions" setting (VS Code)** — archives sessions untouched for a set period, 14 days by default (`v2.1.265`) — chapter 17

### Changed
- **Slash commands typed mid-prompt show a match list** — matches appear as a list instead of a single suggestion (outside fullscreen, `Tab` opens the list), and a plugin skill is found by its bare name (`v2.1.265`) — chapter 03
- **Remote MCP servers get no OAuth client registered until you sign in** — Claude Code waits for you to authenticate before registering an OAuth client with the server (`v2.1.265`) — chapter 09
- **`forceLoginGatewayUrl` makes a machine a Claude apps gateway session from startup** — same as `forceLoginMethod: "gateway"`; a leftover claude.ai login or API key is not used (`v2.1.265`) — chapter 06
- **Claude apps gateway sessions export OpenTelemetry directly** — straight to the collector named in `OTEL_EXPORTER_OTLP_ENDPOINT` by the gateway's managed settings instead of through the gateway's relay; sessions with no collector named still use the relay (`v2.1.265`) — chapter 23
- **`--worktree` starts faster on large repositories** — the new worktree is checked out in parallel, needs git 2.32+ (`v2.1.265`) — chapter 02
- **Version strings** bumped `2.1.263` → `2.1.265` (current-version references only; historical sections kept)

### Why
- Upstream `2.1.265` adds real plugin-loading, output-limit and IDE-session behavior plus several sign-in/telemetry changes worth documenting (no `2.1.264` entry was published)

---

## [1.59.0] — 2026-09-06

### Compatibility
- **Claude Code:** `v2.1.263+`

### Changed
- **Version strings** bumped `2.1.261` → `2.1.263` (current-version references only; historical sections kept)

### Why
- Upstream `2.1.263` ships only bug fixes and reliability improvements (no `2.1.262` entry was published) — no new documentable features, so this release is a compatibility bump keeping the manual's version references current

---

## [1.58.0] — 2026-09-05

### Compatibility
- **Claude Code:** `v2.1.261+`

### Added
- **`/skill-doctor`** — shows which loaded skills go unused and what they cost in context, so you can prune them (`v2.1.261`) — chapters 03, 11
- **"Organization policy" line in `/status` and `claude doctor`** — says why the organization's policy could not be loaded, such as a proxy not passing the endpoint through (`v2.1.261`) — chapter 03
- **`bashOutputMaxChars` + `taskOutputMaxChars` settings** — raise how much command and background-task output Claude receives inline before it is saved to a file, up to 128K characters (`v2.1.261`) — chapter 06
- **`--append-subagent-system-prompt-file`** — reads the subagent system prompt from a file, for prompts too large to pass on the command line (`v2.1.261`) — chapter 02

### Changed
- **The prompt's word-editing keys always match Bash** — `Ctrl+W` deletes back to whitespace, `Alt+F`/`Alt+D` stop at word end, punctuation separates words; the `keybindingFlavor` setting no longer has any effect (`v2.1.261`) — chapters 04, 06
- **Auto mode treats diagram-renderer links as uploads** — a link that packs content into a public diagram renderer's URL counts as an upload to that site and is no longer auto-approved unless the user asked for it (`v2.1.261`) — chapter 05
- **`/context` counts tokens locally when the token-counting API is unavailable** — a local estimate replaces the extra small-model requests (`v2.1.261`) — chapter 03
- **Version strings** bumped `2.1.260` → `2.1.261` (current-version references only; historical sections kept)

### Why
- Upstream `2.1.261` adds `/skill-doctor`, output-size settings, a file-based subagent system prompt flag, and an organization-policy diagnostic, plus behavior changes to the prompt's word-editing keys (retiring `keybindingFlavor`), auto mode's handling of diagram-renderer links, and `/context` token counting; the rest of the release is bug fixes and UI polish — the manual now documents all of it across both languages

---

## [1.57.0] — 2026-09-04

### Compatibility
- **Claude Code:** `v2.1.260+`

### Added
- **`/diff` panel** — in fullscreen mode, `/diff` toggles a diff panel beside the conversation that shows uncommitted changes as Claude edits (`v2.1.260`) — chapter 03
- **`/advisor` text form** — `/advisor`, `/advisor <model>`, and `/advisor off` work as text commands in the desktop app, Remote Control, and other headless (`-p`/Agent SDK) sessions (`v2.1.260`) — chapter 03
- **Cache-miss causes in `/cost`** — `/cost` and the status line's `prompt_cache` field include a likely cause for prompt-cache misses (`v2.1.260`) — chapter 03
- **`/reload-plugins` in headless sessions** — now appears in the Claude Code Desktop and SDK command lists (`v2.1.260`) — chapter 18

### Changed
- **`Ctrl+L` / `Cmd+K` in fullscreen clear the transcript view** — like a terminal `clear`, instead of only repainting (`v2.1.260`) — chapter 04
- **Permission rules with trailing text are reported invalid** — e.g. `Bash(ls) x`, previously silently ignored (`v2.1.260`) — chapter 05
- **`!` bash-mode runs outside the sandbox** — even under strict sandbox mode (`sandbox.allowUnsandboxedCommands: false`) (`v2.1.260`) — chapter 05
- **Managed CLAUDE.md skips the security approval dialog** — hooks, shell-command, sandbox, and unsafe `env` managed settings still require approval (`v2.1.260`) — chapter 06
- **Claude in Chrome follows the organization admin setting** — when an admin turns it off, `--chrome`, `/chrome`, and the browser tools are unavailable (`v2.1.260`) — chapter 40
- **Subagent background commands lose the one-hour limit** — they now run until they exit or are stopped, matching the main session (`v2.1.260`) — chapter 41
- **Version strings** bumped `2.1.259` → `2.1.260` (current-version references only; historical sections kept)

### Why
- Upstream `2.1.260` adds a fullscreen diff panel, text-form `/advisor`, cache-miss diagnostics in `/cost`, and headless `/reload-plugins`, plus behavior changes across keyboard shortcuts, permission-rule validation, the `!` bash-mode sandbox, managed settings, Claude in Chrome admin control, and subagent background commands; the rest of the release is bug fixes and UI polish — the manual now documents all of it across both languages

---

## [1.56.0] — 2026-09-03

### Compatibility
- **Claude Code:** `v2.1.259+`

### Added
- **`managedMcpServers` managed setting** — organizations can provide HTTP/SSE MCP servers to every user, using the same entry shape as `.mcp.json`; entries that name a command to run are skipped (`v2.1.259`) — chapter 09
- **`--permission-prompts none`** — for unattended headless hosts: anything that would show a permission prompt is denied automatically, while the active permission mode (including auto mode) keeps deciding everything else (`v2.1.259`) — chapter 02
- **`--json` on `claude plugin validate`** — machine-readable validation report for scripts and CI (`v2.1.259`) — chapter 18

### Changed
- **`allowedMcpServers` governs only servers users add** — a managed server the allowlist used to filter out now loads on upgrade; use `deniedMcpServers` to keep it off (`v2.1.259`) — chapter 09
- **Version strings** bumped `2.1.258` → `2.1.259` (current-version references only; historical sections kept)

### Why
- Upstream `2.1.259` brings enterprise MCP provisioning (`managedMcpServers` plus the `allowedMcpServers` scope change), a prompt-denial flag for unattended headless hosts, and a machine-readable plugin validation report; the rest of the release is bug fixes and UI polish — the manual now documents all of it across both languages

---

## [1.55.0] — 2026-09-02

### Compatibility
- **Claude Code:** `v2.1.258+`

### Added
- **Claude Fable 5.1** (`claude-fable-5-1`) — the new **default Fable model**: 1M context, **$10/$50 per Mtok** with **$0.25/Mtok cache reads**; Claude apps gateway sessions keep resolving the `fable`/`best` aliases to Fable 5 until gateways support 5.1 (`v2.1.257`) — chapters 02, 06, 25, 26 + READMEs
- **`timeFormat` + `timeZone` settings** — 12-hour, 24-hour, 24-hour UTC, or a strftime pattern for the turn-end clock and transcript-view timestamps (`v2.1.257`) — chapter 06
- **Containment Escape rule in auto mode** — cloud metadata-credential fetches, egress evasion, and cross-tenant reach are no longer auto-approved unless the environment marks them expected (`v2.1.257`) — chapter 05
- **One-time prompt for reads outside the working directories** — auto mode asks before the first outside read, with a `permissions.blockReadsOutsideWorkingDirectories` setting to block such reads (`v2.1.257`) — chapter 05
- **`CLAUDE_CODE_SUBAGENT_MODEL_FORCE`** — apply `CLAUDE_CODE_SUBAGENT_MODEL` (or the main model) to every subagent, ignoring per-spawn and agent-definition model overrides (`v2.1.257`) — chapters 12, 23
- **`s` in `/effort`** — change the effort level for the current session only, matching `/model` (`v2.1.257`) — chapter 03

### Changed
- **`--effort` is session-scoped for default-effort holds** — it lifts a new model's default-effort hold for that session only rather than permanently (`v2.1.257`) — chapter 02
- **`claude --resume <session-id> --bg` continues the session itself** — resumes under its own ID when nothing is running it, instead of silently starting a copy (`v2.1.257`) — chapter 02
- **Network paths refused for extra directories** — `--add-dir`, `/add-dir`, and `additionalDirectories` reject UNC shares and `/net/<host>` automounts (`v2.1.257`) — chapter 02
- **Project-level `defaultMode: "bypassPermissions"` is ignored** — like `"auto"`; set it in user or managed settings, or pass `--permission-mode` (`v2.1.257`) — chapter 05
- **`/btw` history browsing moved to `Shift+←`/`Shift+→` (or `[`/`]`)** — plain `←`/`→` no longer browse side-question history (`v2.1.257`) — chapter 03
- **Version strings** bumped `2.1.252` → `2.1.258` (current-version references only; historical sections kept)

### Why
- Upstream `2.1.257` ships **Claude Fable 5.1** as the new default Fable model plus several documentable platform changes (time-format settings, auto-mode hardening, a subagent model force switch, session-scoped effort, and behavior changes around `--add-dir`, `--resume --bg`, and project permission modes); `2.1.258` is bug-fix-only — the manual now documents all of it across both languages

---

## [1.54.0] — 2026-09-01

### Compatibility
- **Claude Code:** `v2.1.252+`

### Changed
- **Version strings** bumped `2.1.251` → `2.1.252` (current-version references only; historical sections kept)

### Why
- Upstream `2.1.252` is a bug-fix-only release (Bash task output on some Macs, "always allow" persistence, Remote Control stalls, oversized background task notifications) — nothing new to document, so this release only keeps the manual's compatibility reference current

---

## [1.53.0] — 2026-08-29

### Compatibility
- **Claude Code:** `v2.1.251+`

### Added
- **`PreModelSwitch` / `PostModelSwitch` hook events** — block, confirm, or annotate a model switch; `SessionStart` resume hooks now receive session staleness and the estimated re-cache cost (`v2.1.251`) — chapter 10
- **Spend limit bar in `/usage`** — for developers behind a Claude apps gateway with spend limits, plus a `rate_limits.spend_limit` status line field (`v2.1.251`) — chapter 03
- **Per-session prompt-cache stats in `/cost`** — hit ratio, misses, tokens re-cached, warm/cold, with a matching `prompt_cache` object for status line scripts (`v2.1.251`) — chapter 03
- **Background session commands in `claude --help`** — `attach`, `logs`, `stop`, `respawn`, and `rm` are now listed, and the `--resume` message for a running background session names the exact `claude attach <id>` command (`v2.1.251`) — chapter 02
- **Foreground subagent streaming to Remote Control** — a foreground subagent's tool calls and results stream live to Remote Control clients; background subagents still show status only (`v2.1.251`) — chapter 12

### Changed
- **`CLAUDE_CODE_SUBAGENT_MODEL` is now a default, not an override** — an agent definition's `model:` and an explicit per-spawn model take precedence over it (`v2.1.251`) — chapters 12, 23
- **Project-level `env` restrictions** — `.claude/settings.json` `env` in a project can no longer set `CLAUDE_CONFIG_DIR`, `CLAUDE_CODE_TMPDIR`, or `TMPDIR`/`TMP`/`TEMP` (`v2.1.251`) — chapters 06, 23
- **Risky server-managed settings require approval** — settings that terminate sandbox TLS, route sandbox traffic through a proxy, inject credentials, or weaken sandbox isolation now ask first; so does `ANTHROPIC_CUSTOM_HEADERS` from managed or project settings when it sets a sensitive header (`v2.1.251`) — chapters 05, 23
- **Claude in Chrome always uses Claude Code's permission checks** — including in sessions with telemetry disabled, which previously used the Chrome extension's own prompts (`v2.1.251`) — chapters 05, 40
- **`/effort` saves a default per model** — each model keeps its own effort setting when you switch (`v2.1.251`) — chapter 03
- **`/radio` is available everywhere** — on Bedrock, Vertex AI, Foundry, and Claude Platform on AWS, and when telemetry is disabled (`v2.1.251`) — chapter 03
- **Seat-based Enterprise defaults to Opus 5** — matching other premium plans (`v2.1.251`) — chapter 06
- **Version strings** bumped `2.1.250` → `2.1.251` (current-version references only; historical sections kept)

### Why
- Upstream `2.1.251` ships new model-switch hook events, richer `/usage`/`/cost` reporting, first-class background session commands in `--help`, and several security-relevant behavior changes (settings approval, project `env` restrictions, Chrome permission checks) — the manual now documents all of them across both languages

---

## [1.52.0] — 2026-08-28

### Compatibility
- **Claude Code:** `v2.1.250+`

### Changed
- **Version strings** bumped `2.1.248` → `2.1.250` (current-version references only; historical sections kept)

### Why
- Upstream `2.1.250` ships only bug fixes and reliability improvements (no `2.1.249` changelog entry was published), so this release is a compatibility bump — the manual now tracks `v2.1.250` with no content changes needed

---

## [1.51.0] — 2026-08-28

### Compatibility
- **Claude Code:** `v2.1.248+`

### Added
- **`--restricted` flag / `CLAUDE_CODE_RESTRICTED=1`** — removes the built-in tools that run commands or code and `WebFetch` (unless named in `--tools`), keeps file tools inside the working directory, refuses `bypassPermissions`, and ignores user, project, and local settings files (`v2.1.248`) — chapters 02, 23
- **`experimental.cacheTtl` in agent frontmatter** — a per-agent prompt cache TTL (`"5m"` or `"1h"`), used when no subagent cache TTL setting is configured (`v2.1.248`) — chapter 12
- **`claude self-hosted-runner --client-label` / `SELF_HOSTED_RUNNER_CLIENT_LABEL`** — override the label the runner registers with (default: the hostname) (`v2.1.248`) — chapters 02, 23
- **`/usage-credits`** — for Enterprise organizations billed through AWS Marketplace, self-serve Enterprise, and Enterprise trials: members can request a higher usage limit from their admin (`v2.1.248`) — chapter 03
- **`desktopSessionCleanupPeriodDays` setting** — caps how long desktop-written sessions stay exempt from transcript cleanup while they are in the Claude Desktop app (`v2.1.248`) — chapter 06
- **Server-managed settings diagnostics** — a startup warning when the settings fail to load, and a `/doctor` and `/status` line explaining the failure or why they weren't fetched (Bedrock/Vertex/third-party provider, custom `ANTHROPIC_BASE_URL`) (`v2.1.248`) — chapter 03

### Changed
- **Cross-session messaging works everywhere** — `SendMessage` / `ListAgents` between sessions on the same machine now also work on Bedrock, Vertex, and Foundry, and when telemetry is disabled (`v2.1.248`) — chapter 19
- **`/loop` self-paced mode is always available** — the self-paced dynamic mode and the no-prompt autonomous default now also work on Bedrock, Vertex, and Foundry (`v2.1.248`) — chapter 03
- **Leaner Workflow tool prompt** — its description now costs about 1K tokens instead of 5.7K, with the script-writing reference moved into a bundled `workflow-authoring` skill (`v2.1.248`) — chapter 39
- **Version strings** bumped `2.1.247` → `2.1.248` (current-version references only; historical sections kept)

### Why
- Upstream `2.1.248` ships a real new security surface (restricted mode), a per-agent caching control in frontmatter, a runner flag, a new Enterprise slash command, a new cleanup setting, managed-settings diagnostics, and availability changes for cross-session messaging, `/loop`, and the Workflow tool prompt — each landed in its home chapter (02 CLI, 03 slash commands, 06 configuration, 12 subagents, 19 session management, 23 environment variables, 39 dynamic workflows) across both monolithic guides and both atomic-note languages

---

## [1.50.0] — 2026-08-27

### Compatibility
- **Claude Code:** `v2.1.247+`

### Added
- **Claude can draft feedback reports** — the new `SendFeedback` tool lets Claude draft a report when something goes wrong in a session, for you to review and send from `/feedback`; turn off with the new `feedbackDrafts` setting (`v2.1.247`) — chapters 03, 06
- **`/claude-api cost-optimize`** — profiles an existing project's Claude API spend and works through cost levers (caching, token hygiene, batch, effort, model choice) one measured change at a time; the skill also gains Admin API coverage (organization members, invites, workspaces, API keys, rate limit reports, workload identity federation, CMEK) (`v2.1.247`) — chapter 03
- **Bash permission prompts point to auto mode** — a tip explains auto mode, with a one-keystroke "Yes, and switch to auto mode" option (`v2.1.247`) — chapter 05
- **`spinnerTipsOverride` gains richer entries** — `{id, text, cooldownSessions, priority}` entries, `tipsFile`, and `label`, so organizations can rotate their own tips alongside the built-in ones (`v2.1.247`) — chapter 06

### Changed
- **Sonnet 5's default auto-compact window is its full 1M context** — sessions on the 1M window now auto-compact at about 967K tokens instead of about 934K (`v2.1.247`) — chapter 19
- **Cross-session peer messages collapse by default** — a one-line `Message from @<sender>: <first line>` preview, with Ctrl+O to expand the full body (`v2.1.247`) — chapter 19
- **Version strings** bumped `2.1.246` → `2.1.247` (current-version references only; historical sections kept)

### Why
- Upstream `2.1.247` is mostly bug fixes and hardening, but ships one new tool surface (`SendFeedback` + the `feedbackDrafts` setting), a new `/claude-api` subcommand, a new auto-mode affordance on Bash prompts, an org-facing `spinnerTipsOverride` expansion, and two behaviour changes (Sonnet 5 auto-compact window, peer-message preview)
- Each item landed in its home chapter (03 slash commands, 05 permissions, 06 configuration, 19 session management) across both monolithic guides and both atomic-note languages

---

## [1.49.0] — 2026-08-26

### Compatibility
- **Claude Code:** `v2.1.246+`

### Added
- **Auto mode tab in `/permissions`** — view and edit auto mode classifier rules straight from the dialog (`v2.1.246`) — chapter 05
- **Startup warning for wildcard-before-subcommand Bash allow rules** — rules like `Bash(git * main)` also match options inserted before the subcommand, so Claude Code now warns about them at startup (`v2.1.246`) — chapter 05

### Changed
- **`/cd` applies the new directory's setup immediately** — project settings, hooks, `.mcp.json` servers (behind the usual approval prompt), skills, and agents take effect right after the move instead of waiting for `--resume` (`v2.1.246`) — chapter 03
- **Claude can start `/code-review` on its own everywhere** — including on Bedrock, Vertex AI and Foundry, through the Claude apps gateway, and when telemetry or non-essential traffic is disabled (`v2.1.246`) — chapter 03
- **`/goal` idle check-ins capped at three per goal** — the next user message allows three more (`v2.1.246`) — chapter 03
- **Subagents that stop at `maxTurns` return partial output** — marked as partial with a hint to continue via `SendMessage`, instead of appearing finished (`v2.1.246`) — chapter 12
- **Non-interactive sessions auto-continue after a dropped stream** — `claude -p`, SDK and cloud sessions continue a response cut off mid-stream by a server error, connection loss, or stall, instead of ending with an error (`v2.1.246`) — chapter 02
- **Version strings** bumped `2.1.245` → `2.1.246` (current-version references only; historical sections kept)

### Why
- Upstream `2.1.246` is mostly bug fixes and UI polish, but ships two new permission surfaces (the `/permissions` Auto mode tab and the wildcard-rule startup warning) and five documentable behaviour changes (`/cd`, `/code-review`, `/goal`, subagent `maxTurns` results, and headless stream recovery)
- Each item landed in its home chapter (02 CLI, 03 slash commands, 05 permissions, 12 subagents) across both monolithic guides and both atomic-note languages

---

## [1.48.0] — 2026-08-25

### Compatibility
- **Claude Code:** `v2.1.245+`

### Added
- **`modelPicker` setting** — curate the `/model` picker with an ordered, labeled list of models (any id spelling, including Vertex/Bedrock ids), appended to or replacing the built-in lineup (`v2.1.243`) — chapter 06
- **`promptCacheTtl` / `subagentPromptCacheTtl` settings** — API-key and cloud-provider users can keep a 1-hour prompt cache on the main conversation while subagents stay at 5 minutes (`v2.1.243`) — chapter 06
- **`modelPricing` managed setting** — an organization's contracted per-model rates and discount multiplier are used for `/cost`, the status line, and telemetry cost figures instead of list price (`v2.1.243`) — chapters 06, 31
- **Keyless Console sign-in in `/login`** — the Anthropic Console path offers "Sign in with your Console account" (recommended) alongside creating an API key, so organizations that don't allow API keys can sign in (`v2.1.243`) — chapter 03
- **`/usage` Loops breakdown** — per-loop run count, total tokens, tokens per run, and last run, so runaway or chatty `/loop` tasks are easy to spot (`v2.1.243`) — chapters 03, 31
- **`/status` additions** — a `Skipped sources` line for managed settings sources not applied because a higher-precedence source is active, and a line showing whether GitHub is connected for Claude Code on the web (Pro/Max) (`v2.1.243`) — chapter 03

### Changed
- **Sandboxed Bash prompt no longer lists allowed network hosts** — Claude attempts requests (and you can approve new hosts) instead of assuming unlisted hosts are blocked (`v2.1.243`) — chapter 05
- **Sonnet 5's $2/$10 per Mtok is now its standard list price** — no longer presented as a limited-time promo in the `/model` picker and the bundled `claude-api` skill; the manual's "promo through Aug 31, 2026" phrasing updated accordingly (`v2.1.243`) — chapter 06 + READMEs
- **`/model`, `/fast` and `/effort` apply immediately everywhere** — also on Bedrock, Vertex and Foundry and when telemetry is disabled, instead of queueing until the turn ends (`v2.1.243`) — chapter 03
- **Version strings** bumped `2.1.241` → `2.1.245` (current-version references only; historical sections kept)

### Why
- Upstream `2.1.242`–`2.1.245`: the documentable surface all ships in `2.1.243` — four new settings, a keyless Console sign-in, `/usage` and `/status` additions, a sandbox-prompt behaviour change, three commands now applying immediately off the Claude API, and Sonnet 5's promo becoming list price; `2.1.245` is a Linux glibc-2.44 startup-crash fix only
- `modelPricing` and the `/usage` Loops breakdown landed in both their home chapters (06/03) and 31 — they are a setting and a command, but what they change is what cost figures report, so cost management cross-links them
- The Sonnet 5 pricing change also retired the promo phrasing wherever the manual stated it (chapter 06 model tables and both READMEs), keeping historical CHANGELOG entries as written

---

## [1.47.0] — 2026-08-23

### Compatibility
- **Claude Code:** `v2.1.241+`

### Changed
- **Version strings** bumped `2.1.240` → `2.1.241` (current-version references only; historical sections kept)

### Why
- Upstream `2.1.241` ships only "Bug fixes and reliability improvements" — no new model, command, flag, slash command, setting, or environment variable, and no documented behaviour change
- Nothing to add to any chapter, so this release is a compatibility bump: the manual now states it tracks `v2.1.241`, with every chapter's content unchanged and still accurate

---

## [1.46.0] — 2026-08-23

### Compatibility
- **Claude Code:** `v2.1.240+`

### Changed
- **Version strings** bumped `2.1.239` → `2.1.240` (current-version references only; historical sections kept)

### Why
- Upstream `2.1.240` ships only "Bug fixes and reliability improvements" — no new model, command, flag, slash command, setting, or environment variable, and no documented behaviour change
- Nothing to add to any chapter, so this release is a compatibility bump: the manual now states it tracks `v2.1.240`, with every chapter's content unchanged and still accurate

---

## [1.45.0] — 2026-08-22

### Compatibility
- **Claude Code:** `v2.1.239+`

### Added
- **`/claude-api upgrade`** — migrates a Python project from the `anthropic` SDK 0.x to 1.x, and the skill's Python reference is updated for 1.x (timeouts use `anthropic.Timeout`, not `httpx.Timeout`) (`v2.1.239`) — chapter 03
- **Cross-session messaging on Windows** — Claude Code sessions across your machines can now message each other with `SendMessage` and find each other with `ListAgents`, as on macOS and Linux (`v2.1.239`) — chapter 19

### Changed
- **Cost estimates include the US-only-inference premium** — `/cost`, the status line, and `--max-budget-usd` now include the 1.1× premium for data-residency workspaces (`v2.1.239`) — chapter 31
- **Plugins synced from claude.ai show as `name@synced`** — in cloud sessions they work with `claude plugin enable/disable <name>@synced`, and never override a same-named plugin you installed yourself (`v2.1.239`) — chapter 18
- **`keybindingFlavor: "readline"` now also matches Bash for word keys** — `Alt+F` and `Ctrl`/`Option+→` stop at the end of the word, `Alt+D` deletes to it (`Ctrl+Y` pastes it back), and punctuation separates words (`v2.1.239`) — chapter 04
- **`CLAUDE_CODE_RETRY_WATCHDOG` fails fast on hard billing errors** — persistent retry mode now fails immediately on organization spend-limit and out-of-credits errors instead of waiting indefinitely for a reset (`v2.1.239`) — chapter 23
- **`/goal` check-ins back off and survive resume** — repeat check-ins on long-running background work now wait 30 min, then 1 h, then every 2 h; resuming from the `claude --resume` picker restores the active goal (`v2.1.239`) — chapter 03
- **`ListAgents` tells a session its own name and lists live teammates** — `SendMessage` to your own name says so, and reachable teammates no longer look absent in `ListAgents` / `/list-agents` (`v2.1.239`) — chapter 19
- **Claude in Chrome cleans up its tab group** — `/clear` closes the session's Chrome tab group, and empty groups are closed on `/resume` and when Claude Code exits (`v2.1.239`) — chapter 40
- **Version strings** bumped `2.1.238` → `2.1.239` (current-version references only; historical sections kept)

### Why
- `2.1.239` is fix-heavy; the documentable surface is one new skill subcommand, a cost-estimate accuracy change, the claude.ai plugin `@synced` naming, the readline word-key extension, a retry-watchdog fail-fast, two `/goal` behaviour changes, `ListAgents` self/teammate visibility, Chrome tab-group cleanup, and Windows joining cross-session messaging
- The Windows cross-session item went to 19 alongside the existing `SendMessage`/`ListAgents` coverage rather than opening a platform chapter
- The 1.1× premium went to 31 (cost management) because it changes what `/cost` and budget flags report, not how they are invoked

---

## [1.44.0] — 2026-08-21

### Compatibility
- **Claude Code:** `v2.1.238+`

### Added
- **`keybindingFlavor` setting** — set it to `"readline"` to make `Ctrl+W` in the prompt delete back to the previous whitespace, as in Bash; the default `"classic"` is unchanged (`v2.1.238`) — chapters 04, 06
- **`headersHelper` on a url marketplace or a catalog entry** — runs a command that mints HTTP headers (for example a short-lived token) for catalog and same-origin archive fetches; a catalog entry's helper runs only when you install or update that plugin, after its command is shown (`v2.1.238`) — chapter 18
- **`claude self-hosted-runner --defer-shutdown-max-min <minutes>`** — on `SIGTERM`, keep serving attached sessions, park what is left after that many minutes, then exit (`v2.1.238`) — chapter 02
- **`claude self-hosted-runner --proxy-authorization-command` / `--proxy-authorization-file`** — for egress proxies that require a freshly issued `Proxy-Authorization` header on every connection (`v2.1.238`) — chapter 02

### Changed
- **`claude plugin install` / `claude plugin update` ask `[y/N]`** — the confirmation shows a catalog entry's `headersHelper` command before it runs; pass `-y` to skip (`v2.1.238`) — chapters 02, 18
- **A refused or dropped cross-session message is reported** — sending to a session that refuses inbound messages (e.g. `crossSessionInbound: "refuse"`) now reports "refused" instead of a silent success, and a session whose inbox drops messages (rate limit or full queue) tells the sender (`v2.1.238`) — chapter 19
- **Version strings** bumped `2.1.237` → `2.1.238` (current-version references only; historical sections kept)

### Removed
- **The double-press `/clear` shortcut** — `Ctrl+L` and `Cmd+K` in fullscreen now always just repaint, so 1-row nvim terminals no longer trigger automatic `/clear` loops (`v2.1.238`) — chapter 04

### Why
- `2.1.238` is mostly fixes; the documentable surface is one new setting, one new marketplace/catalog field with its install-time confirmation, two `self-hosted-runner` flags, a removed keyboard shortcut, and two cross-session messaging behaviours that now report failure instead of succeeding silently
- `keybindingFlavor` landed in both 04 and 06 — it is a settings key, but what it changes is a prompt keybinding, so each chapter cross-links the other
- The cross-session reporting changes went into 19 rather than 06 because they describe what a sender sees, not how `crossSessionInbound` is configured

---

## [1.43.0] — 2026-08-20

### Compatibility
- **Claude Code:** `v2.1.237+`

### Added
- **Built-in "Concise" output style** — a stock output style where Claude leads with results and skips preamble and narration, while doing the work just as thoroughly; selectable under **Output style** in `/config` (`v2.1.237`) — chapter 06

### Changed
- **Version strings** bumped `2.1.236` → `2.1.237` (current-version references only; historical sections kept)
- **`README.EN.md` manual badge** re-synced — it had been left at `v1.41.0` while the rest of the README moved to `v1.42.0`

### Why
- `2.1.237` is a small release: the only documentable item is the new built-in "Concise" output style. The prompt-caching fix for LLM-gateway / custom-base-URL sessions is a bug fix and is not documented
- The output style went into chapter 06 because it is selected from `/config`, alongside the other output-style and appearance rows

---

## [1.42.0] — 2026-08-20

### Compatibility
- **Claude Code:** `v2.1.236+`

### Added
- **`ANTHROPIC_DEFAULT_MODEL`** — sets the model new sessions start on; unlike `ANTHROPIC_MODEL`, a `/model` pick still overrides it and that pick persists across restarts (`v2.1.236`) — chapter 23
- **`notify_when_idle` on cross-session `SendMessage`** — ask another Claude Code session on this machine to send one notice when it next goes idle; opt-in, one-shot, no polling (macOS and Linux) (`v2.1.236`) — chapter 19
- **Screen reader support for the VS Code transcript** — live announcements for replies, permission requests, errors and status changes, plus per-turn heading navigation (`v2.1.236`) — chapter 17

### Changed
- **Wildcard read-deny rules win inside allowed regions (macOS sandbox)** — a rule like `**/.env` now takes precedence inside a region the sandbox may read, covers the contents of any directory it matches, and can't be bypassed by renaming the denied file (`v2.1.236`) — chapter 05
- **Auto mode reviews `Monitor` like Bash** — `Monitor` allow rules are set aside while auto mode is active (`v2.1.236`) — chapter 05
- **Auto mode's classifier matches the Claude API defaults off-platform** — on Bedrock, Vertex AI and Foundry, and when telemetry is disabled, including severity-scored classification (`v2.1.236`) — chapter 05
- **Auto mode's git status check can't be fooled** by a repo's `status.showUntrackedFiles=no` (`v2.1.236`) — chapter 05
- **A slash-command typo is reported, not guessed** — a misspelled or unavailable command no longer runs the closest fuzzy match; prefixes and aliases still run (`v2.1.236`) — chapter 03
- **`/goal` checks in on its own while parked** — an idle session whose goal waits on long-running background work checks in after 30 minutes, then 1h, then 2h (`v2.1.236`) — chapter 03
- **`/usage` shows the usage-credits spend row for Team and Enterprise**, with a capped row at 0% before anything is spent (`v2.1.236`) — chapter 03
- **SIGTERM exits cleanly in print/SDK mode** — no interrupted turn or synthetic tool denials recorded; commands are still terminated and the exit code is still 143 (`v2.1.236`) — chapter 16
- **`SendMessage` refuses an oversized burst up front** instead of reporting messages as sent while they were dropped, and **Remote Control marks a session offline within seconds** when the CLI or its terminal closes (`v2.1.236`) — chapter 19
- **Version strings** bumped `2.1.235` → `2.1.236` (current-version references only; historical sections kept)

### Why
- `2.1.236` is a larger release than `2.1.235`, but most of it is fixes; the documentable surface is one new env var, one new `SendMessage` option, the macOS sandbox precedence rule, and four behavior changes spread across auto mode, slash commands and headless mode
- The sandbox item is documented in chapter 05 because it changes what a `**/.env`-style deny rule actually guarantees — previously an allowed read region could win over it
- The `/model` picker highlight and scrolling changes, the fullscreen renderer and tmux title fixes, the recap cap, the startup session-counter work and the remaining UI fixes are left out as bug fixes and UI polish with no documented behavior to change

---

## [1.41.0] — 2026-08-19

### Compatibility
- **Claude Code:** `v2.1.235+`

### Added
- **`spellcheck` setting** — optional setting that underlines misspelled words in the prompt input as you type, using an installed `aspell`, `hunspell` or `ispell` (`v2.1.235`) — chapter 06

### Changed
- **Permission dialogs match what a grant actually covers** — display text and the "don't ask again" option always describe what approving would allow, and "don't ask again" is withheld when the contents can't be fully displayed (`v2.1.235`) — chapter 05
- **An omitted `subagent_type` returns a clear error** — in sessions where the general-purpose agent isn't available, the Agent tool no longer advertises it as the default and instead lists the agents that can be used (`v2.1.235`) — chapter 12
- **`claude rc` applies the enterprise-gateway availability check** used by interactive startup (`v2.1.235`) — chapter 02
- **Version strings** bumped `2.1.234` → `2.1.235` (current-version references only; historical sections kept)

### Why
- `2.1.235` is a small, mostly corrective release; only four changes have reader-facing surface, and `spellcheck` is the single genuinely new setting
- The permission-dialog change is documented in chapter 05 because it alters what a "don't ask again" answer means in practice, not just how the dialog looks
- The Shift+Tab fix inside the permission comment field, the `SendMessage` size check, the embedded-`grep` improvements, the context-limit error wording, the Vim-mode and dialog-navigation fixes, and the cloud-session memory work are left out as bug fixes and UI polish with no documented behavior to change

---

## [1.40.0] — 2026-08-18

### Compatibility
- **Claude Code:** `v2.1.234+`

### Added
- **`CLAUDE_CODE_PROJECT_DIR_NAME`** — optional short name for the per-project transcript directory, for hosts that give each session its own config directory (`v2.1.234`) — chapter 23
- **`CLAUDE_CODE_GOAL_CHECKIN_MINUTES`** — how long background tasks may keep a `/goal` waiting (30 minutes by default) before Claude checks in on them; set `0` to opt out (`v2.1.234`) — chapters 03, 23
- **`selection:clear` keybinding action** — a key can be bound to clear an in-app text selection; it also works in the agents view (`v2.1.234`) — chapter 04
- **`/config` row "Continue automatically at usage limit"** — Claude Code continues the session automatically when a claude.ai usage limit resets (`v2.1.234`) — chapter 06
- **GitLab merge request badge in the footer and statusline** — repos with a GitLab remote and an authenticated `glab` CLI show `MR !N` with draft / pending / green states (`v2.1.234`) — chapter 06

### Changed
- **`/permissions` and `/add-dir` work mid-turn** — `/permissions` opens while Claude is working and rule changes apply to the rest of the current turn; the `/add-dir`, `/autocompact`, `/theme`, `/help`, `/config` and `/advisor` dialogs open mid-turn in the fullscreen TUI (`v2.1.234`) — chapter 03
- **`/goal` clears itself on an unrecoverable error** — a turn that dies on revoked auth, an exhausted credit balance, or a context overflow clears the goal with a notice instead of leaving it armed (`v2.1.234`) — chapter 03
- **`/tui` no longer drops launch tool restrictions** — it declines to switch, with the reason, when the session has `--allowed-tools` / `--disallowed-tools` rules a restart can't carry over (`v2.1.234`) — chapter 03
- **`Esc` in fullscreen mode keeps a mouse text selection** — it still interrupts or dismisses, but the highlighted selection stays (`v2.1.234`) — chapter 04
- **`claude setup-token` rejects unexpected extra arguments** instead of silently ignoring them (`v2.1.234`) — chapter 02
- **Between-turn background task notifications are wrapped in `<system-reminder>` tags**, matching mid-turn delivery (`v2.1.234`) — chapter 41
- **Version strings** bumped `2.1.233` → `2.1.234` (current-version references only; historical sections kept)

### Removed
- **"Default teammate model" setting in `/config`** — agent-team teammates now use the leader's model unless the spawn names one (`v2.1.234`) — chapter 06

### Why
- `2.1.234` is mostly a "dialogs no longer block on the turn" release: `/permissions`, `/add-dir` and the other fullscreen dialogs opening mid-turn changes day-to-day flow, so it is documented in the slash-command chapter alongside the `/goal` lifecycle changes it ships with
- The two new env vars are documented with their behavior chapters (`/goal` check-ins in chapter 03, both rows in the chapter 23 table) so readers meet them where the feature lives
- The Windows NT-namespace (`\??\`) path hardening is left out — the manual has never covered that credential-leak vector, and this release only extends the existing rejection to the remaining pre-approval file reads
- Remote Control sync improvements (permission mode / model / effort published to phones and claude.ai/code) are left out as UI-state plumbing with no reader-facing setting to document

---

## [1.39.0] — 2026-08-15

### Compatibility
- **Claude Code:** `v2.1.233+`

### Added
- **GitLab merge request support in `--worktree` and `claude agents`** — the `--worktree` flag accepts a GitLab merge request URL, and the `claude agents` view displays merge requests as `!N` (`v2.1.233`) — chapter 02
- **`CLAUDE_CODE_TOOL_MEMORY_LIMIT`** — opt-in memory cgroup for Bash tool commands on Linux, so a runaway build can't stall the session (`v2.1.233`) — chapter 23
- **`CLAUDE_CODE_WEBFETCH_CACHE_TTL_MS`** — configures the TTL of the WebFetch session URL cache; the default is unchanged at 15 minutes (`v2.1.233`) — chapter 23
- **`CLAUDE_CODE_ENABLE_TODO_TOOLS`** — set `1` to restore the todo/task tools on models that no longer carry them (`v2.1.233`) — chapters 10, 23
- **`[claude-code:unrecognized_model]` print-mode diagnostic** — print mode writes this line to stderr when a request goes out for a model ID Claude Code doesn't recognize; mapping the ID with `modelOverrides` silences it (`v2.1.233`) — chapters 02, 06

### Changed
- **Todo/task tools are gone on newer models** — `TaskCreate`, `TaskGet`, `TaskUpdate`, `TaskList` and `TodoWrite` are no longer available on Opus 4.8, Sonnet 5, Fable 5, Mythos 5, and newer models (`v2.1.233`) — chapters 10, 23
- **`claude plugin validate` checks a bare `.claude/skills` directory** — validation covers skills that aren't wrapped in a plugin and reports SKILL.md files whose frontmatter fails to parse (`v2.1.233`) — chapter 11
- **`claude self-hosted-runner` starts faster** — the session branch is created without rewriting the working tree, and two server round trips no longer block the agent's launch (`v2.1.233`) — chapter 02
- **Version strings** bumped `2.1.232` → `2.1.233` (current-version references only; historical sections kept)

### Why
- The todo/task tool removal is the reader-facing change of `2.1.233`: anyone on Opus 4.8 / Sonnet 5 / Fable 5 / Mythos 5 loses `TodoWrite` and the `Task*` tools by default, which also affects the `TaskCreated` hook — so it is documented in both the hooks chapter and the env-var table alongside its escape hatch
- GitLab support keeps widening after `2.1.232`; merge request URLs in `--worktree` and the `claude agents` view are the practical follow-up for GitLab teams
- Apps gateway items in this release (the opt-in `forward_user_identity` setting on Anthropic upstreams and upstream 400/413 error forwarding for Vertex / Foundry / Claude Platform on AWS) are left out — the manual still has no gateway-configuration chapter, matching the `1.38.0` decision

---

## [1.38.0] — 2026-08-14

### Compatibility
- **Claude Code:** `v2.1.232+`

### Added
- **`@` session mentions** — type `@` in the prompt to mention another Claude session by name; Claude then reaches it directly with `SendMessage` (`v2.1.232`) — chapter 19
- **`/config` rows "Dialog expiry" and "Messages from your other sessions"** — the `dialogExpiry` and `crossSessionInbound` settings are now editable from `/config`, with accept / hold / refuse for cross-session inbound (`v2.1.232`) — chapters 03, 06, 19
- **GitLab secret redaction** — the `glrt-`, `gloas-`, `glptt-`, `glagent-`, `glimt-`, `glsoat-`, `glcbt-`, `glft-` and `glffct-` token families are redacted, routable `glpat-` / `gldt-` tokens are redacted in full, and the `glab` CLI config store gets the same sandbox and credential-path protection as `gh` (`v2.1.232`) — chapter 05
- **GitLab plugin marketplaces** — bare `gitlab.com` repo URLs, nested subgroups included, clone like `github.com` URLs, and clone auth-failure hints name your actual git host (`v2.1.232`) — chapter 18
- **`additionalMarketplaces` / `allowedMarketplaces`** — friendlier setting aliases for `extraKnownMarketplaces` and `strictKnownMarketplaces` (`v2.1.232`) — chapters 06, 18
- **Fable 5 back in `/advisor`** — organizations with Fable access can pick Fable 5 as an advisor again, with usage-credits consent set up through `/model fable` (`v2.1.232`) — chapter 03

### Changed
- **Subagent forking is on by default** — a `subagent_type: "fork"` subagent inherits the full conversation and prompt cache, and non-teammate agent spawns in interactive sessions now run in the background by default (`v2.1.232`) — chapter 12
- **`SendMessage` accepts a bare name** — a bare name matching exactly one live session is delivered straight away instead of asking you to confirm with a ref first (`v2.1.232`) — chapter 19
- **Session names stay unique per machine** — starting or renaming an interactive session to a name another live session already uses produces a `name-word-word` variant and tells you (`v2.1.232`) — chapter 19
- **Server-managed sandbox binary overrides need approval** — `sandbox.bwrapPath`, `sandbox.socatPath` and `sandbox.ripgrep` from managed settings now go through the approval dialog, which also shows endpoint URLs and skips routine OpenTelemetry options (`v2.1.232`) — chapters 05, 06
- **`blockedMarketplaces` url entries also block git clones** — an enterprise-policy url entry for a bare repo URL keeps blocking that URL when the CLI classifies it as a git clone (`v2.1.232`) — chapter 06
- **`/plugin install plugin@marketplace` refreshes the marketplace first** — newly published plugins install without a manual marketplace update; `/feedback` and `/bug` also open immediately instead of waiting for the current turn (`v2.1.232`) — chapters 03, 18
- **Version strings** bumped `2.1.231` → `2.1.232` (current-version references only; historical sections kept)

### Why
- `2.1.232` is a big release with a lot for readers: subagent forking flipping to on-by-default changes how delegation behaves, `@` mentions plus bare-name `SendMessage` and unique session names round out the cross-session story, and GitLab now gets first-class treatment in both secret redaction and plugin marketplaces
- The Cloud gateway changes in this release (the `desktop:` overlay accepting every released Desktop setting, and stricter boot-time validation of `managed.policies[].match.groups` / `admin.admin_groups` / `email_domain`) are not documented here — the manual has no gateway-configuration chapter to attach them to

---

## [1.37.0] — 2026-08-13

### Compatibility
- **Claude Code:** `v2.1.231+`

### Changed
- **Version strings** bumped `2.1.229` → `2.1.231` (current-version references only; historical sections kept)

### Why
- `2.1.231` ships a single change — a fix for MCP OAuth sign-in failing with a redirect URI mismatch on servers that use a pre-registered OAuth client (such as Slack). It is a bug fix with no new command, flag, setting, or behavior for readers to learn, so this release is a compatibility bump only

---

## [1.36.0] — 2026-08-13

### Compatibility
- **Claude Code:** `v2.1.229+`

### Added
- **`claude remote-control --continue`** — resume the most recent Remote Control session instead of starting a new one (`v2.1.229`) — chapter 02
- **`command` marketplace source** — a marketplace can point at a local command (e.g. an IDE) that prints the plugin directory; it is re-resolved each session and applied without a restart, and `mode: "link"` uses the directory in place (`v2.1.229`) — chapter 18
- **`CLAUDE_CODE_WORKFLOW_PREFIX_STAGGER_MS`** — workflow fan-outs stagger same-prefix sibling agents so later agents read the cached prompt prefix; set `0` to disable (`v2.1.229`) — chapters 23, 39
- **Server-supplied hooks on self-hosted runners** — self-hosted runner sessions can receive hooks supplied by the server, matching managed-environment behavior (`v2.1.229`) — chapter 10
- **Session groups and a resizable `/btw` panel (VS Code)** — group sessions in the sidebar (right-click to create/rename/delete, Cmd/Ctrl- or Shift-click to move several) and drag the side-question panel's boundary; "Report a problem" and `/bug` now open the built-in feedback dialog (`v2.1.229`) — chapter 17

### Changed
- **`/commit-push-pr` no longer auto-approves dangerous flags** — git/gh commands carrying `--force`, `--amend`, `--no-verify` and friends go through the normal permission prompt (`v2.1.229`) — chapter 03
- **Sandbox network domain lists are stricter** — IPv6 literals must be bracketed (`[::1]:443`), and ambiguous spellings are enforced fail-closed and flagged by `/doctor` (`v2.1.229`) — chapter 05
- **`claude self-hosted-runner` requires `--base-dir` on Windows** — there is no default checkout directory on Windows (`v2.1.229`) — chapter 02
- **`ListAgents` shows reachability** — disconnected Remote Control sessions are marked `offline` and cloud sessions are labeled `cloud` (`v2.1.229`) — chapter 12
- **Workflow concurrency follows container CPU limits** — inside a CPU-limited container the cap no longer uses the host machine's core count (`v2.1.229`) — chapter 39
- **`/login` repeats the `CLAUDE_CODE_OAUTH_TOKEN` override warning** after a successful login (`v2.1.229`) — chapter 03
- **Version strings** bumped `2.1.228` → `2.1.229` (current-version references only; historical sections kept)

### Why
- `2.1.229` is a large release, but most of it is fixes (streaming duplication, narrow-terminal crashes, Windows UNC paths, MCP OAuth redirect URIs, compaction limits) — the documentable parts are the two new surfaces (`remote-control --continue`, `command` marketplace sources), two behavior changes readers can trip over (`/commit-push-pr` approvals and the stricter sandbox domain parsing), and the workflow prompt-cache stagger with its new env var

---

## [1.35.0] — 2026-08-12

### Compatibility
- **Claude Code:** `v2.1.228+`

### Changed
- **Skills synced from claude.ai are sandboxed** — they can no longer shadow local commands or MCP prompts, their descriptions are sanitized and labeled as synced, and their bodies don't run `!` commands or expand `@` file references on your machine (`v2.1.228`) — chapter 11
- **`Write` drops the read-first requirement for newer models** — newer models can overwrite an existing file they haven't read in the session, matching the `Edit` tool's rules; older models still must read first (`v2.1.228`) — chapter 05
- **Version strings** bumped `2.1.227` → `2.1.228` (current-version references only; historical sections kept)

### Why
- `2.1.228` is mostly fixes (TUI redraw stalls, Git Bash discovery on Windows, `/tui` model reversion, cross-session inbox, self-hosted runner checkout hooks, session/plugin-cache cleanup, marketplace settings merge) plus Vertex AI and compaction polish — the two changes that alter documented behavior are the claude.ai skill-sync hardening (a real trust boundary readers should know about) and the relaxed `Write` read-first rule

---

## [1.34.0] — 2026-08-11

### Compatibility
- **Claude Code:** `v2.1.227+`

### Changed
- **Version strings** bumped `2.1.226` → `2.1.227` (current-version references only; historical sections kept)

### Why
- `2.1.227` ไม่มีอะไรที่คู่มือ track: ทั้งหมดเป็น bug fix (feature flag ตอน login token หมดอายุ, Bash ใต้ `claude-code-action` + `allowed_non_write_users`, `/tui` ดึงบทสนทนาที่ rewind ไปแล้วกลับมา) กับงาน polish (เมนู slash command ทำสีเฉพาะแถวที่เลือก + ตัวหนาตรงตัวอักษรที่ match, ลด event-loop stall) — จึงเป็นการ sync เลขเวอร์ชันอย่างเดียว ไม่มี section "New in" ใหม่

---

## [1.33.0] — 2026-08-08

### Compatibility
- **Claude Code:** `v2.1.226+`

### Added
- **`SendMessage` can start a conversation with a Remote Control session** — message a Remote Control session on another machine *by name* instead of only replying after it messaged you first; `ListAgents` lists them as `name [ref]` (`v2.1.225`) — chapter 12
- **Workspace trust prompt in `claude agents`** — starting it in an untrusted directory now shows the same trust prompt `claude` does (`v2.1.225`) — chapter 02
- **Gateway spend limits in the usage warning** — behind an LLM gateway, the limit-reached message names the cap, its reset time, and the operator's message (requires the gateway on `2.1.225`) (`v2.1.225`) — chapter 31

### Changed
- **A confirmed Remote Control recipient is never swapped** — `SendMessage` no longer substitutes a same-named session on this machine when the remote list can't be checked (`v2.1.225`) — chapter 12
- **Version strings** bumped `2.1.224` → `2.1.226` (current-version references only; historical sections kept)

### Why
- Catch-up sync for the `2.1.225`–`2.1.226` delta: `2.1.226` is bug fixes and reliability only, so everything documentable here comes from `2.1.225` — two `SendMessage`/Remote Control refinements (chapter 12), the `claude agents` workspace-trust prompt (chapter 02), and gateway spend-limit detail in the usage warning (chapter 31). The rest of `2.1.225` is fixes (OAuth token handling, MCP keychain 401s, auto-mode block counting, headless cross-session parking) and Remote Control/VS Code polish, which the manual does not track

---

## [1.32.0] — 2026-08-07

### Compatibility
- **Claude Code:** `v2.1.224+`

### Added
- **`claude self-hosted-runner`** — turn your own machines or containers into self-hosted environments where Claude Code web, mobile, and desktop sessions run (Team and Enterprise plans) (ch 02)
- **`archive` plugin source** — install a plugin from a zip served over HTTPS, without git or npm, with optional SHA-256 pinning (ch 18)
- **Cross-session `SendMessage`** — Claude Code sessions can message each other, including across your machines, with `ListAgents` to discover them (macOS and Linux) (ch 12)
- **`crossSessionInbound` and `dialogExpiry` settings** — cross-session messages sent to a session running with bypassed permissions are held for your approval; messages to other sessions auto-deliver (ch 06)
- **More sandbox credential-masking options** — `extract` + `onExtractNoMatch` for structured env values, `decode: "jwt"` with `maskClaims` for JWT-aware masking, and `awsPairs` / `sigv4` for AWS SigV4 re-signing; all require `network.tlsTerminate` and are honored only from user, managed, or `--settings` settings (ch 05 & 06)
- **`ANTHROPIC_BEDROCK_REGION_PREFIX`** — on Bedrock, prefer a specific cross-region inference profile instead of the `AWS_REGION`-derived one (ch 23)

### Changed
- **Sandbox violations reach the Bash tool result** — a denied command now reports which file or network access was blocked and why, instead of the details never surfacing (ch 05)
- **Managed-settings approval stops re-prompting** — the prompt no longer re-appears after re-login or an organization switch when the org's settings are unchanged (ch 06)

### Removed
- **The 200-subagent-per-session spawn cap** — long-running sessions no longer refuse new agents; the concurrency cap and spawn-depth limit still apply, so the `CLAUDE_CODE_MAX_SUBAGENTS_PER_SESSION` entry was updated (ch 12 & 23)

### Version
- **Version strings** bumped `2.1.223` → `2.1.224` (current-version references only; historical sections kept)

### Why
- Claude Code `v2.1.224` opens up where sessions can run (self-hosted runners), how they talk to each other (cross-session `SendMessage` + `ListAgents`, with the old 200-agent ceiling gone), and how secrets are masked inside the sandbox — all of which change what readers install, configure, and can rely on

---

## [1.31.0] — 2026-08-06

### Compatibility
- **Claude Code:** `v2.1.223+`

### Added
- **Owner wildcards for marketplace policy** — `strictKnownMarketplaces` and `blockedMarketplaces` managed settings accept `"owner/*"` entries to allow or block every marketplace repo under a GitHub org (ch 06)
- **`claude --teleport <session id>`** — cloud sessions show a `/teleport` hint for continuing the session locally (ch 02)
- **Restricted-subagent-model warning** — workflow agents, forked skills, slash commands, and resumed background agents warn when the requested model is restricted and the parent model runs instead (ch 12)
- **`CLAUDE_CODE_DISABLE_UNKNOWN_MODEL_WINDOW_ENFORCEMENT`** — set `1` to let sessions on unrecognized model IDs grow past the assumed context window again (ch 23)

### Changed
- **`/review` is an alias of `/code-review`** — one command reviews the current diff or a PR (`/code-review <level> <pr#>`); `/code-review ultra` runs the deep cloud review, and calling it with no level reuses the level typed last (ch 03)
- **`CLAUDE_CODE_DISABLE_1M_CONTEXT` covers every native-1M model** — it now holds all of them to 200K via auto-compaction instead of a fixed list, with a startup warning when auto-compaction isn't holding the session to 200K (ch 23)
- **Auto-compact bounds unknown model IDs** — sessions on unrecognized model IDs stay inside the assumed context window by default (ch 23)
- **`modelOverrides` ignores unknown keys** — keys that aren't Anthropic model IDs are no longer treated as the session's canonical model ID (ch 06)
- **Admin `env` merges per key** — server-delivered managed settings no longer disable the `env` block of a machine-local `managed-settings.json` or MDM profile (ch 06)

### Why
- Claude Code `v2.1.223` reshapes review into a single `/code-review` surface, tightens context-window enforcement across model IDs, and gives admins org-wide marketplace policy — all of which change what readers should type and configure

---

## [1.30.0] — 2026-08-05

### Compatibility
- **Claude Code:** `v2.1.222+`

### Changed
- **Remote Control auto-start is user-scope only** — repo-local settings (`.claude/settings.json`, `.claude/settings.local.json`) can no longer turn it **on** (they can still turn it **off**); enable it at user scope via `/config` (ch 06)
- **Auto mode screens agent-to-agent messages** — messages sent to other agent sessions via `SendMessage` now pass through the permission classifier before dispatch (ch 05)
- **Diffs read raw git blobs** — the `/diff` view, the Remote Control workspace diff, and file-edit diffs in Claude Code on the web ignore workspace-configured diff drivers and `textconv` (ch 03)
- **`disable-model-invocation` skills aren't reimplemented** — Claude is now told to ask the user to run such a skill instead of replicating its workflow (ch 11)

### Removed
- **ultraplan** — the ultraplan feature (`/ultraplan`, "Refine with Ultraplan" in plan mode) was removed from Claude Code; the manual never documented it, so no content had to be pulled (ch 03 notes the removal)

### Version
- **Version strings** bumped `2.1.221` → `2.1.222` (current-version references only; historical sections kept)

### Why
- Claude Code `2.1.222` is mostly a fix release; the documentable delta is four behavior changes (Remote Control scope, auto-mode `SendMessage` screening, raw-blob diffs, `disable-model-invocation` handling) plus the ultraplan removal — bug fixes and UI polish were skipped per the sync policy

---

## [1.29.0] — 2026-08-04

### Compatibility
- **Claude Code:** `v2.1.221+`

### Added
- **Sandbox credential masking** — `sandbox.credentials` gained `mode: "mask"` (Linux/WSL): sandboxed commands read a sentinel copy (whole file, or only the spans an `extract` regex captures) while the sandbox proxy substitutes the real value on egress; macOS falls back to `deny` (ch 05 & 06)
- **VS Code Focus view** — chat-menu toggle that hides tool activity behind an expandable per-turn summary with a live running-tool indicator; `Ctrl+Alt+F` or "Claude Code: Toggle Focus view" (ch 17)
- **`claude-api` skill `prompt-audit` subcommand** — audits prompts and tool descriptions for older-model patterns (ch 11)
- **`CLAUDE_CODE_RESUME_INTERRUPTED_TURN`** documented — set `0` to disable interrupted-turn auto-resume; falsy values honored since 2.1.221 (ch 19 & 23)

### Changed
- **Background sessions wrap up differently** — commit and push to preserve work, open a draft PR **only when the task calls for one**, follow `CLAUDE.md` git instructions, and always report where the work lives (ch 19 & 41, refines the v2.1.198 behavior)
- **`/fork` creates its own worktree** instead of working in the original session's checkout (ch 03, 19 & 41)
- **`/status` shows the session kind** — `interactive`, or a background job that is `attached` / `unattended` (ch 03, 19 & 41)
- **Plugins** — installs from `/plugin` activate immediately when safe (no forced `/reload-plugins`); `/plugin install` refreshes a stale marketplace catalog and retries; `skills` path accepts `"."`; `claude plugin validate` warns about names Claude Desktop's managed marketplace sync would reject (ch 03, 11 & 18)
- **Permission checks tightened** — commands hidden in zsh `[[ ]]` regex conditionals and Windows paths containing quote characters now prompt; auto-mode checks for parallel tool calls reuse the cached conversation prefix and re-prompt when the mode changes mid-check (ch 05)
- **MCP** — tool search re-enabled on Google Vertex AI for Claude 4.5-generation and newer models; `--mcp-config` servers connect before the first turn in print mode (ch 09)
- **Claude in Chrome closes the tabs it opens** once they're no longer needed (ch 40)
- **Skills named after terminal-only built-ins** (e.g. `/help`, `/feedback`) are invocable in non-interactive sessions again (ch 11)
- **Version strings** bumped `2.1.220` → `2.1.221` (current-version references only; historical sections kept)

### Why
- Claude Code `2.1.221` is a large release: new sandbox credential masking, a VS Code Focus view, reworked background-session wrap-up, plugin activation/validation changes, and permission-check hardening — all of which change documented behavior in this manual

---

## [1.28.0] — 2026-07-25

### Compatibility
- **Claude Code:** `v2.1.220+`

### Changed
- **Version strings** bumped `2.1.219` → `2.1.220` (current-version references only; historical sections kept)

### Why
- Claude Code `2.1.220` ships only bug fixes and reliability improvements — no new commands, flags, settings, models, or behavior changes to document, so this release is a version-reference sync only

---

## [1.27.0] — 2026-07-25

### Compatibility
- **Claude Code:** `v2.1.219+`

### Added
- **Claude Opus 5** (`claude-opus-5`) — the new **default Opus model**: 1M context, fast mode at $10/$50 per Mtok (`v2.1.219`) — chapters 2, 6, 21, 25 + READMEs
- **`sandbox.network.strictAllowlist` setting** — deny non-allowlisted hosts for sandboxed commands without prompting (`v2.1.219`) — chapter 6
- **`workflowSizeGuideline` setting** — set the advisory Dynamic-workflow size guideline from any settings file; the `/config` row hides while set (`v2.1.219`) — chapters 6 & 39
- **`DirectoryAdded` hook** — fires after `/add-dir` or the SDK `register_repo_root` control request registers a new working directory mid-session (`v2.1.219`) — chapter 10
- **`mcp_server_errors` in the headless init event** — `stream-json` init lists `--mcp-config` entries skipped by config validation; terminal runs print a startup warning (`v2.1.219`) — chapter 9
- **Nested subagents in `stream-json`** — depth-2+ subagents appear under `--forward-subagent-text`, keyed by the spawning Agent `tool_use` id (`v2.1.219`) — chapter 12

### Changed
- **Nested subagent spawning on by default** — subagents can spawn nested subagents up to depth 3 (was off by default since `v2.1.217`); set `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH=1` to disable (`v2.1.219`) — chapters 12 & 23
- **Fast mode lineup** — `/fast` now applies to Opus 5 and Opus 4.8; Opus 4.7 removed from fast mode (`v2.1.219`) — chapters 6 & 21
- **Dynamic workflows default to a medium size guideline** (aim for fewer than 15 agents); the running-workflow status line shows the current size with a pointer to `/config` (`v2.1.219`) — chapter 39
- **Managed MCP allowlist/denylist `${VAR}` entries** now resolve from the startup environment and managed-settings env instead of settings-file env (`v2.1.219`) — chapter 9
- **Version strings** bumped `2.1.218` → `2.1.219` (current-version references only; historical sections kept)

### Why
- Claude Code `2.1.219` ships **Claude Opus 5** as the new default Opus model (lineup + fast-mode references updated across the manual) plus several documentable platform changes: new sandbox/workflow settings (chapters 6 & 39), the `DirectoryAdded` hook (chapter 10), headless MCP diagnostics and managed `${VAR}` resolution (chapter 9), and nested-subagent spawning on by default (chapters 12 & 23)

---

## [1.26.0] — 2026-07-23

### Compatibility
- **Claude Code:** `v2.1.218+`

### Added
- **MCP connection diagnostics** — `claude mcp list` and `/mcp` show the HTTP status and error text when a server fails to connect, plus a warning for MCP config values with hidden leading/trailing whitespace (`v2.1.218`) — chapter 9
- **Flexible frontmatter booleans** — skill and plugin frontmatter booleans accept `yes`/`no`/`on`/`off`/`1`/`0` (case-insensitive) alongside `true`/`false` (`v2.1.218`) — chapter 11

### Changed
- **`/code-review` runs as a background subagent** — review work no longer fills the conversation; stacked slash commands stay as its review target (`v2.1.218`) — chapter 3
- **`/deep-research` is manual-only** — it starts only when invoked; Claude no longer launches it on its own (`v2.1.218`) — chapter 3
- **Auto mode opens fewer dialogs** — the dangerous-rm, background-`&`, and suspicious-Windows-path checks are adjudicated by the auto-mode classifier instead of permission dialogs; plan mode with auto no longer prompts for Bash commands the static analyzer can't prove read-only (`v2.1.218`) — chapter 5
- **Server-managed settings prompt less** — benign feature and cost toggles no longer trigger the settings-approval prompt (`v2.1.218`) — chapter 6
- **`context: fork` skills run in the background by default** — opt out per skill with `background: false` (`v2.1.218`) — chapter 11
- **Agent names reject `:`** — reserved for plugin namespacing (`v2.1.218`) — chapter 12
- **Version strings** bumped `2.1.217` → `2.1.218` (current-version references only; historical sections kept)

### Why
- Claude Code `2.1.218` — a large batch of bug fixes plus several behavior changes worth documenting: `/code-review` backgrounding and `/deep-research` manual-only (chapter 3), quieter auto/plan-mode permission flow (chapter 5), MCP connection diagnostics (chapter 9), forked-skill backgrounding + boolean frontmatter (chapter 11), and the `:` restriction in agent names (chapter 12)

---

## [1.25.0] — 2026-07-22

### Compatibility
- **Claude Code:** `v2.1.217+`

### Added
- **`emojiCompletionEnabled` setting** — emoji shortcode autocomplete in the prompt input: type `:heart:` to insert ❤️, or a partial like `:hea` for suggestions; set `false` to disable (`v2.1.217`) — chapter 6
- **Concurrent subagent cap** — at most 20 subagents run at the same time; override with `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS` (`v2.1.217`) — chapters 12 & 23
- **`FORCE_HYPERLINK`** — footer PR badge links render as clickable hyperlinks even when terminal support can't be detected (e.g. over ssh/tmux); set `0` to opt out (`v2.1.217`) — chapter 23

### Changed
- **Nested subagent spawning off by default** — subagents no longer spawn their own subagents unless `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH` allows deeper nesting (`v2.1.217`) — chapters 12 & 23
- **Version strings** bumped `2.1.216` → `2.1.217` (current-version references only; historical sections kept)

### Why
- Claude Code `2.1.217` — mostly bug fixes; the documentable changes are the emoji autocomplete setting (chapter 6) plus new subagent fan-out guards and the `FORCE_HYPERLINK` env var (chapters 12 & 23)

---

## [1.24.0] — 2026-07-21

### Compatibility
- **Claude Code:** `v2.1.216+`

### Added
- **`sandbox.filesystem.disabled` setting** — skip filesystem isolation for sandboxed commands while keeping network egress control (`v2.1.216`) — chapter 6

### Changed
- **Version strings** bumped `2.1.215` → `2.1.216` (current-version references only; historical sections kept)

### Why
- Claude Code `2.1.216` — a fixes-heavy release; the only documentable change is the new `sandbox.filesystem.disabled` setting (chapter 6). Everything else is bug fixes and UI polish

---

## [1.23.0] — 2026-07-20

### Compatibility
- **Claude Code:** `v2.1.215+`

### Changed
- **`/verify` and `/code-review` are no longer auto-invoked** — Claude no longer runs these skills on its own; invoke them explicitly with `/verify` or `/code-review` when you want them (`v2.1.215`) — chapter 3
- **Version strings** bumped `2.1.214` → `2.1.215` (current-version references only; historical sections kept)

### Why
- Claude Code `2.1.215` — a single-item release: the `/verify` and `/code-review` skills stop being auto-invoked by Claude and become manual-only (chapter 3); everything else in the release notes is unchanged behavior

---

## [1.22.0] — 2026-07-18

### Compatibility
- **Claude Code:** `v2.1.214+`

### Added
- **EndConversation tool** — Claude can end a session outright with highly abusive users or jailbreak attempts, as on claude.ai since 2025 (`v2.1.214`) — chapter 19
- **`CLAUDE_CODE_OTEL_CONTENT_MAX_LENGTH`** — configure the 60 KB truncation limit on OpenTelemetry content attributes (`v2.1.214`) — chapter 23
- **OTel log attributes** — `message.uuid`, `client_request_id`, and `tool_source` added to OpenTelemetry log events for message-level correlation and tool provenance (`v2.1.214`) — chapter 23
- **`modified` timestamp in memory frontmatter** — memory files now carry an ISO `modified` timestamp (`v2.1.214`) — chapter 8
- **Reasoning effort in `subagentStatusLine`** — the payload now includes each subagent's reasoning effort (`v2.1.214`) — chapter 12
- **Permission prompts for `docker` daemon-redirect flags** — `--url`, `--connection`, `--identity`, and Podman's remote mode now prompt (`v2.1.214`) — chapter 5

### Changed
- **Hook `if:` single-segment `dir/**` conditions** now match only `<cwd>/dir`; write `**/dir/**` for any-depth matching (`deny`/`ask` permission rules keep any-depth match) (`v2.1.214`) — chapter 10
- **SessionStart hooks report source `"fork"`** when a session begins as a fork instead of `"resume"` (`v2.1.214`) — chapter 10
- **`file` with `-m`/`--magic-file` or `-f`/`--files-from`** now requires permission instead of being auto-allowed as read-only (`v2.1.214`) — chapter 5
- **Version strings** bumped `2.1.212` → `2.1.214` (current-version references only; historical sections kept)

### Why
- Claude Code `2.1.214` — a security/observability-heavy release: the new EndConversation tool (chapter 19), a batch of permission-check hardenings with two documentable behavior changes (`docker` daemon-redirect flags and `file` magic/list flags, chapter 5), the hook `if:` glob-scope change and SessionStart `"fork"` source (chapter 10), plus OpenTelemetry additions (`CLAUDE_CODE_OTEL_CONTENT_MAX_LENGTH` + new log attributes, chapter 23), a memory-frontmatter `modified` timestamp (chapter 8), and reasoning effort in `subagentStatusLine` (chapter 12); there is no 2.1.213 entry in the official changelog

---

## [1.21.0] — 2026-07-17

### Compatibility
- **Claude Code:** `v2.1.212+`

### Added
- **`claude auto-mode reset`** — restore the default auto-mode configuration, with a confirmation prompt (`--yes` to skip) (`v2.1.212`) — chapter 2
- **`/subtask`** — new command carrying the old in-session `/fork` behavior (launch a subagent inside the session) (`v2.1.212`) — chapter 3
- **`/resume` in the agent view** — opens a picker of past sessions (including ones deleted from the list) and resumes the pick as a background session (`v2.1.212`) — chapter 3
- **Runaway-loop guards** — session-wide WebSearch limit (`CLAUDE_CODE_MAX_WEB_SEARCHES_PER_SESSION`, default 200) and per-session subagent cap (`CLAUDE_CODE_MAX_SUBAGENTS_PER_SESSION`, default 200; `/clear` resets) (`v2.1.212`) — chapters 12 & 23
- **Long MCP calls auto-background** — MCP tool calls over 2 minutes move to the background automatically; threshold/disable via `CLAUDE_CODE_MCP_AUTO_BACKGROUND_MS` (`v2.1.212`) — chapters 9 & 23

### Changed
- **`/fork` now forks into a background session** — copies the conversation into a new background session (its own row in `claude agents`) while you keep working; the in-session subagent role moved to `/subtask` (`v2.1.212`) — chapter 3
- **Bare `/btw` reopens the side-question panel** on the most recent exchange (`v2.1.212`) — chapter 3
- **Task tool `mode` parameter deprecated** (now ignored) — subagents inherit the parent session's permission mode by default (`v2.1.212`) — chapter 12
- **Version strings** bumped `2.1.211` → `2.1.212` (current-version references only; historical sections kept)

### Why
- Claude Code `2.1.212` — headline change is `/fork` becoming a background-session fork with the new `/subtask` taking over the in-session role (chapter 3); plus a `claude auto-mode reset` subcommand (chapter 2), three new env vars for runaway-loop guards and MCP auto-backgrounding (chapters 9, 12 & 23), an agent-view `/resume` picker and bare-`/btw` panel (chapter 3), and the Task tool `mode` deprecation (chapter 12)

---

## [1.20.0] — 2026-07-16

### Compatibility
- **Claude Code:** `v2.1.211+`

### Added
- **`--forward-subagent-text` flag + `CLAUDE_CODE_FORWARD_SUBAGENT_TEXT` env var** — include subagent text and thinking in `stream-json` output (`v2.1.211`) — chapters 2 & 23
- **"Always allow" rules now save at the repository root** — approvals granted in a git worktree persist across sessions and other worktrees of the same repo (`v2.1.211`) — chapter 5
- **`/usage-credits` asks for confirmation** before sending a request to organization admins (`v2.1.211`) — chapter 3
- **Integer env vars accept `1e6` / `64_000` spellings** — scientific notation and digit separators for timeouts, token budgets, retry counts (`v2.1.211`) — chapter 23

### Changed
- **Version strings** bumped `2.1.210` → `2.1.211` (current-version references only; historical sections kept)

### Why
- Claude Code `2.1.211` (16 Jul 2026) — mostly a bug-fix release; documentable items are the new stream-json subagent-text flag/env var (chapters 2 & 23), worktree-persistent "always allow" rules (chapter 5), a `/usage-credits` confirmation step (chapter 3), and relaxed integer env-var spellings (chapter 23)

---

## [1.19.0] — 2026-07-15

### Compatibility
- **Claude Code:** `v2.1.210+`

### Added
- **Startup warning for misnamed permission rules** — `Write(path)` / `NotebookEdit(path)` / `Glob(path)` rules now warn at startup; use `Edit(path)` or `Read(path)` instead (`v2.1.210`) — chapter 5
- **Auto mode classifier defaults to Sonnet 5** for external sessions — validated on the session's first request and pinned for the session (`v2.1.210`) — chapter 5

### Changed
- **Version strings** bumped `2.1.209` → `2.1.210` (current-version references only; historical sections kept)

### Why
- Claude Code `2.1.210` (15 Jul 2026) — mostly a bug-fix release; the two documentable items are both permission-related (rule-name startup warning + Auto mode classifier default), added to chapter 5 in both languages

---

## [1.18.0] — 2026-07-14

### Compatibility
- **Claude Code:** `v2.1.209+`

### Changed
- **Version strings** bumped `2.1.208` → `2.1.209` (current-version references only; historical sections kept)

### Why
- Claude Code `2.1.209` (14 Jul 2026) — single bug-fix release (reverts an overly broad dialog guard in `claude agents` background sessions); no documentable features, so this is a version-reference sync only

---

## [1.17.0] — 2026-07-14

### Compatibility
- **Claude Code:** `v2.1.208+`

### Added
- **Screen reader mode** — flag `--ax-screen-reader` / env `CLAUDE_AX_SCREEN_READER=1` / setting `axScreenReader` for plain-text rendering (`v2.1.208`) — chapters 2, 6 + env-var table
- `vimInsertModeRemaps` setting — map two-key insert-mode sequences (e.g. `jj`) to Escape in vim mode (`v2.1.208`) — chapter 6
- `CLAUDE_CODE_PROCESS_WRAPPER` env var — corporate launcher wrapper for every Claude Code self-spawn (`v2.1.208`) — env-var table
- **Hidden catastrophic removals always prompt** — e.g. `rm -rf ~` wrapped in `$(…)`, backticks, or `<(…)` now asks for confirmation even in `--dangerously-skip-permissions` / Auto mode (`v2.1.208`) — chapter 5

### Changed
- **Version strings** bumped `2.1.207` → `2.1.208` (current-version references only; historical sections kept)

### Why
- Claude Code `2.1.208` (14 Jul 2026) — accessibility milestone (screen reader mode) plus a hardened catastrophic-removal guard; the rest of the release is bug fixes / performance work, which the manual skips per policy

---

## [1.16.0] — 2026-07-13

### Compatibility
- **Claude Code:** `v2.1.207+`

### Added
- **Auto mode on by default on Bedrock / Vertex AI / Foundry** — the `CLAUDE_CODE_ENABLE_AUTO_MODE` opt-in is no longer required; disable with the `disableAutoMode` setting (`v2.1.207`) — chapter 5 + env-var table
- `/cd` directory path suggestions (matching `/add-dir`) and a `/doctor` check that proposes trimming checked-in `CLAUDE.md` files (`v2.1.206`) — chapter 3

### Changed
- **Version strings** bumped `2.1.205` → `2.1.207` (current-version references only; historical sections kept)
- Auto mode config no longer read from repo-resident `.claude/settings.local.json` — documented pointer to `~/.claude/settings.json` (`v2.1.207`)
- `CLAUDE_CODE_ENABLE_AUTO_MODE` env-var description annotated as not required since `v2.1.207`

### Why
- Catch-up sync for the `2.1.206`–`2.1.207` delta (the scheduled autosync missed its slots while the machine slept over the weekend); mostly reliability fixes upstream, with the Auto-mode default change being the one doc-impacting item

---

## [1.15.0] — 2026-07-10

### Compatibility
- **Claude Code:** `v2.1.205+`

### Added
- **`/doctor` is now a full setup checkup** that can diagnose *and fix* issues, with `/checkup` as an alias (`v2.1.205`) — chapter 3
- **Manual-mode footer badge** — a grey ⏸ badge shows while in Manual permission mode (`v2.1.203`) — chapter 5
- **Auto mode hardening** — blocks session-transcript tampering; asks before `rm -rf` on unresolved variables (`v2.1.205`) — chapter 5
- **"Dynamic workflow size" setting** in `/config` (small/medium/large agent counts, advisory) (`v2.1.202`) — chapter 39

### Changed
- **Version strings** bumped `2.1.201` → `2.1.205` (current-version references only; historical sections kept)
- **`/review <pr>`** documented as a fast single-pass review again — `/code-review <level> <pr#>` for the multi-agent review (`v2.1.202`) — chapter 3

### Why
- Track Claude Code `v2.1.205` — a reliability-heavy stretch (`2.1.202`–`2.1.205`) with a handful of documentable features, captured as targeted edits

---

## [1.14.0] — 2026-06-28

### Compatibility
- **Claude Code:** `v2.1.201+`

### Added
- **Stacked skill invocations** — `/skill-a /skill-b do XYZ` loads all leading skills, up to 5 (`v2.1.199`) — noted in chapter 3
- **Permission mode rename** — the "default" mode is now labeled **"Manual"**; `--permission-mode manual` / `"defaultMode": "manual"` accepted alongside `default` (`v2.1.200`) — noted in chapter 5, plus the `AskUserQuestion` no-auto-continue change

### Changed
- **Version strings** bumped `2.1.198` → `2.1.201` (current-version references only; historical `New in v2.1.198` sections and the ch.40 GA note kept)
- **`CLAUDE_CODE_RETRY_WATCHDOG`** description updated — now raises default retries for transient errors to 300 and lifts the 15-cap on `CLAUDE_CODE_MAX_RETRIES` (`v2.1.199`)

### Why
- Track Claude Code `v2.1.201` — a small delta (mostly reliability fixes), captured as targeted edits without a full refresh

---

## [1.13.0] — 2026-06-28

### Compatibility
- **Claude Code:** `v2.1.198+`

### Added
- **🔎 Deep Dives — 3 new atomic notes per language (TH + EN):**
  - `39-dynamic-workflows` — Dynamic Workflows & `ultracode` in depth: triggering, script anatomy (`agent`/`parallel`/`pipeline`/`phase`/`budget`), a worked review-workflow example, `/workflows` monitoring, limits (~16 concurrent / 1000 agents per run), and cost guidance
  - `40-claude-in-chrome` — Claude in Chrome (GA in `2.1.198`): setup + `/chrome`, capabilities (navigate/read/click/forms/screenshots/console/network), real use cases, safety practices
  - `41-background-agents` — Background sessions & `claude agents` in depth: `--bg`/`/bg`/`Ctrl+B`, the agents view + `--json`, lifecycle & resilience, auto commit/push/draft-PR, `Notification` hook events, permissions & reaping
- **Mermaid diagrams** embedded in chapters 5 / 10 / 13 (both languages, atomic + single-page): permission decision flow, hooks lifecycle in a turn, agent-team fan-out
- New **🔎 Deep Dives** category in both MOC indexes and both root-README TOCs

### Changed
- Atomic-note count 38 → **41 per language** (9 categories); chapter-19 notes link to the new deep-dive

### Why
- The three fastest-moving feature areas (workflows, browser automation, background agents) deserved more than a paragraph each — and the long-planned lifecycle/flow diagrams make chapters 5/10/13 much easier to grasp

---

## [1.12.0] — 2026-06-28

### Compatibility
- **Claude Code:** `v2.1.198+`

### Added
- **New model — Claude Sonnet 5** (`claude-sonnet-5`): the **new default model in Claude Code** (introduced in `2.1.197`), with a **native 1M-token context window** and promotional pricing of $2/$10 per Mtok through Aug 31, 2026. Documented lineup is now **Fable 5 / Opus 4.8 / Sonnet 5 / Haiku 4.5**
- **Hooks** — `Notification` hook now fires for background agents (`agent_needs_input` / `agent_completed`)
- **Slash** — `/dataviz` skill (chart/dashboard design guidance + color-palette validator)
- **Settings** — organization default models (shows as "Org default" in `/model`); streaming idle watchdog on by default (`CLAUDE_ENABLE_STREAM_WATCHDOG=0` to disable)
- **Background agents** — finish code work in a worktree by committing, pushing, and opening a **draft PR** automatically
- **Claude in Chrome** — now generally available

### Changed
- **Version strings** bumped `2.1.195` → `2.1.198` (current-version references only; historical `New in v2.1.19x` sections kept)
- **`/agents` wizard removed** (Claude Code `2.1.198`) — create/manage subagents by asking Claude or editing `.claude/agents/` directly; chapter 12 and the slash-command tables updated
- **Explore agent** now inherits the main session's model (capped at Opus) instead of running on Haiku; subagents/compaction inherit extended-thinking config
- **Security** — `claude mcp list`/`get` no longer auto-spawn `.mcp.json` servers self-approved via committed settings (`⏸ Pending approval` in untrusted workspaces)

### Why
- Track the Claude Code `v2.1.198` release — headlined by **Sonnet 5 becoming the default model**, which changes the recommended-model guidance throughout the manual

---

## [1.11.0] — 2026-06-26

### Compatibility
- **Claude Code:** `v2.1.195+`

### Added
- **🔰 Absolute-Beginners pack** — 4 new atomic notes per language (TH + EN) aimed at complete non-technical newcomers:
  - `35-glossary` — plain-language glossary (45 terms) with everyday/household analogies
  - `36-zero-to-first-win` — hand-held "zero to first win" walkthrough (install → first success) with on-screen mockups and "common confusion" callouts
  - `37-beginner-faq` — beginner FAQ (14 common stumbles) with reassuring, plain answers
  - `38-cheat-sheet` — one-page pocket cheat sheet (launch commands, slash commands, shortcuts, example prompts, emergency moves)
- New **🔰 Absolute Beginners** category in both atomic-note MOC indexes (`docs/{th,en}/README.md`), plus a beginner on-ramp callout and a TOC group in both root READMEs

### Changed
- Atomic-note count bumped 34 → **38 notes per language** (now 8 categories)

### Why
- The manual was strong for developers but assumed terminal/Git familiarity; this pack lets a true beginner ("ระดับแม่บ้าน") follow along and reach a first win without prior command-line experience

---

## [1.10.0] — 2026-06-26

### Compatibility
- **Claude Code:** `v2.1.195+`

### Added
- **Env vars** — `CLAUDE_CODE_DISABLE_MOUSE_CLICKS` (disable mouse click/drag/hover in fullscreen, keep wheel scroll), `CLAUDE_CODE_DISABLE_BG_SHELL_PRESSURE_REAP` (disable idle background-shell memory-pressure reaping), `OTEL_LOG_ASSISTANT_RESPONSES` (log model response text via OpenTelemetry)
- **Setting** — `autoMode.classifyAllShell` (route all Bash/PowerShell through the Auto-mode classifier); Auto-mode denial reasons now surfaced in the transcript, denial toast, and `/permissions`
- **Hooks** — matchers now exact-match hyphenated identifiers (`code-reviewer`, `mcp__brave-search`); use `mcp__brave-search__.*` to match all tools of a hyphenated MCP server
- **Bash mode (`!`)** — live file-path autocomplete

### Changed
- **Version strings** bumped `2.1.191` → `2.1.195` (current-version references in guides, atomic notes, and READMEs; the `New in v2.1.191` feature sections are kept as historical markers)

### Why
- Sync the manual with the Claude Code `v2.1.195` release — the `2.1.192`–`2.1.195` delta was mostly bug fixes, so this captures the handful of new settings, env vars, and hook behavior

---

## [1.9.0] — 2026-06-25

### Compatibility
- **Claude Code:** `v2.1.191+`

### Added
- **New model — Claude Fable 5** (`claude-fable-5`): Anthropic's newest **Mythos-class** model and the most capable model generally available (introduced in Claude Code `2.1.170`), shipping with a **1M-token context window by default**. The documented lineup is now **Fable 5 / Opus 4.8 / Sonnet 4.6 / Haiku 4.5** (fast mode still uses Opus 4.7)
- **New subcommands** — `claude mcp login`/`logout <name>` (authenticate MCP servers from the CLI, `--no-browser` for SSH), `claude plugin init <name>` (scaffold a plugin under `.claude/skills`)
- **New flags** — `--safe-mode` (start with all customizations disabled for troubleshooting; env `CLAUDE_CODE_SAFE_MODE`), `--agent <name>` (pick the agent a dispatched/background session runs as), `--fallback-model` now applies to interactive sessions
- **New slash commands** — `/rewind` (resume from before `/clear`), `/cd <dir>` (move working dir without breaking the prompt cache), `/config key=value` (+ `/config --help`), `/plugin list`
- **New settings** — `fallbackModel` (≤3), `availableModels` + `enforceAvailableModels`, `requiredMinimumVersion`/`requiredMaximumVersion`, `respondToBashCommands`, `language`, `attribution.sessionUrl`, `disableBundledSkills`, `teammateMode: "iterm2"`, `sandbox.credentials`, `sandbox.allowAppleEvents`
- **Hooks** — `Stop`/`SubagentStop` can return `hookSpecificOutput.additionalContext`; self-hosted `post-session` lifecycle hook; comma-separated matchers (`"Bash,PowerShell"`); path-based `if` conditions (`Edit(src/**)`, `Read(.env)`)
- **Skills** — auto-load from `.claude/skills` (no marketplace); nested skills disambiguated as `<dir>:<name>`; frontmatter accepts kebab/snake/camelCase; `\$` literal-dollar escape
- **Subagents** — can spawn their own subagents, up to **5 levels deep**
- **Env vars** — `CLAUDE_CODE_SAFE_MODE`, `CLAUDE_CODE_DISABLE_BUNDLED_SKILLS`, `CLAUDE_CLIENT_PRESENCE_FILE`, `CLAUDE_CODE_ENABLE_AUTO_MODE`, `CLAUDE_CODE_RETRY_WATCHDOG`, `CLAUDE_CODE_MCP_TOOL_IDLE_TIMEOUT`

### Changed
- **Version strings** bumped `2.1.156` → `2.1.191` across the guides (EN/TH), atomic notes (`docs/{en,th}`), and READMEs
- **Model framing** — Opus 4.8 reframed from "the smartest/newest flagship" to "top Opus / strongest coding"; **Fable 5** is now the most capable model overall
- **Permissions** — new `Tool(param:value)` parameter-matching rules (e.g. `Agent(model:opus)`); `"*"` glob allowed in deny tool-name position; `SendMessage` cross-session relays no longer carry user authority
- **Auto mode** — now available on Bedrock/Vertex/Foundry (opt in with `CLAUDE_CODE_ENABLE_AUTO_MODE=1`); blocks destructive git (`reset --hard`, `clean -fd`, …) and `terraform/pulumi/cdk destroy` unless explicitly requested
- **Dynamic Workflows** — trigger keyword renamed **`workflow` → `ultracode`** (with `/effort ultracode`); agent-teams `TeamCreate`/`TeamDelete` tools removed in favor of an implicit team (`CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` + the Agent tool's `name` parameter)
- **`!` bash commands** are now auto-answered by Claude (toggle with `respondToBashCommands`)

### Why
- Keep the manual aligned with the current Claude Code release (`v2.1.191`) and the new **Fable 5** model lineup, capturing ~35 releases of new commands, flags, settings, and hook/skill/subagent capabilities since `2.1.156`

---

## [1.8.0] — 2026-05-30

### Compatibility
- **Claude Code:** `v2.1.156+`

### Changed
- **docs: refresh manual for Claude Code `v2.1.156`** — version strings bumped `2.1.114` → `2.1.156` and model lineup updated to **Opus 4.8** (`claude-opus-4-8`, newest flagship, defaults to high effort) / **Sonnet 4.6** / **Haiku 4.5**; fast mode now uses **Opus 4.7**
- **`--effort max` note corrected** — now documented as the **Opus** family behavior (e.g. Opus 4.8 defaults to high effort on demanding tasks); models without an effort parameter fall back to their default

### Added
- **New subcommands** — `claude ultrareview [target]` (non-interactive CI review, `--json`, exit 0/1), `claude project purge [path]` (`--dry-run`, `-y`, `-i`, `--all`), `claude plugin prune` (`uninstall --prune` cascades)
- **New flags** — `--bg` / `--bg --exec "<cmd>"` (background sessions/exec), `--plugin-url <url>` (+ `--plugin-dir` accepts `.zip`), `--from-pr` now accepts GitHub Enterprise / GitLab MR / Bitbucket
- **New sections** — Dynamic Workflows (orchestrate tens–hundreds of agents from a script), Background Sessions & Agent View, Auto mode `hard_deny` rule type

### Why
- Keep the manual aligned with the current Claude Code release (`v2.1.156`) and the Opus 4.8 model lineup

---

## [1.7.0] — 2026-04-26

### Compatibility
- **Claude Code:** `v2.1.114`

### Added
- **`ProjectEx2/` — Advanced Claude Code showcase project** (companion to ProjectEx)
  - **`taskflow/`** — runnable Task Management app (CLI + HTTP API), zero deps, 25 tests
    - `src/core/` (pure logic: store/task/validate), `src/cli/` (commands/format), `src/server/` (node:http routes)
    - `tests/` (5 test files) + `scripts/` (lint, headless-review, scheduled-summary, setup-cron)
  - **CLAUDE.md hierarchy** — root + nested `src/CLAUDE.md` (subtree rules for import boundaries)
  - **`.claude/settings.json`** — permissions (allow/deny/ask) + defaultMode + env + 7 hook types + statusLine + outputStyle + model
  - **Hooks (7, full lifecycle)** — `SessionStart`, `UserPromptSubmit`, `PreToolUse` (Edit|Write & Bash), `PostToolUse`, `Notification`, `Stop`, `SubagentStop` + statusline script
  - **Slash commands × 6** — `/test`, `/lint`, `/review`, `/security-scan`, `/release`, `/docs`
  - **Subagents × 4** — `reviewer`, `tester`, `security`, `docs-writer` (each with focused tool list + system prompt)
  - **Skill** — `commit-formatter` (Conventional Commits playbook)
  - **Output Style** — `senior-engineer` (concise, evidence-first voice)
  - **MCP config** — `.claude/mcp.json` with 4 example servers (filesystem, github, sqlite-readonly, fetch)
  - **Plugin example** — standalone `plugin-example/` (`taskflow-tools`) with `plugin.json`, slash command, subagent
  - **13 Walkthroughs** — atomic notes (Obsidian-friendly): getting-started → CLAUDE.md hierarchy → permissions → hooks lifecycle → skills vs subagents → MCP → plugins → headless mode → scheduled tasks → output styles & status line → agent teams → real-world end-to-end flow → **scaling beyond single-process**
  - **`FEATURE-MATRIX.md`** — explicit map of each Claude Code feature → file in the project
  - **`README.md` / `README.EN.md`** — TH + EN landing pages
- Both root `README.md` and `README.EN.md` now have a **🚀 Advanced Showcase (ProjectEx2)** section after ProjectEx

### Polished (post-review)
- **Concurrency model documented** in `ProjectEx2/taskflow/CLAUDE.md` — explicit "single-process only" constraint with safe/unsafe matrix; pointer to migration walkthrough; aligns with `security` subagent so the JSON-store race is treated as a design choice, not a bug
- **Plugin install scripts** in `ProjectEx2/plugin-example/` — `setup.sh` (Bash) + `setup.ps1` (PowerShell), supporting symlink, copy fallback, custom target, and uninstall; replaces the manual `ln -s` instructions
- **Walkthrough 13 — Scaling Beyond Single-Process** — when the JSON store breaks (with reproducer), 3-step migration ladder (file lock + atomic rename → SQLite + WAL → Postgres), per-step Plan Mode prompts, anti-patterns, concurrent test scaffolding

### Why
- ProjectEx (v1.6.0) is a great starter, but readers asked for a more substantial example showing how every Claude Code feature actually composes — multi-file architecture, multiple hook types, agent teams, MCP, plugins, headless CI, scheduled tasks
- ProjectEx2 fills that gap with one runnable, opinionated reference project
- Post-review polish addresses three gaps a code review caught: implicit concurrency assumption, missing install path for the plugin, and no migration story when the JSON store outgrows its design

---

## [1.6.0] — 2026-04-26

### Compatibility
- **Claude Code:** `v2.1.114`

### Added
- **`ProjectEx/` — Hands-on example project** demonstrating Claude Code end-to-end (from first `claude` to `git commit`)
  - **`todo-app/`** — runnable Todo CLI with zero dependencies
    - `index.js` (CLI dispatcher: add/list/done/rm/help)
    - `lib/todo.js` (pure logic, easy to test)
    - `tests/todo.test.js` (5 tests using built-in `node:test`)
    - `package.json` with `npm test` script
  - **`claude-config/`** — copy-paste-ready Claude Code configuration pack
    - `CLAUDE.md` — project instructions (stack, conventions, workflow, don't-do list)
    - `.claude/settings.json` — permissions (allow Bash/git/Edit, deny `rm -rf` and force push) + **PostToolUse hook** that auto-runs `npm test` after edits
    - `.claude/commands/test-all.md` — slash command `/test-all`
    - `.claude/agents/reviewer.md` — subagent code reviewer (`model: sonnet`, tools: Read/Grep/git diff)
  - **Walkthrough decks** — 12-slide presentations in both languages (`ProjectEx-Walkthrough-TH.pptx` 256 KB · `EN.pptx` 258 KB) covering Cover → Stack → Start session → CLAUDE.md → Plan Mode → Implement → Test → Subagent review → Commit → Hooks/Skills → Lessons → Links
  - **`screenshots/`** — 7 mockup images (rendered with Python/PIL) used in the slides
  - **`_build/`** — Python scripts to regenerate screenshots and rebuild both decks (`make_screenshots.py`, `make_pptx.py`)
  - **`ProjectEx/README.md`** — full instructions for running the example, copying the config pack into a project, and trying it with `claude`
- Both root `README.md` and `README.EN.md` now feature a **🎯 Example Project (ProjectEx)** section between the Quick Start and Table of Contents, with a 5-row capability table and a 30-second try-it-now snippet

### Why
- Documentation alone wasn't enough — readers asked for a concrete, runnable starting point that shows how Claude Code, `CLAUDE.md`, hooks, slash commands, and subagents all fit together in one project
- ProjectEx is the missing piece that takes someone from "I read the manual" to "I've used Claude Code on something real"

---

## [1.5.0] — 2026-04-26

### Compatibility
- **Claude Code:** `v2.1.114`

### Added
- **Chapter 02 (CLI Commands and Flags) — Beginner-friendly deep-dive rewrite** (TH + EN)
  - **Per-flag detailed explanations** — every flag now has a "What it does / When to use / Example" structure, replacing the previous one-line table descriptions that beginners found too terse
  - **Real Examples section** — 7 hands-on examples with mock output (quick Q&A, git log analysis, Plan Mode, CI/CD code review, batch processing, parallel worktrees, subagent + plan mode combo)
  - **Combo Patterns section** — 7 production-grade multi-flag recipes with rationale (CI/CD review, long-running refactor, quick Q&A alias, multi-project analysis, structured pipeline, safe sandbox exploration, headless cron job)
  - **Common Pitfalls section** — 10 traps beginners commonly fall into (`-p` vs `--bare` confusion, dangerous use of `--dangerously-skip-permissions`, missing prompt quotes, binary pipe gotchas, `-c` directory binding, model overuse, max-budget cache caveat, allowedTools Bash patterns, `claude update` in CI/CD, `--bare` ≠ no-network)
  - **Beginner Cheat Sheet** — 3+3+3 quick-start commands at the bottom
  - **Car-and-buttons analogy** in the intro to make CLI flags approachable
  - **Model analogies** — Opus = professor / Sonnet = researcher / Haiku = quick-witted student

### Changed
- `docs/th/02-cli-commands.md`: 124 → 700+ lines
- `docs/en/02-cli-commands.md`: 124 → 700+ lines
- `Claude-Code-Guide-TH.md`: chapter 2 expanded with new sections (Real Examples, Combo Patterns, Pitfalls, Cheat Sheet)
- `Claude-Code-Guide-EN.md`: chapter 2 expanded with the same new sections
- All four files synchronized 1:1

### Why
- User feedback: original tables were too terse for newcomers — flags didn't show usage context, common combos, or the gotchas seasoned users learn the hard way
- This sets the template for expanding the rest of the chapters in future minor releases

---

## [1.4.1] — 2026-04-26

### Compatibility
- **Claude Code:** `v2.1.114`

### Fixed
- **Sync monolithic guides with atomic notes** — chapters 27-34 (Tutorial Path, Cookbook, Cost, Security, Use Cases, Comparison) were added to `docs/{th,en}/` in v1.4.0 but not appended to the single-file guides. Now mirrored:
  - `Claude-Code-Guide-TH.md`: 3,317 → 5,619 lines (TOC + 8 chapters added)
  - `Claude-Code-Guide-EN.md`: 3,321 → 5,623 lines (TOC + 8 chapters added)
- Both monolithic guides now contain all **34 chapters** matching the atomic-note collection 1:1.
- Wikilinks stripped to plain text (monolithic version doesn't use Obsidian linking).
- Heading levels demoted by one to nest correctly under each chapter.

---

## [1.4.0] — 2026-04-26

### Compatibility
- **Claude Code:** `v2.1.114`

### Added
- **Tutorial Path** — 3-day onboarding for absolute beginners (TH + EN)
  - `27-tutorial-day1-hello-world.md` — install → first chat → create files (30 min)
  - `28-tutorial-day2-first-project.md` — build a real Todo app + git/GitHub setup (1 hr)
  - `29-tutorial-day3-power-user.md` — slash commands, subagents, plan mode, headless, hooks
- **Cookbook** — `30-cookbook-recipes.md` with 40+ ready-to-use prompts across 14 categories (TH + EN)
  - Code reading, bug fixing, refactoring, testing, code review, docs, migration, performance, git, devops, security, productivity, learning, emergency
  - Plus a "prompt template" + power keywords cheat-sheet
- **Production-Ready Section** (TH + EN)
  - `31-cost-management.md` — token economy, model selection (Haiku/Sonnet/Opus), `/clear` discipline, prompt caching, cost workflow, before/after savings examples (9-14× reduction)
  - `32-security-best-practices.md` — secret management, permissions hardening, prompt injection defense, sensitive data handling, MCP/skill safety, incident response playbook, production checklist
- **Use Cases & Comparisons** (TH + EN)
  - `33-use-cases-analogies.md` — explains Claude Code with everyday analogies (private chef, contractor, senior coworker), 15 detailed real-world use cases, "ChatGPT vs Claude Code" head-to-head examples, "when NOT to use" guidance
  - `34-comparison-tools.md` — side-by-side comparisons with Cursor, GitHub Copilot, Aider, Codex CLI; pricing, combos developers actually use, 30-second cheat sheet
- 8 new atomic notes per language → **52 atomic notes total** (16 new files)
- TH and EN MOC (`docs/{th,en}/README.md`) reorganized into **7 categories** (added: Tutorial / Cookbook & Use Cases / Production Ready)
- Root `README.md` and `README.EN.md` updated with bonus topics tables

### Changed
- README documentation modes table updated: 26 → 34 atomic notes per language
- About section updated: 3,300+ lines → 5,000+ lines, mentions bonus topics

---

## [1.3.2] — 2026-04-26

### Compatibility
- **Claude Code:** `v2.1.114`

### Added
- `README.EN.md` — full English version of the landing-page README (mirrors structure of TH `README.md`)
- Cross-language switcher: both `README.md` and `README.EN.md` link to each other at the top

### Changed
- `README.md` language badges now link to the language-specific README (not the long guide), so the "Thai/English" badge acts as a language toggle

---

## [1.3.1] — 2026-04-26

### Compatibility
- **Claude Code:** `v2.1.114`

### Added
- `.obsidian/` shared vault config — clone แล้วเปิดเป็น Obsidian vault ได้ทันที โดยไม่ต้อง setup ใหม่
  - `app.json`, `appearance.json` — base settings
  - `core-plugins.json` — เปิด Graph, Backlinks, Outline, Tag pane, Properties, Bookmarks ที่จำเป็น
  - `graph.json` — graph view ปรับแต่งไว้สำหรับโครงสร้างคู่มือ (linkDistance/repelStrength/scale)
- README section "🪨 เปิดเป็น Obsidian Vault ทันที" พร้อมขั้นตอน clone → open vault

### Changed
- `.gitignore` exclude เฉพาะ `workspace.json` / `workspace-mobile.json` / `cache` (state ส่วนตัวของผู้ใช้แต่ละคน) — ส่วน config ที่ใช้ร่วมกันได้ commit ขึ้น repo แล้ว

---

## [1.3.0] — 2026-04-26

### Added
- `docs/th/` and `docs/en/` directories with 26 atomic notes per language (52 files total)
- YAML frontmatter (title, tags, aliases, related, lang) on every atomic note for Obsidian compatibility
- Wikilink-based navigation (prev/next/index/cross-language) at the bottom of every note
- MOC (Map of Content) index at `docs/th/README.md` and `docs/en/README.md`, grouped into 5 categories
- "📚 Documentation Modes" section in root README explaining single-page vs atomic reading modes
- `Obsidian: Ready` badge in root README

### Compatibility
- Claude Code: `v2.1.114`

### Notes
- The original `Claude-Code-Guide-TH.md` and `Claude-Code-Guide-EN.md` remain at the repo root for single-page reading.
- Atomic notes mirror the same 26-section structure 1:1 — no content was rewritten, only restructured.

---

## [1.2.0] — 2026-04-26

### Compatibility
- **Claude Code:** `v2.1.114`

### Added
- `Claude-Code-Guide-EN.md` — **English translation** ของคู่มือเต็ม (1:1 จากฉบับ TH)
- README: badge และ link สำหรับ EN guide
- README: ระบุ Claude Code version (`2.1.114`) ที่เนื้อหาคู่มืออ้างอิง
- README: link ไป `CHANGELOG.md` ใต้หมวด "ลิงก์ที่เกี่ยวข้อง"

### Changed
- README หัวข้อ "เกี่ยวกับ" — อัปเดตเป็น "คู่มือภาษาไทยและอังกฤษ"

---

## [1.1.0] — 2026-04-26

### Compatibility
- **Claude Code:** `v2.1.114`

### Added
- `README.md` — landing page ของ repo พร้อม:
  - Quick Start สำหรับติดตั้ง
  - สารบัญแบ่ง 5 หมวด (พื้นฐาน / ตั้งค่า / ขั้นสูง / ใช้งานจริง / Reference)
  - Badge และลิงก์ deep-link ไปแต่ละ section ของ guide เต็ม
- `CHANGELOG.md` — ไฟล์นี้ สำหรับ track version

---

## [1.0.0] — 2026-04-26

### Compatibility
- **Claude Code:** `v2.1.114`

### Added
- `Claude-Code-Guide-TH.md` — คู่มือภาษาไทยฉบับเต็ม **3,317 บรรทัด** ครอบคลุม **26 หัวข้อใหญ่**:
  1. แนะนำ Claude Code
  2. การติดตั้งและตั้งค่าเริ่มต้น
  3. คำสั่ง CLI พื้นฐาน
  4. Slash Commands
  5. การทำงานกับไฟล์และโปรเจกต์
  6. Configuration & Settings
  7. Permissions System
  8. Hooks
  9. Skills
  10. MCP (Model Context Protocol)
  11. Subagents
  12. Agent Teams
  13. Custom Slash Commands
  14. Memory และ CLAUDE.md
  15. Plan Mode
  16. Background Tasks
  17. Git Integration
  18. GitHub Actions
  19. IDE Integration
  20. Headless Mode
  21. Cost & Usage Monitoring
  22. Best Practices
  23. Troubleshooting
  24. Tips & Tricks
  25. การประยุกต์ใช้งานจริง (Use Cases)
  26. Reference & Resources

### Notes
- เริ่มต้น repo ด้วย initial commit `dfdccf9`
- รองรับ Claude Code เวอร์ชันล่าสุด (Opus 4.7 / Sonnet 4.6 / Haiku 4.5)

---

## รูปแบบ Entry

แต่ละ version ใช้หัวข้อย่อยเหล่านี้ตามที่จำเป็น:

- **Added** — สิ่งที่เพิ่มใหม่
- **Changed** — สิ่งที่เปลี่ยนพฤติกรรม
- **Deprecated** — สิ่งที่จะถูกลบใน version ถัดไป
- **Removed** — สิ่งที่ถูกลบออก
- **Fixed** — แก้ bug / typo / link เสีย
- **Security** — ปิดช่องโหว่ (ถ้ามี)

---

[Unreleased]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.33.0...HEAD
[1.135.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.134.0...v1.135.0
[1.134.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.133.0...v1.134.0
[1.133.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.132.0...v1.133.0
[1.132.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.131.0...v1.132.0
[1.131.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.130.0...v1.131.0
[1.130.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.129.0...v1.130.0
[1.129.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.128.0...v1.129.0
[1.128.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.127.0...v1.128.0
[1.127.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.126.0...v1.127.0
[1.126.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.125.0...v1.126.0
[1.125.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.124.0...v1.125.0
[1.124.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.123.0...v1.124.0
[1.123.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.122.0...v1.123.0
[1.122.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.121.0...v1.122.0
[1.121.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.120.0...v1.121.0
[1.120.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.119.0...v1.120.0
[1.119.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.118.0...v1.119.0
[1.118.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.117.0...v1.118.0
[1.117.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.116.0...v1.117.0
[1.116.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.115.0...v1.116.0
[1.115.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.114.0...v1.115.0
[1.114.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.113.0...v1.114.0
[1.113.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.112.0...v1.113.0
[1.112.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.111.0...v1.112.0
[1.111.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.110.0...v1.111.0
[1.110.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.109.0...v1.110.0
[1.109.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.108.0...v1.109.0
[1.108.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.107.0...v1.108.0
[1.107.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.106.0...v1.107.0
[1.106.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.105.0...v1.106.0
[1.105.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.104.0...v1.105.0
[1.104.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.103.0...v1.104.0
[1.103.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.102.0...v1.103.0
[1.102.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.101.0...v1.102.0
[1.101.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.100.0...v1.101.0
[1.100.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.99.0...v1.100.0
[1.99.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.98.0...v1.99.0
[1.98.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.97.0...v1.98.0
[1.97.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.96.0...v1.97.0
[1.96.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.95.0...v1.96.0
[1.95.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.94.0...v1.95.0
[1.94.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.93.0...v1.94.0
[1.93.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.92.0...v1.93.0
[1.92.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.91.0...v1.92.0
[1.91.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.90.0...v1.91.0
[1.90.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.89.0...v1.90.0
[1.89.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.88.0...v1.89.0
[1.88.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.87.0...v1.88.0
[1.87.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.86.0...v1.87.0
[1.86.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.85.0...v1.86.0
[1.85.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.84.0...v1.85.0
[1.84.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.83.0...v1.84.0
[1.83.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.82.0...v1.83.0
[1.82.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.81.0...v1.82.0
[1.81.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.80.0...v1.81.0
[1.80.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.79.0...v1.80.0
[1.79.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.78.0...v1.79.0
[1.78.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.77.0...v1.78.0
[1.77.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.76.0...v1.77.0
[1.76.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.75.0...v1.76.0
[1.75.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.74.0...v1.75.0
[1.74.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.73.0...v1.74.0
[1.73.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.72.0...v1.73.0
[1.72.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.71.0...v1.72.0
[1.71.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.70.0...v1.71.0
[1.70.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.69.0...v1.70.0
[1.69.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.68.0...v1.69.0
[1.68.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.67.0...v1.68.0
[1.67.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.66.0...v1.67.0
[1.66.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.65.0...v1.66.0
[1.65.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.64.0...v1.65.0
[1.64.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.63.0...v1.64.0
[1.63.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.62.0...v1.63.0
[1.62.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.61.0...v1.62.0
[1.61.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.60.0...v1.61.0
[1.60.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.59.0...v1.60.0
[1.59.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.58.0...v1.59.0
[1.58.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.57.0...v1.58.0
[1.57.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.56.0...v1.57.0
[1.56.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.55.0...v1.56.0
[1.55.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.54.0...v1.55.0
[1.54.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.53.0...v1.54.0
[1.53.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.52.0...v1.53.0
[1.52.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.51.0...v1.52.0
[1.51.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.50.0...v1.51.0
[1.50.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.49.0...v1.50.0
[1.49.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.48.0...v1.49.0
[1.48.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.47.0...v1.48.0
[1.47.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.46.0...v1.47.0
[1.46.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.45.0...v1.46.0
[1.45.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.44.0...v1.45.0
[1.44.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.43.0...v1.44.0
[1.43.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.42.0...v1.43.0
[1.42.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.41.0...v1.42.0
[1.41.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.40.0...v1.41.0
[1.40.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.39.0...v1.40.0
[1.39.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.38.0...v1.39.0
[1.38.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.37.0...v1.38.0
[1.37.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.36.0...v1.37.0
[1.36.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.35.0...v1.36.0
[1.35.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.34.0...v1.35.0
[1.34.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.33.0...v1.34.0
[1.33.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.32.0...v1.33.0
[1.32.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.31.0...v1.32.0
[1.31.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.30.0...v1.31.0
[1.30.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.29.0...v1.30.0
[1.29.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.28.0...v1.29.0
[1.28.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.27.0...v1.28.0
[1.27.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.26.0...v1.27.0
[1.26.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.25.0...v1.26.0
[1.25.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.24.0...v1.25.0
[1.24.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.23.0...v1.24.0
[1.23.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.22.0...v1.23.0
[1.22.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.21.0...v1.22.0
[1.21.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.20.0...v1.21.0
[1.20.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.19.0...v1.20.0
[1.19.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.18.0...v1.19.0
[1.18.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.17.0...v1.18.0
[1.17.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.16.0...v1.17.0
[1.16.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.15.0...v1.16.0
[1.15.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.14.0...v1.15.0
[1.14.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.13.0...v1.14.0
[1.13.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.12.0...v1.13.0
[1.12.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.11.0...v1.12.0
[1.11.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.10.0...v1.11.0
[1.10.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.9.0...v1.10.0
[1.9.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.8.0...v1.9.0
[1.8.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.7.0...v1.8.0
[1.7.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.6.0...v1.7.0
[1.6.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.5.0...v1.6.0
[1.5.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.4.1...v1.5.0
[1.4.1]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.4.0...v1.4.1
[1.4.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.3.2...v1.4.0
[1.3.2]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.3.1...v1.3.2
[1.3.1]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.3.0...v1.3.1
[1.3.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/your-org/CLAUDE-CODE-MANUAL/releases/tag/v1.0.0
