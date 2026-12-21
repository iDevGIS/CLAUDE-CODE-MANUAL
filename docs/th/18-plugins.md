---
title: "Plugins (ปลั๊กอิน)"
section: 18
lang: th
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

# Plugins (ปลั๊กอิน)

### ประโยชน์และ Use Cases

> **ทำไมต้องใช้ Plugins?**
>
> Plugins ทำให้คุณ **แชร์ชุดเครื่องมือที่สร้างเอง** (Skills, Agents, Hooks, MCP) เป็น Package เดียว — ติดตั้งง่าย แจกจ่ายให้ทีมได้ อัปเดตได้จากที่เดียว

**Use Cases:**

| Plugin | สถานการณ์ | ผลลัพธ์ |
|--------|----------|--------|
| **Company Standard Plugin** | ทีม 50 คน ต้องการ Skills + Hooks เหมือนกัน | สร้าง Plugin ที่รวม Deploy Skill, Lint Hook, Security Agent → ทุกคนติดตั้งเหมือนกัน |
| **Framework Plugin** | ใช้ Next.js ทุกโปรเจกต์ | สร้าง Plugin ที่มี Skills สำหรับสร้าง Page, API Route, Component → ใช้ซ้ำได้ทุกโปรเจกต์ |
| **DevOps Plugin** | ต้องจัดการ K8s, Docker, Terraform | สร้าง Plugin ที่มี Skills + Agents สำหรับ DevOps → ใช้ได้ทุกโปรเจกต์ |
| **Community Plugin** | อยากใช้ Plugin ที่คนอื่นสร้าง | ติดตั้งจาก Marketplace ได้ทันที |
| **Language-Specific Plugin** | ทีม Go / Rust / Python | สร้าง Plugin เฉพาะภาษา รวม Linter, Test Runner, Code Generator |

### โครงสร้าง Plugin

```
my-plugin/
├── .claude-plugin/
│   └── plugin.json       # Manifest
├── skills/                # Skills ของ Plugin
│   └── skill-name/
│       └── SKILL.md
├── agents/                # Agents ของ Plugin
│   └── agent.md
├── hooks/                 # Hooks ของ Plugin
│   └── hooks.json
└── .mcp.json              # MCP Config ของ Plugin
```

### Plugin Manifest

```json
{
  "name": "my-plugin",
  "description": "ปลั๊กอินสำหรับ...",
  "version": "1.0.0",
  "author": { "name": "ชื่อผู้สร้าง" },
  "homepage": "https://example.com",
  "repository": "https://github.com/user/repo"
}
```

### โหลด Plugin

```bash
# จากไดเรกทอรี Local (รับไฟล์ .zip ได้แล้ว)
claude --plugin-dir ./my-plugin

# ติดตั้งจาก URL ตรงๆ
claude --plugin-url <url>

# ติดตั้งจาก Marketplace
/plugins install <plugin-name>
```

### จัดการ Plugins

```
/plugins              # เรียกดูและจัดการ (แท็บ Discover แนะนำ plugin ที่ตรงกับ directory ปัจจุบัน)
/reload-plugins       # โหลด Plugins ใหม่โดยไม่ต้อง Restart
```

```bash
claude plugin prune              # ลบ plugin dependency ที่ค้าง
claude plugin uninstall --prune  # ถอนการติดตั้งแล้วลบ deps ที่ค้างแบบ cascade
```

> **หมายเหตุ Manifest:** manifest ของ plugin ประกาศ `"defaultEnabled": false` ได้ เพื่อให้ติดตั้งมาแบบปิดไว้ก่อน

### 🆕 ใหม่ใน v2.1.191

- `claude plugin init <name>` สร้างโครง plugin ใต้ `.claude/skills`; plugin ในนั้นโหลดอัตโนมัติ (ไม่ต้องผ่าน marketplace)
- `/plugin list` แสดง plugin ที่ติดตั้ง (`--enabled` / `--disabled`)

### 🆕 ใหม่ใน v2.1.221

- **ติดตั้งแล้วใช้ได้ทันทีถ้าปลอดภัย** — plugin ที่ติดตั้งผ่าน `/plugin` เริ่มทำงานเลย ไม่ต้องรอสั่ง `/reload-plugins` ทุกครั้งแล้ว
- **`/plugin install` ลองใหม่เมื่อ catalog เก่า** — จะรีเฟรช catalog ของ marketplace แล้วลองอีกครั้ง ก่อนแจ้งว่าหา plugin ไม่เจอ
- **`skills` ใส่ `"."` ได้** — ชี้ path `skills` ของ plugin ไปที่ root ของ plugin ได้เลย และข้อความ validation error ของ `SKILL.md` ระดับ root ก็แนะนำวิธีนี้
- **`claude plugin validate` เตือนชื่อที่ใช้ไม่ได้** — แจ้งเตือนเมื่อชื่อ marketplace หรือชื่อ plugin จะถูกปฏิเสธโดย managed marketplace sync ของ Claude Desktop

### 🆕 ใหม่ใน v2.1.224

- **plugin source แบบ `archive`** — ติดตั้ง plugin จากไฟล์ zip ที่เสิร์ฟผ่าน HTTPS ได้เลย ไม่ต้องใช้ git และไม่ต้องใช้ npm; ระบุ SHA-256 ที่คาดไว้เพื่อ pin และตรวจสอบไฟล์ที่โหลดมาได้ด้วย

### 🆕 ใหม่ใน v2.1.229

- **marketplace source แบบ `command`** — ให้ marketplace ชี้ไปที่คำสั่งในเครื่อง (เช่น IDE) ที่พิมพ์ path ของไดเรกทอรี plugin ออกมา โดยระบบจะ resolve path ใหม่ทุกครั้งที่เริ่ม session และใช้ผลลัพธ์ได้เลยโดยไม่ต้อง restart Claude Code; ถ้าตั้ง `mode: "link"` จะใช้ไดเรกทอรีนั้นที่เดิมแทนการคัดลอก

### 🆕 ใหม่ใน v2.1.232

- **marketplace บน GitLab** — URL ของ repo บน `gitlab.com` แบบเปล่า ๆ (รวมถึงที่อยู่ใน subgroup ซ้อนกัน) โคลนได้เหมือน URL ของ `github.com` แล้ว และถ้า clone ติด auth ข้อความแนะนำจะระบุ git host จริงของเราให้ด้วย
- **`additionalMarketplaces` / `allowedMarketplaces`** — เป็น alias ที่อ่านง่ายกว่าของ setting `extraKnownMarketplaces` และ `strictKnownMarketplaces`
- **`/plugin install plugin@marketplace` refresh marketplace ให้ก่อน** — plugin ที่เพิ่งถูกเผยแพร่หลัง refresh ครั้งล่าสุดก็ติดตั้งได้เลย ไม่ต้องสั่งอัปเดต marketplace เอง

### 🆕 ใหม่ใน v2.1.238

- **`headersHelper` ใน marketplace แบบ url หรือใน catalog entry** — สั่งรันคำสั่งที่ออก HTTP header ให้ (เช่น token อายุสั้น) แล้วใช้ header ชุดนั้นตอนดึง catalog และตอนดึงไฟล์ archive ที่อยู่ origin เดียวกัน
- **`headersHelper` ของ catalog entry จะรันเฉพาะตอนติดตั้งหรืออัปเดต** plugin ตัวนั้น และรันหลังจากโชว์คำสั่งให้เราดูแล้วเท่านั้น โดย `claude plugin install` / `claude plugin update` จะถาม `[y/N]` ก่อน (หรือใส่ `-y`) ดูที่ [[02-cli-commands]]

### 🆕 ใหม่ใน v2.1.239

- **Plugin ที่ sync มาจาก claude.ai แสดงเป็น `name@synced`** — ใน cloud session ใช้กับ `claude plugin enable/disable <name>@synced` ได้ และจะไม่ทับ plugin ชื่อเดียวกันที่เราติดตั้งเองเด็ดขาด

### 🆕 ใหม่ใน v2.1.259

- **`--json` บน `claude plugin validate`** — พิมพ์รายงานผลตรวจแบบ machine-readable เอาไปใช้ต่อในสคริปต์/CI ได้สะดวก ดู [[02-cli-commands]]

### 🆕 ใหม่ใน v2.1.260

- **`/reload-plugins` ใช้ใน session แบบ headless ได้แล้ว** — โผล่ในรายการคำสั่งของ Claude Code Desktop และ SDK แล้ว ดู [[16-headless-mode]]

### 🆕 ใหม่ใน v2.1.265

- **`--plugin-dir` ชี้ไปที่โฟลเดอร์รวม plugin ได้แล้ว** — ชี้ไปที่โฟลเดอร์แม่ แล้วโฟลเดอร์ลูกทุกตัวที่มี manifest จะถูกโหลด และถ้าเพิ่ม/ลบโฟลเดอร์ลูกระหว่างที่ Claude รันอยู่ก็จับได้ ดู [[02-cli-commands]]

### 🆕 ใหม่ใน v2.1.273

- **sign in แล้วขอสิทธิ์เข้าถึง plugin บน claude.ai ด้วย** — การ sign in ด้วยบัญชี Claude ขอสิทธิ์เข้าถึง plugin ในบัญชี claude.ai ของเราเพิ่มเข้ามาแล้ว

### 🆕 ใหม่ใน v2.1.275

- **plugin ที่เปิดใช้บน claude.ai sync ลงเทอร์มินัล** — session ที่ sign in ด้วยบัญชี Claude นั้นจะดึง plugin ที่เปิดไว้ในบัญชี claude.ai มาใช้ ถ้าไม่ต้องการให้ตั้ง `syncClaudeAiPlugins: false` ดู [[06-configuration]]
- **`/plugin install <plugin> --marketplace <source>`** — ติดตั้ง plugin จาก marketplace ที่ระบุ ถ้ายังไม่ได้เพิ่ม marketplace นั้นไว้จะเสนอให้เพิ่มก่อน ดู [[03-slash-commands]]

### 🆕 ใหม่ใน v2.1.280

- **marketplace ที่ตั้งชื่อเลียนแบบชื่อสงวนจะถูกปฏิเสธ** — ถ้าชื่อ marketplace เลียนแบบชื่อ marketplace ที่สงวนไว้ จะเพิ่มไม่ได้ และถ้าเคยเพิ่มไว้แล้วก็จะหยุดโหลด
- **commit ที่บันทึกไว้ของ plugin ไม่หายตอนอัปเดต** — การอัปเดต plugin จาก GitHub repo หรือ git URL ที่ track branch/tag ไว้ จะไม่ทิ้ง `installed_plugins.json` ค้างที่ commit ตอนติดตั้งอีกต่อไป และ `claude plugin update` จะไม่ย้าย plugin ไปเป็น version "unknown" เมื่อไฟล์ snapshot ของ marketplace ทางการเป็น link หรือใหญ่เกินไป
- **skill ที่ปิดไว้ไม่ถูกแสดงว่าพัง** — skill ที่เราปิดเองจะขึ้น ◯ สีจาง ใน `/plugin` และ `/skills` แทนที่จะเป็น ✘ สีแดงซึ่งใช้กับ plugin ที่โหลดไม่สำเร็จ ดู [[11-skills]]

### 🆕 ใหม่ใน v2.1.281

- **`claude plugin validate` ตรวจ MCP server ด้วย** — รายงาน entry ใน `.mcp.json` ที่จะถูกทิ้งเงียบ ๆ ตอนโหลด, การอ้าง `${user_config.*}` ที่ไม่ได้ประกาศ และ URL ที่ไม่ปลอดภัย ดู [[09-mcp-servers]]
- **เตือนเมื่อ `${CLAUDE_PLUGIN_ROOT}` ไม่ได้ครอบ quote** — `claude plugin validate` เตือนเมื่อ hook แบบ shell-form ใช้ `${CLAUDE_PLUGIN_ROOT}` โดยไม่ครอบ quote (พังเมื่อ path ของ plugin มีช่องว่าง) และ error ตอน hook ของ plugin ล้มจะบอกชื่อ plugin ตัวต้นเหตุแล้ว

### 🆕 ใหม่ใน v2.1.285

- **`claude plugin configure <plugin>`** — แสดง option ของ plugin และบอกว่าตัวไหนยังไม่ได้ตั้ง หรือบันทึกค่าใหม่ที่อ่านจาก stdin ด้วย `--values-stdin` ดู [[02-cli-commands]]
- **`claude plugin install --config <server>.<key>=<value>`** — ตั้งค่าของ MCP server แบบ `.mcpb` ที่มากับ plugin ได้ตั้งแต่ตอนติดตั้ง ทำให้ server เริ่มทำงานได้เลยโดยไม่ต้องเข้า `/plugin` → Configure ดู [[09-mcp-servers]]
- **server `.mcpb` ที่ยังไม่ได้ตั้งค่าไม่ถูกข้ามเงียบ ๆ อีก** — `/plugin`, ข้อความตอนติดตั้ง และ `claude plugin install` จะบอกเมื่อ MCP server แบบ `.mcpb` ที่มากับ plugin ยังต้องตั้งค่า พร้อมชี้ไปที่ Configure

### 🆕 ใหม่ใน v2.1.286

- **source แบบ npm ของ plugin เข้มขึ้น** — การติดตั้ง plugin ปฏิเสธ npm source ที่เป็น git repository หรือโฟลเดอร์ และติดตั้ง dependency ของ plugin จาก package บน registry เท่านั้น
- **error ของ marketplace ที่ถูกปฏิเสธชัดขึ้น** — error ของ plugin จาก marketplace ที่ Claude Code ไม่ยอมโหลด จะบอกเหตุผลและวิธีแก้ แทนที่จะขึ้นแค่ "not found"

### 🆕 ใหม่ใน v2.1.287

- **Claude Mods** — plugin ปรับพฤติกรรมเชิงลึกของ Claude Code ได้แล้ว
- **mod ในตัว "You should know"** — มี side agent คอยระวังหลังให้ และ flag สิ่งที่เราหรือ Claude อาจมองข้าม · เปิดด้วย `/plugin enable cc-plugin-you-should-know@builtin` (สำหรับ session first-party ที่เปิด telemetry)
- **รายการ plugin บอกเมื่อ dependency ยังไม่ได้ติดตั้ง** — และการอัปเดต plugin จะลองติดตั้งที่ค้างไม่เสร็จใหม่ให้ · error ของ marketplace บอกเป็นภาษาคนว่าทำไม marketplace ถูกข้ามหรือถูกปฏิเสธ และต้องทำอะไรต่อ

### 🆕 ใหม่ใน v2.1.288

- **`$.ui.selection()` สำหรับ mod** — คืนข้อความที่เราเลือกล่าสุดในโหมด fullscreen และถ้าส่วนที่เลือกอยู่ใน transcript แถวเดียว ก็คืนแถวนั้นมาด้วย
- **`requestTimeout` ของ LSP ใน plugin** — LSP tool call timeout ที่ 60 วินาทีแทนที่จะค้างไปเรื่อย ๆ เมื่อ language server ใช้ dynamic capability registration หรือไม่ตอบ · ปรับได้ต่อ server ด้วย `requestTimeout`
- **ติดตั้ง plugin จาก GitHub fallback เป็น HTTPS** — `claude plugin install` บน macOS/Linux ที่ไม่มี GitHub SSH key จะ clone ผ่าน HTTPS แทนและพิมพ์ notice บอก

### 🆕 ใหม่ใน v2.1.289

- **`agent.spawn` สำหรับ teammate** — mod สั่ง spawn teammate ได้แล้วผ่าน `agent.spawn`
- **agent id เดียวกันทุก hook event ของ plugin** — plugin เห็น agent id ตัวเดียวกันของ agent หนึ่ง ๆ ในทุก hook event จึงจับคู่ event ได้โดยไม่ต้องเทียบจากชื่อ
- **สถานะ `idle` และ `waiting` ใน `$.agent.list()`** — รายการ agent บอกได้แล้วว่า agent ตัวไหนว่าง (idle) หรือรออยู่ (waiting) เพิ่มจากสถานะเดิมที่คืนมา

### 🆕 ใหม่ใน v2.1.290

- **`serverToolUses` ในผลของ hook `turn.step` ของ mod** — tool call ที่ API รันเอง (advisor) แต่ละตัวมี id, name, input, start และ end
- **`agentId` ใน event `tool.check` ของ plugin hooks** — hook แยกได้ว่า permission check มาจาก subagent หรือ session หลัก
- **`ceiling` ใน `tool.check`** — question และ verdict ที่ hook `tool.check` ของ mod อ่าน บอกระดับการอนุมัติที่องค์กรกำหนดให้ tool นั้น
- **type `ThemeKey` และ `Color`** ใน typings ของ plugin hooks · editor จึงแสดงสีของ theme ที่ mod ใช้วาดได้
- **`claude plugin validate` แสดง gating hook** — hook ที่ mod ลงทะเบียนไว้ที่ gating site ถูกแสดงพร้อมบอกว่ามี `.catch` หรือไม่ (`gatingHooks` เมื่อใช้ `--json`)
- **plugin hooks ตัดข้อความยาว** — ข้อความยาวจะถูกตัดและ log ไว้ แทนที่จะถูกปฏิเสธหรือทิ้งเงียบ ๆ · `$.process.spawn` ที่ mod อื่นปฏิเสธหลัง child รันไปแล้วจะบอกว่าคำสั่งรันแล้วแต่ plugin กักผลไว้

### 🆕 ใหม่ใน v2.1.292

- **`claude plugin install --marketplace <source>`** — เพิ่ม marketplace ให้เองถ้ายังไม่มี (ผ่าน policy check ชุดเดียวกับ `claude plugin marketplace add`) แล้วติดตั้ง plugin จาก marketplace นั้น
- **event `prompt.autocomplete`** — mod ใช้ hook นี้เพิ่มแถวของตัวเองลงในรายการ autocomplete ของช่อง prompt
- **prompt caching ใน `$.model.complete`** — `prompt` และ `system` รับข้อความเป็น block ได้ และใส่ `cache: true` ที่ block ไหนจะ cache request จนถึง block นั้น
- **workflow agent ใน `agent.spawn`** — mod hook เห็น workflow agent พร้อม run และ index แล้ว จึงปฏิเสธได้
- **`claude plugin test` ไม่ผ่านแบบเงียบ ๆ อีกต่อไป** — `expect` ที่ fail ใน hook ที่ test ลงทะเบียนไว้ หรือ stub answer ที่ engine ปฏิเสธ จะทำให้ test fail

### 🆕 ใหม่ใน v2.1.293

- **`isDeferred` ใน `$.tool.register`** — ตั้ง `false` เพื่อให้ schema ของ tool ใน mod อยู่ใน prompt ตั้งแต่แรก แทนที่จะซ่อนอยู่หลัง tool search
- **`mock.session` ใน `claude plugin test`** — test ของ mod ที่เรียก `$.session.append` อ่านแถวที่ append ไปกลับมาตรวจได้

### 🆕 ใหม่ใน v2.1.299

- **`claude plugin eval --disallow-tools`** (และ field `disallowed_tools` ใน case) กัน built-in tool บางตัว เช่น Agent ออกจาก eval run · run ที่จบด้วย API error ได้ 0 คะแนนและทำให้ suite exit 1
- **mod ที่ติดตั้งผ่าน managed settings ได้ความสามารถเพิ่ม** — `$.prompt.media` ให้ hook `prompt.submit` อ่าน bytes ของรูป/เอกสารที่แนบมา · `$.session.identity()` บอกว่า session sign in ด้วยวิธีไหน
- **UI ของ mod** — `Text` มี `size`, `weight`, `mono` และ `tabular` (`bold` deprecated ให้ใช้ `weight` แทน) · `Box` มีระยะห่างแบบตั้งชื่อ `xs` ถึง `xl`
- **`/plugin` และ `claude plugin validate` บอกชื่อ hook ของ mod ที่ถูกข้าม** ในที่ที่องค์กรจัดการ Claude Code

### 🆕 ใหม่ใน v2.1.300

- **`virtualText` ใน prompt decoration ของ mod** — ข้อความที่วาดในช่อง prompt แต่ไม่เข้าไปอยู่ใน draft หรือ prompt ที่ส่งออกไป
- **`$.ui.view({ agentId })`** — แสดง transcript ของ agent ใน view หลักเมื่อเราสั่ง · `$.ui.view({})` เพื่อกลับ
- **prop `dir` ของ `Text` ใน mod** — สำหรับข้อความขวาไปซ้าย: บน Windows และใน terminal ของ VS Code แถวจะอ่านตามทิศนั้นและชิดขวา
- **`agent.spawn` แก้ workflow agent ได้** — hook นี้เปลี่ยน `prompt` และ `model` ของ workflow agent ได้แล้ว จากเดิมทำได้แค่ปฏิเสธ ดู [[39-dynamic-workflows]]
- **hook `prompt.change` ของ mod** — ถูกเรียกเมื่อข้อความในช่อง prompt เปลี่ยนโดยไม่ได้พิมพ์แก้: เรียกประวัติขึ้นมา, ล้าง, undo หรือ plugin เติมข้อความให้

### 🆕 ใหม่ใน v2.1.301

- **`rows` ใน `Input` ของ mod** — ช่องข้อความหลายบรรทัดใน terminal: Enter ส่ง · Shift+Enter หรือ backslash ก่อน Enter ขึ้นบรรทัดใหม่
- **tree เหนือ dialog คำถามรองรับมากขึ้น** — ใน VS Code และแอป desktop/mobile tree ของ mod ใส่ Markdown ได้และยาวได้ถึง 48 แถว · ใน terminal ยังเป็น 12 แถวแบบข้อความล้วน
- **`.catch` ของ mod hook ทำงานเฉพาะตอน hook throw หรือ timeout** — event ที่เกิดใต้การเรียกของ hook เองจะข้าม hook นั้นไปโดยไม่ถาม `.catch`
- **`$.env.set` คืนผลลัพธ์** — resolve เป็น `{}` เมื่อ set/unset ตัวแปรสำเร็จ หรือ `{ deny }` พร้อมเหตุผลเมื่อเขียนไม่ได้

### 🆕 ใหม่ใน v2.1.304

- **`decider: "person"` ในคำตอบ `tool.check` ของ mod** — มีแค่ permission dialog หรือ callback ของ host ที่อนุมัติคำขอนั้นได้ · ในที่ที่ไม่มีใครให้ถาม คำขอจะถูกปฏิเสธพร้อมเหตุผลของ mod ดู [[05-permissions]]
- **`e.isReadOnly` ใน event `tool.check`** — ตั้งค่าเมื่อการเรียก tool นั้นเป็นแบบอ่านอย่างเดียว
- **hook `settings.read` เห็นทุกชั้นของ settings** — ได้รับแต่ละ layer และเขียน settings ที่ merge แล้วใหม่ได้ ทำให้ managed mod ตั้ง setting ขององค์กรเป็นเพดานได้ รวมถึง `cleanupPeriodDays` ที่ใช้ตอนกวาดลบตาม retention ดู [[06-configuration]]
- **transcript บอกชื่อ mod hook ที่ถูกข้าม** — เมื่อ plugin ที่รันก่อนข้าม hook ของ mod เรา จะมีบรรทัดใน transcript ระบุ event และ plugin นั้น
- **`claude plugin validate` ไม่ทำนายแล้วว่า hook ของ mod จะรันที่ไหน** — ตัดหมายเหตุเหล่านั้นออก

### 🆕 ใหม่ใน v2.1.305

- **plugin ที่ Claude Desktop mount ตาม path ไม่ได้ `allowed-tools` ภายใต้ `allowManagedPermissionRulesOnly`** — เมื่อ managed settings ขององค์กรตั้งค่านี้ plugin ที่ Claude Desktop mount ตาม path จะไม่คง `allowed-tools` ของตัวเองอีกต่อไป ดู [[05-permissions]]

### 🆕 ใหม่ใน v2.1.323

- **`engines["claude-code"]` ใน `plugin.json`** — plugin ที่อยู่นอกช่วงเวอร์ชัน Claude Code ที่ระบุไว้จะไม่ถูกติดตั้ง อัปเดต หรือโหลด · ตอน install และ update จะเลือกเวอร์ชันใหม่สุดที่เข้าช่วง
- **`claude plugin validate` ตรวจ type ของ TypeScript hooks module ของ plugin** — ผลแต่ละข้อเป็น warning และ `--strict` จะ fail · ยังแสดง `$` noun ที่ hook `engine.create` ของ mod เพิ่ม กันไว้ หรือแทนที่ด้วย
- **hook `engine.create` ต้องระบุชื่อตรง ๆ** — hook แบบ `*`, namespace หรือ negated บน `engine.create` ตอนนี้ทำได้แค่สังเกต · ถ้าจะเพิ่มหรือกัน `$` noun ให้ hook `engine.create` ด้วยชื่อ · `claude plugin validate` จะ fail mod ที่ hook `engine.create` ไม่ได้เขียนในรูปแบบเดียวที่รับ ส่วน mod ที่ติดตั้งไว้แล้วยังโหลดได้
- **hook `tool.list` มีผลทุกที่** — tool ที่เพิ่มหรือเอาออกมีผลกับโมเดลและทุก agent
- **`unsetOptionCount` ในผลของ `claude plugin install --json`** — บอกจำนวน option ใน `userConfig` ที่ยังไม่ได้ตั้ง
- **setting `agent` ของ plugin ถูก deprecate** — ยังมีผลอยู่ แต่จะเตือนตอนเริ่ม ใน `claude plugin list` และใน `claude plugin validate`

### 🆕 ใหม่ใน v2.1.325

- **MCP bundle ของ plugin (`.mcpb`, `.dxt`) แตกไฟล์ไว้ใต้ plugins directory** — ไม่ใช่ `.mcpb-cache` ในโฟลเดอร์ของ plugin แล้ว ทำให้โฟลเดอร์ plugin แบบ read-only โหลดได้ · ตัวที่ดึงจาก URL จะดาวน์โหลดใหม่หนึ่งครั้ง
- **`pluginDigests` ถูก deprecate และถูกเมิน** — plugin จาก remote marketplace ที่ managed settings ประกาศ เปิดใช้ และระบุใน `prependPlugins` หรือ `appendPlugins` จะนับเป็นของ organization
- **path และ link ที่ไม่ปลอดภัย** — การโหลด plugin จะข้าม และ `claude plugin validate` จะรายงาน path และ link ที่ไม่ปลอดภัยบางแบบในโฟลเดอร์ของ plugin
- **skill ซ้อนใน plugin ของ `--plugin-dir`** — โฟลเดอร์ `.claude/skills` ใน plugin ที่โหลดด้วย `--plugin-dir` จะไม่โหลดจาก session ที่เริ่มในโฟลเดอร์ระดับบนอีกต่อไป · ให้เริ่ม Claude Code ในโฟลเดอร์ plugin แทน
- **marketplace `ref` รับ full commit ID ของ commit ใดก็ได้บน branch หรือ tag** — client ก่อน 2.1.325 จะ clone pin แบบนี้ไม่ได้ marketplace ที่ pin แบบนี้จึงโหลดไม่ขึ้นบน client เหล่านั้น
- **ตั้งแค่ `ALL_PROXY` จะใช้ CONNECT tunnel** สำหรับดาวน์โหลด plugin marketplace และ plugin · proxy ที่ไม่รับ CONNECT จะทำให้ดาวน์โหลดล้ม

### 🆕 ใหม่ใน v2.1.326

- **field แสดงผลใน `plugin.json` ที่ผิดรูปไม่บล็อก plugin อีกต่อไป** — plugin ที่เปิดไว้แต่เคยถูกปฏิเสธเพราะ field แสดงผลอย่าง `author` หรือ `homepage` ผิดรูป ตอนนี้โหลดได้พร้อม hooks และ MCP server · `/plugin` และ `claude plugin list` จะบอก field ที่ถูกเมิน · admin ควรตรวจ plugin ที่ deploy อยู่
- **uninstall ลบไฟล์ที่แตกจาก MCP bundle ด้วย** (`.mcpb`, `.dxt`) เว้นแต่ plugin อื่นใช้ bundle เดียวกัน
- **session ใน worktree บางแบบข้าม plugin settings บางตัว** — มี notice บอกว่าข้ามอะไรไป
- **คำถาม uninstall, remove และ switch ใน `/plugin` เป็นรายการ** ตอบด้วยลูกศรและ Enter หรือ Esc เพื่อยกเลิก · กด `y`, `n`, `u` ตอบไม่ได้แล้ว
- **prop ใหม่ของ UI ใน mod** — `overflowX="scroll"` บน `Box` และ `maxLines` กับ `wrap="clip"` บน `Text`

### 🆕 ใหม่ใน v2.1.330

- **easel — mod วาดกราฟในตัว** — วาดกราฟเมื่อขอ และใต้ผลลัพธ์ metrics จาก MCP บนแพ็กเกจ Pro, Max และ Team/Enterprise (ถ้ามีให้ใช้) บน macOS และ Linux · ปิดกราฟอัตโนมัติได้ใน `/config`
- **`commandPrinted` และ `commandFailed` ใน `claude plugin install --json`** — `commandPrinted` เป็น true เมื่อคำสั่ง install ของ plugin เขียนลง stderr · `commandFailed` เมื่อคำสั่งนั้น exit ด้วย error, ถูก kill หรือ timeout
- **notice เรื่อง marketplace ใน cloud และ self-hosted runner session** — เมื่อดึง plugin marketplace ไม่ได้เพราะ repository ของมันไม่ใช่ของ session และบน self-hosted runner เมื่อ git ที่ Anthropic จัดการปฏิเสธ repository ของ plugin เอง (บอกชื่อ plugin และวิธีแก้) ดู [[41-background-agents]]

### 🆕 ใหม่ใน v2.1.331

- **`optionalDependencies` ใน plugin manifest** — plugin ที่ติดตั้งมาพร้อมกับ plugin ที่ระบุมันไว้ แต่ปิดหรือถอนการติดตั้งแยกเองได้ · notice ตอน plugin auto-update จะบอกชื่อ plugin ที่เพิ่งติดตั้งในฐานะ dependency แยกจาก plugin ที่อัปเดต
- **การเปลี่ยนแปลงที่กำลังจะมา: marketplace แบบ managed auto-update เป็นค่าเริ่มต้น** — ใน release ในอนาคต (ตั้งแต่ 30 พฤศจิกายน 2026 เป็นต้นไป) plugin marketplace ใน managed `extraKnownMarketplaces` จะ auto-update โดย default · ตั้ง `"autoUpdate": false` ที่ entry นั้นเพื่อไม่เข้าร่วม ดู [[06-configuration]]

### 🆕 ใหม่ใน v2.1.333

- **`claude plugin validate` แสดงข้อมูลมากขึ้น** — มีรายการ `Runs` ของคำสั่งและ server ที่ไฟล์ของ plugin หรือ marketplace เองระบุไว้ · `--json` เพิ่มชื่อที่ mod register (พร้อมเครื่องหมายบน call ที่อาจ register ชื่ออื่น) · และแสดง mod ที่ hook `ui.key` อาจกิน Enter ในช่อง prompt
- **ของใหม่ใน `/plugin`** — แท็บ Built-in แสดง built-in plugin แยกตามกลุ่ม (และตัวที่ setting ขององค์กรล็อกเปิดหรือปิดไว้), แถว `Used by` แสดง mod ที่เรียก noun ที่ mod อื่นให้ไว้ และคำเตือนที่บอกชื่อโฟลเดอร์เมื่อ skill folder ของ plugin สองตัวได้ชื่อเดียวกัน ดู [[03-slash-commands]]
- **API ใหม่สำหรับ mod (ไฮไลต์)** — `$.session.load` พร้อม event `session.load` ที่ veto ได้สำหรับ `/resume`, `/clear`, `/branch` และ `/rewind` · event `session.state` (busy, waiting, idle) · event `ui.key` · `$.ui.render` · `$.model.stream` และ `schema`/`thinking` บน `$.model.complete` · `$.http.stream` · `$.fs.remove`, `$.fs.rename`, `$.fs.copy` และ compare-and-set (`ifVersion`) บน `$.fs` และ `$.store` · `lasts: "transcript"` บน `$.state.set` · trait ของ tool บน `$.tool.register` · `dispose()` บนค่าที่ register call คืนมา · `$.session.waitUntil` (รอได้สูงสุด 30 วินาทีตอนจบใน `-p` และ SDK) · `wait: false` และ `consent` บน `$.prompt.submit` · render site `Ask` และ `Placeholder` · `promptCache` ใน `$.session.usage()` · mod ส่ง record ไป OpenTelemetry ได้ในชื่อ `claude_code.plugin_event` ดู [[06-configuration]]
- **พฤติกรรม mod ที่เปลี่ยน** — output ของ `/compact` ไปถึง `session.append` ผ่าน door `compaction` แล้ว ซึ่งทำให้ mod ที่ match มันบน door `command` พัง · `next.origin` บน `$` call ของ mod เพิ่ม `pluginId` (และ `isOfficial`) ทำให้ test ของ mod ที่เทียบ origin แบบตรงตัวต้องใส่ field ใหม่ · `session.end` ถูกเรียกเมื่อ Claude Code restart ตัวเอง และด้วย reason `unload` เมื่อ plugin ของ mod ถูกปิดหรือถอนการติดตั้ง

### 🆕 ใหม่ใน v2.1.334

- **pane ของ mod แบบเต็ม terminal** — `placement: "full"` ทำให้ pane ของ mod เต็ม terminal ในโหมด fullscreen จนกว่าจะกด Esc และ `autoFocus` ของ `Client` ทำให้ `Client` รับปุ่มกดได้ตั้งแต่แรก

### 🆕 ใหม่ใน v2.1.335

- **cloud session โหลด plugin และ mod จาก `.claude/skills` ของ repository** — hook ที่อ้างออกนอกโฟลเดอร์ plugin ของตัวเองด้วย `../` จะล้มเหลวที่นั่น และอาจบล็อก shell command ได้
- **mod เรียก `on()` ภายใน hook `session.start` ได้** — จึงลงทะเบียน hook ตามผลของ fetch หรือ MCP call ได้
- **mod event `session.stop` เพิ่ม `source` และ `via`** — บอกว่าใครส่ง Stop และส่งมาทางไหน
- **`claude plugin list --json` เพิ่ม `requiredByOrganization`** — สำหรับ plugin ที่องค์กรกำหนดให้ต้องมี
- **plugin ที่ fetch ตอนเริ่มครั้งแรกแบบ headless** (`-p`, Agent SDK) อาจยังไม่โหลดจนกว่าจะเริ่มครั้งถัดไปหรือ SDK reload ดู [[16-headless-mode]]

### 🆕 ใหม่ใน v2.1.336

- **Mod API: `$.process.open` และ `view.isScrolledBack`** — ถือ child process ที่รันยาว ๆ ไว้ได้ และบอกได้ว่า transcript แบบ fullscreen ถูกเลื่อนออกจากด้านล่างอยู่หรือไม่
- **`claude plugin validate` เตือนเมื่อ plugin มีไฟล์ในโฟลเดอร์ `bin/`** — claude.ai ปฏิเสธ plugin แบบนี้ · `--strict` จะ fail กับ plugin แบบนี้แล้ว

### 🆕 ใหม่ใน v2.1.337

- **`/plugin install <git address>`** — ใน terminal พิมพ์หรือวาง address แบบ `git@`, `https://` หรือ `owner/repo` เพื่อติดตั้ง plugin แล้วใช้ได้ทันที
- **ไฮไลต์ Mod API** — `overflowY="scroll"` สำหรับ pane, chord ที่ยังไม่ผูกใน `ui.key`, spinner สำหรับ `Progress` ที่กำลังรัน, file path ที่คลิกได้ใน Markdown ของ mod และ picture card (`Button` ใส่ `Box` และ `Image` รวมเป็น control เดียวได้)
- **plugin ที่ติดตั้งจากที่อื่นโหลดได้โดยไม่ต้อง `/reload-plugins`** — session ที่เปิดอยู่รับ plugin ที่ติดตั้งด้วย `claude plugin install` จาก terminal อื่น หรือจาก SessionStart hook ได้เลย
- **plugin ที่องค์กรบล็อกจะไม่รับ option** — `claude plugin configure`, `claude plugin install --config` และ `/plugin install` ปฏิเสธ option ของ plugin ที่องค์กรบล็อกไว้

### 🆕 ใหม่ใน v2.1.339

- **`/plugin install <name>@<marketplace>`** — ติดตั้งที่ user scope ทันทีเมื่อพิมพ์ แทนการเปิดหน้ารายละเอียด
- **session ที่เปิดอยู่โหลด plugin ที่เพิ่งติดตั้งเอง** — ไม่ต้องถามหรือรอ `/reload-plugins`
- **Mod API** — `$.model.complete` และ `$.model.stream` รับ messages, tools และ option `from` (`from` ทำบทสนทนาต่อจาก prefix ที่ cache ไว้) · โค้ดของ mod เองรันแบบไม่มี JIT แล้ว

### 🆕 ใหม่ใน v2.1.340

- **การแก้ listing ของ marketplace จาก third-party** — ส่วนใหญ่จะมาถึงคุณเมื่อมี plugin version ใหม่หรือติดตั้งใหม่เท่านั้น

### 🆕 ใหม่ใน v2.1.346

- **คำเตือนเมื่อ option หรือ secret ที่ plugin บันทึกไว้อาจยังไม่ถูกลบ** — จาก `claude plugin uninstall` และ `/plugin` พร้อมบอกว่าควรทำอะไรต่อ
- **`claude plugin validate` รายงานไฟล์ในโฟลเดอร์ `bin/` ของ plugin เป็น note ไม่ใช่ warning** — `--strict` จึงไม่ fail เพราะไฟล์เหล่านี้อีก

### 🆕 ใหม่ใน v2.1.347

- **คำเตือนเมื่อลบ option หรือ secret ที่ plugin บันทึกไว้ไม่ได้** — ตอนลบ plugin marketplace หรือรัน `claude plugin prune`
- **mod ไม่แสดงบรรทัด routine ใน transcript** — เช่น load และ reload · ความล้มเหลวยังแสดงอยู่

### 🆕 ใหม่ใน v2.1.348

- **การอัปเดต marketplace ไม่ลบงานที่คุณแก้เองและยังไม่ได้ push** — การแก้ในโฟลเดอร์ของ marketplace จะถูกย้ายไป `~/.claude/plugins/.trash` ชั่วระยะหนึ่งแทนการลบ
- **Mods: `ui.offer` ทำงานก่อนสร้าง prompt suggestion ด้วย** — mod จึงปฏิเสธได้ · ใช้ `place: "toast"` ถ้าต้องการรับเฉพาะ toast

### 🆕 ใหม่ใน v2.1.349

- **Claude Platform เป็น plugin ที่มากับระบบ** — ค้นเอกสาร Claude API ให้ระหว่างที่คุณพัฒนา บน Pro, Max และ Ultra ใน session แบบ interactive ใน terminal · ปิดได้ใน `/plugin`
- **session แบบ interactive ไม่โหลด plugin ที่ยังไม่ได้ติดตั้งจาก `enabledPlugins` ของโปรเจกต์แล้ว** — เมื่อตั้งค่า `extraKnownMarketplaces` ของโปรเจกต์ · ให้ติดตั้ง plugin หรือรัน `/reload-plugins`
- **ตอน startup จะไม่ดาวน์โหลด plugin บางตัวจาก `enabledPlugins` ของคุณเองแล้ว** — เมื่อมีแค่โปรเจกต์ที่ประกาศ marketplace ของ plugin นั้น หรือโปรเจกต์ตั้ง environment variable เอง · ให้รัน `claude plugin install`

### 🆕 ใหม่ใน v2.1.352

- **managed setting `pluginRedirects`** — องค์กรย้ายผู้ใช้จาก plugin หนึ่งไปยังสำเนาที่ตรวจแล้วใน marketplace ที่องค์กรดูแลได้ โดยคงสถานะเปิดใช้งานและ option ที่ไม่ใช่ความลับไว้
- **`claude plugin list --json` แสดง placeholder `${user_config.*}` ของ server `.mcpb` หรือ `.dxt` ของ plugin** — เหมือนที่ทำกับ plugin server อื่น

### 🆕 ใหม่ใน v2.1.353

- **Mods: option `{ asApp: true }` ของ `$.mcp.call`** — เรียก MCP tool ที่ติดป้าย app-only (`_meta.ui.visibility: ["app"]`) ซึ่งซ่อนจากโมเดล
- **`claude plugin disable --all` ไม่แตะ built-in plugin ที่เปิดเป็นค่าเริ่มต้น** — ถ้ารอบก่อนปิดไปแล้ว ให้รัน `claude plugin enable cc-plugin-<name>@builtin`
- **VS Code: `/plugin install <plugin>@<marketplace>` และ `/plugin install <plugin> --marketplace <source>`** — เปิดขั้นติดตั้งของ plugin นั้น

### 🆕 ใหม่ใน v2.1.354

- **plugin ที่ติดตั้งจาก npm ต้องใช้ npm 7 ขึ้นไป** — ตัว wrapper ที่ครอบ `npm` ต้องส่งต่อ `NODE_OPTIONS` และอยู่ในโฟลเดอร์เดิม

---

---

## Navigation

- ⬅️ Previous: [[17-ide-integration]]
- ➡️ Next: [[19-session-management]]
- 🏠 Index: [[README]]
- 🌐 Other language: [[../en/18-plugins]]
