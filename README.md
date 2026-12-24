<div align="center">

# 📘 CLAUDE-CODE-MANUAL

### คู่มือ **Claude Code** ฉบับภาษาไทยที่ละเอียดที่สุด

ตั้งแต่ `claude` ครั้งแรก → จนสร้าง **Agent Teams** ของตัวเอง<br/>
ครอบคลุม **Hooks · Skills · MCP · Subagents · Plugins · Headless** และ workflow ใช้งานจริง

<br/>

[![Made with Claude Code](https://img.shields.io/badge/Made_with-Claude_Code-7B61FF?style=for-the-badge)](https://docs.claude.com/claude-code)

[![Claude Code](https://img.shields.io/badge/Claude_Code-v2.1.358-7B61FF?style=flat-square)](https://docs.claude.com/claude-code)
[![Manual](https://img.shields.io/badge/Manual-v1.135.0-22C55E?style=flat-square)](./CHANGELOG.md)
[![Docs](https://img.shields.io/badge/docs-TH_%2B_EN-3B82F6?style=flat-square)](./README.EN.md)
[![Obsidian Ready](https://img.shields.io/badge/Obsidian-Ready-7C3AED?style=flat-square&logo=obsidian&logoColor=white)](./docs/th/README.md)
[![Last commit](https://img.shields.io/github/last-commit/iDevGIS/CLAUDE-CODE-MANUAL?style=flat-square&color=orange)](https://github.com/iDevGIS/CLAUDE-CODE-MANUAL/commits)
[![Stars](https://img.shields.io/github/stars/iDevGIS/CLAUDE-CODE-MANUAL?style=flat-square)](https://github.com/iDevGIS/CLAUDE-CODE-MANUAL/stargazers)

<br/>

**📖 [อ่านคู่มือเต็ม](./Claude-Code-Guide-TH.md)** &nbsp;·&nbsp; **🧠 [เปิดใน Obsidian](./docs/th/README.md)** &nbsp;·&nbsp; **🎯 [ตัวอย่างโปรเจกต์](./ProjectEx/README.md)** &nbsp;·&nbsp; **🇬🇧 [English](./README.EN.md)**

</div>

---

## 🔰 เพิ่งเริ่มต้นใช้ Claude Code?

ไม่เคยใช้ command line เลยก็ทำตามได้ 👇
**[🙌 จับมือทำจากศูนย์](./docs/th/36-zero-to-first-win.md)** · **[📖 อภิธานศัพท์ฉบับบ้าน ๆ](./docs/th/35-glossary.md)** · **[❓ FAQ มือใหม่](./docs/th/37-beginner-faq.md)** · **[🪪 การ์ดสรุปพกพา](./docs/th/38-cheat-sheet.md)**

---

## 🆕 มีอะไรใหม่ — sync ตาม Claude Code `v2.1.358`

> คู่มืออัปเดตตรงเวอร์ชันล่าสุด ครอบคลุมของใหม่เหล่านี้แล้ว 👇

| 🔥 ของใหม่ | รายละเอียด |
|---|---|
| 🚀 **โมเดล Opus 5.6** | `claude-opus-5-6` — **default Opus ตัวใหม่**บนแผนและ provider ส่วนใหญ่ (v2.1.354), context 1M, ราคา $4/$20 ต่อ Mtok, effort เริ่มที่ medium (ก่อนหน้านี้คือ `claude-opus-5-5` ตั้งแต่ v2.1.280 — บน Enterprise ยังเป็น default อยู่ตอนนี้) |
| ✨ **โมเดล Sonnet 5.6** | `claude-sonnet-5-6` — **default Sonnet ตัวใหม่**บนแผนและ provider ส่วนใหญ่ (v2.1.354), context 1M, $2/$10 ต่อ Mtok, effort เริ่มที่ medium (ก่อนหน้านี้คือ `claude-sonnet-5-5` ตั้งแต่ v2.1.284) |
| 🧠 **โมเดล Fable 5** | `claude-fable-5` — Mythos-class, context **1M** เป็นค่าเริ่มต้น — Fable ตัวแรกของตระกูล (ดู Fable 5.1 ด้านล่าง) |
| ⚡ **Dynamic Workflows** | orchestrate agent หลักสิบ–หลักร้อยตัวจากสคริปต์ ด้วย keyword **`ultracode`** |
| ⌨️ **คำสั่งใหม่** | `/rewind` · `/cd` · `claude mcp login` · `claude plugin init` |
| 🚩 **Flags ใหม่** | `--safe-mode` · `--agent` · `--bg` (background sessions) |
| 🛡️ **Auto mode** | ใช้บน Bedrock/Vertex/Foundry + บล็อก `git reset --hard` / `terraform destroy` อัตโนมัติ |
| ⚙️ **Settings & Hooks** | `autoMode.classifyAllShell` · hook คืน `additionalContext` · skills auto-load จาก `.claude/skills` |
| 🔐 **Sandbox credential mask** | `sandbox.credentials` โหมด `mode: "mask"` (v2.1.221) — คำสั่งใน sandbox อ่านไฟล์ sentinel ค่าจริงถูกสลับกลับตอน egress |
| 🖥️ **Focus view (VS Code)** | ซ่อนรายละเอียด tool ไว้หลังสรุปต่อ turn — `Ctrl+Alt+F` (v2.1.221) |
| 🌿 **Background & `/fork`** | background session commit/push แล้วเปิด draft PR เฉพาะเมื่อจำเป็น · `/fork` ได้ worktree ของตัวเอง · `/status` บอก `attached`/`unattended` (v2.1.221) |
| 🔒 **Remote Control auto-start** | เปิดได้เฉพาะ user scope ผ่าน `/config` — settings ระดับ repo ปิดได้อย่างเดียว เปิดไม่ได้แล้ว (v2.1.222) |
| 🛡️ **Auto mode ตรวจ `SendMessage`** | ข้อความที่ส่งหา agent session อื่นต้องผ่าน permission classifier ก่อน (v2.1.222) |
| 🗑️ **ถอด ultraplan** | ฟีเจอร์ ultraplan (`/ultraplan`, "Refine with Ultraplan") ถูกถอดออกแล้ว (v2.1.222) |
| 🔎 **`/review` = `/code-review`** | รวมเหลือคำสั่งเดียว รีวิว diff หรือ PR (`/code-review <level> <pr#>`) · จำ effort level ล่าสุดให้ (v2.1.223) |
| 🧮 **คุม context window** | `CLAUDE_CODE_DISABLE_1M_CONTEXT` กดโมเดล 1M ทุกตัวเหลือ 200K · auto-compact คุม model ID ที่ไม่รู้จักด้วย (v2.1.223) |
| 🏬 **wildcard marketplace** | `strictKnownMarketplaces` / `blockedMarketplaces` รับ `"owner/*"` คุมทั้ง org ได้ในบรรทัดเดียว (v2.1.223) |
| 🖥️ **Self-hosted environment** | `claude self-hosted-runner` เปลี่ยนเครื่อง/container ของเราเองให้เป็นที่รัน session ฝั่งเว็บ/มือถือ/เดสก์ท็อป — แพลน Team & Enterprise (v2.1.224) |
| 💬 **`SendMessage` ข้าม session** | session คุยกันเองข้ามเครื่องได้ · `ListAgents` หา session ที่ติดต่อได้ · ถอดเพดาน subagent 200 ตัว (macOS/Linux, v2.1.224) |
| 📦 **plugin source แบบ `archive`** | ติดตั้ง plugin จาก zip ผ่าน HTTPS — ไม่ต้องใช้ git หรือ npm — pin ด้วย SHA-256 ได้ (v2.1.224) |
| 💬 **`SendMessage` ทักก่อนได้** | เริ่มคุยกับ session Remote Control บนเครื่องอื่นด้วยชื่อได้เลย · `ListAgents` แสดงเป็น `name [ref]` (v2.1.225) |
| 🔐 **`claude agents` ถาม trust** | เปิดในไดเรกทอรีที่ยังไม่ trust จะขึ้น prompt ยืนยันเหมือน `claude` (v2.1.225) |
| 🔏 **skill จาก claude.ai ถูกจำกัดสิทธิ์** | บัง command ในเครื่อง/MCP prompt ไม่ได้ · ไม่รัน `!` และไม่ expand `@` บนเครื่องเรา (v2.1.228) |
| ✍️ **`Write` ไม่บังคับอ่านก่อน** | โมเดลรุ่นใหม่เขียนทับไฟล์ที่ยังไม่ได้อ่านได้ ตามกติกาเดียวกับ `Edit` (v2.1.228) |
| 🔌 **marketplace แบบ `command`** | ให้คำสั่งในเครื่อง (เช่น IDE) พิมพ์ path ของ plugin ออกมา · resolve ใหม่ทุก session ไม่ต้อง restart · `mode: "link"` ใช้ที่เดิมเลย (v2.1.229) |
| ↩️ **`claude remote-control --continue`** | ต่อ session Remote Control ล่าสุดได้ทันที (v2.1.229) |
| 🛑 **`/commit-push-pr` ไม่ auto-approve flag อันตราย** | `--force` · `--amend` · `--no-verify` ฯลฯ ต้องกดอนุมัติเอง (v2.1.229) |
| 🍴 **fork subagent เป็นค่าเริ่มต้น** | `subagent_type: "fork"` สืบทอดบทสนทนาเต็ม + prompt cache · agent ที่ไม่ใช่ teammate รันเป็น background โดย default (v2.1.232) |
| 💬 **พิมพ์ `@` ทัก session อื่น** | mention session อื่นด้วยชื่อในช่อง prompt แล้ว Claude ใช้ `SendMessage` ทักให้ · ชื่อ session บนเครื่องเดียวกันไม่ซ้ำกันแล้ว (v2.1.232) |
| 🦊 **รองรับ GitLab** | marketplace โคลนจาก URL `gitlab.com` ตรง ๆ ได้ (รวม subgroup ซ้อน) · redact token ตระกูล GitLab · `glab` ได้การป้องกันระดับเดียวกับ `gh` (v2.1.232) |
| 🔀 **GitLab merge request** | ใส่ URL ของ MR ให้ `--worktree` ได้แล้ว · หน้า `claude agents` แสดง MR เป็น `!N` (v2.1.233) |
| 🗂️ **โมเดลใหม่ไม่มี todo/task tools** | `TaskCreate`/`TaskGet`/`TaskUpdate`/`TaskList` + `TodoWrite` ถูกถอดจาก Opus 4.8 · Sonnet 5 · Fable 5 · Mythos 5 และรุ่นใหม่กว่า — ตั้ง `CLAUDE_CODE_ENABLE_TODO_TOOLS=1` เพื่อเอากลับ (v2.1.233) |
| 🧪 **env var ใหม่** | `CLAUDE_CODE_TOOL_MEMORY_LIMIT` จำกัด memory ของคำสั่ง Bash ด้วย cgroup บน Linux · `CLAUDE_CODE_WEBFETCH_CACHE_TTL_MS` ปรับ TTL ของ WebFetch URL cache (v2.1.233) |
| ⌨️ **เปิด dialog กลาง turn ได้** | `/permissions` และ `/add-dir` ใช้ระหว่าง Claude ทำงานได้แล้ว · กฎ permission ที่แก้มีผลกับ turn ที่รันอยู่เลย (v2.1.234) |
| ⏳ **ทำต่อเองเมื่อ limit รีเซ็ต** | Claude Code เดินงาน session ต่อให้อัตโนมัติเมื่อ usage limit ของ claude.ai รีเซ็ต — ปิดได้ใน `/config` (v2.1.234) |
| 🧪 **env var ใหม่อีก 2 ตัว** | `CLAUDE_CODE_PROJECT_DIR_NAME` ตั้งชื่อสั้น ๆ ให้โฟลเดอร์ transcript ต่อโปรเจกต์ · `CLAUDE_CODE_GOAL_CHECKIN_MINUTES` คุมว่า `/goal` ปล่อยงาน background รอได้นานแค่ไหน (v2.1.234) |
| 🔤 **setting `spellcheck`** | ขีดเส้นใต้คำสะกดผิดในช่องพิมพ์ prompt ระหว่างพิมพ์ โดยใช้ `aspell` / `hunspell` / `ispell` ที่ติดตั้งไว้ในเครื่อง (v2.1.235) |
| 🔐 **dialog permission ตรงกับสิทธิ์จริง** | ข้อความและตัวเลือก "don't ask again" บอกตรงกับสิ่งที่การอนุมัติครอบคลุม · แสดงเนื้อหาไม่ครบก็ไม่ยื่น "don't ask again" ให้ (v2.1.235) |
| 🧪 **env var `ANTHROPIC_DEFAULT_MODEL`** | ตั้งโมเดลตั้งต้นของ session ใหม่ — ต่างจาก `ANTHROPIC_MODEL` ตรงที่เลือกด้วย `/model` ทับได้ และค่าที่เลือกอยู่ข้าม restart (v2.1.236) |
| 🔔 **`notify_when_idle` ใน `SendMessage`** | สั่งให้ session อื่นบนเครื่องเดียวกันส่งแจ้งเตือนกลับมา 1 ครั้งตอนมัน idle ครั้งถัดไป — opt-in ยิงครั้งเดียวจบ ไม่ต้อง poll (macOS/Linux, v2.1.236) |
| 🔐 **กฎ deny แบบ wildcard ชนะในเขตที่อ่านได้** | `**/.env` มีลำดับเหนือกว่าในเขตที่ sandbox อ่านได้ (macOS) · ครอบถึงไฟล์ในไดเรกทอรีที่ match · เปลี่ยนชื่อไฟล์หนีไม่ได้ (v2.1.236) |
| 🛡️ **auto mode ตรวจ `Monitor` เหมือน Bash** | กฎ allow ของ `Monitor` ถูกพักไว้ระหว่าง auto mode · classifier บน Bedrock/Vertex/Foundry ใช้ค่าเริ่มต้นชุดเดียวกับ Claude API แล้ว (v2.1.236) |
| ✂️ **output style "Concise"** | output style สำเร็จรูปที่ตอบด้วยผลลัพธ์ก่อน ตัดคำเกริ่นและการบรรยายระหว่างทาง แต่ทำงานละเอียดเท่าเดิม — เลือกที่ **Output style** ใน `/config` (v2.1.237) |
| ⌨️ **setting `keybindingFlavor`** | ตั้งเป็น `"readline"` ให้ `Ctrl+W` ลบย้อนถึงช่องว่างก่อนหน้าแบบ Bash — ค่าเริ่มต้น `"classic"` เหมือนเดิม · `Ctrl+L`/`Cmd+K` ใน fullscreen แค่วาดจอใหม่ ทางลัด `/clear` กดสองครั้งถูกถอด (v2.1.238) |
| 🔑 **`headersHelper` ของ marketplace** | รันคำสั่งออก HTTP header (เช่น token อายุสั้น) ให้ตอนดึง catalog และ archive origin เดียวกัน · ของ catalog entry รันเฉพาะตอน install/update และโชว์คำสั่งก่อน — `claude plugin install/update` ถาม `[y/N]` (หรือใส่ `-y`) (v2.1.238) |
| 🖥️ **flag ใหม่ของ self-hosted runner** | `--defer-shutdown-max-min` ให้เสิร์ฟ session ที่ยัง attach ต่อหลัง `SIGTERM` แล้วค่อย park ส่วนที่เหลือ · `--proxy-authorization-command` / `--proxy-authorization-file` สำหรับ proxy ที่ต้องออก header ใหม่ทุกการเชื่อมต่อ (v2.1.238) |
| 💰 **ค่าประเมิน cost รวม premium 1.1×** | `/cost` · status line · `--max-budget-usd` คิดรวม premium 1.1× ของ US-only inference สำหรับ workspace แบบ data-residency (v2.1.239) |
| 🐍 **`/claude-api upgrade`** | migrate โปรเจกต์ Python จาก `anthropic` SDK 0.x ไป 1.x · Python reference ของ skill อัปเดตเป็น 1.x แล้ว (v2.1.239) |
| 🪟 **cross-session messaging บน Windows** | session ข้ามเครื่องคุยกันด้วย `SendMessage` / หากันด้วย `ListAgents` ได้เหมือน macOS/Linux · `ListAgents` บอกชื่อตัวเองและแสดง teammate ที่ออนไลน์ด้วย (v2.1.239) |
| 🔌 **plugin จาก claude.ai เป็น `name@synced`** | ใน cloud session ใช้ `claude plugin enable/disable <name>@synced` ได้ และไม่ทับ plugin ชื่อเดียวกันที่เราติดตั้งเอง (v2.1.239) |
| ⚙️ **settings ใหม่ 3 ตัว** | `modelPicker` จัดรายการ `/model` picker เองด้วยลิสต์โมเดลเรียงลำดับพร้อมป้ายชื่อ · `promptCacheTtl`/`subagentPromptCacheTtl` ตั้ง prompt cache บทสนทนาหลัก 1 ชม. · `modelPricing` (managed) ใช้เรตราคาตามสัญญาองค์กรกับ `/cost` และ telemetry (v2.1.243) |
| 🔑 **`/login` ด้วยบัญชี Console** | เส้นทาง Anthropic Console เพิ่ม "Sign in with your Console account" — องค์กรที่ไม่อนุญาต API key ก็ sign in ได้ (v2.1.243) |
| 📊 **`/usage` แสดง breakdown ของ Loops** | จำนวนรอบต่อ loop · token รวม · token ต่อรอบ · รอบล่าสุด — จับ `/loop` ที่หลุดคุมหรือกินเปลืองได้ง่าย (v2.1.243) |
| 🌐 **sandbox เลิก list host ที่อนุญาต** | prompt ของ Bash แบบ sandbox ไม่แจกรายชื่อ network host แล้ว — Claude ลองยิง request เอง (แล้วเราค่อยอนุมัติ host ใหม่) แทนการเหมาว่า host นอกรายชื่อถูกบล็อก (v2.1.243) |
| 💵 **Sonnet 5 ราคา standard** | $2/$10 ต่อ Mtok เป็นราคา list ปกติแล้ว ไม่ใช่โปรโมชันจำกัดเวลา (v2.1.243) |
| 🛡️ **แท็บ Auto mode ใน `/permissions`** | ดู/แก้ rule ของ auto mode classifier ได้จาก dialog · เตือน Bash allow rule ที่มี wildcard ก่อน subcommand เช่น `Bash(git * main)` (v2.1.246) |
| 📂 **`/cd` มีผลทันที** | settings, hooks, `.mcp.json`, skills, agents ของ directory ใหม่ใช้ได้ทันทีหลังย้าย ไม่ต้องรอ `--resume` (v2.1.246) |
| 📝 **Claude ร่างรายงาน feedback** | มีอะไรพังใน session Claude ใช้เครื่องมือ `SendFeedback` ร่างรายงานไว้ให้ตรวจแล้วส่งจาก `/feedback` · ปิดได้ด้วย setting `feedbackDrafts` (v2.1.247) |
| 💸 **`/claude-api cost-optimize`** | วิเคราะห์ค่าใช้จ่าย Claude API ของโปรเจกต์ แล้วไล่ปรับ caching · token hygiene · batch · effort · การเลือกโมเดล ทีละอย่างแบบวัดผลได้ · skill เพิ่มเนื้อหา Admin API (v2.1.247) |
| 🗜️ **Sonnet 5 auto-compact ที่ 1M เต็ม** | หน้าต่าง auto-compact ตั้งต้นครอบ 1M เต็มแล้ว — session บนหน้าต่าง 1M compact ที่ราว 967K token แทน 934K (v2.1.247) |
| 🔒 **flag `--restricted`** | ถอด tool ที่รันคำสั่ง/โค้ดและ `WebFetch` ออก (เว้นแต่ระบุใน `--tools`) · จำกัด file tools ใน working directory · ปฏิเสธ `bypassPermissions` · ไม่อ่าน settings user/project/local — หรือตั้ง `CLAUDE_CODE_RESTRICTED=1` (v2.1.248) |
| 💳 **`/usage-credits`** | สมาชิกองค์กร Enterprise (AWS Marketplace · self-serve · trial) ขอเพิ่ม usage limit จาก admin ได้ (v2.1.248) |
| ⏱️ **`experimental.cacheTtl` ต่อ agent** | ตั้ง TTL ของ prompt cache ใน frontmatter ของ agent (`"5m"`/`"1h"`) ใช้เมื่อไม่ได้ตั้ง setting `subagentPromptCacheTtl` (v2.1.248) |
| 💬 **cross-session messaging ใช้ได้ทุกที่** | `SendMessage`/`ListAgents` บนเครื่องเดียวกันใช้ได้บน Bedrock/Vertex/Foundry และตอนปิด telemetry · `/loop` แบบ self-paced ก็ใช้ได้ทุกที่แล้ว (v2.1.248) |
| 🪝 **hook เปลี่ยนโมเดล** | event ใหม่ `PreModelSwitch`/`PostModelSwitch` — block/confirm/แนบหมายเหตุการสลับโมเดลได้ · hook `SessionStart` ตอน resume ได้ข้อมูล staleness + cost ของการ re-cache (v2.1.251) |
| 💰 **`/usage` + `/cost` ละเอียดขึ้น** | แถบ Spend limit ใน `/usage` (+ field `rate_limits.spend_limit`) · `/cost` แสดง prompt-cache ราย session (hit ratio · miss · re-cache · warm/cold) + object `prompt_cache` ใน status line (v2.1.251) |
| 🖥️ **คำสั่ง background ใน `--help`** | `attach` · `logs` · `stop` · `respawn` · `rm` โผล่ใน `claude --help` แล้ว · ข้อความ `--resume` บอกคำสั่ง `claude attach <id>` ให้เป๊ะ ๆ (v2.1.251) |
| 🤖 **`CLAUDE_CODE_SUBAGENT_MODEL` เป็นแค่ default** | `model:` ใน agent definition และโมเดลที่ระบุตอน spawn มีลำดับเหนือกว่า · `env` ระดับ project ตั้ง `CLAUDE_CONFIG_DIR`/`CLAUDE_CODE_TMPDIR`/`TMPDIR` ไม่ได้แล้ว (v2.1.251) |
| 🎚️ **`/effort` จำต่อโมเดล · `/radio` ทุกที่** | `/effort` เก็บค่า default แยกตามโมเดล · `/radio` ใช้ได้บน Bedrock/Vertex/Foundry/Claude Platform on AWS และตอนปิด telemetry (v2.1.251) |
| 🔐 **ขออนุมัติ settings เสี่ยง** | server-managed settings ที่แตะ TLS/proxy/credential/isolation ของ sandbox ต้องขออนุมัติก่อน · `ANTHROPIC_CUSTOM_HEADERS` ที่ตั้ง header อ่อนไหวก็เช่นกัน · ทุก browser action ผ่าน permission check ของ Claude Code (v2.1.251) |
| 🧠 **โมเดล Fable 5.1** | `claude-fable-5-1` — **default Fable ตัวใหม่**, context 1M, $10/$50 ต่อ Mtok + cache read $0.25/Mtok — เก่งสุดในไลน์อัป · gateway ที่ยังไม่รองรับยัง resolve `fable`/`best` เป็น Fable 5 (v2.1.257) |
| 🕐 **settings `timeFormat` + `timeZone`** | เลือก 12-hour / 24-hour / 24-hour UTC / pattern แบบ strftime ให้นาฬิกาท้าย turn และ timestamp ใน transcript view (v2.1.257) |
| 🛡️ **กฎ Containment Escape ใน auto mode** | ดึง credential จาก cloud metadata · หลบ egress control · ข้ามไปแตะ tenant อื่น — ไม่ถูก auto-approve แล้ว เว้นแต่ environment ระบุว่าคาดหมาย (v2.1.257) |
| 📖 **คุมการอ่านไฟล์นอก working dir** | auto mode ถามครั้งแรกก่อนอ่านไฟล์นอก working directories + setting `permissions.blockReadsOutsideWorkingDirectories` (v2.1.257) |
| 🤖 **`CLAUDE_CODE_SUBAGENT_MODEL_FORCE`** | บังคับทุก subagent ใช้ `CLAUDE_CODE_SUBAGENT_MODEL` (หรือโมเดลหลัก) ทับ model override ตอน spawn และใน agent definition (v2.1.257) |
| 🎚️ **effort ราย session** | `s` ใน `/effort` ตั้งเฉพาะ session ปัจจุบันเหมือน `/model` · `--effort` ปลด default-effort hold ของโมเดลใหม่เฉพาะ session แล้ว (v2.1.257) |
| ⚙️ **behavior เปลี่ยนหลายจุด** | `defaultMode: "bypassPermissions"` ระดับ project ถูกเมิน · `--add-dir`/`additionalDirectories` ไม่รับ network path · `claude --resume <id> --bg` ต่อ session เดิม · `/btw` ไล่ประวัติด้วย `Shift+←`/`Shift+→` (v2.1.257) |
| 🏢 **`managedMcpServers`** | องค์กรจัด MCP server แบบ HTTP/SSE ให้ผู้ใช้ทุกคนผ่าน managed settings · `allowedMcpServers` คุมเฉพาะ server ที่ผู้ใช้เพิ่มเอง — ใช้ `deniedMcpServers` กัน managed server (v2.1.259) |
| 🤖 **`--permission-prompts none`** | สำหรับ headless host ที่ไม่มีคนเฝ้า — อะไรที่จะขึ้น permission prompt ถูกปฏิเสธอัตโนมัติ ส่วน permission mode ที่ใช้อยู่ยังตัดสินใจส่วนอื่นตามปกติ (v2.1.259) |
| 🧪 **`claude plugin validate --json`** | รายงานผลตรวจ plugin/skill แบบ machine-readable สำหรับสคริปต์และ CI (v2.1.259) |
| 🪞 **panel `/diff`** | โหมด fullscreen ใช้ `/diff` เปิด panel แสดง diff ข้างบทสนทนา เห็น uncommitted changes สด ๆ ระหว่างที่ Claude แก้ไฟล์ (v2.1.260) |
| 💬 **`/advisor` แบบข้อความ + `/reload-plugins` headless** | `/advisor <model>` / `/advisor off` ใช้ใน desktop app/Remote Control/headless ได้ · `/reload-plugins` โผล่ในรายการคำสั่งของ Desktop และ SDK (v2.1.260) |
| 🧹 **behavior เปลี่ยนหลายจุด** | `/cost` บอกสาเหตุ prompt-cache miss · `Ctrl+L`/`Cmd+K` ใน fullscreen เคลียร์ transcript · กฎ permission ที่มีข้อความห้อยท้ายถูกรายงานว่า invalid · `!` bash-mode รันนอก sandbox เสมอ · Chrome ทำตาม admin setting ขององค์กร · ถอดเพดาน 1 ชม. ของ background command ที่ subagent สั่ง (v2.1.260) |
| 🩺 **`/skill-doctor`** | เช็กว่า skill ที่โหลดอยู่ตัวไหนไม่ถูกเรียกใช้ และแต่ละตัวกิน context เท่าไหร่ จะได้ตัดออกได้ถูกตัว (v2.1.261) |
| 📏 **คุมปริมาณ output + prompt ไฟล์ใหญ่** | settings `bashOutputMaxChars` + `taskOutputMaxChars` ขยาย output ที่ Claude รับแบบ inline ได้ถึง 128K ตัวอักษร · `--append-subagent-system-prompt-file` อ่าน system prompt ของ subagent จากไฟล์ (v2.1.261) |
| ⌨️ **behavior เปลี่ยนหลายจุด** | ปุ่มแก้ไขระดับคำเป็นแบบ Bash เสมอ (`keybindingFlavor` ไม่มีผลแล้ว) · auto mode ถือว่า link แบบ diagram renderer เป็นการ upload · `/status`/`claude doctor` มีบรรทัด "Organization policy" · `/context` ประมาณ token แบบ local เมื่อ API ใช้ไม่ได้ (v2.1.261) |
| 📦 **`--plugin-dir` รับโฟลเดอร์รวม plugin + จำกัดไฟล์ผลลัพธ์ 1 GB** | ชี้ `--plugin-dir` ไปที่โฟลเดอร์แม่ แล้วโฟลเดอร์ลูกทุกตัวที่มี manifest จะถูกโหลด — เพิ่ม/ลบระหว่างที่รันอยู่ก็จับได้ · ไฟล์ผลลัพธ์ของ tool ที่เซฟลงดิสก์ถูกจำกัดไว้ที่ 1 GB และตัวอย่างในบทสนทนาจะบอกเมื่อไฟล์โดนตัด (v2.1.265) |
| 🗂️ **behavior เปลี่ยนหลายจุด** | พิมพ์ slash command กลางประโยคขึ้นเป็นรายการที่ตรงกัน และค้น skill ของ plugin ด้วยชื่อเปล่า ๆ ได้ · remote MCP server ยังไม่ลงทะเบียน OAuth client จนกว่าจะ sign in · `forceLoginGatewayUrl` ทำให้เครื่องเป็น gateway session ตั้งแต่เริ่ม · VS Code archive session ที่ทิ้งไว้นานให้ (ค่าเริ่มต้น 14 วัน) · `--worktree` checkout แบบขนาน (v2.1.265) |
| 🎚️ **`maxEffortLevel` + `--system-prompt-snapshot off`** | setting `maxEffortLevel` จำกัดเพดาน effort level ทุก provider รวม Bedrock/Vertex/Foundry (ตั้งระดับบนสุดหรือรายโมเดลใต้ `modelSettings`) · `--system-prompt-snapshot off` สร้าง system prompt ใหม่ทุก request แทนการใช้ตัวที่บันทึกไว้กับบทสนทนา (v2.1.267) |
| 🔌 **`--json` ทั่วคำสั่ง `claude plugin` + คุม WebFetch ไม่ให้ค้าง** | `install`/`uninstall`/`update`/`enable`/`disable` รับ `--json` และ `plugin list --json` มี `errorDetails`/`noteDetails` · env `CLAUDE_CODE_WEBFETCH_DEADLINE_MS` ตั้งเพดานเวลา WebFetch (ค่าเริ่มต้น 300 วินาที) (v2.1.268) |
| 🛡️ **กฎ `WebFetch` ไม่ครอบ Artifact tool + managed setting `gatewayInternalNetworks`** | ต้องเขียนกฎ `Artifact` (หรือ `WebFetch(domain:claude.ai)`) ถ้าจะบล็อก/ขอสิทธิ์การอ่าน-อัปเดต artifact · `gatewayInternalNetworks` อนุญาต `/login` เข้า gateway จากบล็อก public IPv4 ขององค์กร · todo/task tools ให้เฉพาะ Claude 3.x, Opus 4.0–4.7, Sonnet 4.0–4.6, Haiku 4.5 (v2.1.268) |
| 🧪 **`claude plugin eval` + `/output-style` ใช้ได้นอกโหมด interactive** | `claude plugin eval` รัน eval suite ของ plugin แล้วคืนผลแบบให้คะแนน (JSON + รายงาน HTML) · `/output-style [name]` แสดงรายการและสลับ output style ได้ผ่าน Remote Control และ session แบบ cloud/headless · `/ultrareview --post` โพสต์คอมเมนต์ลง PR เองทันที (v2.1.269) |
| 🔐 **กฎ `!` ไม่รั่วข้าม settings source + `tee` โดนตรวจ write path** | กฎ deny/ask ที่ขึ้นต้นด้วย `!` มีผลเฉพาะในไฟล์ settings ที่เขียนมัน (`!` เปล่า ๆ ถูกเมิน) · deny rule ของ `Edit()` ตามไปถึงไฟล์ที่ `tee` เขียน ทำให้ `Bash(tee:*)` ไม่ครอบปลายทางนอก working directory · setting `bashEditDiffEnabled` แนบ diff ของไฟล์ที่คำสั่งเปลี่ยนมากับผลลัพธ์ Bash tool (v2.1.269) |
| 🌐 **`allowed_domains` รายคำสั่ง + subagent แบบ `omitClaudeMd`** | ใน auto mode ที่เปิด sandbox — Bash/PowerShell/Monitor ระบุ host ที่คำสั่งนั้นต้องใช้ แล้วเปิดให้เฉพาะคำสั่งนั้น host อื่นถูกปฏิเสธ · `omitClaudeMd` ใน frontmatter ของ agent และ JSON ของ `--agents` ให้ subagent รันโดยไม่โหลด CLAUDE.md ระดับ user/project/local (ไฟล์ managed policy ยังโหลดอยู่) (v2.1.271) |
| ⚡ **Fast mode ใน Remote session + `/desktop`** | `/fast` และค่า fast mode ของเครื่อง host ใช้ได้ใน Claude Code Remote session แล้ว (ทั้ง cloud และ self-hosted runner) เท่าที่องค์กรอนุญาต · `/desktop` เสนอให้ดาวน์โหลดแอป Claude desktop (v2.1.271) |
| 🚩 **Flags ใหม่** | `claude self-hosted-runner --drain-marker-file <path>` — ถ้ามีไฟล์นั้นตอนโดน SIGTERM จะรายงาน exit เป็น host drain · `--host-config-snapshot disk\|memory` สำหรับ host ที่ config directory เกิน 64 MiB · `--accept-command <sha256>` บน `claude plugin install`/`update` ยอมรับเฉพาะคำสั่งที่ `--json` รอบก่อนแสดงไว้ แทนการใช้ `-y` (v2.1.271) |
| ⏱️ **Monitor watch มี deadline เสมอ** | ถอดตัวเลือก `persistent` แบบไม่มี timeout ออก — watch หนึ่งรอบอยู่ได้ไม่เกิน 30 นาที (10 นาทีในโหมด `-p` prompt เดียว) แล้วแจ้ง Claude ให้ตั้งใหม่ · session หนึ่งเฝ้า artifact ที่ publish ไว้ได้พร้อมกัน 10 ตัว (เดิม 5) (v2.1.271) |
| 🧮 **ขนาด workflow + multiplier ของ `modelPricing`** | dynamic workflow หยุดรอเมื่อชน usage limit แล้วไปต่อเองตอน limit reset แทนที่จะทิ้ง agent · ค่าเริ่มต้นขนาด workflow เป็น small บนแพลน Pro และเกณฑ์ medium ลดจาก 15 เหลือ 10 agent · `modelPricing` รับ `multiplier` มากกว่า 1 ได้ถึง 10 สำหรับอัตราคิดเงินภายในแบบบวกเพิ่ม (v2.1.271) |
| 🛡️ **Auto mode รัดกุมขึ้นทั้งฝั่ง shell และ subagent** | คำสั่ง shell แบบ `!` ที่ฝังใน skill หรือ slash command ใช้กฎ permission ของ default mode แทน classifier — ตัวที่ไม่มีกฎไหนตัดสินจะรันเป็น tool call ที่ผ่านการตรวจ · subagent รายงานกลับผ่าน hand-back call เฉพาะทางที่ safety classifier ตรวจ แทนการเอาข้อความสุดท้ายมาตรวจย้อนหลัง (v2.1.271) |
| 🌉 **header ใบ้เส้นทางให้ gateway + สลับ classifier ของ auto mode** | `CLAUDE_CODE_GATEWAY_HINT_HEADERS=1` ส่ง `x-claude-code-request-class`, `-agent-type`, `-prev-tool-durations`, `-compaction` และ `-context-compacted` ไปให้ LLM gateway · auto mode บน Bedrock/Vertex/Foundry ใช้ classifier ในเครื่องเป็นค่าเริ่มต้น ตั้ง `CLAUDE_CODE_AUTO_MODE_SERVER=1` ถ้าอยากใช้ตัวฝั่ง server ของแพลตฟอร์ม · `OTEL_LOG_TOOL_DETAILS=1` ใส่ชื่อจริงของ agent/skill/plugin/MCP ลง metric ด้าน cost และ token (v2.1.273) |
| 🔌 **แจ้งเตือนเมื่อ MCP หลุดถาวร + fork session แบบ Remote Control** | server ที่หลุดกลาง session แล้ว reconnect ไม่ไหวจะมี notification บอกพร้อมชี้ไปที่ `/mcp` · session แบบ Remote Control สั่ง fork จาก Claude app ได้ โดยตัวที่ fork รันเป็น background session บนเครื่องเรา · `/bug` กับ `/feedback` ส่งเฉพาะพารามิเตอร์ที่มีผลต่อพฤติกรรมโมเดล · การ sign in ขอสิทธิ์เข้าถึง plugin บน claude.ai ด้วย (v2.1.273) |
| ⏳ **คุมเวลารอ MCP ตอนเปิดเครื่อง + telemetry ละเอียดขึ้น** | `CLAUDE_CODE_MCP_STARTUP_WAIT_MS` จำกัดเวลาที่เทิร์นแรกของ session แบบ non-interactive จะรอ MCP server ที่ยังต่อไม่เสร็จ (`0` = ไม่รอ) · trace span `claude_code.llm_request` มี attribute `effort` · event ใหม่ `claude_code.managed_settings_resolved` บอกแหล่งของ managed settings และสถานะ policy helper โดยตั้ง `OTEL_LOG_MANAGED_SETTINGS=1` จะใส่ค่าแบบ redact พร้อม digest ให้ · มีคำเตือนตอนหน่วยความจำเหลือน้อยขั้นวิกฤตพร้อมวิธีคืนหน่วยความจำหรือ restart อย่างปลอดภัย (v2.1.274) |
| ⌨️ **ปุ่มส่งทันที + sync skill/plugin จาก claude.ai** | `Ctrl+Enter` (หรือ `Ctrl+X Ctrl+S`) ขัดจังหวะเทิร์นที่รันอยู่แล้วส่งข้อความที่ต่อคิวไว้ทั้งหมดพร้อมกัน · session ที่ sign in ด้วยบัญชี Claude ดึง skill/plugin ที่เปิดใช้บน claude.ai มาให้ ปิดได้ด้วย `syncClaudeAiSkills` / `syncClaudeAiPlugins: false` · `/plugin install <plugin> --marketplace <source>` เสนอเพิ่ม marketplace ให้ก่อนติดตั้ง · sign in ผ่าน gateway ต้องยืนยันบัญชีก่อนบันทึก credential แล้ว `/status` แสดงบัญชีนั้น (v2.1.275) |
| 📄 **รองรับ `AGENTS.md` + header ของ gateway upstream** | โปรเจกต์ที่ไม่มี CLAUDE.md จะอ่าน `AGENTS.md` แทน เปลี่ยนได้ที่ "Project instructions" ใน `/config` (ยังไม่มีบน Bedrock/Vertex/Foundry) · upstream ของ Claude apps gateway ตั้ง `headers:` เป็น static header ได้ · `CLAUDE_GATEWAY_PROXY_IS_EGRESS_BOUNDARY=1` ให้ gateway ที่ออกเน็ตผ่าน forward proxy อย่างเดียวส่งชื่อ host ให้ proxy resolve แทน (v2.1.277) |
| 🧮 **auto mode เลิกคิดเงินค่า classifier ของตัวเอง** | auto mode ใช้ server-side classifier เป็นค่าเริ่มต้นแล้วสำหรับผู้ใช้ Claude API/Enterprise และบน Bedrock, Vertex, Foundry, gateway ซึ่งไม่คิดเงินค่า overhead ของ classifier · ตั้ง `CLAUDE_CODE_AUTO_MODE_SERVER=0` ถ้าไม่อยากใช้บน Bedrock/Vertex/Foundry/gateway · ถ้าต้องถอยไปใช้ตัวที่คิดเงินจะมีคำเตือน และดูได้จากแถว "Auto mode server" ใน `/status` (v2.1.278) |
| 🚀 **Opus 5.5 ขึ้นเป็น default Opus + Pro/Team Standard ได้ Opus** | `claude-opus-5-5` เป็น **default Opus ตัวใหม่** — context 1M, ราคา $4/$20 ต่อ Mtok, cache read $0.20/Mtok · แผน Pro และ Team Standard เปลี่ยน default จาก Sonnet เป็น Opus เท่าเทียมกับ Max/Team Premium/Enterprise · `CLAUDE_CODE_MAX_MCP_DESCRIPTION_LENGTH` ปรับเพดาน 2,048 ตัวอักษรของ description/instructions ฝั่ง MCP ได้ · `PermissionRequest` hook ไม่รับ hook ชนิด agent อีกต่อไป (v2.1.280) |
| 🛡️ **กัน `rm` อันตรายแน่นขึ้น + `"attribution": false`** | `rm` แบบ recursive ที่เป้าหมายมาจาก command substitution ต้องถามก่อนแม้ใน auto mode/`--dangerously-skip-permissions` (ปิดด้วย `CLAUDE_CODE_DISABLE_SUBSTITUTION_RM_PROMPT=1`) · prompt `rm` อันตรายหมดเวลาใน 2 นาทีแล้วปฏิเสธให้ (`CLAUDE_CODE_DISABLE_DANGEROUS_RM_TIMEOUT=1`) · `"attribution": false` ใน settings ซ่อน attribution ทั้งหมด · MCP URL-mode elicitation · `claude plugin validate` ตรวจ MCP server · `--agents` รับ path ไฟล์ JSON · self-hosted runner ต้องใช้ `--system-prompt-file` (v2.1.281) |
| 📐 **`maxProseWidth` + สงวน namespace `anthropic-skills`/`claude-ai`** | setting `maxProseWidth` จำกัดความกว้าง prose ในจอกว้าง (ตาราง/code block ยังเต็มจอ) · project/local settings เมินตัวแปร OTel ที่เปิด telemetry พร้อม notice ใน `/status` และ `claude doctor` · managed `allowClaudeInChromeWithManagedMcp` ให้ `--chrome` คู่กับ `managed-mcp.json` แบบ exclusive · skill/command ใน namespace `anthropic-skills`/`claude-ai` ไม่โหลดแล้ว และ `Skill(anthropic-skills:*)` ครอบแค่ skill ที่ sync จาก claude.ai · ปิด telemetry แล้ว auto mode ใช้ server-side classifier เป็นค่าเริ่มต้น (v2.1.282) |
| 🔒 **`deniedModels` + `/doctor prompt-audit`** | managed `deniedModels` บล็อกโมเดลที่ระบุแม้ `availableModels` อนุญาต และ `availableModelsMatch: "exact"` กันโมเดลรุ่นใหม่ไว้จนกว่าจะใส่ในรายการ · `/doctor prompt-audit` ตรวจ CLAUDE.md, skill, agent และ command หาแพทเทิร์น prompt ที่เขียนไว้สำหรับโมเดลรุ่นเก่า · ยกเลิกการสงวนชื่อ `claude-ai` ของ v2.1.282 · third-party provider / ปิด telemetry เริ่มด้วย auto mode ถ้าไม่ได้ตั้ง permission mode · `--system-prompt` ใช้คู่ `--system-prompt-file` ได้ · gateway hint header `x-claude-code-prompt-id` (v2.1.283) |
| ✨ **Sonnet 5.5 ขึ้นเป็น default Sonnet + auto mode ทุกที่** | `claude-sonnet-5-5` เป็น **default Sonnet ตัวใหม่**บน Anthropic API — context 1M, $2/$10 ต่อ Mtok + cache read $0.20/Mtok · session interactive ใน terminal และ VS Code เริ่มด้วย auto mode ทุก plan ทุก provider ถ้าไม่ได้ตั้ง permission mode · Ultracode แยกเป็น toggle ใน `/effort` (Tab หรือ `/effort ultracode [on\|off]`) ไม่บังคับ xhigh แล้ว · `/mcp reconnect all` · spend limit ของ gateway เป็นดอลลาร์ใน `/usage` และ status line (v2.1.284) |
| 🖥️ **`claude --desktop` + `allowedProviders`** | `claude --desktop` เปิดแอป Claude desktop ที่โฟลเดอร์ปัจจุบันหรือ session เดิม (`--continue`/`--resume <id>`) · `claude plugin configure` + `claude plugin install --config <server>.<key>=<value>` ตั้งค่า MCP server แบบ `.mcpb` ได้ตั้งแต่ติดตั้ง · managed `allowedProviders` จำกัด API provider ต่อเครื่อง · `CLAUDE_CODE_DISABLE_WEB_FETCH` ปิด WebFetch · fork subagent ใช้ permission mode ของตัวแม่ (v2.1.285) |
| 🪶 **`--bare` เบาลง + skill `verify` ก่อน commit** | `--bare` เชื่อมเฉพาะ MCP server ที่ระบุใน command line ไม่ส่ง system reminder ไม่เริ่ม background task · skill ชื่อ `verify` ถูกรันก่อน commit (ยกเว้น docs/tests ล้วน) · prompt permission ที่ซ้อนกันมีตัวนับ "2 of 5" · retry มากสุด 14 request ต่อการเรียกโมเดล และโมเดลที่ถูกปฏิเสธถอยไปรุ่นก่อนใน tier เดียวกัน · `/hooks` เปิดเป็นรายการเดียวตาม event · VS Code มี Bookmarks (v2.1.286) |
| 🧩 **Claude Mods + mod "You should know"** | plugin ปรับพฤติกรรมเชิงลึกได้ (Claude Mods) · mod ในตัว "You should know" มี side agent คอย flag สิ่งที่อาจมองข้าม (`/plugin enable cc-plugin-you-should-know@builtin`) · Opus 4.7+ และ Fable ใช้ context 1M เป็นค่าเริ่มต้นบน Bedrock/Vertex/Foundry/gateway โดยไม่ต้องมี `[1m]` · MCP URL prompt บน protocol 2025-11-25 (`bareElicitationCapability`) · `alwaysLoad: false` defer ทั้ง server · filter `n:<text>` ในหน้า agents · VS Code "Run in background" (v2.1.287) |
| 🧹 **`claude purge` + `/code-review --max-findings`** | `claude project purge` เปลี่ยนชื่อเป็น `claude purge` (ชื่อเดิมยังใช้ได้) · `/code-review --max-findings <n>\|all` · `/autocompact` บันทึกแยกตามโมเดล · match hook `PreToolUse`/`PermissionRequest` ไม่ได้ = block tool call · MCP มี prompt ให้ re-authenticate เมื่อขอ OAuth scope เพิ่ม · `CLAUDE_CODE_DISABLE_STRUCTURED_OUTPUTS` · Ctrl+F / Alt+↑↓ ในหน้า agents · เวลาจำกัดของ background command ใช้เฉพาะ session ที่ไม่มีคนเฝ้า · `$.ui.selection()` สำหรับ mod (v2.1.288) |
| 🧩 **mod API: `agent.spawn` + สถานะ agent** | mod สั่ง spawn teammate ได้ผ่าน `agent.spawn` · plugin เห็น agent id เดียวกันทุก hook event · `$.agent.list()` บอกสถานะ `idle` / `waiting` · ที่เหลือเป็น bug fix (permission rule ใน sandbox auto-allow, plugin/mod rendering, VS Code revert `claude auth status` ของ 2.1.288) (v2.1.289) |
| 📡 **WebSearch เติมโควตา + mod `tool.check` รู้ `agentId`/`ceiling`** | โควตา WebSearch เติมคืน 100 ครั้ง/ชม. (`CLAUDE_CODE_WEB_SEARCH_REFILLS_PER_HOUR`) · `claude attach`/`logs <name>` ใช้ชื่อบางส่วนได้ · `/claude-api managed-agents-onboard` · `/code-review` medium รายงาน cleanup บน Opus 5.5/Sonnet 5.5 · `pyright` และ `ps` บางรูปแบบต้องขออนุญาต · settings ของ repo เปิด Chrome / ตั้ง `CLAUDE_CODE_DISABLE_ATTACHMENTS` ไม่ได้ · mod API: `serverToolUses`, `ThemeKey`/`Color`, `gatingHooks` ใน `claude plugin validate` (v2.1.290–291) |
| 🎚️ **Agent tool รับ `effort` + `plugin install --marketplace`** | Agent tool มีพารามิเตอร์ `effort` · `claude plugin install --marketplace <source>` · stdio MCP negotiate protocol 2026-07-28 เป็น default (`MCP_PROTOCOL_NEGOTIATION=legacy` เพื่อ opt out) · `CLAUDE_CODE_OVERLOADED_RETRY_BASE_DELAY_MS` · strict sandbox อนุญาต `FOO=bar python3 ...` อัตโนมัติ · ชื่อ agent ไม่เกิน 256 ตัวอักษร · mod API: `prompt.autocomplete`, prompt caching ใน `$.model.complete`, workflow agent ใน `agent.spawn` (v2.1.292) |
| 🐇 **Claude Haiku 5.5 เป็น default Haiku** | `claude-haiku-5-5` — context 1M, $0.10/$0.50 ต่อ Mtok · `agentType` ใน payload ของ `subagentStatusLine` · `claude purge` ลบที่เหลือต่อ + exit 1 เมื่อมีไฟล์ลบไม่ได้ · sync skill จาก claude.ai เช็กทุก ~40 นาทีตอนว่าง · mod API: `isDeferred` ใน `$.tool.register`, `mock.session` ใน `claude plugin test` (v2.1.293) |
| 🧱 **Hook `onFailure: "block"` + เพดาน skill ของ subagent** | command/HTTP hook ที่เริ่มไม่ได้ หมดเวลา หรือ exit code แปลก บล็อก action ได้ · subagent preload skill ได้ไม่เกิน 32 ตัว · `CLAUDE_CODE_RETRY_WATCHDOG_MAX_WAIT_MS` · claude.ai connector negotiate MCP protocol 2026-07-28 · คำอธิบาย tool ผ่าน tool search ยาวถึง 16,384 ตัวอักษร · `forceLoginMethod: "gateway"` ใน user settings · OSC 7501 · Ctrl+C ไม่หยุด `/loop` ของ background session (v2.1.294–295) |
| 🗜️ **`autoCompactWindow` ของ subagent + โมเดลเดียวทั้ง workflow** | subagent ตั้ง `autoCompactWindow` ให้ compact เร็วกว่า conversation หลัก · `CLAUDE_CODE_WORKFLOW_SUBAGENT_MODEL` · `CLAUDE_CODE_OVERLOADED_RETRY_MAX_DELAY_MS` · key `code` ใน `managed.policies[]` ของ gateway · เพดานคำอธิบาย MCP tool/server instructions 4,096 ตัวอักษร · cache read Sonnet 5.5 $0.10/Mtok · `←` หยุดงานที่เริ่มระหว่างย้ายไป background (v2.1.296) |
| 💤 **Idle compaction + MCP rule ที่เข้มขึ้น** | conversation 200K+ ที่ว่างราว 54 นาทีถูก compact ก่อน cache หมดอายุ (`idleCompaction` · `CLAUDE_CODE_IDLE_COMPACT_MIN_TOKENS`) · `CLAUDE_CODE_DISABLE_FILE_MENTIONS` · allow rule และ `tools:` ของ MCP ครอบเฉพาะ server ที่ระบุชื่อ · `UserPromptSubmit` รันก่อน skill ขยาย · `/effort` `/fast` ใน agent view · `claude plugin eval --disallow-tools` (v2.1.299) |
| 🪝 **hook `updatedInput` ถูกตรวจ + mod API เพิ่ม** | `updatedInput` จาก `PreToolUse`/`PermissionRequest` ถูกตรวจแบบ input ของ Claude · agent hook ใช้ `model` ของตัวเองจริง · `/advisor` บน Claude Platform on AWS (`CLAUDE_CODE_DISABLE_ADVISOR_TOOL`) · `CLAUDE_CODE_GZIP_REQUEST_BODIES` · `claude remote-control` ถอด `--sandbox`/`--no-sandbox` · mod: `virtualText`, `$.ui.view`, hook `prompt.change` · OTel `cache_creation_5m_tokens`/`cache_creation_1h_tokens` (v2.1.300) |
| 🔁 **สลับไปโมเดล context เล็กกว่าแบบสรุปก่อน + vim `%`** | บทสนทนาที่ยาวเกินโมเดลใหม่ถูกสรุปด้วยโมเดลเดิมก่อน · alias `fable`/`best` fallback ไป Fable ตัวก่อน · `CLAUDE_CODE_RETRY_WATCHDOG_MAX_USAGE_LIMIT_WAIT_MS` · vim motion `%` · OTel `tool_decision` มี `classifier_verdict`/`permission_mode`/`classifier_category` · mod: `Input` `rows`, `.catch`, `$.env.set` · VS Code render LaTeX (v2.1.301) |
| 🍴 **fork subagent เปิดทุกที่ + เลือกโมเดล classifier** | `subagent_type: "fork"` เปิดเป็นค่าเริ่มต้นใน `claude -p`/SDK/desktop/VS Code (`CLAUDE_CODE_FORK_SUBAGENT=0` ปิด) · `CLAUDE_CODE_AUTO_MODE_MODEL` · `claude -p` บน third-party provider เริ่มที่ `default` · แถว `Idle compaction` ใน `/config` · prompt/agent hook รันพร้อมกันได้ 12 ตัวต่อ event (v2.1.302) |
| 🧭 **`/auto-mode-setup` + mod `tool.check` ให้คนตัดสิน** | `/auto-mode-setup` สอน auto mode ให้รู้จัก environment · `/claude-api managed-agents-secure` · mod: `decider: "person"`, `e.isReadOnly`, `settings.read` ได้ทุก layer · compaction ส่งรายการ skill ใหม่ให้เอง (`/reload-skills` ส่งเฉพาะที่เปลี่ยน) · tool search เปิดหลัง `ANTHROPIC_BASE_URL` · `CLAUDE_CODE_AUTO_COMPACT_WINDOW` รับ `k`/`M` · เตือนก่อน resume ที่กินโควตา Pro/Max (v2.1.304) |
| 🧰 **`sandbox.allowNestedUserNamespaces` + `/usage` กด `f` แก้ให้** | คำสั่งใน sandbox บน Linux สร้าง user namespace ได้ (Chromium, rootless podman) · คำเตือนใน `/usage` เป็นวิธีแก้บรรทัดเดียว กด `f` apply (VS Code/`/doctor` ด้วย) · `CLAUDE_CODE_RETRY_WATCHDOG_USAGE_LIMIT_RECHECK_MS` · `allowedMcpServers` เลิกกรอง stdio server ใน `managed-mcp.json` ที่ใช้ `${VAR}` แค่ใน `env` · plugin ที่ Desktop mount ตาม path ไม่ได้ `allowed-tools` ใต้ `allowManagedPermissionRulesOnly` · `/artifacts` ไม่รับ `y`/`n` (v2.1.305) |
| 🛡️ **`/claude-api api-version` + OTel `safety_event`** | `/claude-api api-version` ย้ายโค้ด Claude API ไป API version `2026-10-21` · `claude_code.safety_event` ทุก tool call ที่ถูกหยุด/ถามยืนยัน/ตีกลับ · `axScreenReader` รับเฉพาะจาก user/managed/`--settings` · checkout hook ของ self-hosted runner หยุดที่ 30 นาที (`--checkout-hook-timeout-min`) (v2.1.307) |
| 🔐 **`ultrareview` ต้องผ่าน workspace trust + `sed -i` ได้ prompt จริง** | `claude ultrareview` ถามบน terminal ไม่งั้นปฏิเสธ · สคริปต์ใส่ `--trust-workspace` หรือ `CLAUDE_CODE_DISABLE_ULTRAREVIEW_TRUST_CHECK=1` · `sed -i` ได้ Bash prompt มาตรฐาน (`/rewind` ไม่กู้ให้) · `rm`/`rmdir` อันตรายใน bypass mode บน Desktop/VS Code ถูก deny ทันทีพร้อม rewrite hint · คำสั่งที่ยกเว้นจาก sandbox ถามก่อนเขียน write-list เมื่อ sandbox รันไม่ได้ (v2.1.309) |
| 📡 **Monitor ใช้ได้บน Bedrock/Vertex/Foundry** | Monitor tool + plugin monitor ใช้ได้บน Bedrock/Vertex/Foundry และตอนปิด telemetry/nonessential traffic · foreground sleep นาน ๆ ถูกบล็อกที่นั่นด้วย (v2.1.310) |
| 🧠 **`ultrathink` = effort xhigh** | `ultrathink` ใน terminal รัน turn ที่ effort xhigh บน Opus 5.5/Sonnet 5.5/Haiku 5.5/Fable 5.1 · runner flags `--hold-idle-file`/`--max-hold-min` · ตัด suffix `[1m]` ที่ไม่มีผล · env `CLAUDE_CODE_MODEL_CATALOG=off` (v2.1.311) |
| 🪝 **hook cap 24 ต่อ session + เลิกส่ง OTel `safety_event`** | prompt/agent hook รันพร้อมกันได้ 24 ตัวต่อ session (+12 ที่รอเกิน timeout) · `autoCompactWindow` ของ subagent ลด `CLAUDE_CODE_AUTO_COMPACT_WINDOW` ได้ · ชื่อโมเดลที่ไม่รู้จักบน Bedrock/Vertex/Foundry/Mantle ใช้ prompt สั้น (`CLAUDE_CODE_SIMPLE_SYSTEM_PROMPT=0`) · `CLAUDE_CODE_DISABLE_REFUSAL_FALLBACK=1` · "5-hour limit" (v2.1.312) |
| 🛡️ **`blockWritesOutsideWorkingDirectories`** | `permissions.blockWritesOutsideWorkingDirectories` กัน Write/Edit/NotebookEdit นอก working dir ทุก mode · `/permissions` แท็บ "Recently blocked" · hook `if` แบบ `Monitor(tail *)` · PreCompact output ตัดที่ 10,000 ตัวอักษร · gateway `groups`/`guardrail_trace` · idle compaction บน VS Code/Desktop · `FORCE_HYPERLINK=false` ปิดลิงก์ (v2.1.314) |
| ⏳ **Fast mode Opus 4.8 ถูก deprecate** | ถอดวันที่ 30 พ.ย. 2026 → ย้ายไป Opus 5.5 · env var `CLAUDE_CODE_DISABLE_ULTRATHINK` / `CLAUDE_CODE_SUBAGENT_EFFORT` / `CLAUDE_CODE_DISABLE_LOOPED_CROSS_CERT_DROP` · gateway `pooled_budget` / `policy_mode: layered` / `guardrail.input_tagging` (v2.1.316) |
| 📧 **ถามก่อนส่งอีเมลบัญชีออก network** | tool web/shell ต้องถามก่อนส่งอีเมลบัญชี · OTel attribute `anthropic.plan` / `seat_type` / `provider` / `custom_base_url` · subagent ต่างโมเดลใช้ effort ของโมเดลนั้น · Read เลิกคืน stub "unchanged" · gateway cost report · env `CLAUDE_CODE_DISABLE_NESTED_SESSION_ID` (v2.1.317) |
| ⏳ **บอกวันหมดอายุ sign-in** | `claude auth status` มี `loginExpiresAt` · JSON ของ `claude -p` มี `credential_expires_at` + เตือน stderr 10 วันก่อนหมด · `deniedMcpServers` URL บล็อก connector ด้วย · background subagent ย้าย shell ไป background หลัง 3 นาทีทุก provider (v2.1.318) |
| 🚫 **deny แทนการถาม + MCP task ใน background** | `permissions.denyInsteadOfPrompting` deny tool call ที่ต้องรอ prompt แล้วทำงานต่อ · MCP task ย้ายไป background ทันที (`CLAUDE_CODE_DISABLE_MCP_TASK_BACKGROUND` / `CLAUDE_CODE_DISABLE_MCP_TASKS`) · auto mode เลิกถอยไปใช้ classifier ในตัวเมื่อปิด telemetry/feature flag · `/loop` self-paced จบเอง (`CLAUDE_CODE_LOOP_KEEPALIVE=1`) · `/claude-api latency-optimize` (v2.1.319) |
| 🧠 **โมเดล Fable 5.2** | `claude-fable-5-2` — **default Fable ตัวใหม่**, context 1M, $8/$40 ต่อ Mtok + cache read $0.20/Mtok · ค่าที่เลือก Fable 5.1 ไว้ย้ายไป `fable` · `claude remote-control --settings <file>` · mod ที่ Claude เขียนเปิดเองใน auto/bypass · `CLAUDE_CODE_PLUGIN_DIR_WATCH` (v2.1.321) |
| ⚡ **Fast mode บน Vertex** | fast mode ใช้บน Vertex AI ได้ใน region `global`, `us` และ `eu` — ถ้า Vertex ปฏิเสธจะ fallback กลับไปความเร็วปกติ (v2.1.322) |
| 🧪 **Code Mode + plugin `engines`** | Code Mode (experimental) ให้ Claude เขียน JavaScript เรียก tool · `engines["claude-code"]` ใน `plugin.json` · ถอด MCP client v1 และ `subagentStatusLine` · model ID ที่ไม่รู้จักถือว่า context 1M · "Don't ask again" ไม่บันทึกกฎที่มี secret · `CLAUDE_CODE_DISABLE_AGENT_PROGRESS_SUMMARIES` (v2.1.323) |
| 🛡️ **Bash ใน sandbox ถามก่อนเป็นค่าเริ่มต้น** | คำสั่ง Bash ใน sandbox เข้า permission flow ปกติ — ตั้ง `sandbox.autoAllowBashIfSandboxed: true` เพื่อคงแบบเดิม · `/loop` และ scheduled tasks ถามก่อนรัน skill ที่มี `allowed-tools`/hooks (อนุญาตด้วย `Skill(name)`) · deprecate `pluginDigests` · bundle `.mcpb` แตกไฟล์ใต้ plugins directory (v2.1.325) |
| 🔐 **Sandbox/permission เข้มขึ้น** | sandbox ไม่เขียนโฟลเดอร์ sensitive ใน home (`sandbox.filesystem.allowWrite`) · file tool ไม่เขียน `.credentials.json` · bypass mode ถามบาง call · auto mode เมิน wildcard rule ที่ไม่ระบุโปรแกรม · `"decision": "block"` ของ hook มีผลมากขึ้น · `ExitWorktree` ไม่ลบ worktree ที่ยังมีงาน · `OTEL_RESOURCE_INCLUDE_HOST` (v2.1.326) |
| 🔌 **`claude mcp add-json` ผ่าน stdin** | `claude mcp add-json <name> -` อ่าน JSON จาก stdin ให้ token ไม่โผล่บน command line · setting `attributionProject` · `/tui classic` · `/status` แสดง setup ที่พัง · `ExitWorktree` ถามก่อนลบ worktree · auto mode เมิน `Bash(pnpm dlx *)` · `CLAUDE_CODE_DISABLE_SHELL_HEAD_START` (v2.1.327) |
| 🛡️ **Auto mode บน Opus 4.6 / Sonnet 4.6 (3P)** | auto mode ใช้ได้กับ Opus 4.6 และ Sonnet 4.6 บน Bedrock, Agent Platform, Foundry และ Claude apps gateway · `/code-review` รายงานแค่ bug + การละเมิด CLAUDE.md (cleanup ไปใช้ `/simplify`) · `mcp_tool` hook รองรับ `"onFailure": "block"` · `deniedMcpServers` แบบ `claude.ai <name>` มีผลใน cloud session · `CLAUDE_CODE_DISABLE_DEFERRED_TOOL_RESUME` (v2.1.328) |
| 📋 **`/tasks` เห็นครบขึ้น** | `/tasks` แสดง scheduled task, wakeup ของ `/loop`, goal และ fork (กด `x` หยุด) · `/status` มีแถว "Marketplace auto-update" · `/mcp` มีแถว "Server message" · trust dialog บอกที่มาของ hook · Code Mode ใช้คู่ OTel events/metrics ได้ (v2.1.329) |
| 📊 **easel วาดกราฟในตัว** | mod `easel` วาดกราฟเมื่อขอและใต้ผล metrics ของ MCP (ปิดใน `/config`) · sign in องค์กรจาก Enterprise Admin Console · `/loop` และ scheduled task รันได้ 30 วัน · `rm` ที่เล็ง root/home/โฟลเดอร์งานขอ approval · VS Code `/fork`, `/workflows` + setting ใหม่ 3 ตัว · `CLAUDE_CODE_FULL_SIGN_IN_LINK` (v2.1.330) |
| 🧩 **Plugin `optionalDependencies`** | plugin manifest ระบุ `optionalDependencies` ได้ (ติดตั้งมาด้วย แต่ปิด/ถอนแยกได้) · Code Mode ใช้ได้บน Bedrock, Agent Platform, Foundry และ Claude Platform on AWS · `claude doctor` มีส่วน API connectivity · span `claude_code.llm_request` มี `gen_ai.*` · managed marketplace จะ auto-update โดย default ตั้งแต่ 30 พ.ย. 2026 · `CLAUDE_CODE_DISABLE_RESPONSE_COMPRESSION` (v2.1.331) |
| 🧠 **Skill จาก MCP server (beta)** | skill จาก MCP server แสดงเป็น `server:skill` ในเมนู `/` · hook event `PreSkillShellCommand` · `computer-use` เป็นชื่อ skill สงวนบน Mac · `sonnet` บน Agent Platform/Foundry = Sonnet 5.5 และ default บน Foundry เป็น Sonnet 5.5 · `--model default` step down แทน error · OTel event `assistant_response` · `/permissions` ปฏิเสธ rule ที่จะถูกข้าม · `VERTEX_REGION_CLAUDE_5_5_SONNET` (v2.1.332) |
| 🧩 **Mod API ชุดใหญ่ + built-in plugin** | `/code-review` ทำตาม `REVIEW.md` · แท็บ Built-in ใน `/plugin` และ `/stickers`/`/radio`/spinner tip ย้ายเป็น built-in plugin · `claude plugin validate` มีรายการ `Runs` · mod API ใหม่ (`$.session.load`, `ui.key`, `$.model.stream`, compare-and-set) · OTel `claude_code.plugin_event` · หยุด agent ตัวเดียวใน workflow · `--allowedTools`/`--tools` รับรายการเป็นค่าเดียว · `CLAUDE_CODE_STOP_HOOK_BLOCK_CAP` (v2.1.333) |
| 🔍 **ค้นหาใน `/model` + auto-compact ~400K** | ช่องค้นหาใน `/model` เมื่อมีเกิน 25 model · แถว Auto-compact window ใน `/config` · auto-compact ค่าเริ่มต้นราว 400K บน model 1M · `/code-review` ทำตาม `REVIEW.md` ระดับโฟลเดอร์ · `--desktop` บน Windows Arm · `claude gateway --check config` · key ใหม่ใน `modelPricing` · mod pane `placement: "full"` (v2.1.334) |
| 🌐 **`claude mcp add --web` + hook `Interrupt`** | เพิ่ม remote MCP server เป็น claude.ai connector จาก terminal · Tab completion สำหรับ argument ของ `/model`, `/effort`, `/mcp` ฯลฯ · `/access` · `/claude-api harness-audit` · คลิก path เพื่อดูไฟล์ · `/desktop` บน Linux · hook event `Interrupt` · การอนุมัติ computer use หมดอายุ · managed setting `disableWindowsBashCommandSplit` · mod `on()` ใน `session.start` (v2.1.335) |
| 🏢 **`allowedAdminConsoleOrgUUIDs` + ค้นหาใน `/help`** | managed setting ใหม่ใช้ settings องค์กร Enterprise Admin Console แต่ยังใช้ API key ได้ · hook และ status line จาก Admin Console · ค้นหาใน `/help` · แถวใหม่ใน `/status` · `/model` ซ่อน model ที่ปลดระวาง · mod `$.process.open` · `claude plugin validate` เตือนไฟล์ใน `bin/` · `BASH_DEFAULT_BACKGROUND_TIMEOUT_MS` · `CLAUDE_CODE_WEBFETCH_SILENCE_MS` (v2.1.336) |
| 🔌 **`/plugin install <git address>` + skill เบื้องหลัง** | ติดตั้ง plugin จาก address แบบ `git@`, `https://` หรือ `owner/repo` · "Run in background" สำหรับ skill ที่กำลังรัน (`background: false` เพื่อไม่ใช้) · `built_in` ในรายละเอียด MCP server ที่ hook ได้รับ · `claude -p` fail เมื่อ auto mode ตรวจ action ไม่ได้ · `allowedMcpServers` ไม่บล็อก Artifacts server · mod picture card และ `overflowY="scroll"` · `CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR` · `CLAUDE_CODE_DISABLE_TERMINAL_TITLE` (v2.1.337) |
| 🔐 **sandbox ไม่อ่าน login ที่บันทึกไว้ + `customHeadersHelper`** | คำสั่งใน sandbox ไม่อ่าน login ของ SSH/cloud ตาม default (`sandbox.credentials.preset`) · setting `customHeadersHelper` สำหรับ gateway · managed setting `lockedEffortLevel` · prompt สลับบัญชี + `--allow-account-switch` · `--callback-port` สำหรับ MCP sign-in · accept edits ถามก่อนทุก `mv` · `/plugin install <name>@<marketplace>` ติดตั้งทันที · Haiku 5.5 บน Bedrock/Vertex/Foundry · `CLAUDE_CODE_DISABLE_ACCOUNT_DIALOG`, `CLAUDE_CODE_GOOGLE_CREDENTIAL_HOSTS` (v2.1.341) |
| 🧭 **resume workflow + `/changelog` + auto mode ตรวจ Bash ใน sandbox** | กด `p` ใน `/workflows` เพื่อรัน workflow ที่ล้มเหลว/หยุดต่อ · `/release-notes` เปลี่ยนเป็น `/changelog` · `claude login` ชี้ไป `claude auth login` · managed `permissions.webFetchAllowRulesSkipAsk`, `sandbox.allowManagedExcludedCommandsOnly`, `sandbox.allowNewRepositories` · `sandbox.autoAllowBashIfSandboxed` ไม่อนุมัติใน auto mode แล้ว · Workforce Identity/Entra ID ใน `/login` · fast mode ใช้ usage credit · `model` + `context_window` ใน hook input · `claude mcp get` ซ่อน secret · `OTEL_LOG_SYSTEM_PROMPTS`, `CLAUDE_CODE_ENABLE_FINE_GRAINED_TOOL_STREAMING` (v2.1.346) |
| 🧪 **`/eval-builder` + อนุญาตสิ่งที่ auto mode บล็อก + Bash rule ไม่ครอบคลุม `xargs`** | `/eval-builder` (beta) ทดสอบ `/code-review` กับ pull request เก่า · `ctrl+x y` / `ctrl+x o` อนุญาต action ที่ auto mode บล็อก · ตัวตรวจที่ปฏิเสธการ `rm` โฟลเดอร์ home, ทั้งดิสก์ หรือโฟลเดอร์ระบบ · rule แบบ `Bash(rm *)` ไม่ครอบคลุมคำสั่งที่ `xargs` รัน (breaking) · `CLAUDE_CONFIG_DIR` ทำให้ instruction ใน `~/.claude` ไม่โหลด (breaking) · TLS ปฏิเสธ certificate ที่ไม่ใช่ CA (breaking) · sign-in ผ่าน managed `inferenceIdpOidc` · skill จาก MCP server บน cloud อื่นผ่าน `disableDirectMcpSkills` · `/remote-control <message>` · `/desktop` สำหรับบัญชี API key/Console · `$N` เป็นเลขหลักเดียวใน skill · `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS`, `CLAUDE_STREAM_IDLE_TIMEOUT_MS` (v2.1.347) |
| 📎 **`attachments` ใน hook + กู้คืน config + `/code-review` ที่คมขึ้น** | `attachments` ใน input ของ hook `UserPromptSubmit` · `CLAUDE_CODE_RESTORE_CONFIG_FROM_BACKUP` กู้ `~/.claude.json` ที่เสียหายใน `claude -p` · คำเตือนบน stderr เมื่อ managed hook ล้มเหลว · `/code-review` มองหา bug ที่หลุดรอดและซ่อน finding เล็กน้อย (`--include-nits`, `--include-pre-existing`) · `Shift+Left` / `Ctrl+]` เลือกข้อความและเปิด link ใน fullscreen · คำสั่งที่มี pipe อนุญาตทั้ง session ได้หลัง auto mode บล็อก · ตัวตรวจบน Windows ที่ปฏิเสธการ `rm` โฟลเดอร์ home ใน Git Bash · `MEMORY.md` ไม่ใช่คำสั่งเคร่งครัดแล้ว · OpenTelemetry ระบุชื่อ plugin ของ third-party (`OTEL_LOG_TOOL_DETAILS=0` เพื่อไม่ให้มีชื่อ) · Artifact ได้ถึง 23 MiB (v2.1.348) |
| 🤖 **subagent พร้อมกัน 64 ตัว + event จาก MCP server + plugin Claude Platform** | subagent รันพร้อมกันได้ 64 ตัวต่อ session (เดิม 20 · เครื่องที่มีหน่วยความจำไม่เกิน 4 GB ได้ 32) · subscribe event จาก MCP server (beta แบบ opt-in) · plugin Claude Platform ค้นเอกสาร Claude API · prompt ให้ sign in MCP ระหว่าง tool call · `CLAUDE_CODE_WEB_SEARCH_MODEL` เลือก model ค้นเว็บ · sandbox ถามเรื่อง network หลังจบ turn (`Ctrl+X O` / `Ctrl+X Y`) · คำสั่ง `sleep` นาน ๆ ไม่ถูกบล็อกแล้ว · `git status`/`diff`/`log` ถามก่อนเมื่อ trust แค่โฟลเดอร์ย่อยของ repository · plugin ที่ยังไม่ได้ติดตั้งใน `enabledPlugins` ของโปรเจกต์ไม่โหลดเอง · OpenTelemetry `api_request` หนึ่ง event ต่อการลองหนึ่งครั้ง (v2.1.349–350) |
| 🥞 **`/code-review --stack` + กฎ MCP ระดับ parameter + `pluginRedirects`** | `/code-review --stack` รีวิว branch ที่ซ้อนกันในรันเดียว · กฎ deny/ask เช่น `mcp__github__create_pull_request(repo:acme*)` · managed setting `pluginRedirects` · `/diff` แยกแท็บตาม repo · `sandbox.network.allowLocalPorts` · fast mode บน Claude Models on Google Cloud · `OTEL_LOG_TOOL_NAMES` · ถอด XAA sign-in ของ MCP (v2.1.352) |
| 🧩 **Skills จาก MCP server GA + `ctrl+x d` + `onFailure` ของ `mcp_tool` hook** | Skills จาก MCP server เป็น GA · `earlier_results` ใน `claude -p --output-format json` · `ctrl+x d` ปฏิเสธ site/คำสั่งที่ถูกบล็อก · auto mode เห็นกฎบล็อกใน settings · `"onFailure": "continue"` ของ `mcp_tool` hook · Mods `$.mcp.call` `{ asApp: true }` · คำเตือนปลดระวาง Opus 4.1 · `CLAUDE_CODE_IMAGE_THUMBNAILS` / `CLAUDE_CODE_DIM_BEHIND_DIALOGS` / `CLAUDE_CODE_SHOW_HIDDEN_CHARACTERS` (v2.1.353) |
| 🚀 **Opus 5.6 + Sonnet 5.6 เป็น default + ส่งไฟล์ให้ connector** | `claude-opus-5-6` / `claude-sonnet-5-6` เป็น default Opus/Sonnet (effort เริ่มที่ medium) · ส่งไฟล์ในเครื่องให้ connector และบันทึกไฟล์จาก connector ลง `connector-downloads` · `Shift+Up/Down` ปรับ effort · `sandbox.filesystem.ask` · `/goal` รับได้ 8,000 ตัวอักษร · `mcp_tool` hook retry แทนบล็อก · ยกเลิก `SubagentStop` บล็อก structured output · plugin จาก npm ต้องใช้ npm 7+ · `CLAUDE_CODE_HORIZONTAL_SCROLL` / `VERTEX_REGION_CLAUDE_5_6_OPUS` / `VERTEX_REGION_CLAUDE_5_6_SONNET` (v2.1.354) |
| 🪟 **Windows: auto mode ตรวจ `rm` ที่เป้าหมายไม่ชัด** | ใน Git Bash คำสั่ง `rm` ที่ไม่ได้เขียนเป้าหมายไว้ตรง ๆ จะถูก auto mode ตรวจให้ แทนการถามหรือปฏิเสธ (v2.1.358) |

> 📋 ดูครบทุกเวอร์ชันใน [`CHANGELOG.md`](./CHANGELOG.md) — คู่มืออ้างอิง Claude Code `v2.1.358` (manual `v1.135.0`)

---

## ✨ ทำไมต้องคู่มือนี้

<table>
<tr>
<td width="33%" align="center" valign="top">

### 🇹🇭 ไทยเต็มร้อย
อธิบายทุกอย่างเป็นภาษาไทย พร้อมตัวอย่างจริง — ไม่ต้องเดาศัพท์เทคนิค

</td>
<td width="33%" align="center" valign="top">

### 📚 ครบ 41 บท
5,000+ บรรทัด ตั้งแต่ติดตั้ง ยัน Hooks · MCP · Agent Teams

</td>
<td width="33%" align="center" valign="top">

### 🔄 อัปเดตสด
ตรงกับ Claude Code **v2.1.358** + โมเดล Fable 5.2 / Opus 5.6 / Sonnet 5.6 / Haiku 5.5

</td>
</tr>
<tr>
<td align="center" valign="top">

### 🧠 พร้อม Obsidian
41 atomic notes + graph view — clone แล้วเปิดเป็น vault ได้ทันที

</td>
<td align="center" valign="top">

### 🎯 มีโปรเจกต์จริง
ProjectEx + ProjectEx2 — โค้ดรันได้ + config ครบทุก feature

</td>
<td align="center" valign="top">

### 🌗 สองภาษา
TH + EN สลับได้ทุกหน้า อ่านสบายทั้งคู่

</td>
</tr>
</table>

---

## 📚 Documentation Modes

อ่านคู่มือได้ 2 รูปแบบ — เลือกตามสไตล์ของคุณ:

| โหมด | ลักษณะ | เหมาะสำหรับ | เริ่มที่ |
|------|--------|------------|---------|
| 📄 **Single-page** | ไฟล์เดียวยาวต่อภาษา (3,300+ บรรทัด) | อ่านไล่ลำดับ, ค้นหา (Ctrl+F), แชร์ลิงก์เดียว | [`Claude-Code-Guide-TH.md`](./Claude-Code-Guide-TH.md) · [`Claude-Code-Guide-EN.md`](./Claude-Code-Guide-EN.md) |
| 🧠 **Atomic / Obsidian-friendly** | 41 โน้ตเล็กต่อภาษา + frontmatter + wikilinks | เปิดใน Obsidian ดู Graph View, เลือกอ่านเฉพาะหัวข้อ | [`docs/th/README.md`](./docs/th/README.md) · [`docs/en/README.md`](./docs/en/README.md) |

> โฟลเดอร์ `docs/` แยกแต่ละหัวข้อเป็นโน้ตเล็ก ๆ พร้อม YAML frontmatter, tags, aliases, related และ wikilink ระหว่างหัวข้อ — เปิดทั้งโฟลเดอร์เป็น vault ใน Obsidian เพื่อใช้งาน Graph/Backlink ได้ทันที

### 🪨 เปิดเป็น Obsidian Vault ทันที

Repo นี้แถม `.obsidian/` มาด้วย — clone แล้วเปิดเป็น vault ได้เลยโดยไม่ต้องตั้งค่าใหม่:

```bash
git clone https://github.com/iDevGIS/CLAUDE-CODE-MANUAL.git
# Obsidian → Open folder as vault → เลือกโฟลเดอร์ที่ clone
```

มาให้แล้ว: **core plugins** ที่จำเป็น (Graph, Backlinks, Outline, Tag pane, Properties, Bookmarks) + **graph view** ที่ปรับแต่งไว้สำหรับโครงสร้างคู่มือ (linkDistance, repelStrength, scale)

ส่วน `workspace.json` (state ของ pane/tab/cursor ส่วนตัว) ถูก exclude ใน `.gitignore` ไว้แล้ว — แต่ละคนจะมีของตัวเอง

---

## 📖 เกี่ยวกับ

Repo นี้เป็น **คู่มือภาษาไทยและอังกฤษ** สำหรับใช้งาน [Claude Code](https://docs.claude.com/claude-code) — เครื่องมือ CLI อย่างเป็นทางการจาก Anthropic ที่ช่วยนักพัฒนาในการเขียนโค้ด แก้บัก รีแฟคเตอร์ และจัดการโปรเจกต์ด้วย AI

เนื้อหารวมทั้งหมด **5,000+ บรรทัด** แบ่งเป็น **26 หัวข้อหลัก + 15 atomic notes พิเศษ** (ชุดมือใหม่ 4 บท, Deep Dives 3 บท, Tutorial 3 ตอน, Cookbook 40+ recipes, Cost Management, Security, Use Cases, Tool Comparisons) พร้อมตัวอย่าง CLI, config, และ flow การทำงานจริง

> **Claude Code Version:** `2.1.358`
> _เนื้อหาในคู่มืออ้างอิงจาก Claude Code เวอร์ชันนี้ — feature/flag/command บางส่วนอาจเปลี่ยนใน version ใหม่กว่า_

📕 **อ่านคู่มือเต็ม:**
- 🇹🇭 ภาษาไทย → [`Claude-Code-Guide-TH.md`](./Claude-Code-Guide-TH.md)
- 🇬🇧 English → [`Claude-Code-Guide-EN.md`](./Claude-Code-Guide-EN.md)

---

## 🚀 เริ่มต้นเร็ว

```bash
# ติดตั้ง Claude Code (ต้องมี Node.js 18+)
npm install -g @anthropic-ai/claude-code

# เข้าโปรเจกต์ของคุณ
cd your-project

# เริ่มใช้งาน
claude
```

> ครั้งแรกระบบจะให้ login ผ่านเบราว์เซอร์ หรือใช้ API Key จาก [Anthropic Console](https://console.anthropic.com)

---

## 🎯 ตัวอย่างโปรเจกต์ (ProjectEx)

อยากเห็น Claude Code ทำงานจริงตั้งแต่ `claude` ครั้งแรกจนถึง `git commit`? โฟลเดอร์ [`ProjectEx/`](./ProjectEx/) มีตัวอย่างพร้อมใช้:

| สิ่งที่อยู่ใน ProjectEx | รายละเอียด |
|---|---|
| 🛠️ **Todo CLI App** | โค้ดรันได้จริง zero dependencies — `index.js` + `lib/todo.js` + 5 tests (`node:test`) |
| ⚙️ **Claude Config Pack** | ตัวอย่าง `CLAUDE.md`, `.claude/settings.json` (permissions + PostToolUse hook), slash command `/test-all`, subagent `reviewer` |
| 📊 **Walkthrough Decks** | สไลด์ 12 หน้า TH + EN ([`TH.pptx`](./ProjectEx/ProjectEx-Walkthrough-TH.pptx) · [`EN.pptx`](./ProjectEx/ProjectEx-Walkthrough-EN.pptx)) |
| 🖼️ **Screenshots** | 7 รูป mockup ประกอบสไลด์ (regen ได้ด้วย Python) |
| 🔧 **Build Scripts** | `_build/make_screenshots.py` + `make_pptx.py` regenerate ได้ |

**ลองรันใน 30 วินาที:**

```bash
cd ProjectEx/todo-app
node index.js add "buy milk"
node index.js list
npm test
```

> 📥 อ่านรายละเอียดเต็มที่ [`ProjectEx/README.md`](./ProjectEx/README.md)

---

## 🚀 ตัวอย่างขั้นสูง (ProjectEx2)

อยากเห็น Claude Code ครบทุก feature ในโปรเจกต์ขนาดกลางจริง ๆ? โฟลเดอร์ [`ProjectEx2/`](./ProjectEx2/) คือ **showcase ขั้นสูง**:

| สิ่งที่อยู่ใน ProjectEx2 | รายละเอียด |
|---|---|
| 🌊 **TaskFlow App** | CLI + HTTP API (Node.js zero-deps) — 25 tests, 6 modules |
| 🧠 **CLAUDE.md hierarchy** | root + nested (`src/CLAUDE.md`) แสดง memory แบบหลายระดับ |
| 🪝 **Hooks ครบทุก lifecycle** | 7 events: SessionStart / UserPromptSubmit / Pre-Post ToolUse / Notification / Stop / SubagentStop |
| ⚙️ **Slash commands × 6** | `/test` `/lint` `/review` `/security-scan` `/release` `/docs` |
| 🤖 **Subagents × 4** | reviewer, tester, security, docs-writer (พร้อม system prompt + tool list) |
| 🎨 **Skill + Output Style + Status Line** | commit-formatter / senior-engineer / custom bash statusline |
| 🔌 **MCP + Plugin** | `mcp.json` 4 servers + standalone `plugin-example/` ที่ install แยก |
| 🤖 **Headless + Cron** | `claude -p` ใน CI + scheduled summary script |
| 📚 **12 Walkthroughs** | atomic notes ครบทุกหัวข้อ (Obsidian-friendly) |

**Feature → file map ครบ:** [`ProjectEx2/FEATURE-MATRIX.md`](./ProjectEx2/FEATURE-MATRIX.md)

```bash
cd ProjectEx2/taskflow
node src/cli/index.js add "ลอง ProjectEx2" --priority high
npm test                # 25/25 pass
claude                  # ดู hooks + statusline + output style ทำงาน
```

> 📥 รายละเอียดเต็ม [`ProjectEx2/README.md`](./ProjectEx2/README.md)

---

## 📚 สารบัญคู่มือ

<details>
<summary><b>📖 กดดูสารบัญทั้ง 41 บท</b> — มือใหม่ · พื้นฐาน · ตั้งค่า · ขั้นสูง · ใช้งานจริง · Deep Dives · Tutorial · Cookbook</summary>

<br/>

### 🔰 สำหรับมือใหม่สุด ๆ (Absolute Beginners)

| # | หัวข้อ (TH) | Topic (EN) |
|---|--------|--------|
| 35 | [อภิธานศัพท์ฉบับบ้าน ๆ](./docs/th/35-glossary.md) | [Glossary — Plain-Language Terms](./docs/en/35-glossary.md) |
| 36 | [เริ่มจากศูนย์ จับมือทำ](./docs/th/36-zero-to-first-win.md) | [Zero to First Win](./docs/en/36-zero-to-first-win.md) |
| 37 | [FAQ มือใหม่ — ติดตรงไหน เริ่มตรงนี้](./docs/th/37-beginner-faq.md) | [Beginner FAQ — Stuck? Start Here](./docs/en/37-beginner-faq.md) |
| 38 | [การ์ดสรุปฉบับพกพา](./docs/th/38-cheat-sheet.md) | [Pocket Cheat Sheet](./docs/en/38-cheat-sheet.md) |

### พื้นฐาน / Basics
| # | หัวข้อ (TH) | Topic (EN) |
|---|--------|--------|
| 1 | [การติดตั้งและเริ่มต้นใช้งาน](./Claude-Code-Guide-TH.md#1-การติดตั้งและเริ่มต้นใช้งาน) | [Installation and Getting Started](./Claude-Code-Guide-EN.md#1-installation-and-getting-started) |
| 2 | [คำสั่ง CLI และ Flags](./Claude-Code-Guide-TH.md#2-คำสั่ง-cli-และ-flags) | [CLI Commands and Flags](./Claude-Code-Guide-EN.md#2-cli-commands-and-flags) |
| 3 | [Slash Commands](./Claude-Code-Guide-TH.md#3-slash-commands-คำสั่งลัด) | [Slash Commands](./Claude-Code-Guide-EN.md#3-slash-commands) |
| 4 | [คีย์ลัด (Keyboard Shortcuts)](./Claude-Code-Guide-TH.md#4-คีย์ลัด-keyboard-shortcuts) | [Keyboard Shortcuts](./Claude-Code-Guide-EN.md#4-keyboard-shortcuts) |

### การตั้งค่า / Configuration
| # | หัวข้อ (TH) | Topic (EN) |
|---|--------|--------|
| 5 | [ระบบ Permission](./Claude-Code-Guide-TH.md#5-ระบบ-permission-สิทธิ์การเข้าถึง) | [Permission System](./Claude-Code-Guide-EN.md#5-permission-system) |
| 6 | [Configuration](./Claude-Code-Guide-TH.md#6-การตั้งค่า-configuration) | [Configuration](./Claude-Code-Guide-EN.md#6-configuration) |
| 7 | [CLAUDE.md - คำสั่งถาวรของโปรเจกต์](./Claude-Code-Guide-TH.md#7-claudemd---คำสั่งถาวรสำหรับโปรเจกต์) | [CLAUDE.md - Persistent Project Instructions](./Claude-Code-Guide-EN.md#7-claudemd---persistent-project-instructions) |
| 8 | [ระบบ Memory](./Claude-Code-Guide-TH.md#8-ระบบ-memory-ความจำ) | [Memory System](./Claude-Code-Guide-EN.md#8-memory-system) |

### ฟีเจอร์ขั้นสูง / Advanced Features
| # | หัวข้อ (TH) | Topic (EN) |
|---|--------|--------|
| 9 | [MCP Servers](./Claude-Code-Guide-TH.md#9-mcp-servers-model-context-protocol) | [MCP Servers](./Claude-Code-Guide-EN.md#9-mcp-servers-model-context-protocol) |
| 10 | [Hooks (Event Handler)](./Claude-Code-Guide-TH.md#10-hooks-ระบบ-event-handler) | [Hooks (Event Handler System)](./Claude-Code-Guide-EN.md#10-hooks-event-handler-system) |
| 11 | [Skills (คำสั่งที่สร้างเอง)](./Claude-Code-Guide-TH.md#11-skills-คำสั่งที่สร้างเอง) | [Skills (Custom Commands)](./Claude-Code-Guide-EN.md#11-skills-custom-commands) |
| 12 | [Subagents](./Claude-Code-Guide-TH.md#12-subagents-ตัวช่วยเฉพาะทาง) | [Subagents](./Claude-Code-Guide-EN.md#12-subagents-specialized-helpers) |
| 13 | [Agent Teams](./Claude-Code-Guide-TH.md#13-agent-teams-ทีม-ai) | [Agent Teams](./Claude-Code-Guide-EN.md#13-agent-teams) |
| 14 | [การจัดการ Context](./Claude-Code-Guide-TH.md#14-การจัดการ-context) | [Context Management](./Claude-Code-Guide-EN.md#14-context-management) |

### การใช้งานจริง / Real-World Usage
| # | หัวข้อ (TH) | Topic (EN) |
|---|--------|--------|
| 15 | [Git Integration](./Claude-Code-Guide-TH.md#15-git-integration) | [Git Integration](./Claude-Code-Guide-EN.md#15-git-integration) |
| 16 | [Headless Mode](./Claude-Code-Guide-TH.md#16-headless-mode-โหมดอัตโนมัติ) | [Headless Mode](./Claude-Code-Guide-EN.md#16-headless-mode) |
| 17 | [IDE Integration](./Claude-Code-Guide-TH.md#17-ide-integration) | [IDE Integration](./Claude-Code-Guide-EN.md#17-ide-integration) |
| 18 | [Plugins](./Claude-Code-Guide-TH.md#18-plugins-ปลั๊กอิน) | [Plugins](./Claude-Code-Guide-EN.md#18-plugins) |
| 19 | [Session Management](./Claude-Code-Guide-TH.md#19-session-management) | [Session Management](./Claude-Code-Guide-EN.md#19-session-management) |
| 20 | [Scheduled Tasks](./Claude-Code-Guide-TH.md#20-scheduled-tasks-งานตั้งเวลา) | [Scheduled Tasks](./Claude-Code-Guide-EN.md#20-scheduled-tasks) |

### Reference
| # | หัวข้อ (TH) | Topic (EN) |
|---|--------|--------|
| 21 | [ฟีเจอร์พิเศษอื่น ๆ](./Claude-Code-Guide-TH.md#21-ฟีเจอร์พิเศษอื่น-ๆ) | [Other Special Features](./Claude-Code-Guide-EN.md#21-other-special-features) |
| 22 | [โครงสร้างไดเรกทอรี](./Claude-Code-Guide-TH.md#22-โครงสร้างไดเรกทอรี) | [Directory Structure](./Claude-Code-Guide-EN.md#22-directory-structure) |
| 23 | [Environment Variables](./Claude-Code-Guide-TH.md#23-environment-variables) | [Environment Variables](./Claude-Code-Guide-EN.md#23-environment-variables) |
| 24 | [การแก้ปัญหาเบื้องต้น](./Claude-Code-Guide-TH.md#24-การแก้ปัญหาเบื้องต้น) | [Basic Troubleshooting](./Claude-Code-Guide-EN.md#24-basic-troubleshooting) |
| 25 | [เคล็ดลับและแนวทางปฏิบัติที่ดี](./Claude-Code-Guide-TH.md#25-เคล็ดลับและแนวทางปฏิบัติที่ดี) | [Tips and Best Practices](./Claude-Code-Guide-EN.md#25-tips-and-best-practices) |
| 26 | [จำลอง Flow การทำงานจริง](./Claude-Code-Guide-TH.md#26-จำลอง-flow-การทำงานจริง) | [Real-World Workflow Simulations](./Claude-Code-Guide-EN.md#26-real-world-workflow-simulations) |

> ⚠️ **Note:** EN anchor links เป็นการประมาณจาก heading EN ที่ sub-agent แปล — ถ้า GitHub render แล้ว link พัง ผมแก้ให้ได้

### 🔎 เจาะลึก (Deep Dives)

| # | หัวข้อ (TH) | Topic (EN) |
|---|--------|--------|
| 39 | [Dynamic Workflows & ultracode](./docs/th/39-dynamic-workflows.md) | [Dynamic Workflows & ultracode](./docs/en/39-dynamic-workflows.md) |
| 40 | [Claude in Chrome (สั่งงานเบราว์เซอร์)](./docs/th/40-claude-in-chrome.md) | [Claude in Chrome (Browser Automation)](./docs/en/40-claude-in-chrome.md) |
| 41 | [Background Sessions & claude agents](./docs/th/41-background-agents.md) | [Background Sessions & claude agents](./docs/en/41-background-agents.md) |

### 🎓 Tutorial (เริ่มจากศูนย์ → ใช้เป็น)

| # | หัวข้อ (TH) | Topic (EN) |
|---|--------|--------|
| 27 | [Day 1: Hello World (30 นาทีแรก)](./docs/th/27-tutorial-day1-hello-world.md) | [Day 1: Hello World (First 30 Minutes)](./docs/en/27-tutorial-day1-hello-world.md) |
| 28 | [Day 2: สร้าง Todo App ใน 1 ชั่วโมง](./docs/th/28-tutorial-day2-first-project.md) | [Day 2: Build a Todo App in 1 Hour](./docs/en/28-tutorial-day2-first-project.md) |
| 29 | [Day 3: Power User Tricks](./docs/th/29-tutorial-day3-power-user.md) | [Day 3: Power User Tricks](./docs/en/29-tutorial-day3-power-user.md) |

### 📖 Cookbook & Use Cases

| # | หัวข้อ (TH) | Topic (EN) |
|---|--------|--------|
| 30 | [Cookbook (40+ Recipes)](./docs/th/30-cookbook-recipes.md) | [Cookbook (40+ Recipes)](./docs/en/30-cookbook-recipes.md) |
| 33 | [Use Cases & เปรียบเทียบเข้าใจง่าย](./docs/th/33-use-cases-analogies.md) | [Use Cases & Easy-to-Understand Comparisons](./docs/en/33-use-cases-analogies.md) |
| 34 | [Claude Code vs Cursor vs Copilot vs Aider](./docs/th/34-comparison-tools.md) | [Claude Code vs Cursor vs Copilot vs Aider](./docs/en/34-comparison-tools.md) |

### 🛡️ Production Ready

| # | หัวข้อ (TH) | Topic (EN) |
|---|--------|--------|
| 31 | [จัดการ Cost & Token](./docs/th/31-cost-management.md) | [Cost & Token Management](./docs/en/31-cost-management.md) |
| 32 | [Security & Privacy Best Practices](./docs/th/32-security-best-practices.md) | [Security & Privacy Best Practices](./docs/en/32-security-best-practices.md) |

> 💡 หัวข้อ 27-34 มีเฉพาะใน Atomic Notes (Obsidian-friendly) เท่านั้น — เปิดผ่าน [`docs/th/README.md`](./docs/th/README.md) หรือ [`docs/en/README.md`](./docs/en/README.md) เพื่อดู graph view เต็ม

---

</details>

## 💡 เหมาะสำหรับใคร

- 🆕 **มือใหม่** ที่อยากเริ่มต้นใช้ Claude Code แต่หาเอกสารภาษาไทยไม่เจอ
- 👨‍💻 **นักพัฒนา** ที่อยากเข้าใจ Hooks, Skills, MCP เพื่อปรับแต่งให้เข้ากับ workflow
- 🤖 **AI Engineer** ที่อยากสร้าง Agent Teams หรือ Subagents เฉพาะทาง
- 🏢 **ทีมพัฒนา** ที่อยากใช้ CLAUDE.md เป็นมาตรฐานของโปรเจกต์

---

## 🔗 ลิงก์ที่เกี่ยวข้อง

- 📘 [Claude Code Official Docs](https://docs.claude.com/claude-code)
- 💬 [Anthropic Console](https://console.anthropic.com)
- 🐛 [Claude Code Issues (GitHub)](https://github.com/anthropics/claude-code/issues)
- 📝 [Changelog](./CHANGELOG.md)

---

## 🤝 Contribute

เจอข้อผิดพลาด หรืออยากเพิ่มเนื้อหา? เปิด Issue หรือส่ง Pull Request ได้เลย

---

## 📄 License

เนื้อหาในคู่มือนี้เผยแพร่เพื่อการศึกษา สามารถนำไปใช้และดัดแปลงต่อได้
