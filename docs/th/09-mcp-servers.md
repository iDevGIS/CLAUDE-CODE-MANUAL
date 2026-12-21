---
title: "MCP Servers (Model Context Protocol)"
section: 9
lang: th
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

### ประโยชน์และ Use Cases

> **ทำไมต้องใช้ MCP?**
>
> MCP ทำให้ Claude Code **เชื่อมต่อกับเครื่องมือภายนอกได้** — ไม่ใช่แค่อ่าน/เขียนไฟล์ในโปรเจกต์ แต่ยังสามารถเข้าถึง Database, ส่งข้อความ Slack, อ่านเอกสารจาก Google Drive, ควบคุม Browser ได้อีกด้วย

**Use Cases:**

| MCP Server | Use Case | ตัวอย่างการใช้งานจริง |
|-----------|----------|-------------------|
| **Puppeteer** | ทดสอบ UI อัตโนมัติ | "เปิดหน้า Login, กรอก Email/Password, กดปุ่ม Submit แล้วถ่าย Screenshot" — Claude ทำทั้งหมดนี้ให้ผ่าน Browser จริง |
| **Slack** | แจ้งเตือนทีม | "ส่งข้อความไป #dev-channel ว่า Deploy เสร็จแล้ว" — Claude ส่ง Slack ให้ทันที |
| **GitHub** | จัดการ PR/Issues | "ดู Issues ที่ยังเปิดอยู่ในโปรเจกต์ X แล้วสรุปให้" — Claude อ่าน Issues จาก GitHub ตรง ๆ |
| **Google Drive** | อ่านเอกสาร Spec | "อ่าน Google Doc เรื่อง API Spec แล้วสร้าง Endpoint ตามนั้น" — Claude อ่านเอกสารแล้วเขียนโค้ดให้ |
| **Linear/Jira** | จัดการ Tasks | "สร้าง Ticket ใน Linear สำหรับ Bug ที่เพิ่งเจอ" — Claude สร้าง Ticket พร้อมรายละเอียดให้ |
| **Notion** | อ่าน/เขียนเอกสาร | "อัปเดต Meeting Notes ใน Notion ด้วยสรุปจาก Code Review" — Claude เขียนลง Notion ให้ |
| **Database MCP** | Query ข้อมูลจริง | "ดูว่ามี User กี่คนที่ลงทะเบียนวันนี้" — Claude Query Database แล้วตอบ |
| **Custom MCP** | เชื่อมต่อ Internal Tools | สร้าง MCP Server เอง เชื่อมต่อกับระบบภายในองค์กร |

**ตัวอย่างสถานการณ์จริง:**

```
สถานการณ์: ทีมรายงาน Bug ว่าปุ่ม Submit ไม่ทำงานบนหน้า Login

ก่อนมี MCP:
  1. เปิด Browser เอง
  2. ไปหน้า Login
  3. ทดสอบเอง
  4. ถ่าย Screenshot
  5. กลับมาบอก Claude

หลังมี Puppeteer MCP:
  คุณ: "ลองเปิดหน้า Login แล้วทดสอบปุ่ม Submit ให้หน่อย"
  Claude: (เปิด Browser → กรอกฟอร์ม → กดปุ่ม → ถ่าย Screenshot → วิเคราะห์ Error)
  Claude: "เจอปัญหาแล้ว ปุ่ม Submit มี event handler ที่ throw Error เพราะ..."
  → Claude ทำทั้งหมดเองโดยไม่ต้องออกจาก Terminal
```

### MCP คืออะไร?

โปรโตคอลที่เชื่อมต่อ Claude Code กับเครื่องมือและแหล่งข้อมูลภายนอก เช่น ฐานข้อมูล, API, Cloud Services

### MCP Servers ที่มีให้ใช้

- **Google Drive** - เข้าถึงเอกสาร
- **Slack** - อ่าน/เขียนข้อความ
- **GitHub** - เข้าถึง Repos, PRs, Issues
- **Linear** - Project Management
- **Jira** - Issue Tracking
- **Notion** - Notes และ Databases
- **Puppeteer** - ควบคุม Browser
- และอื่น ๆ อีกมากมาย

### วิธีตั้งค่า MCP Server

**ใน settings.json:**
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

**ใน .mcp.json (ระดับโปรเจกต์):**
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

**ผ่าน CLI:**
```bash
claude mcp add <server-name>
```

**ผ่าน CLI Flag:**
```bash
claude --mcp-config ./mcp.json
```

### การใช้งาน MCP ในเซสชัน

- เครื่องมือ MCP จะปรากฏเป็นคำสั่งที่ใช้ได้
- ใช้รูปแบบ `mcp__<server>__<tool>` ในการเรียก
- ใช้ `/mcp` เพื่อดูสถานะ Server
- สิทธิ์ MCP ตั้งค่าได้ใน `permissions.allow/deny`

### ตัวอย่าง: ตั้งค่า Puppeteer MCP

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

ใช้งาน: Claude สามารถเปิดเว็บ, ถ่ายสกรีนช็อต, คลิกปุ่ม ฯลฯ ได้

### 🆕 ใหม่ใน v2.1.198

- **เข้มความปลอดภัย** — `claude mcp list`/`get` ไม่ spawn server จาก `.mcp.json` ที่ repo อนุมัติตัวเองผ่าน `.claude/settings.json` ที่ commit มา; workspace ที่ยังไม่ trust จะเห็นเป็น `⏸ Pending approval`

### 🆕 ใหม่ใน v2.1.212

- **MCP call ที่รันนานย้ายไป background เอง** — MCP tool call ที่รันเกิน 2 นาทีจะถูกย้ายไปทำงาน background อัตโนมัติ เพื่อให้ session ใช้งานต่อได้; ปรับ threshold หรือปิดได้ด้วย `CLAUDE_CODE_MCP_AUTO_BACKGROUND_MS`

### 🆕 ใหม่ใน v2.1.218

- **error ตอนต่อไม่ติดชัดขึ้น** — `claude mcp list` และ `/mcp` แสดง HTTP status พร้อมข้อความ error เมื่อ server ต่อไม่สำเร็จ และเตือนถ้าค่าใน MCP config มี whitespace แอบนำหน้า/ต่อท้าย

### 🆕 ใหม่ใน v2.1.219

- **`mcp_server_errors` ใน init event ของ headless** — init event แบบ `stream-json` แสดงรายการ `--mcp-config` ที่ถูกข้ามเพราะไม่ผ่าน config validation; ส่วนการรันใน terminal จะพิมพ์คำเตือนตอน startup แทน
- **การ resolve `${VAR}` ของ managed เปลี่ยน** — รายการ allowlist/denylist ของ managed MCP ตอนนี้ resolve `${VAR}` จาก environment ตอน startup และ `env` ของ managed settings ไม่ใช่จาก `env` ใน settings ไฟล์อีกต่อไป

### 🆕 ใหม่ใน v2.1.221

- **tool search ใช้บน Google Vertex AI ได้อีกครั้ง** — เปิดใช้กลับมาสำหรับโมเดลรุ่น Claude 4.5 ขึ้นไป ทำให้ schema ของ MCP tool แบบ deferred โหลดตอนต้องใช้ได้บน Vertex ด้วย
- **server จาก `--mcp-config` ต่อให้เสร็จก่อน turn แรกใน print mode** — บน `claude -p` เครื่องมือ MCP พร้อมใช้ตั้งแต่ต้น ไม่เกิดอาการโมเดลพิมพ์ tool call ออกมาเป็นข้อความธรรมดาอีก

### 🆕 ใหม่ใน v2.1.259

- **managed setting `managedMcpServers`** — องค์กรจัด MCP server แบบ HTTP/SSE ให้ผู้ใช้ทุกคนได้ โดยใช้รูปแบบ entry เดียวกับ `.mcp.json`; ส่วน entry ที่ระบุ command ให้รันจะถูกข้าม
- **`allowedMcpServers` คุมเฉพาะ server ที่ผู้ใช้เพิ่มเองแล้ว** — server จาก managed ที่ allowlist เราเคยกรองออกจะกลับมาโหลดเมื่ออัปเกรด; ถ้าไม่อยากให้โหลดต้องใช้ `deniedMcpServers` กันไว้

### 🆕 ใหม่ใน v2.1.265

- **ยังไม่ลงทะเบียน OAuth client จนกว่าจะ sign in จริง** — สำหรับ remote MCP server ที่ต้อง authenticate ตัว Claude Code จะรอให้เรา authenticate ก่อน แล้วค่อยไปลงทะเบียน OAuth client กับ server นั้น

### 🆕 ใหม่ใน v2.1.273

- **รู้ทันทีเมื่อ server หลุดถาวร** — ถ้า MCP server หลุดกลาง session แล้วการ reconnect อัตโนมัติยอมแพ้ จะมี notification บอกพร้อมชี้ให้ไปดูที่ `/mcp`
- **sign-in ของ server หมดอายุแล้วบอกวิธีแก้** — เมื่อการ authenticate ของ server หมดอายุกลาง session ข้อความจะบอกให้ไป re-authenticate ด้วย `/mcp`

### 🆕 ใหม่ใน v2.1.274

- **จำกัดเวลารอ server ที่ยังต่อไม่เสร็จในเทิร์นแรก** — `CLAUDE_CODE_MCP_STARTUP_WAIT_MS` กำหนดเพดานว่าเทิร์นแรกของ session แบบ non-interactive จะรอ MCP server ที่ยังเชื่อมต่อไม่เสร็จได้นานแค่ไหน ตั้ง `0` = ไม่รอเลย ดู [[23-environment-variables]]

### 🆕 ใหม่ใน v2.1.280

- **ปรับเพดานความยาวของ description ได้แล้ว** — `CLAUDE_CODE_MAX_MCP_DESCRIPTION_LENGTH` ใช้เปลี่ยนเพดาน 2,048 ตัวอักษรของ description ของ MCP tool และ instructions ของ server โดยมีผลกับทุก MCP server ใน session ดู [[23-environment-variables]]
- **server ที่เพิ่มกลับด้วยชื่อเดิมจะ reconnect ให้** — หลังสั่ง `claude mcp remove` แล้วเพิ่มกลับด้วยชื่อเดิม จะไม่ขึ้นว่าต้อง authenticate ใหม่อีกต่อไป
- **`/mcp` ใช้ไอคอนเตือนแบบเดียวกันแล้ว** — ทั้งลิสต์ server, หน้ารายละเอียด และ `/plugin` ใช้ ⚠ เหมือนกันสำหรับ server ตัวเดียวกัน

### 🆕 ใหม่ใน v2.1.281

- **URL-mode elicitation** — บน connection ที่ใช้ protocol 2026-07-28 server ขอให้ Claude Code เปิด flow ผ่านเบราว์เซอร์ได้ และถ้า server ไม่มีทางยืนยันว่าเสร็จแล้ว จะไม่มี dialog รอค้างบนจอ
- **resource ของ MCP Apps UI ไม่โผล่ในลิสต์ resource** — tool ลิสต์ resource และคำแนะนำตอน @-mention จะข้ามมันไป แต่อ่านด้วย URI ตรง ๆ ยังได้
- **`claude plugin validate` ตรวจ MCP server ของ plugin** — รายงาน entry ใน `.mcp.json` ที่จะถูกทิ้งเงียบ ๆ ตอนโหลด, การอ้าง `${user_config.*}` ที่ไม่ได้ประกาศ และ URL ที่ไม่ปลอดภัย ดู [[18-plugins]]

### 🆕 ใหม่ใน v2.1.282

- **server ที่ตั้งชื่อ `anthropic-skills` หรือ `claude-ai` จะไม่ลิสต์ skill หรือ prompt** — tool ของมันยังใช้ได้ตามปกติ · ถ้าอยากให้ลิสต์กลับมาให้เปลี่ยนชื่อ server ใน MCP config · namespace สองชื่อนี้สงวนไว้ให้ skill ที่ sync มาจาก claude.ai ดู [[11-skills]]

### 🆕 ใหม่ใน v2.1.283

- **ยกเลิกการสงวนชื่อ `claude-ai`** — MCP server ที่ชื่อ `claude-ai` กลับมาลิสต์ skill และ prompt ได้แล้ว ดู [[11-skills]]
- **รูปที่ MCP tool ส่งกลับมาถูกเซฟเป็นไฟล์ด้วย** — เพื่อให้ Bash, Read และเครื่องมืออื่นเปิดอ่านได้
- **`/context` นับ instructions ของ MCP server** เป็นแถวของตัวเองและรวมใน total
- **รายการ tool ใน `/mcp`** แสดงได้มากขึ้นในหน้าเดียว เลื่อนด้วยปุ่ม page และเมาส์ได้ และติดไอคอนเตือนให้ tool ที่องค์กรบล็อกไว้
- **OpenTelemetry `tool.output` ครอบ MCP tool แล้ว** — เมื่อตั้ง `OTEL_LOG_TOOL_CONTENT=1` ผลลัพธ์ของ MCP tool, WebFetch และ WebSearch จะอยู่ใน span event `tool.output` ด้วย ดู [[23-environment-variables]]

### 🆕 ใหม่ใน v2.1.284

- **`/mcp reconnect all`** — ใน terminal แบบ interactive สั่งลองต่อใหม่ทุก MCP server ที่ต่อไม่ติดหรือรอ authentication ในทีเดียว ดู [[03-slash-commands]]
- **turn แรกแบบ non-interactive ยังรอ server ที่ระบุชื่อไว้** — MCP server ที่ถูกอ้างใน `--allowedTools` หรือใน hook แบบ `mcp_tool` ได้เวลาต่อสูงสุด 2 วินาที แม้ตั้ง `CLAUDE_CODE_MCP_STARTUP_WAIT_MS` เป็น `0` ดู [[23-environment-variables]]

### 🆕 ใหม่ใน v2.1.287

- **URL prompt บน protocol 2025-11-25** — MCP server ที่ใช้ protocol 2025-11-25 แสดง URL prompt ได้แล้ว เช่น ให้ไป sign in · ถ้า server ต่อไม่ติดหลังอัปเดตนี้ ให้เพิ่ม `"bareElicitationCapability": true` ใน entry ของ server นั้นใน MCP config
- **`alwaysLoad: false` defer ทั้ง server** — ตั้งค่านี้ที่ MCP server แล้ว tool ทุกตัวของ server นั้นจะถูก defer ไว้หลัง tool search

### 🆕 ใหม่ใน v2.1.288

- **prompt ให้ re-authenticate เมื่อขอ OAuth scope เพิ่ม** — ถ้า MCP server ขอ OAuth scope เพิ่มระหว่าง tool call จะมี prompt ให้ authenticate ใหม่
- **URL prompt รอจนกด "I'm done, continue"** — สำหรับ server ที่บอกไม่ได้ว่าเราทำเสร็จเมื่อไร tool call จะรอให้ยืนยันก่อน จะได้ทำในเบราว์เซอร์ให้เสร็จก่อน

### 🆕 ใหม่ใน v2.1.292

- **stdio server negotiate protocol 2026-07-28 เป็นค่า default** — ทุกการติดตั้ง รวม Bedrock, Vertex และ Foundry · ตั้ง `MCP_PROTOCOL_NEGOTIATION=legacy` เพื่อ opt out ดู [[23-environment-variables]]
- **จำ stdio server ที่ต่อช้าไว้ 7 วัน** — local server ที่ไม่ตอบ protocol check แบบใหม่ หลังต่อช้าไปหนึ่งครั้งจะถูกต่อแบบเก่าโดยไม่ต้องรอ
- **`claude -p` และ SDK session เริ่มเร็วขึ้น** — turn แรกไม่ต้องรอ HTTP และ SSE MCP server ตอบ `resources/list` แล้ว

### 🆕 ใหม่ใน v2.1.295

- **claude.ai connector negotiate protocol 2026-07-28 เป็นค่า default** — บนการติดตั้งที่ไม่ได้ดึง flag · `MCP_PROTOCOL_NEGOTIATION=legacy` เพื่อ opt out ดู [[23-environment-variables]]
- **คำอธิบาย tool ผ่าน tool search ยาวขึ้น** — คำอธิบาย MCP tool ที่โมเดลโหลดผ่าน tool search ถูกตัดที่ 16,384 ตัวอักษร (จากเดิม 2,048)
- **WebSocket (`ws`) server มีเพดานข้อความ 16 MiB** — ข้อความที่ใหญ่กว่านี้จะไม่ถูก parse และปิด connection ทันที เท่ากับ transport แบบอื่น

### 🆕 ใหม่ใน v2.1.296

- **เพดาน MCP ที่ส่งไปตั้งแต่ต้นเพิ่มเป็นสองเท่า** — ค่า default ของความยาวคำอธิบาย MCP tool ที่ส่งไปตั้งแต่ต้น และ MCP server instructions เป็น 4,096 ตัวอักษร (จากเดิม 2,048)

### 🆕 ใหม่ใน v2.1.299

- **MCP server ของ Anthropic เองไม่ถูกตัด** — คำอธิบาย tool และ server instructions จาก server ที่ `api.anthropic.com` ส่งถึง Claude ครบ ไม่ถูกตัดที่ 4,096 ตัวอักษร
- **ไม่ follow HTTP redirect ผ่าน MCP proxy ของ Anthropic** — request ไปยัง connector proxy ของ claude.ai, MCP server ที่ Anthropic host และผ่าน MCP proxy ของ cloud session / self-hosted runner จะไม่ตาม redirect แล้ว · redirect จาก server ของ connector เองไม่ได้รับผลกระทบ
- **connector ของ cloud session และ Remote Control negotiate protocol 2026-07-28** เป็นค่า default บน install ที่ไม่ได้ดึง flag · opt out ด้วย `MCP_PROTOCOL_NEGOTIATION=legacy`

### 🆕 ใหม่ใน v2.1.304

- **tool search เปิดเป็นค่า default เมื่อใช้ `ANTHROPIC_BASE_URL` แบบกำหนดเอง** — ถ้า gateway ตอบ 400 หรือ 422 จะส่งซ้ำโดยไม่ใช้ tool search ดู [[23-environment-variables]]
- **cloud session ไม่รอ MCP server ในเครื่องของ plugin** — turn แรกของบทสนทนาใหม่ไม่ต้องรอ MCP server แบบ local (stdio) ของ plugin ที่ sync มาจาก claude.ai อีกต่อไป ยกเว้น server นั้นตั้ง `alwaysLoad: true`

### 🆕 ใหม่ใน v2.1.305

- **`allowedMcpServers` เลิกกรอง stdio server ใน `managed-mcp.json` ที่ใช้ `${VAR}` เฉพาะใน `env`** — server แบบนี้ที่ allowlist เราเคยกันไว้จะกลับมาโหลดเมื่ออัปเกรด · ถ้าไม่อยากให้โหลดให้ใช้ `deniedMcpServers` กันไว้

### 🆕 ใหม่ใน v2.1.318

- **รายการ URL ใน `deniedMcpServers` บล็อกกว้างขึ้น** — ตอนนี้บล็อก server ที่ Anthropic จัดให้ซึ่ง upstream URL ตรงกันด้วย รวมถึง connector ใน cloud session และบน self-hosted runner (ที่ session ได้ URL ของ connector เอง) · กรณีอื่นให้ deny connector ด้วยชื่อ
- **เรียก MCP tool ก่อนโหลดเสร็จจะได้ schema กลับมา** — ถ้าเรียก tool ก่อนที่มันจะถูกโหลด error จะคืน input schema ของ tool นั้นให้

### 🆕 ใหม่ใน v2.1.319

- **MCP task ใน terminal** — เมื่อ MCP server รัน tool call เป็น task, Claude Code จะย้ายไป background ทันทีแล้วแจ้งผลให้ Claude เมื่อเสร็จ · ใช้ได้โดยไม่ต้องดึง feature flag (Bedrock, Vertex, Foundry, LLM gateway, `DISABLE_TELEMETRY`) · อยากให้รอ task อยู่ใน tool call แทนให้ตั้ง `CLAUDE_CODE_DISABLE_MCP_TASK_BACKGROUND=1` หรือปิด MCP task ไปเลยด้วย `CLAUDE_CODE_DISABLE_MCP_TASKS=1` ดู [[23-environment-variables]]

### 🆕 ใหม่ใน v2.1.323

- **ถอด MCP client v1 ออกแล้ว** — `MCP_SDK_GENERATION=v1` จะรัน MCP client v2 ในโหมด compatibility แทน (handshake แบบเดิม และตรวจ OAuth sign-in แบบผ่อนลง)
- **การอนุมัติ server ใน `.mcp.json` ของ project ต้องตรงชื่อเป๊ะ** — entry อนุมัติที่สะกดชื่อต่างไปจะถูกถามใหม่
- **ขั้นสุดท้ายของการ sign-in MCP server ต้องให้เรายืนยัน** — แม้ใน bypass และ auto mode · ในที่ที่ถามใครไม่ได้ เช่น `dontAsk` mode ให้ใช้ `/mcp` ดู [[05-permissions]]
- **`/mcp` บอก tool ที่ถูกตัดออก** — แสดงว่า tool ของ server ถูกตัดออกกี่ตัวเพราะ API จะปฏิเสธ input schema ของมัน และเพราะอะไร

### 🆕 ใหม่ใน v2.1.326

- **`managed-mcp.json` ที่เพิ่มเข้ามากลาง session** — อาจมีผลในรอบเช็กถัดไป · ให้ restart session ที่เปิดอยู่เพื่อให้มีผลเต็มที่ · มีข้อความอธิบายแล้วว่าทำไม MCP server หยุดโหลดเมื่อ admin เพิ่มไฟล์นี้ระหว่าง session
- **`claude mcp serve` เมิน `sandbox.excludedCommands`**

### 🆕 ใหม่ใน v2.1.327

- **`claude mcp add-json <name> -`** อ่าน JSON ของ server จาก stdin ทำให้ token ไม่ต้องโผล่บน command line (ใช้ภายใน session ของ Claude Code ไม่ได้)
- **`claude mcp add --scope project` หยุดแทนการเขียนทับ** เมื่อ `.mcp.json` วาง server ไว้ระดับบนสุดโดยไม่มี key `mcpServers`
- **log ของ MCP server กระชับขึ้น** — บันทึกแค่ mode, action และชื่อ field ของ elicitation request และคำตอบจาก hook ไม่เก็บเนื้อหาเต็ม

### 🆕 ใหม่ใน v2.1.328

- **entry ใน `deniedMcpServers` แบบ `claude.ai <name>`** มีผลกับ connector นั้นใน cloud session และ self-hosted runner session ด้วยแล้ว

### 🆕 ใหม่ใน v2.1.329

- **`/mcp` มีแถว "Server message"** ในหน้าของ server แสดงข้อความ JSON-RPC error ของ remote HTTP MCP server ที่ปฏิเสธการเชื่อมต่อ

### 🆕 ใหม่ใน v2.1.330

- **entry แบบชื่อใน `deniedMcpServers` ซ่อนแค่ claude.ai connector ตัวที่ระบุชื่อ** ไม่รวมตัวอื่นที่ใช้ URL เดียวกัน · ถ้าจะบล็อกทั้งหมดให้ deny ด้วย URL ตรงตัว
- **`/mcp` แบ่งกลุ่ม server ตามที่มา** — server จาก plugin อยู่ใต้ "Plugin MCPs", ส่วน `--mcp-config` และ server ในตัวอยู่ใต้ "Other MCPs" และหน้าของ server บอกชื่อ plugin ของมัน ดู [[18-plugins]]
- **`claude mcp remove` กับ claude.ai connector** จะบอกให้ไปปิดใน `/mcp` หรือลบบน claude.ai

### 🆕 ใหม่ใน v2.1.332

- **skill จาก MCP server (beta)** — แสดงเป็น `server:skill` ในเมนู `/` · skill อื่นยังใช้ชื่อเดิม ดู [[11-skills]]

### 🆕 ใหม่ใน v2.1.335

- **`claude mcp add --web`** — เพิ่ม remote MCP server เป็น claude.ai connector ได้จาก terminal (เฉพาะ plan แบบเสียเงิน)
- **`/mcp enable` และ `/mcp disable` แบบไม่ระบุชื่อ server** — เปิดหน้าจอ MCP ใน terminal · พิมพ์ `all` เพื่อเปลี่ยนทุก server
- **ปิด "Allow local MCP servers" แล้ว local server จะหยุดจริง** — ในองค์กรที่จัดการผ่าน Enterprise Admin Console ของ Anthropic ถ้าปิดตัวเลือกนี้ local MCP server จะถูกหยุด เว้นแต่ admin ใส่ชื่อไว้ใน allowlist

### 🆕 ใหม่ใน v2.1.337

- **`allowedMcpServers` ไม่บล็อก Artifacts server ของ Claude Code เองอีกต่อไป** — แต่ `deniedMcpServers` และการตั้งค่า Artifacts ขององค์กรยังบล็อกได้

### 🆕 ใหม่ใน v2.1.341

- **`--callback-port` สำหรับ MCP sign-in** — MCP sign-in เลือก local port ด้วยวิธีใหม่ · ถ้า provider รับ port เดียว ให้กำหนดด้วย `--callback-port`
- **claude.ai connector ที่องค์กรจำกัดไว้จะถามก่อนใช้ทุกครั้ง** — สำหรับ tool ที่ไม่มี setting ของตัวเอง

### 🆕 ใหม่ใน v2.1.346

- **`claude mcp get` ซ่อนค่า header และ environment ที่เป็นความลับ** — เช่น token ใน `Authorization` · script ที่อ่านค่าเหล่านี้จะได้ `[REDACTED]`
- **ผลลัพธ์ของ background MCP tool ที่เกิน 50,000 ตัวอักษรถูกบันทึกลงไฟล์** — เพื่อใช้ context น้อยลง · tool ขยายเพดานได้ด้วย `anthropic/maxResultSizeChars`

### 🆕 ใหม่ใน v2.1.347

- **skill จาก MCP server (beta) บน Bedrock, Vertex, Foundry และ cloud อื่น** — ยกเว้นใน `claude -p` · ใช้ได้เมื่อ admin ตั้ง `disableDirectMcpSkills` เป็น `false` ใน managed settings
- **MCP tasks ใช้ได้ในที่มากขึ้น** — MCP tasks (tool call ที่รันนาน) ใช้ได้ใน fork, ใน subagent บน VS Code และ Claude Desktop และในทั้งสองแอปบน Bedrock, Vertex, Foundry · `CLAUDE_CODE_DISABLE_MCP_TASKS=1` ใช้ปิด
- **logout ขอให้ MCP server เพิกถอน login ที่เพิ่งใช้** — `/logout` และ `claude auth logout` ทำเท่าที่ทำได้ (บาง server จะ sign out คุณจากเครื่องอื่นด้วย) และเตือนพร้อมชื่อ login ของ MCP server ที่เพิกถอนไม่ได้

### 🆕 ใหม่ใน v2.1.349

- **subscribe event จาก MCP server ได้ (beta แบบ opt-in)** — บน Pro, Max และ Ultra · ดู [เอกสาร MCP](https://code.claude.com/docs/en/mcp)
- **prompt ให้ sign in ระหว่าง tool call** — แสดงเมื่อ MCP server หรือ connector ของ claude.ai ขอการยืนยันตัวตน

### 🆕 ใหม่ใน v2.1.352

- **กฎ deny และ ask ระดับ parameter เดียวของ MCP tool** — เช่น `mcp__github__create_pull_request(repo:acme*)` ในไฟล์ settings
- **`/mcp` แสดง server ใน `.mcp.json` ของโปรเจกต์ที่รออนุมัติหรือถูกปฏิเสธ** — พร้อมบอกว่าต้องทำอะไรกับแต่ละตัว
- **การ subscribe event จาก MCP server ไม่หมดอายุหลัง 30 นาทีแล้ว** — ใน session Remote Control, VS Code และ Claude Desktop
- **ถอด sign-in แบบ XAA (experimental)** — `CLAUDE_CODE_ENABLE_XAA`, `claude mcp xaa`, `--xaa`, `oauth.xaa` และ `xaaIdp` ถูกถอดแล้ว · server เหล่านี้ใช้ OAuth sign-in ปกติใน `/mcp`
- **`OTEL_LOG_TOOL_NAMES`** — log ชื่อ MCP, skill และ plugin (ไม่รวม input ของ tool) ใน event tool, `skill_activated` และ `plugin_loaded` ของ OpenTelemetry

### 🆕 ใหม่ใน v2.1.353

- **Skills จาก MCP server เป็น GA แล้ว**
- **sign-in MCP จากลิงก์ที่ Claude ให้** — หลังทำเสร็จในเบราว์เซอร์ Claude Code จะถามยืนยันโดยเลือก No ไว้ก่อน; session ที่ถามไม่ได้จะถูกส่งไป `/mcp`
- **`mcp_tool` hook เมื่อการเชื่อมต่อหลุด** — บางกรณีจะบล็อก action ที่ hook คุมอยู่เมื่อ connection หรือ session ของ server หลุด; ตั้ง `"onFailure": "continue"` ใน hook เพื่อให้ action ไปต่อ

### 🆕 ใหม่ใน v2.1.354

- **ส่งไฟล์ในเครื่องให้ connector** ที่รองรับ (terminal, VS Code, desktop app; ไม่รวม `-p`) — Claude จะถามก่อนส่งไฟล์แรกให้แต่ละตัว · บน Team และ Enterprise owner ต้องเปิด File transfers
- **บันทึกไฟล์ที่ connector ส่งมา** — เก็บไว้ใน `connector-downloads` ใต้ `~/.claude/projects` (ใช้ได้ที่เดียวกัน และต้องเปิด File transfers บน Team/Enterprise)
- **sign-in MCP ที่ Claude เริ่มให้ จบจาก browser ได้อีกครั้ง** — ไม่มีคำถามรอบสองใน Claude Code ที่เพิ่มมาใน 2.1.353 แล้ว
- **connector ที่ใช้ชื่อสงวนจะถูกข้าม** — session บน cloud และ Remote Control จะข้าม connector ที่ชื่อเช่น `workspace` เมื่อรายการ connector อัปเดต · เปลี่ยนชื่อ connector เพื่อใช้งาน

---

---

## Navigation

- ⬅️ Previous: [[08-memory]]
- ➡️ Next: [[10-hooks]]
- 🏠 Index: [[README]]
- 🌐 Other language: [[../en/09-mcp-servers]]
