---
title: "IDE Integration"
section: 17
lang: th
tags:
  - claude-code
  - ide
  - editor
aliases:
  - "IDE Integration"
related:
  - "[[09-mcp-servers]]"
  - "[[15-git-integration]]"
---

# IDE Integration

### ประโยชน์และ Use Cases

> **ทำไมต้องใช้ IDE Integration?**
>
> IDE Integration ทำให้คุณ **ใช้ Claude Code ได้โดยไม่ต้องออกจาก Editor** — เห็น Diff แบบ Visual, คลิกลิงก์ไฟล์ได้, Select โค้ดแล้วส่งให้ Claude ได้ทันที ทำงานได้ลื่นไหลกว่า CLI อย่างเดียว

**Use Cases:**

| Use Case | IDE | คำอธิบาย |
|----------|-----|----------|
| **Highlight โค้ดแล้วให้ Claude อธิบาย** | VS Code | Select โค้ดที่ไม่เข้าใจ → Claude อธิบายให้ทันที ไม่ต้อง Copy-Paste |
| **เห็น Diff แบบ Visual ก่อน Approve** | VS Code / Desktop | เห็นสีแดง/เขียวว่า Claude แก้อะไรบ้าง ก่อนตัดสินใจ Accept |
| **อ้างอิงไฟล์ด้วย @** | VS Code | พิมพ์ `@src/auth.ts` → Claude อ่านไฟล์นั้นทันที ไม่ต้อง Copy-Paste เนื้อหาไฟล์ |
| **ดู Task List ขณะทำงาน** | VS Code / Desktop | เห็นรายการ Task ที่ Claude กำลังทำ ติดตามความคืบหน้าได้ |
| **ทำงานหลาย Tab พร้อมกัน** | Desktop | เปิดหลาย Session ในหลาย Tab ทำงานหลายงานคู่ขนาน |
| **ใช้ Claude ระหว่าง Debug** | JetBrains | Claude เห็น Context ของ IDE เช่น Variable Values, Stack Trace |

### VS Code Extension

**ติดตั้ง:**
1. เปิด Extensions (`Ctrl+Shift+X`)
2. ค้นหา "Claude Code"
3. กด Install

**ฟีเจอร์:**
- แสดง Diff แบบ Visual
- ใช้ `@` เพื่ออ้างอิงไฟล์
- รีวิวแผนก่อนลงมือทำ
- ประวัติบทสนทนา
- คลิกลิงก์ไฟล์เพื่อเปิดตรง ๆ

**การตั้งค่า VS Code:**
- `claudeCode.initialPermissionMode` - โหมด Permission เริ่มต้น

### 🆕 ใหม่ใน v2.1.221

- **Focus view (VS Code)** — toggle ในเมนูแชตที่ซ่อนรายละเอียดการเรียก tool ไว้หลังสรุปแบบ "ต่อ turn" ที่กดขยายได้ พร้อมตัวบอกสถานะ tool ที่กำลังรันแบบสด เปิด/ปิดด้วย `Ctrl+Alt+F` หรือคำสั่ง **"Claude Code: Toggle Focus view"**

### 🆕 ใหม่ใน v2.1.229

- **จัดกลุ่ม session ได้ (VS Code)** — จัดกลุ่ม session ใน sidebar ได้แล้ว คลิกขวาเพื่อสร้าง/เปลี่ยนชื่อ/ลบกลุ่ม และกด Cmd/Ctrl หรือ Shift ค้างเพื่อย้ายหลาย session พร้อมกัน
- **ปรับขนาดพาเนล `/btw` ได้ (VS Code)** — ลากขอบพาเนลถามแทรกข้างได้ทั้งแบบ dock ด้านข้างและแบบวางซ้อน
- **"Report a problem" กับ `/bug` เปิด dialog ส่ง feedback ในตัว** ของ VS Code แทนลิงก์แบบสอบถามเดิมที่เลิกใช้แล้ว

### 🆕 ใหม่ใน v2.1.236

- **รองรับ screen reader ในหน้า transcript (VS Code)** — ประกาศสดเมื่อมีคำตอบใหม่ คำขอ permission ข้อผิดพลาด และการเปลี่ยนสถานะ · พร้อมเดินอ่านทีละ turn ด้วย heading navigation

### 🆕 ใหม่ใน v2.1.265

- **archive session ที่ทิ้งไว้นานให้อัตโนมัติ (VS Code)** — setting ใหม่ **"Archive inactive sessions"** จะ archive session ที่ไม่ถูกแตะเกินระยะที่ตั้งไว้ ค่าเริ่มต้น 14 วัน ดู [[19-session-management]]

### 🆕 ใหม่ใน v2.1.280

- **พิมพ์ slash command เรียก dialog ได้มากขึ้น (VS Code)** — พิมพ์ `/status`, `/sandbox`, `/chrome`, `/export`, `/skills` และ `/plan` ในช่องแชทได้แล้ว · `/status` เปิด dialog แสดง version, บัญชี, โมเดล และรายละเอียด server ของ session · `/sandbox` เปิด dialog ของโหมด sandbox, fallback แบบไม่ sandbox และคำสั่งที่ยกเว้น · `/chrome` เปิด dialog ของ Claude in Chrome · `/export` คัดลอกหรือบันทึกบทสนทนาเป็น plain text · `/plan` สลับไปโหมด plan, ส่ง prompt วางแผนตัวแรก หรือแสดงแผนของ session ดู [[03-slash-commands]]
- **dialog Slash commands แสดงรายละเอียดของ skill (VS Code)** — บอกที่มา, ค่าประเมิน token และสถานะเปิด/ปิดของแต่ละ skill และคลิกเปลี่ยนสถานะได้เลย ดู [[11-skills]]
- **ข้อความที่ paste จะถูกทำเครื่องหมายและทำความสะอาด (VS Code)** — การ paste ที่ยาวเกิน 800 ตัวอักษร หรือมีการขึ้นบรรทัดใหม่เกิน 2 ครั้ง จะถูกทำเครื่องหมายไว้ให้ Claude แยกออกจากข้อความที่เราพิมพ์เอง · อักขระ Unicode ที่มองไม่เห็นและ tag character จะถูกลบออกจากข้อความที่ paste พร้อมแจ้งเตือน และลบออกจากข้อความอื่นก่อนส่งด้วย
- **การ์ดอนุมัติแผนมีตัวเลือก auto mode (VS Code)** — ถ้า auto mode ใช้ได้ ตัวเลือกแรกจะเป็น "Yes, and use auto mode" เหมือนในเทอร์มินัล ดู [[05-permissions]]
- **"Open in New Tab" เปิดข้าง editor group ที่เราทำงานอยู่ (VS Code)** — แทนที่จะไปต่อท้าย group สุดท้าย

### 🆕 ใหม่ใน v2.1.286

- **Bookmarks (VS Code)** — บันทึกคำตอบของ Claude ไว้แล้วเปิดดูได้ตลอดใน side panel ชื่อ Bookmarks
- **Stop และ Escape หยุดแค่ turn ปัจจุบัน (VS Code)** — background agent ยังรันต่อ และสั่งหยุดทีละตัวได้จาก agent map ดู [[41-background-agents]]
- **คำถามที่ตอบแล้วอยู่ในบทสนทนา (VS Code)** — หลังตอบการ์ดคำถาม จะมีแถว Questions แสดงแต่ละคำถามพร้อมตัวเลือกที่เราเลือก · การ์ดคำถามยังแสดง preview mockup หรือ snippet ของตัวเลือกที่ไฮไลต์อยู่ด้วย
- **ปุ่ม "✻ Claude Code" บน status bar แสดงทุกหน้าต่าง (VS Code)** — เปิด Claude ได้แม้ไม่ได้เปิดไฟล์ไหนอยู่

### 🆕 ใหม่ใน v2.1.287

- **"Run in background" (VS Code)** — ย้ายคำสั่งหรือ subagent ที่กำลังรันไปเบื้องหลังแล้วทำงานต่อได้เลย ดู [[41-background-agents]]
- **background shell และ Monitor ใน agent map (VS Code)** — output ของมันแสดงบนการ์ดใน agent map แล้ว
- **สวิตช์ "Enabled by default" ของ Claude in Chrome ครอบ session ของ editor ด้วย (VS Code)** — สวิตช์นี้เชื่อม session ของ editor เองด้วยแล้ว แต่ยังถามก่อนทำ action บนเบราว์เซอร์ ดู [[40-claude-in-chrome]]

### 🆕 ใหม่ใน v2.1.300

- **`claudeCode.attachSelection` (VS Code)** — setting สำหรับหยุดไม่ให้ข้อความที่เลือกไว้ใน editor ถูกแนบเข้าไปในข้อความที่เราส่ง

### 🆕 ใหม่ใน v2.1.301

- **แสดงสูตรคณิต LaTeX ใน VS Code** — คำตอบของ Claude render บล็อก `$$` และ `\[ … \]` หลายบรรทัด รวมถึง inline `$…$` และ `\(…\)`
- **ลิงก์ "Get more usage"** — บนแบนเนอร์ usage limit ของแพ็กเกจ Pro และ Max ใน panel ของ VS Code และ JetBrains

### 🆕 ใหม่ใน v2.1.304

- **background sub-agent ใน VS Code แสดงเป็นบรรทัดสถานะเดียว** — อยู่ใต้การ์ด Agent แทนการ stream ทุกขั้นเข้ามาในแชท · transcript เต็มยังดูได้ใน /tasks ดู [[41-background-agents]]
- **mod วาดใน chat panel ของ VS Code ได้บน setup มากขึ้น** — session บน Amazon Bedrock, Google Vertex AI และ Microsoft Foundry, หลัง LLM gateway หรือที่ปิด telemetry ดู [[18-plugins]]

### 🆕 ใหม่ใน v2.1.330

- **`/fork` (VS Code)** — fork บทสนทนาต่อจากคำตอบล่าสุด
- **`/workflows` (VS Code)** — เปิด agent map พร้อม workflow ที่กำลังรัน ดู [[39-dynamic-workflows]]
- **setting ใหม่ของ VS Code** — `claudeCode.escapeStopsClaude` (ปิดเพื่อไม่ให้ Escape หยุด Claude), `claudeCode.pinPrompt` (ให้ข้อความของเราเลื่อนหายไปแทนการปักไว้) และ `claudeCode.contextUsageThreshold` (กำหนดว่าตัวบอก context จะแสดงเมื่อไร)
- **argument `prompt` ของคำสั่ง "Open in Side Bar" (VS Code)** — สำหรับ keybinding และ extension
- **Move up / Move down ในเมนูของ session group (VS Code)**

### 🆕 ใหม่ใน v2.1.349

- **ตัวเลือก `full` ของ `claudeCode.transcriptWidth` (VS Code)** — ให้แชตกว้างเต็ม panel ในหน้าตาแบบใหม่ · แท็บ plan ก็ทำตาม setting นี้แล้ว
- **Claude in Chrome ทำตาม permission mode ของ session (VS Code)** — เมื่อเปิดใช้เป็นค่า default อยู่ โหมด auto และ bypass จะไม่ถามก่อนทำ action ในเบราว์เซอร์แล้ว

### JetBrains IDEs

**ติดตั้ง:**
1. เปิด Settings > Plugins
2. ค้นหา "Claude Code" ใน Marketplace
3. กด Install

**ฟีเจอร์:**
- รัน Claude ใน Integrated Terminal
- คีย์ลัดเหมือน CLI
- เข้าถึง Context ของ IDE ได้

### Desktop App

**ฟีเจอร์เพิ่มเติม:**
- รีวิว Diff แบบ Visual
- เปิดหลายเซสชันใน Tab
- UI สำหรับ Scheduled Tasks
- แสดงสถานะ PR
- Git Isolation

---

---

## Navigation

- ⬅️ Previous: [[16-headless-mode]]
- ➡️ Next: [[18-plugins]]
- 🏠 Index: [[README]]
- 🌐 Other language: [[../en/17-ide-integration]]
