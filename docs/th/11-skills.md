---
title: "Skills (คำสั่งที่สร้างเอง)"
section: 11
lang: th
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

# Skills (คำสั่งที่สร้างเอง)

### ประโยชน์และ Use Cases

> **ทำไมต้องใช้ Skills?**
>
> Skills ทำให้คุณ **สอน Claude ให้ทำงานซ้ำ ๆ ได้อย่างสม่ำเสมอ** — แทนที่จะพิมพ์คำสั่งยาว ๆ ทุกครั้ง คุณสร้าง Skill ครั้งเดียว แล้วเรียกด้วย `/ชื่อ-skill` ได้ตลอดไป

**Use Cases:**

| Skill | สถานการณ์ | ผลลัพธ์ |
|-------|----------|--------|
| **`/deploy`** | Deploy แอปทุกสัปดาห์ | พิมพ์ `/deploy staging` → Claude รัน Test, Build, Deploy, Health Check ให้ครบวงจร ไม่ลืมขั้นตอนใด |
| **`/new-component`** | สร้าง React Component บ่อย ๆ | พิมพ์ `/new-component UserCard` → Claude สร้างไฟล์ Component, Style, Test, Story ตาม Template ของทีม |
| **`/db-migrate`** | สร้าง Database Migration | พิมพ์ `/db-migrate add_email_to_users` → Claude สร้าง Migration File, เขียน Up/Down, รัน Migration |
| **`/hotfix`** | แก้ Bug ด่วนบน Production | พิมพ์ `/hotfix` → Claude สร้าง Branch จาก main, แก้ Bug, รัน Test, สร้าง PR อัตโนมัติ |
| **`/api-endpoint`** | สร้าง API Endpoint ใหม่ | พิมพ์ `/api-endpoint GET /users/:id` → Claude สร้าง Route, Controller, Service, Validator, Test ครบ |
| **`/changelog`** | สร้าง Release Notes | พิมพ์ `/changelog v2.1.0` → Claude อ่าน Git Log แล้วสร้าง Changelog ที่จัดหมวดหมู่สวยงาม |
| **`/status`** | ดูสถานะโปรเจกต์เร็ว ๆ** | พิมพ์ `/status` → เห็น Branch, Commit ล่าสุด, จำนวนไฟล์ที่เปลี่ยน, สถานะ CI |
| **`/translate`** | แปลภาษาในโปรเจกต์ i18n | พิมพ์ `/translate th` → Claude แปลไฟล์ภาษาทั้งหมดเป็นภาษาไทย |

**ตัวอย่างสถานการณ์จริง:**

```
ก่อนมี Skill "/deploy":
  1. npm run test           ← ต้องรันเอง
  2. npm run build:prod     ← ต้องจำคำสั่ง
  3. aws s3 sync ...        ← ต้องจำ Bucket
  4. aws cloudfront ...     ← ต้องจำ Distribution ID
  5. curl health-check      ← ต้องจำ URL
  → 5 ขั้นตอน ใช้เวลา 15 นาที ผิดพลาดได้ง่าย

หลังมี Skill "/deploy":
  1. พิมพ์ /deploy production
  → Claude ทำทั้ง 5 ขั้นตอนให้ ใช้เวลา 2 นาที ไม่ผิดพลาด
```

### Skills คืออะไร?

คำสั่งที่ผู้ใช้สร้างเอง ใช้เรียกด้วย `/ชื่อ-skill` หรือ Claude เรียกใช้อัตโนมัติ

### ตำแหน่งเก็บ Skills

| ตำแหน่ง | ขอบเขต |
|---------|--------|
| `~/.claude/skills/<name>/SKILL.md` | ส่วนตัว ใช้ได้ทุกโปรเจกต์ |
| `.claude/skills/<name>/SKILL.md` | โปรเจกต์ (commit ร่วมกับทีม) |
| `<plugin>/skills/<name>/SKILL.md` | จาก Plugin |

### สร้าง Skill พื้นฐาน

**ไฟล์ `.claude/skills/deploy/SKILL.md`:**

```markdown
---
name: deploy
description: Deploy แอปพลิเคชันไปยัง Production
disable-model-invocation: true
---

ทำตามขั้นตอนเหล่านี้:

1. รัน Test Suite ให้ผ่านทั้งหมด
2. Build แอปพลิเคชัน
3. Deploy ไปยัง Production
4. ตรวจสอบ Health Checks
```

ใช้งาน: พิมพ์ `/deploy` ในเซสชัน

### Frontmatter Options

```yaml
---
name: skill-name                    # ชื่อคำสั่ง
description: "ทำอะไร"                # เมื่อไหร่ที่ Claude ควรใช้
when_to_use: "ตัวกระตุ้นเพิ่มเติม"    # คำกระตุ้นเพิ่ม
argument-hint: "[file] [action]"    # คำแนะนำ Argument
disable-model-invocation: true      # เฉพาะผู้ใช้เรียก (ไม่ให้ Claude เรียกเอง)
user-invocable: false               # เฉพาะ Claude เรียก
allowed-tools: "Read,Bash"          # อนุมัติเครื่องมือล่วงหน้า
model: claude-opus-5                # Override โมเดล
effort: high                        # Override Effort
context: fork                       # รันใน Subagent
agent: Explore                      # ประเภท Agent
paths:                              # จำกัดเฉพาะไฟล์บางประเภท
  - "src/**/*.ts"
---
```

### Skill พร้อม Arguments

```markdown
---
name: deploy
description: Deploy ไปยัง Environment ที่ระบุ
---

Deploy ไปยัง $ARGUMENTS:

1. Build แอป
2. Deploy ไปยัง $ARGUMENTS
3. ตรวจสอบ Health Check

Environment ที่ใช้: $0
ตัวเลือกเพิ่ม: $1
```

ใช้งาน: `/deploy staging --verbose` → `$0` = staging, `$1` = --verbose

### Shell Injection ใน Skill

```markdown
---
name: status
---

สถานะปัจจุบัน:
- Branch: !`git rev-parse --abbrev-ref HEAD`
- Commit ล่าสุด: !`git log -1 --oneline`
- ไฟล์ที่เปลี่ยนแปลง: !`git status --short | wc -l`
```

คำสั่ง Shell จะถูกรันก่อนที่ Claude จะเห็นเนื้อหา

### ไฟล์ประกอบ

```
my-skill/
├── SKILL.md          # ไฟล์หลัก
├── template.md       # Template
├── examples.md       # ตัวอย่าง Output
└── scripts/
    └── validate.sh   # Script ช่วยเหลือ
```

อ้างอิงใน SKILL.md: `ดูตัวอย่างที่ [examples.md](examples.md)`

### 🆕 ใหม่ใน v2.1.191

- skill/plugin ที่วางใน `.claude/skills` จะถูก **โหลดอัตโนมัติ** (ไม่ต้องผ่าน marketplace) สร้างโครงด้วย `claude plugin init <name>`
- `.claude/skills` แบบ nested จะโหลดเมื่อทำงานกับไฟล์ในนั้น; ถ้าชื่อชนกัน skill ที่ซ้อนอยู่จะแสดงเป็น `<dir>:<name>` เพื่อให้ใช้ได้ทั้งคู่
- คีย์ frontmatter รับทั้ง kebab-case, snake_case, camelCase (`display-name`, `default-enabled`, `fallback`, `metadata.*`)
- ใช้ `\$` เพื่อใส่ `$` ตรง ๆ หน้าตัวเลขใน command body
- ซ่อน bundled skills ด้วย `disableBundledSkills` / `CLAUDE_CODE_DISABLE_BUNDLED_SKILLS`

### 🆕 ใหม่ใน v2.1.218

- **skill แบบ `context: fork` รันใน background เป็นค่าเริ่มต้นแล้ว** — ปิดเฉพาะ skill ได้ด้วย `background: false` ใน frontmatter
- **frontmatter boolean ยืดหยุ่นขึ้น** — boolean ใน frontmatter ของ skill/plugin รับ `yes`/`no`/`on`/`off`/`1`/`0` (ไม่สนตัวพิมพ์) เพิ่มจาก `true`/`false`

### 🆕 ใหม่ใน v2.1.221

- **skill `claude-api` มี subcommand `prompt-audit`** — ใช้ตรวจ prompt และคำอธิบาย tool ว่ายังเขียนตามแพตเทิร์นของโมเดลรุ่นเก่าอยู่หรือไม่
- **path `skills` ของ plugin ใส่ `"."` ได้แล้ว** — ชี้ไปที่ root ของ plugin ได้ตรง ๆ และข้อความ validation error ของ `SKILL.md` ที่อยู่ระดับ root ก็แนะนำวิธีนี้ให้ด้วย
- **skill ที่ชื่อชนกับ built-in ใช้ในโหมด headless ได้แล้ว** — skill จาก plugin/องค์กรที่ตั้งชื่อทับ built-in ของ terminal (เช่น `/help`, `/feedback`) กลับมาเรียกใช้ได้ใน session แบบ non-interactive

### 🆕 ใหม่ใน v2.1.222

- **skill ที่ตั้ง `disable-model-invocation` จะไม่ถูกทำเลียนแบบ** — เมื่อ Claude พยายามเรียก skill ที่ตั้ง `disable-model-invocation` ระบบจะบอกให้ Claude ขอให้เราสั่ง skill นั้นเอง แทนที่จะไปทำ workflow ของ skill เลียนแบบเอง

### 🆕 ใหม่ใน v2.1.228

- **skill ที่ sync มาจาก claude.ai ถูกจำกัดสิทธิ์แล้ว** — บัง command ในเครื่องเราหรือ MCP prompt ไม่ได้อีกต่อไป, คำอธิบายถูก sanitize และติดป้ายว่ามาจากการ sync, และเนื้อ skill พวกนี้จะ**ไม่**รันคำสั่ง `!` หรือ expand ไฟล์ด้วย `@` บนเครื่องเรา

### 🆕 ใหม่ใน v2.1.233

- **`claude plugin validate` ตรวจโฟลเดอร์ `.claude/skills` เปล่า ๆ ได้แล้ว** — ตรวจ skill ที่ไม่ได้ห่อเป็น plugin ด้วย และรายงานไฟล์ SKILL.md ที่ frontmatter parse ไม่ผ่าน

### 🆕 ใหม่ใน v2.1.261

- **`/skill-doctor`** — แสดงว่า skill ที่โหลดอยู่ตัวไหนไม่ถูกเรียกใช้ และแต่ละตัวกิน context ไปเท่าไหร่ จะได้ตัด (prune) ได้ถูกตัว ดู [[03-slash-commands]]

### 🆕 ใหม่ใน v2.1.275

- **skill ที่เปิดใช้บน claude.ai sync ลงเทอร์มินัล** — session ที่ sign in ด้วยบัญชี Claude นั้นจะดึง skill ที่เปิดไว้ในบัญชี claude.ai มาใช้ ถ้าไม่ต้องการให้ตั้ง `syncClaudeAiSkills: false` ดู [[06-configuration]]

### 🆕 ใหม่ใน v2.1.282

- **namespace `anthropic-skills` และ `claude-ai` สงวนไว้ให้ skill ที่ sync มา** — โฟลเดอร์ skill, ไฟล์ command และ workflow command ที่อยู่ใน namespace สองชื่อนี้จะไม่ถูกโหลดอีกต่อไป · plugin ที่ตั้งชื่อแบบนี้ยังโหลดได้ แต่ถ้าชื่อชนกันจะยอมให้ skill ที่ sync มาก่อน · MCP server ที่ตั้งชื่อแบบนี้จะไม่ลิสต์ skill หรือ prompt (ดู [[09-mcp-servers]])
- **allow rule `Skill(anthropic-skills:*)` และ `Skill(claude-ai:*)` แคบลง** — ครอบเฉพาะ skill ที่ sync มาจาก claude.ai เท่านั้น ไม่รวม plugin หรือ skill อื่นที่แค่ใช้ชื่อแบบนี้ ดู [[05-permissions]]

### 🆕 ใหม่ใน v2.1.283

- **ยกเลิกการสงวนชื่อ `claude-ai` ที่เพิ่มใน v2.1.282** — skill, command, workflow และ skill/prompt ของ MCP server ที่ชื่อ `claude-ai` กลับมาโหลดได้ และ rule `Skill(claude-ai:*)` กลับเป็น prefix rule ธรรมดา · การสงวน `anthropic-skills` ยังอยู่เหมือนเดิม
- **deny rule ของ skill match กว้างขึ้น** — deny `Skill(anthropic-skills:<name>)` กัน skill นั้นด้วยแม้ Claude Desktop ส่งมาในรูป plugin และ deny `Skill(skill:<name>)` match ทั้ง alias และ display name ของ skill ดู [[05-permissions]]
- **`/doctor prompt-audit`** ตรวจ skill (รวมถึงไฟล์ CLAUDE.md, agent และ command) ว่ามีแพทเทิร์น prompt ที่เขียนไว้สำหรับโมเดลรุ่นเก่าหรือเปล่า ดู [[03-slash-commands]]
- **skill ของ plugin ที่โหลดไม่ขึ้น** — Claude จะบอกว่า plugin โหลดไม่ได้ แทนที่จะบอกว่า skill ไม่ได้ติดตั้ง

### 🆕 ใหม่ใน v2.1.286

- **skill ชื่อ `verify` จะถูกรันก่อน commit** — ถ้าใน skill ระดับ project หรือ user มีตัวที่ชื่อ `verify` Claude จะถูกบอกให้รันมันก่อน commit ทุกครั้ง ยกเว้น commit ที่แก้แค่ docs หรือแค่ tests ดู [[15-git-integration]]
- **คำแนะนำ slash command match ด้วย prefix ของคำ** — รายการแนะนำยังลื่นแม้ติดตั้ง skill หรือ plugin command ไว้เยอะ และคำอธิบายของ command match ด้วย prefix ของคำแล้ว

### 🆕 ใหม่ใน v2.1.287

- **ชื่อ `/skill` ที่พิมพ์กลางข้อความถูกรู้จักว่าเป็น skill** — Claude จะถูกบอกว่าชื่อ `/skill` ที่พิมพ์ไว้กลางข้อความคือ skill รวมถึง skill ที่ตั้ง `disable-model-invocation` ด้วย

### 🆕 ใหม่ใน v2.1.290

- **รายการ skill แสดงทั้งสองชื่อ** — ถ้าชื่อโฟลเดอร์ของ skill ต่างจาก `name` ใน SKILL.md (เช่นโฟลเดอร์ชื่อภาษาไทย) รายการจะแสดงทั้งคู่ จึงเรียกด้วยชื่อไหนก็เจอ
- **คำสั่ง `!` ที่มี control character ดิบถูกปฏิเสธ** — skill และ custom command จะไม่รันคำสั่ง `!` ที่มี control character นอกจาก tab และ newline พร้อมข้อความชี้ตำแหน่ง

### 🆕 ใหม่ใน v2.1.293

- **sync skill จาก claude.ai เช็กห่างขึ้นตอนว่าง** — ระหว่างที่ไม่มี session ใช้งาน จะเช็กการเปลี่ยนแปลงของ skill ที่ sync ไว้ราว ๆ ทุก 40 นาที แทนทุก 10 นาที

### 🆕 ใหม่ใน v2.1.299

- **ชื่อ skill ที่น่าสงสัยถูกปฏิเสธ** — skill หรือ command ที่ชื่อไฟล์/โฟลเดอร์มีตัวอักษรซ่อน ตัวเปลี่ยนทิศทาง ตัวที่ดูเหมือนช่องว่าง หรือ `<` / `>` จะไม่ถูกเสนอจนกว่าจะเปลี่ยนชื่อ · `name:` แบบนั้นจะถูกเมิน
- **hook `skill.prompt` ของ mod ได้ข้อมูลมากขึ้น** — frontmatter, source, ชื่อ plugin และ path ไฟล์ของ skill

### 🆕 ใหม่ใน v2.1.301

- **skill `claude-api` มีคำแนะนำเรื่อง OpenTelemetry tracing** — รวมถึงการตั้งปลายทาง trace ด้วย `ant` CLI
- **จำกัดจำนวนชื่อ argument ที่ถูกเติม** — skill และ command จะเติมเฉพาะชื่อ argument 64 ตัวแรก แต่ละชื่อยาวไม่เกิน 64 ตัวอักษร

### 🆕 ใหม่ใน v2.1.304

- **compaction ส่งรายการ skill ให้ใหม่** — หลัง compaction Claude ได้รายการ skill อีกครั้งเอง · `/reload-skills` ส่งเฉพาะ skill ที่ใหม่หรือเปลี่ยนแล้ว ดู [[03-slash-commands]]
- **จำกัดจำนวน hook ของ skill ต่อแหล่ง** — skill จากแหล่งเดียวกัน (repo, โฟลเดอร์ของเราเอง หรือ plugin) ลงทะเบียน hook ได้ไม่เกิน 1,024 ตัว และ matcher รวมไม่เกิน 16,384 ตัวอักษรต่อ session ดู [[10-hooks]]
- **ไม่ได้ `allowed-tools` เมื่อ hook ของ skill ถูกกันไว้** — ภายใต้ policy ที่อนุญาต hook จาก plugin เท่านั้น skill ที่ใช้ในบทสนทนาหลักซึ่ง hook ถูกกันไว้จะไม่ได้ `allowed-tools` ของมันแล้ว

### 🆕 ใหม่ใน v2.1.321

- **ไม่โหลด nested skill จาก `~/.claude/plugins`** — โฟลเดอร์ `.claude/skills` ที่อยู่ใน `~/.claude/plugins` จะไม่ถูกโหลดแล้วเมื่อ Claude ทำงานกับไฟล์ในนั้น
- **session แบบ headless โหลด mod ใน `.claude/skills` ใหม่** — เมื่อไฟล์ของมันเปลี่ยน · ตั้ง `CLAUDE_CODE_PLUGIN_DIR_WATCH=0` เพื่อปิด ดู [[23-environment-variables]]

### 🆕 ใหม่ใน v2.1.330

- **setting `model` ของ skill ไม่ลามไปที่อื่น** — skill ที่ Claude รันโดยมี setting `model` (ยกเว้น skill แบบ `context: fork`) จะปล่อยให้ subagent, fork, compaction และ `/recap` ใช้โมเดลของ session ตามเดิม ดู [[12-subagents]]

### 🆕 ใหม่ใน v2.1.332

- **skill จาก MCP server (beta)** — แสดงเป็น `server:skill` ในเมนู `/` · skill อื่นยังใช้ชื่อเดิม ดู [[09-mcp-servers]]
- **hook `PreSkillShellCommand`** — ปฏิเสธ inline shell command ของ skill หรือ command ได้ตั้งแต่ตอนโหลด ดู [[10-hooks]]
- **`computer-use` เป็นชื่อ skill สงวน** บน Mac ที่เปิด computer use — skill หรือ command ของเราที่ใช้ชื่อนี้จะไม่ถูกโหลด และมี notice ตอนเริ่มบอกให้เปลี่ยนชื่อ

### 🆕 ใหม่ใน v2.1.337

- **"Run in background" สำหรับ skill ที่กำลังรัน** — ใน session ของ Desktop, cloud และ Remote Control (ยกเว้นบน third-party provider) · ใส่ `background: false` ใน frontmatter ของ skill เพื่อให้มันอยู่ในบทสนทนาต่อ

### 🆕 ใหม่ใน v2.1.340

- **frontmatter เกิน 64 KB จะไม่ถูกโหลด** — skill, command และ agent จาก project หรือ plugin ที่ frontmatter เกิน 64 KB จะไม่โหลด · `/status` บอกชื่อไฟล์

### 🆕 ใหม่ใน v2.1.347

- **`$N` เป็นเลขหลักเดียวแล้ว** — ราคาอย่าง `$20` ใน skill และ command จึงไม่ถูก argument เขียนทับอีก · argument ลำดับถัดไปให้ใช้ `$ARGUMENTS[10]`
- **`$N` ที่เขียนต่อจากตัวพิมพ์ใหญ่ 1–2 ตัวจะคงไว้ตามที่เขียน** — เช่น `ID$1` · ให้ใช้ `$ARGUMENTS[1]` แทน

### 🆕 ใหม่ใน v2.1.348

- **`claude -p` และการรันแบบ pipe ปล่อยบรรทัด shell `!` บางส่วนให้ Claude เป็นคนรัน** — คือบรรทัดใน skill และ command ที่ใช้ argument ซึ่ง pipe เข้ามา และเป็นมากกว่าคำธรรมดาคำเดียว · argument ที่คุณเชื่อถือให้ส่งใน prompt แทน

### 🆕 ใหม่ใน v2.1.352

- **skill `/claude-api` รองรับ Rust** — ในโปรเจกต์ Rust Claude จะใช้ Anthropic SDK for Rust แทนการแนะนำ cURL

---

---

## Navigation

- ⬅️ Previous: [[10-hooks]]
- ➡️ Next: [[12-subagents]]
- 🏠 Index: [[README]]
- 🌐 Other language: [[../en/11-skills]]
