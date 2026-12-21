---
title: "Hooks (ระบบ Event Handler)"
section: 10
lang: th
tags:
  - claude-code
  - hooks
  - automation
aliases:
  - "Hooks"
related:
  - "[[09-mcp-servers]]"
  - "[[11-skills]]"
---

# Hooks (ระบบ Event Handler)

**ภาพรวม: hook ยิงตรงไหนบ้างใน 1 turn**

```mermaid
flowchart TD
    S["เริ่ม session"] --> SS["SessionStart"]
    SS --> U["คุณพิมพ์ prompt"]
    U --> UP["UserPromptSubmit"]
    UP --> E{"Claude เรียก tool?"}
    E -- "เรียก" --> PRE["PreToolUse"]
    PRE -- "อนุญาต" --> TL["tool ทำงาน"]
    PRE -- "บล็อก" --> U
    TL --> POST["PostToolUse"]
    POST --> E
    E -- "ไม่เรียกแล้ว" --> RE["Claude ตอบ"]
    RE --> ST["Stop / SubagentStop"]
    ST -- "additionalContext" --> U
    N["Notification<br/>(ขอ permission · idle · agent_needs_input / agent_completed)"] -. "ยิงได้ตลอด" .-> U
```

### ประโยชน์และ Use Cases

> **ทำไมต้องใช้ Hooks?**
>
> Hooks ทำให้คุณ **สร้างกระบวนการทำงานอัตโนมัติ** ที่รันทุกครั้งเมื่อ Claude ทำบางอย่าง — ไม่ต้องบอกซ้ำว่า "รัน Lint หลังแก้ไฟล์ด้วยนะ" เพราะ Hook จะทำให้อัตโนมัติ

**Use Cases:**

| Hook | Use Case | ตัวอย่างจริง |
|------|----------|------------|
| **PostEdit** + Prettier | Auto-format หลังแก้ไฟล์ | ทุกครั้งที่ Claude แก้ไฟล์ `.ts` → Prettier จะ Format ให้อัตโนมัติ ไม่ต้องรัน Format เอง โค้ดสวยเสมอ |
| **PostEdit** + ESLint | Auto-lint หลังแก้ไฟล์ | ทุกครั้งที่ Claude แก้ไฟล์ → ESLint ตรวจสอบ ถ้ามี Error Claude เห็นทันทีและแก้ไขเอง |
| **PostWrite** + Test Runner | Auto-test หลังสร้างไฟล์ | ทุกครั้งที่ Claude สร้างไฟล์ใหม่ → Test รันอัตโนมัติ ถ้า Test Fail Claude แก้ไขทันที |
| **PreCommit** + Lint | ตรวจสอบก่อน Commit | ป้องกันไม่ให้ Commit โค้ดที่มี Lint Error เข้า Git |
| **PostCommit** + Slack | แจ้งเตือนหลัง Commit | ส่ง Notification ไป Slack ทุกครั้งที่ Claude Commit |
| **Init** + Setup | ตั้งค่าเมื่อเริ่มเซสชัน | รัน `docker-compose up`, ตรวจสอบ Dependencies, ตั้งค่า Environment |
| **PreToolUse** + Custom Logic | ตรวจสอบสิทธิ์เอง | ป้องกันไม่ให้ Claude เข้าถึงไฟล์บางประเภท หรือรันคำสั่งบางอย่าง |
| **TaskCompleted** + Verify | ตรวจสอบผลงาน | เมื่อ Claude ทำ Task เสร็จ → รัน Test Suite อัตโนมัติ ยืนยันว่าไม่พังอะไร |

**ตัวอย่างสถานการณ์จริง:**

```
ก่อนมี Hooks:
  Claude แก้ไฟล์ → โค้ดไม่ Format → คุณต้องบอก "รัน Prettier ด้วย"
  Claude แก้อีกไฟล์ → ลืม Format อีก → บอกอีกรอบ
  → เสียเวลาบอกซ้ำ ๆ

หลังมี PostEdit Hook:
  Claude แก้ไฟล์ → Prettier รันอัตโนมัติ → Format เรียบร้อย
  Claude แก้อีกไฟล์ → Prettier รันอัตโนมัติ → Format เรียบร้อย
  → ไม่ต้องบอกเลย ทุกไฟล์ Format สวยอัตโนมัติ
```

### Hooks คืออะไร?

Event Handler ที่รันคำสั่ง Shell อัตโนมัติเมื่อเกิดเหตุการณ์ต่าง ๆ ใน Claude Code

### รายการ Hooks ที่มี

| Hook | เมื่อไหร่ | ใช้สำหรับ |
|------|---------|----------|
| `Init` | เซสชันเริ่ม | Setup เริ่มต้น |
| `Maintenance` | โหมดบำรุงรักษา | ล้างไฟล์ชั่วคราว |
| `PreToolUse` | ก่อนใช้เครื่องมือ | ตรวจสอบสิทธิ์เอง |
| `PostToolUse` | หลังใช้เครื่องมือ | Auto-format, Validate |
| `MessageDisplay` | ก่อนแสดงข้อความ | แปลงข้อความก่อนแสดงผล |
| `PostWrite` | หลังเขียนไฟล์ | Lint, Format |
| `PostEdit` | หลังแก้ไฟล์ | Auto-test |
| `PreCommit` | ก่อน Git Commit | Pre-commit Check |
| `PostCommit` | หลัง Git Commit | แจ้งเตือน |
| `PermissionRequest` | เมื่อขออนุญาต | อนุมัติเอง |
| `PermissionDenied` | เมื่อถูกปฏิเสธ | Log |
| `TaskCreated` | สร้าง Task | ตรวจสอบ Task |
| `TaskCompleted` | Task เสร็จ | Verify ผลลัพธ์ |
| `TeammateIdle` | Teammate ว่าง | Quality Gates |

### ตั้งค่า Hooks

**ใน `.claude/settings.json`:**

```json
{
  "hooks": {
    "PostWrite": [
      {
        "matcher": "Edit(src/**/*.ts)",
        "hooks": [
          {
            "type": "command",
            "command": "npx prettier --write $FILE"
          }
        ]
      }
    ],
    "PostEdit": [
      {
        "matcher": "Edit(src/**/*.py)",
        "hooks": [
          {
            "type": "command",
            "command": "black $FILE"
          }
        ]
      }
    ],
    "PreCommit": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "npm run lint"
          }
        ]
      }
    ]
  }
}
```

### ตัวอย่าง: Auto-format TypeScript หลังแก้ไข

```json
{
  "hooks": {
    "PostEdit": [
      {
        "matcher": "Edit(src/**/*.{ts,tsx})",
        "hooks": [
          {
            "type": "command",
            "command": "npx prettier --write $FILE && npx eslint --fix $FILE"
          }
        ]
      }
    ]
  }
}
```

### ความสามารถ Hook ใหม่

- **hook event `MessageDisplay`** — แปลงข้อความก่อนแสดงผล
- **`SessionStart` hook** คืน `reloadSkills: true` ได้ และตั้ง title ผ่าน `hookSpecificOutput.sessionTitle`
- **input ของ `PostToolUse` / `PostToolUseFailure`** มี `duration_ms` (เวลาที่ tool ใช้)
- **`PostToolUse`** แทนที่ output ของ tool ได้ผ่าน `hookSpecificOutput.updatedToolOutput`
- **exec form** — hook รองรับ `args: string[]` (รันโดยไม่ผ่าน shell) และรับ effort level (`$CLAUDE_EFFORT` / JSON)

#### 🆕 ใหม่ใน v2.1.191

- hook `Stop` และ `SubagentStop` คืน `hookSpecificOutput.additionalContext` เพื่อป้อนข้อมูลให้ Claude แล้วทำ turn ต่อได้ (ไม่ถูกนับเป็น hook error)
- self-hosted runner: เพิ่ม lifecycle hook `post-session` ที่รันหลัง session จบ ก่อนลบ workspace (snapshot งานที่ยังไม่ commit / export log)
- matcher ใส่แบบ **คั่นด้วยจุลภาค** ได้ เช่น `"Bash,PowerShell"`
- เงื่อนไข `if` ของ hook จับ path ของ tool ได้ — `Edit(src/**)`, `Read(~/.ssh/**)`, `Read(.env)` match ถูกต้องแล้ว

#### 🆕 ใหม่ใน v2.1.195

- **Matcher ของ hook จับ identifier ที่มีขีดกลางแบบ exact-match** — ชื่ออย่าง `code-reviewer` หรือ `mcp__brave-search` ไม่ substring-match แล้ว ถ้าจะ match ทุก tool ของ MCP server ที่ชื่อมีขีดกลาง ใช้ pattern เช่น `mcp__brave-search__.*`

> Skills & slash commands ตั้ง `disallowed-tools` ใน frontmatter ได้

#### 🆕 ใหม่ใน v2.1.198

- hook **`Notification`** ยิงให้ background agent แล้ว: `agent_needs_input` (session รอคุณตอบ) และ `agent_completed` (session เสร็จ)

#### 🆕 ใหม่ใน v2.1.214

- **เงื่อนไข `if:` ของ hook แบบ `dir/**` segment เดียว match เฉพาะ `<cwd>/dir` แล้ว** — ถ้าต้องการ match ทุกระดับความลึกให้เขียน `**/dir/**` (rule `deny`/`ask` ของ permission ยัง match ทุกระดับเหมือนเดิม)
- **SessionStart รายงาน source `"fork"`** — session ที่เริ่มจากการ fork จะรายงาน `"fork"` แทน `"resume"`

#### 🆕 ใหม่ใน v2.1.219

- **hook `DirectoryAdded`** — ยิงหลัง `/add-dir` (หรือ control request `register_repo_root` ของ SDK) ลงทะเบียน working directory ใหม่กลาง session

#### 🆕 ใหม่ใน v2.1.229

- **self-hosted runner รับ hook จากฝั่ง server ได้แล้ว** — session ที่รันบน self-hosted runner รับ hook ที่ server ส่งมาให้ได้ เหมือนกับที่ managed environment ทำอยู่แล้ว

#### 🆕 ใหม่ใน v2.1.233

- **โมเดลรุ่นใหม่ไม่มี todo/task tools แล้ว** — `TaskCreate`, `TaskGet`, `TaskUpdate`, `TaskList` และ `TodoWrite` (กลุ่มเครื่องมือที่ทำให้เกิด event `TaskCreated`) ให้เฉพาะ Claude 3.x, Opus 4.0–4.7, Sonnet 4.0–4.6 และ Haiku 4.5; โมเดลอื่นตั้ง `CLAUDE_CODE_ENABLE_TODO_TOOLS=1` เพื่อเอากลับมา *(ระบุชัดใน v2.1.268)*

#### 🆕 ใหม่ใน v2.1.251

- **hook event `PreModelSwitch` / `PostModelSwitch`** — ทำงานตอนกำลังจะเปลี่ยนโมเดลและหลังเปลี่ยนเสร็จ — hook `PreModelSwitch` ใช้ block, ขอ confirm หรือแนบหมายเหตุให้การสลับโมเดลได้
- **hook `SessionStart` ตอน resume รู้ความเก่าของ session** — ได้รับข้อมูล staleness ของ session และค่าประเมิน cost ของการ re-cache แนบมาด้วย

#### 🆕 ใหม่ใน v2.1.280

- **`PermissionRequest` ไม่รับ hook ชนิด agent แล้ว** — คำตอบจาก agent hook ไม่มีทางอนุญาตหรือปฏิเสธ request ได้อยู่ดี ถ้าตั้งไว้จะขึ้น error พร้อมชี้ให้ไปใช้ hook ชนิด `command` หรือ `http` แทน
- **telemetry ของ `hook_execution_complete` ละเอียดขึ้น** — OpenTelemetry event นี้แนบขนาด output ของ hook และจำนวน output ที่ใหญ่เกินจนต้องเซฟลงไฟล์มาให้ด้วยแล้ว ดู [[23-environment-variables]]
- **hook `UserPromptSubmit` ที่ timeout จะบอกชื่อ** — ทั้งข้อความแจ้ง timeout และ debug log ระบุแล้วว่าคำสั่ง hook ตัวไหนที่ timeout

#### 🆕 ใหม่ใน v2.1.286

- **`/hooks` เปิดมาเป็นรายการเดียวจัดกลุ่มตาม event** — เปิดมาเจอรายการ hook ที่ตั้งไว้ทั้งหมดจัดกลุ่มตาม event เลย ดู hook หนึ่งตัวกด Enter ครั้งเดียวแทนสามครั้ง ดู [[03-slash-commands]]

#### 🆕 ใหม่ใน v2.1.288

- **match hook ไม่ได้ = block** — ถ้าการ match hook `PreToolUse` หรือ `PermissionRequest` ล้มเหลว หรือ input ของ tool แปลงเป็น JSON ไม่ได้ จากเดิมที่ข้าม hook ไปเฉย ๆ ตอนนี้ tool call นั้นจะถูก block
- **`InstructionsLoaded` บอกข้อมูลครบขึ้น** — เมื่อ subagent เข้าถึงไฟล์แล้วโหลด rule หรือ CLAUDE.md ซ้อน hook จะได้ `agent_id` และ `agent_type` · rule และ CLAUDE.md ซ้อนที่โหลดตอนเข้าถึงไฟล์รายงาน effort ด้วย
- **`idle_prompt` notification ไม่ยิงระหว่างที่ background agent ยังทำงาน**

#### 🆕 ใหม่ใน v2.1.292

- **tag `<system-reminder>` ใน output ของ hook ถูก escape** — tag ที่ hook เขียนลง output จะถูก escape ก่อนส่งถึง Claude

#### 🆕 ใหม่ใน v2.1.295

- **`onFailure: "block"` สำหรับ command hook และ HTTP hook** — hook ที่เริ่มไม่ได้ หมดเวลา หรือจบด้วย exit code ที่ไม่คาดไว้ จะบล็อก action นั้นแทนที่จะปล่อยผ่าน

#### 🆕 ใหม่ใน v2.1.299

- **`UserPromptSubmit` รันก่อน skill หรือ custom slash command ถูกขยาย** — hook ที่บล็อก prompt จะหยุด shell command ที่ฝังอยู่ในคำสั่งนั้นด้วย · ส่วน `UserPromptSubmit` hook ใน front-matter ของ skill เองจะเริ่มรันกับ prompt ถัดจาก prompt ที่เรียก skill
- **Windows: guard hook fail แบบปิด** — `PreToolUse` และ `PermissionRequest` hook ที่ไม่ได้กำหนด shell จะไม่ปล่อยผ่านอีกเมื่อไม่ได้ติดตั้ง Git for Windows · guard ที่ล้มเหลวจะบล็อกการเรียกนั้น
- **plugin hook ปฏิเสธสิ่งที่ตรวจไม่ได้** — action ที่ plugin hook บล็อกได้ จะถูกปฏิเสธถ้าส่งให้ hook ไม่ได้หรือ hook ตอบกลับไม่ได้ · tool ที่รันไปแล้วจะถูกกักผลลัพธ์ไว้

#### 🆕 ใหม่ใน v2.1.300

- **`updatedInput` ถูกตรวจแบบเดียวกับ input ของ Claude เอง** — จาก hook `PreToolUse` และ `PermissionRequest` key ที่ไม่รู้จักจะถูกตัดทิ้ง และ input ที่ tool ปฏิเสธจะทำให้การเรียกนั้นถูก deny
- **agent hook ใช้ `model` ของตัวเองจริง** — alias อย่าง `haiku` resolve ได้ · โมเดลของ subagent ไม่ทับอีกต่อไป · ถ้าโมเดลใช้ไม่ได้จะ fallback ไปใช้โมเดลของผู้เรียกแทนการปล่อยผ่าน action
- **Cowork cloud session เมิน `setMode` ใน allow ของ hook `PermissionRequest`** — ส่วนอื่นของการอนุมัติยังมีผลตามเดิม

#### 🆕 ใหม่ใน v2.1.302

- **prompt hook และ agent hook รันพร้อมกันได้สูงสุด 12 ตัวต่อ event** — hook ประเภท prompt/agent ของ event เดียวกันรันพร้อมกันได้ไม่เกิน 12 ตัว ที่เหลือรอคิว

#### 🆕 ใหม่ใน v2.1.312

- **prompt hook และ agent hook รันพร้อมกันได้สูงสุด 24 ตัวต่อ session** — นับรวม sub-agent ด้วย บวกอีกไม่เกิน 12 ตัวที่รอนานเกิน timeout ของ event นั้นแล้ว · `timeout` ของ hook ที่ต่ำกว่า 1 วินาทีนับเป็น 1 วินาที

#### 🆕 ใหม่ใน v2.1.314

- **เงื่อนไข `if` ของ hook match คำสั่งของ Monitor ได้** — เงื่อนไขอย่าง `Monitor(tail *)` จะ match shell command ของ Monitor tool แบบเดียวกับที่ `Bash(tail *)` match ของ Bash · และ hook ที่ match Bash ตอนนี้รันกับ shell command ที่ Monitor สั่งด้วย (block หรือ ask ได้ แต่ approve หรือ rewrite ไม่ได้)
- **output ของ PreCompact hook ถูกตัดที่ 10,000 ตัวอักษร** ต่อ hook — output ใหญ่มาก ๆ จะไม่ทำให้ compaction ล้มหรือวนซ้ำอีก

#### 🆕 ใหม่ใน v2.1.323

- **permission check ล้มหลัง hook ตอบไปแล้ว** — ถ้า permission check ของ tool ล้มด้วย error หลังจาก `PreToolUse` hook ตอบ "allow" ไปแล้ว Claude Code จะตัดสิน call นั้นเหมือนไม่มี hook ตอบเลย · ถ้าล้มกับ input ที่ `PermissionRequest` hook rewrite มา Claude Code จะถามใหม่ หรือปฏิเสธ call ในที่ที่ไม่มีใครตอบได้ ดู [[05-permissions]]
- **heartbeat ระหว่าง hook รันนาน** — ทุก 30 วินาทีขณะ hook รันนานใน `claude -p` และ SDK session เพื่อไม่ให้ host อย่าง Claude Desktop ตัดจบ turn เพราะคิดว่าค้าง

#### 🆕 ใหม่ใน v2.1.326

- **`"decision": "block"` มีผลในกรณีมากขึ้น** — hook ที่พิมพ์ค่านี้ออกมาตลอดอาจเริ่มบล็อก call จริง
- **`updatedInput` ของ `PreToolUse` ถูกเก็บไว้เมื่อมีหลาย hook ตอบ** tool call เดียวกัน · การ rewrite จะทำงานในกรณีมากขึ้น
- **`PreToolUse` hook ที่ exit 127** จะแสดง error ว่า check ของมันอาจไม่ได้รัน
- **HTTP hook เมิน `Content-Length` และ `Transfer-Encoding` ใน setting `headers`** — ความยาว request คิดจาก body · `allowedHttpHookUrls` และ `httpHookAllowedEnvVars` ใช้กับ hook จาก managed settings ต่างไปจากเดิมด้วย
- **ผลของ hook ใน transcript** — ล้มแสดงเป็นสีแดงแทนสีเทา · hook ที่สั่งหยุด Claude เป็นสีเหลือง และแสดงเหตุผลไว้ด้านล่าง

#### 🆕 ใหม่ใน v2.1.328

- **`"onFailure": "block"` สำหรับ `mcp_tool` hook** เหมือน command hook และ HTTP hook — hook ที่ call ล้มจะบล็อก action นั้น
- **managed `PostToolUse` hook ไม่ทำงานกับ call ที่ถูกปฏิเสธก่อนรันแล้ว** — ไม่มี log entry, rewrite, block หรือ stop ตรงนั้น · `PostToolBatch` ได้รับเกือบทั้งหมดโดยไม่ได้ติดป้ายว่าถูกปฏิเสธ
- **Code Mode ไม่รัน `UserPromptSubmit` hook กับ output ของสคริปต์อีกแล้ว** (รวม managed hook) — ถ้าต้องการ redact output นั้นให้ใช้ `PostToolUse` hook คู่ `updatedToolOutput`
- **คำสั่ง shell ที่ `PermissionRequest` hook rewrite** ให้เป็นคำสั่งที่ถูก exclude จาก sandbox จะรันนอก sandbox
- **`CLAUDE_CODE_DISABLE_DEFERRED_TOOL_RESUME`** ให้ host หยุด `claude -p --resume` และ `--continue` ไม่ให้รัน tool call ที่ hook เลื่อนไว้ ดู [[23-environment-variables]]

#### 🆕 ใหม่ใน v2.1.329

- **trust dialog บอกว่า hook ของโฟลเดอร์ถูกประกาศไว้ที่ไหน**
- **hook ใน managed settings ที่โหลดไม่ขึ้น** จะมีคำเตือนในบทสนทนาบน Claude Desktop และ host แบบ non-interactive อื่น ๆ

#### 🆕 ใหม่ใน v2.1.330

- **prompt hook รับ model alias** อย่าง `haiku` หรือ `sonnet` ใน field `model` ได้

#### 🆕 ใหม่ใน v2.1.331

- **ข้อความของ `retry: true` ใน hook `PermissionDenied` เปลี่ยนไป** — ตอนนี้บอก Claude ให้เรียก call ที่ถูกปฏิเสธซ้ำ ก็ต่อเมื่อผู้ใช้เป็นคนขอ call นั้นเท่านั้น

#### 🆕 ใหม่ใน v2.1.332

- **hook event `PreSkillShellCommand`** — ปฏิเสธ inline shell command ของ skill หรือ command ได้ตั้งแต่ตอนโหลด · บน 2.1.331 หรือเก่ากว่า ไฟล์ settings ที่ระบุ event นี้จะเปิด dialog ตอนเริ่ม ดู [[11-skills]]

#### 🆕 ใหม่ใน v2.1.334

- **managed hook `PostToolUse` แจ้งเมื่อ rewrite ใช้ไม่ได้** — เมื่อ tool ใช้ผล rewrite ไม่ได้ Claude จะได้ error ที่บอกเรื่องนี้ · ให้คืนค่าในรูปแบบ output ของ tool นั้นเองเพื่อให้ rewrite ยังมีผล

#### 🆕 ใหม่ใน v2.1.335

- **hook event `Interrupt`** — ถูกเรียกเมื่อ turn ถูกขัดจังหวะ และบอกว่าใครหยุด: คน, session อื่น หรือระบบ
- **ภาพหน้า PDF จาก Read** — hook และ script ควรอ่านภาพเหล่านี้ระหว่างที่ call และ hook `PostToolUse` ที่มันรออยู่กำลังทำงาน ไม่ใช่ทีหลัง

#### 🆕 ใหม่ใน v2.1.337

- **field `built_in` ในรายละเอียด MCP server ที่ hook ได้รับ** — Claude Desktop ใส่ไว้กับ server ของตัวเอง ซึ่งบางตัวรันคำสั่งหรือควบคุมคอมพิวเตอร์ได้

#### 🆕 ใหม่ใน v2.1.339

- **HTTP hook หลัง proxy บริษัทเมื่อเปิด Bash sandbox** — ใส่ host ของแต่ละ hook ใน `sandbox.network.allowedDomains`

#### 🆕 ใหม่ใน v2.1.340

- **Windows: Bash จัดการ backslash แบบเดียวกับ Git Bash** — ตรวจ skill และ instruction ที่มีคำสั่งใช้ backslash สองตัวติดกัน

#### 🆕 ใหม่ใน v2.1.341

- **Windows: Bash ปฏิเสธคำสั่งส่วนใหญ่ที่ backslash ถูก `PreToolUse` hook เบิ้ลไว้** — ให้ลบ hook แบบนั้นออก เพราะตั้งแต่ 2.1.340 ไม่จำเป็นแล้ว

#### 🆕 ใหม่ใน v2.1.345

- **`model` และ `context_window.context_window_size` ใน input ของ hook** — สำหรับ hook ของ tool, permission และ Stop

#### 🆕 ใหม่ใน v2.1.346

- **auto mode ตรวจการแก้ script ที่ hook `PreToolUse` และ `PermissionRequest` ของคุณรันด้วย**

#### 🆕 ใหม่ใน v2.1.348

- **`attachments` ใน input ของ hook `UserPromptSubmit`** — รูปภาพและเอกสารที่ส่งมากับ prompt พร้อม path ของไฟล์สำหรับแต่ละรูป
- **`claude -p` เตือนบน stderr เมื่อทำงานต่อทั้งที่ managed hook ล้มเหลว** — คือ hook รันไม่ได้, timeout หรือคืน JSON ที่ไม่ถูกต้อง (บน Windows เฉพาะเมื่อใช้ text output ใน terminal)

#### 🆕 ใหม่ใน v2.1.349

- **hook `PostToolUse` ได้ output น้อยมากหรือไม่ได้เลยจากคำสั่ง `sleep` ที่ย้ายไป background** — `CLAUDE_CODE_DISABLE_BACKGROUND_TASKS=1` เลี่ยงปัญหานี้ได้ แต่จะปิด background task ทั้งหมด

#### 🆕 ใหม่ใน v2.1.352

- **`PostToolUse` เห็นผลสำเร็จว่าง ๆ สำหรับคำสั่งที่ถูกย้ายไปเบื้องหลัง** — คำสั่งที่รันเกินหนึ่งนาทีจะย้ายไปเบื้องหลังเมื่อ subagent มีข้อความ (Bedrock, Vertex, Foundry หรือเมื่อปิด telemetry) แล้ว hook `PostToolUse` จะเห็นผลสำเร็จที่ไม่มี output · `CLAUDE_CODE_DISABLE_BACKGROUND_TASKS=1` เลี่ยงได้แต่จะปิด background task ทั้งหมด

#### 🆕 ใหม่ใน v2.1.353

- **`mcp_tool` hook บล็อกได้เมื่อ server หลุด** — บางกรณีจะบล็อก action ที่ hook คุมอยู่เมื่อ connection หรือ session ของ server หลุด; ตั้ง `"onFailure": "continue"` ใน hook เพื่อให้ action ไปต่อ
- **`SubagentStop` บล็อก subagent ที่รายงานผ่าน `SubagentHandback` ได้** — สูงสุด `CLAUDE_CODE_STOP_HOOK_BLOCK_CAP` ครั้ง; `last_assistant_message` เก็บรายงานนั้น
- **`disableAllHooks` ใน user settings ชนะ `.claude/settings.json` ของโปรเจกต์** — แต่ไม่ชนะ `settings.local.json`

#### 🆕 ใหม่ใน v2.1.354

- **`mcp_tool` hook retry แทนการบล็อก** เมื่อ server restart หรือการเชื่อมต่อหลุดซ้ำ ๆ จึงอาจรันสองครั้ง · ตั้ง `"onFailure": "block"` เพื่อบล็อกถ้า retry ล้มเหลว
- **managed `PostToolUse` hook เปลี่ยน tool call ที่ล้มเหลวให้เป็นสำเร็จไม่ได้** — เมื่อ rewrite output แล้วผลยังคงเป็น error
- **ยกเลิก: `SubagentStop` กับ structured output** — การเปลี่ยนแปลงใน 2.1.353 ที่ให้ `SubagentStop` hook บล็อก structured output หรืออ่านใน `last_assistant_message` ถูก revert แล้ว · ใช้ `PreToolUse` hook บน `StructuredOutput` แทน

---

---

## Navigation

- ⬅️ Previous: [[09-mcp-servers]]
- ➡️ Next: [[11-skills]]
- 🏠 Index: [[README]]
- 🌐 Other language: [[../en/10-hooks]]
