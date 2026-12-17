---
title: "Background Sessions & claude agents (เจาะลึก)"
section: 41
lang: th
tags:
  - claude-code
  - background
  - agents
  - sessions
  - deep-dive
aliases:
  - "Background Agents"
  - "claude agents"
related:
  - "[[19-session-management]]"
  - "[[16-headless-mode]]"
  - "[[20-scheduled-tasks]]"
  - "[[39-dynamic-workflows]]"
---

# Background Sessions & claude agents (เจาะลึก)

> **เป้าหมาย:** ส่งงานไปทำเบื้องหลัง เปิดหลายงานพร้อมกัน และคุมทั้งฝูงจากจอเดียว — จนถึงขั้นเปิด draft PR ให้เองอัตโนมัติ

งานบางอย่างไม่ควรต้องนั่งเฝ้า — refactor ก้อนใหญ่, test suite ที่รันเป็นชั่วโมง, หรือ bug ที่อยากปล่อยให้ Claude ไล่เองทั้ง repo **Background session** คือ session ที่รันต่อแบบแยกจากจอปัจจุบัน ส่วน **`claude agents`** คือหน้าจอศูนย์บัญชาการ: dispatch งานใหม่ ดู progress ตอบคำถาม และเก็บเกี่ยวผลลัพธ์ของทุก session ได้จากที่เดียว

## ส่งงานไปเบื้องหลัง

มีทางเข้า 3 ทาง:

| ทางเข้า | วิธีใช้ | เหมาะกับ |
|--------|--------|---------|
| **เริ่ม session ใหม่แบบ detached** | `claude --bg` — ตั้งชื่อด้วย `--name <ชื่อ>` หรือใช้ `--bg --exec "<คำสั่ง>"` เพื่อรันคำสั่ง shell เบื้องหลัง | งานที่รู้ตั้งแต่แรกว่าจะปล่อยยาว |
| **ดัน turn ปัจจุบันไปเบื้องหลัง** | `/bg` หรือ `Ctrl+B` (หรือ `←` `←` หลังจบ turn) | turn ที่เริ่มไปแล้วเพิ่งรู้ตัวว่านาน — ไม่ต้องยกเลิกแล้วเริ่มใหม่ |
| **ส่ง subagent ที่กำลังรัน** | background subagent ที่รันอยู่ได้เลย โดยไม่ต้อง restart | subagent งานยาวที่ไม่อยากรอใน session หลัก |

```bash
claude --bg --name nightly-refactor      # เริ่ม background session พร้อมตั้งชื่อ
claude --bg --exec "npm run test:e2e"    # รันคำสั่ง shell เป็นงานเบื้องหลัง
```

## คุมฝูงด้วย claude agents

`claude agents` เปิด **agent view** — ตัวจัดการ session สำหรับหลาย session พร้อมกัน:

- **Dispatch session ใหม่จากในนั้นได้เลย** — เคารพ field `agent` ใน settings และ override ได้ด้วย `--agent <name>`
- **Attach / ตอบกลับ** session ไหนก็ได้ — หรือ attach ตรงจาก terminal ด้วย `claude attach <id>`
- **ค้นหาไว** — พิมพ์ URL แล้ว view จะกรองเหลือ session ที่ prompt แรกมี URL นั้น (ค้นด้วย PR URL ก็ได้)
- **แต่ละแถวแสดง progress** แบบ `done/total`
- กด `←` **ครั้งเดียว** ก็เปิด agent view ได้ (ตั้งแต่ v2.1.196)

### สำหรับสคริปต์: `--json`

```bash
claude agents --json          # สถานะ session เป็น JSON
claude agents --json --all    # รวม session ที่เสร็จแล้วด้วย
```

ผลลัพธ์มี field `id`, `state` และ `waitingFor` — บอกว่า session ที่ค้างอยู่กำลังรออะไร

## วงจรชีวิต & ความทนทาน

- **Pinned background session อยู่ยาว** — restart ตัวเองในที่เดิม และสละทรัพยากรอย่างนุ่มนวลเมื่อ memory ตึง
- **คำสั่งและ workflow ที่รันยาว รอดข้ามการ stop/restart/update ของโปรเซส session** — รวมถึงบน Windows ที่ background shell ถูก "ส่งต่อ" แทนที่จะโดน kill (v2.1.196)
- **Worker ที่ตายเพราะ daemon restart จะ resume เองอัตโนมัติ** ครั้งถัดไปที่เปิด agents view (v2.1.196)
- **Background agent session อัปเดต Claude Code เวอร์ชันใหม่เองในเบื้องหลัง** (v2.1.163)

## ปิดงานเองจบ: auto draft-PR (v2.1.198)

Background agent ที่ dispatch จาก `claude agents` และทำงานโค้ดใน worktree จนเสร็จ จะ **commit → push → เปิด draft PR ให้อัตโนมัติ** แทนที่จะหยุดรอถาม

- ผลลัพธ์ที่พูดถึง PR จะมี**ลิงก์คลิกได้**
- agent ที่ค้างไปต่อไม่ได้ จะถูกติดป้าย **"Needs attention"**

## แจ้งเตือนผ่าน Notification hook (v2.1.198)

session ที่**รอ input** หรือ**ทำงานเสร็จ** จะยิง hook `Notification` ด้วย event `agent_needs_input` / `agent_completed` — ต่อ alert ไปที่ไหนก็ได้ (รายละเอียด hook ดู [[10-hooks]])

```json
{
  "hooks": {
    "Notification": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "curl -s -d 'Claude Code: agent update' ntfy.sh/my-agents"
          }
        ]
      }
    ]
  }
}
```

## ข้อควรรู้

- **Permission เด้งที่ session หลัก** — background subagent ที่ขอ permission จะแสดง dialog ใน session หลัก พร้อมบอกว่า agent ตัวไหนขอ; กด `Esc` เพื่อปฏิเสธเฉพาะ tool นั้น (v2.1.186)
- `claude agents --dangerously-skip-permissions` แสดง disclaimer ของโหมด bypass และ apply bypass ให้ agent ทุกตัวที่ spawn ออกไป (v2.1.196)
- **Shell เบื้องหลังที่ idle จะถูกเก็บกวาดเมื่อ memory ตึง** — ปิดพฤติกรรมนี้ด้วย `CLAUDE_CODE_DISABLE_BG_SHELL_PRESSURE_REAP=1` (v2.1.193)
- **`claude --bg` ใช้ร่วมกับ `-p`/`--print` ไม่ได้** — โดน reject ตั้งแต่ยังไม่เริ่มรัน (v2.1.198) ถ้าต้องการ headless ดู [[16-headless-mode]]
- กลับมาคุยกับ background session ทีหลังได้ด้วย `/resume` — มองหา marker `bg` ในรายการ

### 🆕 ใหม่ใน v2.1.221

- **วิธีปิดงานของ background session เปลี่ยนไป** — จะ commit + push เพื่อรักษางานไว้, เปิด **draft PR เฉพาะเมื่องานนั้นควรมี** (ไม่ใช่ทุกครั้งที่แก้โค้ดแล้ว), ทำตามคำสั่งเรื่อง git ใน `CLAUDE.md` ของเรา และจบด้วยการรายงานเสมอว่างานไปอยู่ที่ไหน
- **`/status` บอกชนิดของ session** — `interactive` หรือถ้าเป็น background job ก็บอกว่า `attached` หรือ `unattended`
- **`/fork` สร้าง worktree ของตัวเอง** แทนการทำงานใน checkout ของ session ต้นทาง

### 🆕 ใหม่ใน v2.1.234

- **การแจ้งเตือนงาน background ระหว่าง turn ถูกห่อด้วยแท็กแล้ว** — notification ของ background task ที่ส่งช่วงคั่นระหว่าง turn จะถูกส่งให้โมเดลในแท็ก `<system-reminder>` เหมือนกับที่ส่งกลาง turn

## Use cases

- ปล่อย refactor ยาว ๆ หรือ test suite ใหญ่ ๆ รันเบื้องหลัง ระหว่างที่คุณเขียนโค้ดต่อ
- dispatch หนึ่ง session ต่อหนึ่ง repo หรือหนึ่ง bug แล้วดูภาพรวมจาก agent view
- งานข้ามคืน — จับคู่กับ [[20-scheduled-tasks]]
- review หลาย PR พร้อมกัน แล้วค้นกลับด้วย PR URL

### 🆕 ใหม่ใน v2.1.260

- **ถอดเพดาน 1 ชั่วโมงของ background command ที่ subagent สั่ง** — ตอนนี้รันไปจนจบหรือจนถูกสั่งหยุด เท่าเทียมกับ session หลัก ดู [[12-subagents]]

### 🆕 ใหม่ใน v2.1.269

- **session แบบ remote และ headless ไม่บอกว่าว่างทั้งที่ background agent ยังทำงานอยู่** — เลิกรายงาน "waiting for your input" เมื่องาน background ยังไม่จบ; ตั้ง `CLAUDE_CODE_BG_TASKS_REPORT_RUNNING=0` ถ้าอยากได้พฤติกรรมเดิม
- **task notification สะอาดขึ้นตอน resume** — escape code ของ terminal, การขึ้นบรรทัดใหม่ และข้อความยาวเกินจากไฟล์บันทึกของ background task ไม่หลุดเข้ามาใน task list และ task notification อีกแล้ว

### 🆕 ใหม่ใน v2.1.271

- **Monitor watch มีเส้นตายเสมอ** — หนึ่ง watch รันได้ไม่เกิน 30 นาที (10 นาทีใน run แบบ single-prompt `-p`) แล้วแจ้ง Claude ให้ตั้งใหม่ ส่วนตัวเลือก `persistent` ที่ไม่มี timeout ถูกถอดออก
- **watch artifact ได้ถึง 10 ชิ้นต่อ session** — จากเดิม 5 ชิ้น สำหรับคอยดูการ republish ที่เกิดจากที่อื่น และ session แบบ background (`claude --bg`, `claude agents`) ก็ watch artifact ที่ตัวเองเผยแพร่ด้วยแล้ว
- **fast mode ใน session แบบ Claude Code Remote** — session บน cloud และ self-hosted runner ใช้ค่า fast-mode ของ host หรือ `/fast` ที่พิมพ์ใน session ได้แล้ว เท่าที่องค์กรอนุญาต ดู [[03-slash-commands]]

### 🆕 ใหม่ใน v2.1.273

- **fork session แบบ Remote Control จาก Claude app ได้** — session ที่เปิดด้วย `claude --remote-control` หรือ `/remote-control` สั่ง fork จาก Claude app ได้แล้ว โดยตัวที่ fork ออกมาจะรันเป็น background session บนเครื่องเรา ดู [[19-session-management]]

### 🆕 ใหม่ใน v2.1.286

- **send now (ctrl+enter) ย้ายคำสั่งที่รันอยู่ไปเบื้องหลัง** — ในหน้าจอของ subagent จะย้ายคำสั่งที่ subagent รันอยู่ไปเบื้องหลัง เพื่อให้ข้อความของเราถูกอ่านทันที · ส่วนคำสั่ง shell ของ skill เองก็ถูกย้ายไปเบื้องหลังแทนที่จะถูกหยุด ดู [[12-subagents]]
- **`/compact`, `/clear` และ `/rewind` ถามก่อนเมื่ออยู่ในหน้าจอของ agent** — ถ้าพิมพ์ตอนกำลังดู transcript ของ background agent หรือ teammate จะขึ้น dialog บอกเป้าหมายและถามก่อน แทนที่จะไปทำกับบทสนทนาหลักเงียบ ๆ
- **ไม่มีสรุปซ้ำในคำตอบ** — คำตอบของ background agent ต่อข้อความของเราไม่ขึ้นต้นด้วยการสรุปสิ่งที่เราพูดแยกอีกต่อไป

### 🆕 ใหม่ใน v2.1.287

- **filter `n:<text>` ในหน้า agents** — match ทั้งชื่อ session และ task · เวลาใช้ filter จะแสดงผลที่ match ใน section ที่ยุบอยู่ด้วย และกด Enter เปิดตัวแรกที่ match ได้เลย
- **คำตอบจาก `claude agents` มาเป็น queued message** — และ slash command อื่นที่ไม่ใช่ `/stop` ที่ส่งระหว่าง turn กำลังรัน จะรันเมื่อ turn นั้นจบ

### 🆕 ใหม่ใน v2.1.288

- **Ctrl+F หา session จากชื่อ · Alt+↑/↓ กระโดดข้ามกลุ่ม** — ทั้งสองปุ่มและการ rename ปรับ binding ได้ใน `keybindings.json` ดู [[04-keyboard-shortcuts]]
- **Enter เปิดตัวที่ match ที่สุด** — filter `n:` (และการค้นด้วย Ctrl+F) จะเปิด session ที่ชื่อ match ที่สุด แทนที่จะเปิดแถวบนสุด
- **เวลาจำกัดของ background command ใช้เฉพาะ session ที่ไม่มีคนเฝ้า** — มีผลแค่ `-p`, Agent SDK, CI และ cloud · session ใน terminal, desktop app และ VS Code ไม่มีเวลาจำกัด

### 🆕 ใหม่ใน v2.1.290

- **`claude attach <name>` / `claude logs <name>`** — ใส่ชื่อ session แค่บางส่วนแทน id ได้
- **`/model`, `/effort` และ `/rename` มีผลทันที** — ส่งจาก `claude agents` ไปยัง background session ที่กำลังทำงานอยู่ก็มีผลเลยโดยไม่ต้องยืนยัน แทนที่จะรอจบ turn
- **session ที่รอ scheduled wakeup (`/loop`) ถูกปล่อยให้รันต่อ** — ผ่านการอัปเดตและช่วง memory ต่ำ ซึ่งเดิมการ restart หรือ shutdown อาจทำให้ wakeup หายเงียบ ๆ
- **session ที่ scheduled task หายไปแล้วย้ายไป Completed** — ราว 20 วินาทีต่อมา และอัปเดตหรือ shutdown ได้เมื่อว่าง

### 🆕 ใหม่ใน v2.1.295

- **Ctrl+C ไม่ยุ่งกับ `/loop` wakeup ที่รออยู่** — ที่ idle prompt ของ background session ที่ attach อยู่ กด Ctrl+C จะไม่หยุด wakeup ของ `/loop` แล้ว กดสองครั้งจึง detach โดย loop ยังรันต่อ · กด Esc ถ้าต้องการหยุด
- **หยุด `claude agents` พร้อม background service** — บน macOS หรือ Linux ที่ไม่ได้ติดตั้ง service ตัว session ที่รันอยู่จะหยุดในราว 1 นาที เว้นแต่รัน `claude agents` อีกครั้ง และมีข้อความแจ้งให้รู้

### 🆕 ใหม่ใน v2.1.296

- **`←` หยุดงานที่เริ่มระหว่างย้าย** — turn หรือคำสั่ง `!` ที่เริ่มขณะ session กำลังย้ายไป background จะถูกหยุดแทนที่จะรันจนจบแบบที่เรามองไม่เห็น

### 🆕 ใหม่ใน v2.1.310

- **Monitor ใช้ได้ทุกที่** — Monitor tool และ plugin monitor ใช้ได้แล้วบน Bedrock, Vertex และ Foundry รวมถึงตอนที่ปิด telemetry หรือ nonessential traffic ไว้ — และบนสภาพแวดล้อมเหล่านี้ foreground sleep นาน ๆ ก็ถูกบล็อกด้วยเช่นกัน

### 🆕 ใหม่ใน v2.1.321

- **คำสั่งยาวถูกย่อใน notification** — notification ของคำสั่ง background และผลลัพธ์ของ TaskStop จะให้ Claude เห็นเฉพาะต้นและท้ายของคำสั่งที่ยาวเกิน 1,000 ตัวอักษร ช่วยประหยัด context

### 🆕 ใหม่ใน v2.1.323

- **`claude rm` เอา session ออกจากรายการ ไม่ได้ลบทิ้ง** — conversation ยังอยู่และ `claude --resume` ยังแสดงให้เห็น · หน้า agents view ก็บอกแบบเดียวกัน
- **`/logout` ใน background session ใช้ได้แล้ว** — ออกจากระบบทุก session บนเครื่อง ลบ MCP login และ plugin secret ที่เก็บไว้ แล้วจบ session — เหมือนทำใน terminal

### 🆕 ใหม่ใน v2.1.341

- **background session และ demo mode (`IS_DEMO`) ถามเรื่อง folder trust** — ถ้าจะข้าม ให้ตั้ง `projects["<path>"].hasTrustDialogAccepted` เป็น `true` ใน `~/.claude.json` (ใช้ `/` ใน path ของ Windows)
- **agents view เก็บ agent ที่ทำเสร็จแล้วให้พร้อมใช้นานขึ้น** — ระหว่างที่เปิดอยู่ ปกติได้ถึง 4 ชั่วโมงแทน 1 ชั่วโมง

### 🆕 ใหม่ใน v2.1.352

- **คำสั่งที่รันนานย้ายไปเบื้องหลังเมื่อ subagent มีข้อความ** — คำสั่งที่รันเกินหนึ่งนาทีจะย้ายบน Bedrock, Vertex และ Foundry หรือเมื่อปิด telemetry (ไม่ใช่ใน `claude -p` หรือบน self-hosted runner)

---

---

## Navigation

- ⬅️ Previous: [[40-claude-in-chrome]]
- ➡️ Next: [[README]]
- 🏠 Index: [[README]]
- 🌐 Other language: [[../en/41-background-agents]]
