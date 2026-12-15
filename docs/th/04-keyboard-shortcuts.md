---
title: "คีย์ลัด (Keyboard Shortcuts)"
section: 4
lang: th
tags:
  - claude-code
  - keyboard
  - shortcuts
aliases:
  - "คีย์ลัด"
related:
  - "[[02-cli-commands]]"
  - "[[03-slash-commands]]"
---

# คีย์ลัด (Keyboard Shortcuts)

### ประโยชน์และ Use Cases

> **ทำไมต้องใช้คีย์ลัด?**
>
> คีย์ลัดช่วยให้คุณ **ควบคุม Claude Code ได้อย่างรวดเร็วโดยไม่ต้องยกมือจากคีย์บอร์ด** ลดเวลาในการสลับโหมด, ยกเลิกการทำงาน, หรือเปิดฟีเจอร์ต่าง ๆ

**Use Cases:**

| สถานการณ์ | คีย์ลัด | คำอธิบาย |
|----------|---------|----------|
| **Claude กำลังเขียนโค้ดผิดทาง** | `Ctrl+C` | หยุดทันที ไม่ต้องรอให้เสร็จ ประหยัดเวลาและค่าใช้จ่าย |
| **อยากดูว่า Claude ใช้เครื่องมืออะไร** | `Ctrl+O` | เปิด Transcript Viewer เห็นทุก Tool Call, ทุกไฟล์ที่อ่าน/แก้ไข |
| **Claude รัน Test นาน อยากทำอย่างอื่นก่อน** | `Ctrl+B` | ย้ายงานไป Background กลับมาพิมพ์คำสั่งใหม่ได้เลย |
| **อยากเปลี่ยนจากโหมดปลอดภัยเป็น Auto** | `Shift+Tab` | สลับโหมด Permission ได้ทันที ไม่ต้องไปตั้งค่า |
| **Claude แก้โค้ดผิด อยากย้อนกลับ** | `Esc + Esc` | เปิด Rewind Menu ย้อนกลับทั้งโค้ดและบทสนทนา |
| **อยากเปลี่ยนโมเดลกลางทาง** | `Cmd+P` / `Meta+P` | เปิด Model Picker เปลี่ยนจาก Opus → Sonnet หรือกลับกัน |
| **ปัญหายาก ต้องเปิด Deep Thinking** | `Cmd+T` / `Meta+T` | เปิด Extended Thinking ให้ Claude คิดวิเคราะห์ลึกขึ้น |
| **อยากตอบเร็ว ๆ ไม่ต้องละเอียดมาก** | `Meta+O` / `Alt+O` | เปิด Fast Mode ได้คำตอบเร็วขึ้น |
| **ต้องการวาง Screenshot ให้ Claude ดู** | `Ctrl+V` / `Cmd+V` | วางรูปภาพจาก Clipboard ให้ Claude วิเคราะห์ UI, Error Screen ฯลฯ |
| **อยากพิมพ์ Prompt หลายบรรทัด** | `\ + Enter` หรือ `Shift+Enter` | ขึ้นบรรทัดใหม่แทนการส่งข้อความ เขียนคำสั่งยาว ๆ ได้สะดวก |

### การควบคุมทั่วไป

| คีย์ลัด | การทำงาน |
|---------|---------|
| `Ctrl+C` | ยกเลิก Input/Generation ปัจจุบัน |
| `Ctrl+D` | ออกจาก Claude Code |
| `Ctrl+L` | ล้างช่อง Input |
| `Ctrl+O` | เปิด/ปิด Transcript Viewer (ดูรายละเอียดเครื่องมือ) |
| `Ctrl+R` | ค้นหาคำสั่งย้อนหลัง |
| `Ctrl+V` / `Cmd+V` | วางรูปภาพจาก Clipboard |
| `Ctrl+B` | ย้ายงานปัจจุบันไป Background |
| `Ctrl+T` | เปิด/ปิด Task List |
| `Ctrl+X Ctrl+K` | หยุด Background Agents ทั้งหมด |
| `Shift+Tab` / `Alt+M` | สลับโหมด Permission |
| `Esc + Esc` | เปิดเมนู Rewind/Checkpoint |

### การแก้ไขข้อความ

| คีย์ลัด | การทำงาน |
|---------|---------|
| `Ctrl+K` | ลบข้อความจากเคอร์เซอร์ถึงท้ายบรรทัด |
| `Ctrl+U` | ลบข้อความจากเคอร์เซอร์ถึงต้นบรรทัด |
| `Ctrl+Y` | วางข้อความที่เพิ่งลบ |
| `Alt+B` | เลื่อนเคอร์เซอร์กลับไปหนึ่งคำ |
| `Alt+F` | เลื่อนเคอร์เซอร์ไปข้างหน้าหนึ่งคำ |

### การสลับโมเดลและโหมด

| คีย์ลัด | การทำงาน |
|---------|---------|
| `Cmd+P` / `Meta+P` | เปิดตัวเลือกโมเดล |
| `Cmd+T` / `Meta+T` | เปิด/ปิด Extended Thinking |
| `Meta+O` / `Alt+O` | เปิด/ปิด Fast Mode |

### การพิมพ์หลายบรรทัด

| วิธี | คีย์ลัด |
|-----|---------|
| Quick escape | `\ + Enter` |
| macOS | `Option+Enter` |
| iTerm2/WezTerm/Ghostty/Kitty | `Shift+Enter` |
| Readline | `Ctrl+J` |

### Input พิเศษ

| คีย์/สัญลักษณ์ | การทำงาน |
|---------------|---------|
| `Space` (กดค้าง) | Push-to-talk พูดแทนพิมพ์ |
| `@` | ค้นหาไฟล์อัตโนมัติ |
| `/` (ต้นบรรทัด) | แสดงคำสั่ง/Skills |
| `!` (ต้นบรรทัด) | เข้าสู่ Bash Mode |
| `Up/Down` | เลื่อนดูประวัติคำสั่ง |

### Vim Mode (เปิดได้ผ่าน `/config`)

**สลับโหมด:** `Esc` (ไป NORMAL), `i/I/a/A/o/O` (ไป INSERT)

**เลื่อน:** `h/j/k/l` (ลูกศร), `w/e/b` (คำ), `0/$` (ต้น/ท้ายบรรทัด), `gg/G` (ต้น/ท้ายเอกสาร)

**แก้ไข:** `x` (ลบตัวอักษร), `dd/D` (ลบบรรทัด), `yy` (คัดลอก), `p/P` (วาง), `>>/<<` (ย่อหน้า)

### 🆕 ใหม่ใน v2.1.234

- **action `selection:clear` สำหรับ keybinding** — ผูกปุ่มไว้ล้าง text selection ในแอปได้ (ตั้งผ่าน `/keybindings` หรือ `~/.claude/keybindings.json`) ใช้ได้ในหน้า agents ด้วย
- **`Esc` ในโหมด fullscreen ไม่ล้าง selection ที่ลากด้วยเมาส์แล้ว** — ยังใช้ interrupt / ปิด dialog ได้เหมือนเดิม แต่ส่วนที่ไฮไลต์ไว้จะอยู่ต่อ

### 🆕 ใหม่ใน v2.1.238

- **setting `keybindingFlavor`** — ตั้งเป็น `"readline"` แล้ว `Ctrl+W` ในช่อง prompt จะลบย้อนไปจนถึงช่องว่างก่อนหน้า เหมือนใน Bash; ค่าเริ่มต้น `"classic"` ยังทำงานเหมือนเดิมทุกอย่าง ดูที่ [[06-configuration]]
- **`Ctrl+L` / `Cmd+K` ในโหมด fullscreen แค่วาดจอใหม่เท่านั้น** — ทางลัดกดสองครั้งเพื่อ `/clear` ถูกถอดออกแล้ว terminal ของ nvim ที่สูงแถวเดียวจึงไม่ไปกระตุ้นวน `/clear` อัตโนมัติอีก

### 🆕 ใหม่ใน v2.1.239

- **`keybindingFlavor: "readline"` จับคู่ปุ่มระดับคำให้เหมือน Bash ด้วยแล้ว** — `Alt+F` และ `Ctrl`/`Option+→` หยุดที่ท้ายคำ, `Alt+D` ลบไปจนถึงท้ายคำ (กด `Ctrl+Y` วางกลับได้) และเครื่องหมายวรรคตอนถือเป็นตัวแบ่งคำ ดูที่ [[06-configuration]]

### 🆕 ใหม่ใน v2.1.260

- **`Ctrl+L` / `Cmd+K` ในโหมด fullscreen เคลียร์ transcript view แล้ว** — เหมือนสั่ง `clear` ใน terminal — เลื่อนขึ้นไปดูข้อความก่อนหน้าได้ตามปกติ

### 🆕 ใหม่ใน v2.1.261

- **ปุ่มแก้ไขระดับคำในช่อง prompt เป็นแบบ Bash เสมอแล้ว** — `Ctrl+W` ลบย้อนถึงช่องว่าง, `Alt+F` กับ `Alt+D` หยุดที่ท้ายคำ และเครื่องหมายวรรคตอนถือเป็นตัวแบ่งคำ; setting `keybindingFlavor` ไม่มีผลอีกต่อไป ดู [[06-configuration]]

### 🆕 ใหม่ใน v2.1.275

- **`Ctrl+Enter` (หรือ `Ctrl+X Ctrl+S`) ส่งข้อความที่ต่อคิวไว้ทันที** — ปุ่ม send-now จะขัดจังหวะเทิร์นที่กำลังทำงานอยู่แล้วส่งข้อความที่ต่อคิวไว้ทั้งหมดพร้อมกัน ไม่ต้องรอให้เทิร์นจบ; ข้อความที่ส่งแล้วและที่ยังรอคิวจะแสดงเป็นสีเทาจนกว่าโมเดลจะได้รับจริง

### 🆕 ใหม่ใน v2.1.280

- **ปุ่ม `y` และ `n` ไม่ตอบ dialog แล้ว** — ใช้ Enter เพื่อยืนยันและ Esc เพื่อยกเลิก · กด `y` หลุดมือจะไม่ยืนยัน dialog และกด `n` หลุดมือจะไม่ปิด dialog อีกต่อไป · ถ้าอยากได้พฤติกรรมเดิมคืน ให้ bind `y`/`n` เป็น `confirm:yes` / `confirm:no` ใน `keybindings.json`
- **`Ctrl+L` / `Cmd+K` ในโหมด fullscreen กลับไปวาดหน้าจอใหม่เหมือนเดิม** — ยกเลิกพฤติกรรมเคลียร์ transcript ที่เพิ่มมาใน v2.1.260 แล้ว
- **ปุ่ม Home และ End ใช้ได้ใน `/config` และ selection list** — รวมถึง `/model`, `/memory` และ permission prompt · ส่วนปุ่ม `Tab` ในลิสต์ของ `/config` จะไม่เปลี่ยนค่าของ setting ที่เลือกอยู่อีกต่อไป
- **ล้อเมาส์เลื่อนลิสต์ได้มากขึ้นในโหมด fullscreen** — เลื่อนลิสต์ `/skills` และ selection list ที่มีตัวเลือกซ่อนอยู่อย่าง `/model` กับ `/permissions` ได้ · ตัวเลือกสถานะของ skill ใน `/plugin` คลิกได้แล้ว
- **กด Ctrl+C / Ctrl+D สองครั้งปิด dialog ไม่ใช่ปิด Claude Code** — ใช้กับ `/model`, `/effort`, `/config`, `/status`, `/usage`, `/plugin`, `/sandbox`, `/permissions`, `/artifacts`, `/mobile`, `/login` และ dialog ชุด setup

### 🆕 ใหม่ใน v2.1.301

- **motion `%` ใน vim mode** — กระโดดไปวงเล็บคู่ของมัน ใช้เดี่ยว ๆ หรือร่วมกับ `d`/`c`/`y` ก็ได้
- **ช่องพิมพ์คำตอบอิสระของ AskUserQuestion รองรับ vim NORMAL mode** — Esc จะยกเลิกได้เฉพาะตอนอยู่ NORMAL จึงไม่ทิ้งคำตอบที่พิมพ์ไว้อีกต่อไป

### 🆕 ใหม่ใน v2.1.348

- **เลือกข้อความและเปิด link ด้วยคีย์บอร์ดในโหมด fullscreen** — กด `Shift+Left` ตอน prompt ว่างเพื่อแสดง cursor สำหรับเลือกข้อความ และ `Ctrl+]` เพื่อเปิด link ที่อยู่ใต้ cursor

---

---

## Navigation

- ⬅️ Previous: [[03-slash-commands]]
- ➡️ Next: [[05-permissions]]
- 🏠 Index: [[README]]
- 🌐 Other language: [[../en/04-keyboard-shortcuts]]
