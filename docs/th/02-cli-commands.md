---
title: "คำสั่ง CLI และ Flags"
section: 2
lang: th
tags:
  - claude-code
  - cli
  - commands
aliases:
  - "คำสั่ง CLI"
related:
  - "[[01-installation]]"
  - "[[03-slash-commands]]"
  - "[[04-keyboard-shortcuts]]"
---

# คำสั่ง CLI และ Flags

### ประโยชน์และ Use Cases

> **ทำไมต้องรู้จัก CLI Flags?**
>
> CLI Flags คือกุญแจสำคัญในการ **ปรับแต่ง Claude Code ให้ทำงานตรงกับสถานการณ์** ที่ต้องการ เช่น รันใน CI/CD แบบอัตโนมัติ, จำกัดงบประมาณ, เลือกโมเดลที่เหมาะสม หรือทำงานหลายงานคู่ขนานกัน
>
> ลองนึกภาพว่า `claude` คือ "รถยนต์" ส่วน Flags คือ "ปุ่มต่างๆ บนคอนโซล" — ปุ่มไฟ, ปุ่มแอร์, ปุ่มล็อกรถ ฯลฯ ถ้ารู้จักทุกปุ่ม จะใช้รถได้คุ้มค่ามากขึ้น

**Use Cases:**

| Use Case | คำสั่งที่ใช้ | คำอธิบาย |
|----------|------------|----------|
| **ถามคำถามเร็ว ๆ ไม่ต้อง Interactive** | `claude -p "อธิบายฟังก์ชัน X"` | ได้คำตอบทันทีแล้วจบ ไม่ต้องเปิดเซสชัน เหมาะกับการ Pipe เข้า Script |
| **ต่อบทสนทนาเมื่อวาน** | `claude -c` | กลับมาทำงานต่อจากที่ค้างไว้ Claude จำบริบททั้งหมดได้ |
| **ทำงาน 2 ฟีเจอร์พร้อมกัน** | `claude -w feature-a` + `claude -w feature-b` | แต่ละ Worktree มี Branch แยก ไม่ Conflict กัน |
| **จำกัดค่าใช้จ่าย** | `claude --max-budget-usd 5` | ป้องกันค่าใช้จ่ายเกินงบ เหมาะกับทีมที่มีงบจำกัด |
| **ใช้โมเดลถูก ๆ สำหรับงานง่าย** | `claude --model sonnet` | ประหยัดค่าใช้จ่ายกับงานที่ไม่ซับซ้อน |
| **รัน Script อัตโนมัติ** | `claude --bare -p "..." --output-format json` | ผลลัพธ์สะอาด ไม่มี UI มาปนเป็น เหมาะกับ CI/CD |
| **ส่ง Error Log ให้วิเคราะห์** | `cat error.log \| claude -p "วิเคราะห์"` | ส่งข้อมูลจาก Pipe ให้ Claude วิเคราะห์ได้ทันที |
| **ทำงานข้ามโปรเจกต์** | `claude --add-dir ../other-project` | เข้าถึงไฟล์จากหลายโปรเจกต์พร้อมกัน |

---

### คำสั่งเปิดเซสชัน

#### `claude` — เปิดเซสชันแบบ Interactive (พื้นฐานสุด)

**ทำอะไร:** เปิดหน้าต่างคุยกับ Claude แบบ Real-time พิมพ์คำถาม → Claude ตอบ → พิมพ์ต่อ → Claude ตอบต่อ ไปเรื่อยๆ จนกด `Ctrl+D` หรือพิมพ์ `/exit`

**ใช้เมื่อ:** อยากนั่งคุยจริงจัง เช่น debug, refactor, สร้างฟีเจอร์ใหญ่ ที่ต้องโต้ตอบหลายรอบ

**ตัวอย่าง:**
```bash
$ claude
╭─────────────────────────────────────────╮
│ Welcome to Claude Code v2.1.354         │
│ Working directory: ~/my-project         │
╰─────────────────────────────────────────╯
> ช่วยอ่านไฟล์ src/index.ts ให้หน่อย
```

#### `claude "คำถาม"` — เปิดพร้อมคำถามแรก

**ทำอะไร:** เหมือน `claude` ปกติ แต่ไม่ต้องพิมพ์คำถามแรก — ส่งให้ทันทีตอนเปิด

**ใช้เมื่อ:** มีคำถามอยู่แล้วในใจ จะได้ไม่ต้องเปิดมานั่งพิมพ์อีก

**ตัวอย่าง:**
```bash
claude "อธิบายโครงสร้างโปรเจกต์นี้ให้ฟัง"
```

#### `claude -p "คำถาม"` — โหมด Non-interactive (Print mode)

**ทำอะไร:** ถามครั้งเดียว → Claude ตอบ → จบ ไม่เปิดเซสชันต่อ พิมพ์ผลลัพธ์ลง stdout เลย

**ใช้เมื่อ:** อยากใช้ใน script, pipe, หรือ automation — เพราะมันไม่รอ input ต่อ

**ตัวอย่าง:**
```bash
$ claude -p "สรุปไฟล์ README.md ใน 2 บรรทัด"
README นี้อธิบายวิธีติดตั้งและใช้งาน Claude Code ฉบับภาษาไทย
ครอบคลุมตั้งแต่ติดตั้งจนถึง CI/CD integration ครบทุกหัวข้อ
$
```

> 💡 **เคล็ดลับ:** `-p` ย่อมาจาก "print" — จำง่ายๆ ว่า "พิมพ์แล้วจบ"

#### `cat file | claude -p "คำถาม"` — ส่งข้อมูลจาก Pipe

**ทำอะไร:** เอา output จากคำสั่งอื่น (เช่น `cat`, `git log`, `curl`) มาเป็น input ให้ Claude วิเคราะห์ต่อ

**ใช้เมื่อ:** อยากให้ Claude ทำงานกับข้อมูลจากไฟล์/คำสั่งอื่นโดยไม่ต้อง copy-paste

**ตัวอย่าง:**
```bash
# วิเคราะห์ error log
cat /var/log/app.log | claude -p "หา error pattern หลัก ๆ ให้หน่อย"

# สรุป commit log
git log --oneline -20 | claude -p "สรุปว่าทำอะไรไปบ้างใน 20 commit ล่าสุด"

# วิเคราะห์ JSON
curl https://api.example.com/data | claude -p "หาข้อมูลที่ผิดปกติ"
```

#### `claude -c` — ต่อบทสนทนาล่าสุด (Continue)

**ทำอะไร:** กลับเข้าเซสชันสุดท้ายที่เคยคุย — Claude จะจำทุกอย่างที่คุยไว้ก่อนหน้า

**ใช้เมื่อ:** วันก่อนคุยค้างไว้ อยากกลับมาทำต่อโดยไม่ต้องเล่าใหม่

**ตัวอย่าง:**
```bash
$ claude -c
[Resumed session from 2 hours ago]
> เมื่อกี้แก้ไฟล์ไหนไปบ้าง?
```

> ⚠️ **Gotcha:** `-c` ต่อจาก **directory ปัจจุบัน** เท่านั้น — ถ้าเปลี่ยน folder จะไม่เจอเซสชันเดิม

#### `claude -r "ชื่อ"` — กลับไปเซสชันที่ระบุ (Resume)

**ทำอะไร:** เลือกเซสชันเฉพาะจาก history (จะเปิด picker ให้เลือกถ้าไม่ระบุชื่อ)

**ใช้เมื่อ:** มีหลายเซสชันค้างไว้ อยากเลือกเฉพาะอันที่ต้องการ

**ตัวอย่าง:**
```bash
claude -r              # เปิด picker
claude -r "auth-bug"   # หาเซสชันชื่อ auth-bug
```

#### `claude -w branch-name` — สร้าง Git Worktree (parallel work)

**ทำอะไร:** สร้าง git worktree ใหม่ + branch ใหม่ + เปิด Claude ในนั้น = ทำงานคู่ขนาน 2-3 features ได้

**ใช้เมื่อ:** อยากให้ Claude แก้ feature A ขณะที่ตัวเองแก้ feature B พร้อมกัน — ไม่ติด lock, ไม่ conflict

**ตัวอย่าง:**
```bash
# Terminal 1: ให้ Claude ลุย feature ใหญ่
claude -w add-payment-gateway

# Terminal 2: ตัวเองแก้ bug เล็กๆ
git checkout main
# แก้บั๊ก, commit, push
```

> 💡 **เปรียบเทียบ:** เหมือนเปิด Word 2 หน้าต่าง คนละ document — ไม่กระทบกัน

#### `claude --fork-session` — แยกเซสชันใหม่จากปัจจุบัน

**ทำอะไร:** copy state ปัจจุบัน (memory, context) ไปสร้างเซสชันใหม่ — เซสชันเก่ายังอยู่

**ใช้เมื่อ:** อยากทดลองทิศทางใหม่โดยไม่ทำลายเซสชันหลัก เช่น ลองวิธี implement A กับ B แล้วเลือกอันที่ดีกว่า

#### `claude --remote` — สร้างเซสชันบน claude.ai

**ทำอะไร:** เซสชันรันบน server ของ Anthropic (ไม่ใช่เครื่องตัวเอง) — ปิด terminal ได้ ไม่ขาด

**ใช้เมื่อ:** งานนาน เช่น migration ใหญ่, refactor หลายร้อยไฟล์ — อยากปิดเครื่องไปนอน

---

### ตัวเลือกโมเดลและ Effort

#### `--model <ชื่อ>` — เลือกโมเดล

**ทำอะไร:** บอก Claude Code ว่าจะใช้โมเดลตัวไหน

**ใช้เมื่อ:** อยากประหยัดเงิน (ใช้ Sonnet) หรือต้องการสมองใหญ่ (ใช้ Opus)

**ตัวอย่าง:**
```bash
claude --model claude-fable-5-2  # Fable 5.2 — เก่งสุด, context 1M (default Fable ตัวใหม่)
claude --model opus              # ใช้ Opus 5.6 (default Opus ตัวใหม่, context 1M)
claude --model sonnet            # ใช้ Sonnet 5.6 (default Sonnet ใหม่, context 1M)
claude --model haiku             # ใช้ Haiku 5.5 (default Haiku ใหม่, context 1M)
claude --model claude-opus-5     # ใช้ชื่อเต็ม (ระบุ version ตรงๆ)
```

> 💡 **เปรียบเทียบ:**
> - **Opus** = ศาสตราจารย์ — เก่งสุด แต่คิดนาน + คิดเงินแพง
> - **Sonnet** = นักวิจัย — เก่งพอใช้ ทำงานเร็ว ราคาพอควร
> - **Haiku** = นักเรียนหัวไว — ตอบเร็วมาก ราคาถูก งานง่ายๆ พอ

#### `--effort low|medium|high|max` — ระดับความพยายาม

**ทำอะไร:** บอกโมเดลว่าจะ "คิดละเอียดแค่ไหน" ก่อนตอบ — สูงกว่า = คิดนานกว่า + แพงกว่า + ถูกต้องกว่า

**ใช้เมื่อ:** งานยากต้องการ reasoning ละเอียด (ใช้ `high`/`max`) หรืองานง่ายขอเร็ว (ใช้ `low`)

**ตัวอย่าง:**
```bash
claude --model opus --effort max         # Opus + คิดสุดความสามารถ
claude --model sonnet --effort low       # Sonnet + ตอบเร็ว
```

> ⚠️ **Gotcha:** `--effort max` ใช้กับตระกูล **Opus** (เช่น Opus 4.8 ที่ default เป็น high effort กับงานหนัก) — โมเดลที่ไม่รองรับพารามิเตอร์ effort จะ fall back เป็นค่า default ของรุ่นนั้น

#### `--fallback-model <ชื่อ>` — โมเดลสำรอง

**ทำอะไร:** ถ้าโมเดลหลักไม่ว่าง (overload) ให้ใช้ตัวสำรองแทน

**ใช้เมื่อ:** ต้องการให้งานไม่ขาดตอน เช่นใน CI/CD ที่รัน 24/7

**ตัวอย่าง:**
```bash
claude --model opus --fallback-model sonnet
# Opus busy → automatically use Sonnet
```

---

### ตัวเลือก Permission

#### `--permission-mode <mode>` — โหมดสิทธิ์

**ทำอะไร:** ตั้งว่า Claude จะถามก่อนรันเครื่องมือต่างๆ ระดับไหน

**ตัวเลือก:**

| โหมด | ความหมาย | ใช้เมื่อ |
|------|----------|---------|
| `default` | ถามทุกครั้งก่อนใช้ Tool | ทำงานปกติ ปลอดภัยที่สุด |
| `acceptEdits` | อนุมัติ Edit อัตโนมัติ แต่ยังถาม Bash | เชื่อใจ Claude แก้ไฟล์แล้ว |
| `plan` | Plan Mode — Claude จะวางแผนก่อน ไม่ได้ลงมือ | งานใหญ่ อยากเห็น roadmap ก่อน |
| `auto` | อนุมัติ Tool ส่วนใหญ่ ยังถามเรื่อง destructive | งานยาว อยากให้ลื่น |
| `dontAsk` | ไม่ถามเรื่อง Tool ที่ allowedTools กำหนด | ใช้คู่กับ `--allowedTools` |
| `bypassPermissions` | ข้ามทุกการขอสิทธิ์ (อันตราย!) | ใช้ใน sandbox เท่านั้น |

**ตัวอย่าง:**
```bash
claude --permission-mode plan          # ขอเห็นแผนก่อน
claude --permission-mode acceptEdits   # ลื่นไหลกว่า ยังปลอดภัย
```

#### `--enable-auto-mode` — เปิด Auto Mode

**ทำอะไร:** เปิดโหมด Auto ที่กดสลับด้วย `Shift+Tab` ในเซสชัน — ลด prompt permission ลง

**ใช้เมื่อ:** อยากเริ่มเซสชันใน Auto mode เลย ไม่ต้องกด Shift+Tab ทีหลัง

#### `--dangerously-skip-permissions` — ข้ามทุกอย่าง ⚠️

**ทำอะไร:** Claude รันคำสั่งอะไรก็ได้ — `rm -rf`, `curl | bash`, **อะไรก็ได้**

**ใช้เมื่อ:** อยู่ใน **container/VM ที่ throwaway ได้** เท่านั้น เช่น GitHub Actions, Docker

**❌ ห้ามใช้ใน:**
- เครื่องส่วนตัว
- Production server
- เครื่องที่มีไฟล์สำคัญ
- ตอน prompt ดึงข้อมูลจาก internet (เสี่ยง prompt injection!)

**ตัวอย่าง CI/CD ที่ใช้ได้:**
```yaml
# GitHub Actions (ใน VM ใช้แล้วทิ้ง)
- run: claude --dangerously-skip-permissions -p "run tests and fix failing"
```

#### `--allowedTools "Tool1,Tool2"` — อนุมัติเครื่องมือล่วงหน้า

**ทำอะไร:** บอกล่วงหน้าว่า tool ไหนใช้ได้โดยไม่ต้องถาม

**ใช้เมื่อ:** อยากให้ Claude รัน tool บางตัวฟรี (ไม่ถามทุกครั้ง) แต่ยังกัน tool อันตราย

**ตัวอย่าง:**
```bash
# อนุญาต Read, Edit, แต่ยังถามก่อน Bash
claude --allowedTools "Read,Edit,Grep,Glob"

# อนุญาต Bash เฉพาะคำสั่ง git/npm
claude --allowedTools "Bash(git *),Bash(npm *)"
```

#### `--disallowedTools "Tool1,Tool2"` — บล็อกเครื่องมือ

**ทำอะไร:** ห้าม Claude ใช้ tool ที่ระบุ — ไม่ว่าจะมี permission อะไรก็ตาม

**ใช้เมื่อ:** อยากกัน tool บางตัว เช่น ไม่ให้ลบไฟล์, ไม่ให้ commit

**ตัวอย่าง:**
```bash
claude --disallowedTools "Bash(rm *),Bash(git push *)"
```

---

### ตัวเลือก System Prompt

#### `--system-prompt "ข้อความ"` — แทนที่ทั้งหมด

**ทำอะไร:** เขียน System Prompt ใหม่ทับของเดิม — Claude จะลืมความเป็น "Claude Code" หมด

**ใช้เมื่อ:** อยากใช้ Claude Code เป็น base แต่เปลี่ยน persona/role ทั้งดุ้น (ขั้นสูงมาก)

**ตัวอย่าง:**
```bash
claude --system-prompt "You are a security auditor. Only point out vulnerabilities."
```

> ⚠️ **Gotcha:** ระวัง! ทำให้ Claude หยุดเป็น coding assistant ปกติ — ใช้เมื่อต้องการ persona พิเศษเท่านั้น

#### `--system-prompt-file <path>` — โหลดจากไฟล์

**ทำอะไร:** เหมือน `--system-prompt` แต่อ่านจากไฟล์ — เหมาะกับ prompt ยาวๆ

**ตัวอย่าง:**
```bash
claude --system-prompt-file ./prompts/security-auditor.md
```

#### `--append-system-prompt "ข้อความ"` — เพิ่มต่อท้าย (แนะนำ!)

**ทำอะไร:** เพิ่มคำสั่งพิเศษ **ต่อท้าย** System Prompt เดิม — Claude ยังเป็น Claude Code อยู่

**ใช้เมื่อ:** อยากให้ Claude ทำตัวพิเศษเฉพาะ session นี้ โดยไม่ทับ behavior หลัก

**ตัวอย่าง:**
```bash
claude --append-system-prompt "ตอบเป็นภาษาไทยเสมอ ใช้ emoji เยอะๆ ดูเป็นมิตร"
claude --append-system-prompt "ห้ามแก้ไฟล์ในโฟลเดอร์ /legacy เด็ดขาด"
```

---

### ตัวเลือก Output

#### `--output-format text|json|stream-json` — รูปแบบผลลัพธ์

**ทำอะไร:** บอก Claude ว่าจะให้ผลลัพธ์เป็นรูปแบบไหน

**ตัวเลือก:**

| Format | ใช้เมื่อ | หน้าตา |
|--------|---------|--------|
| `text` (default) | คนอ่าน | ข้อความปกติ + UI สวยๆ |
| `json` | Script ประมวลผลต่อ | JSON ก้อนเดียวจบ |
| `stream-json` | Streaming + processing real-time | JSON หลายก้อน คั่นด้วย newline |

**ตัวอย่าง:**
```bash
# คนอ่าน
claude -p "สรุป README"

# Script อ่าน
claude -p "สรุป README" --output-format json | jq '.result'
```

#### `--json-schema <schema>` — บังคับรูปแบบ JSON

**ทำอะไร:** บังคับ Claude ตอบเป็น JSON ตาม schema ที่กำหนด — ไม่ต้องเดารูปแบบเอง

**ใช้เมื่อ:** อยากได้ output structured ที่ predictable เช่น `{name, age, email}`

**ตัวอย่าง:**
```bash
claude -p "extract user info from this email" \
  --json-schema '{"type":"object","properties":{"name":{"type":"string"},"email":{"type":"string"}}}'
# Output: {"name":"John","email":"john@example.com"}
```

#### `--input-format text|stream-json` — รูปแบบ Input

**ทำอะไร:** บอก Claude ว่า input ที่ pipe เข้ามาเป็นรูปแบบไหน

**ใช้เมื่อ:** ส่ง input ที่มี metadata มาเป็น JSON (advanced)

#### `--verbose` — แสดง Log ละเอียด

**ทำอะไร:** แสดงทุก tool call, ทุก decision ที่ Claude ทำ — ดู step-by-step

**ใช้เมื่อ:** Debug ว่าทำไม Claude ทำแบบนี้ หรือ profile ดูว่าใช้เวลา/token ตรงไหน

**ตัวอย่าง:**
```bash
claude -p "เพิ่ม test ให้ utils.ts" --verbose
# จะเห็น: Reading utils.ts... Writing utils.test.ts... etc.
```

#### `--debug <categories>` — เปิด Debug Mode

**ทำอะไร:** ส่ง log ละเอียดมากๆ ไป stderr — เฉพาะ category ที่เลือก

**ใช้เมื่อ:** รายงาน bug ให้ Anthropic หรือ debug deep issue

**ตัวอย่าง:**
```bash
claude --debug api,mcp -p "test"   # debug เฉพาะ API + MCP
```

---

### ตัวเลือกขั้นสูง

#### `--bare` — โหมดเปล่า ⭐ สำคัญมาก

**ทำอะไร:** ปิด **ทุกอย่าง** ที่เป็น customization: Hooks, Skills, Plugins, MCP, Memory (CLAUDE.md)

**ใช้เมื่อ:**
- รัน CI/CD ที่ต้องการพฤติกรรม **predictable** ไม่ขึ้นกับ config ส่วนตัว
- Reproduce bug ที่อาจเกิดจาก plugin
- Benchmark performance ของ Claude Code core เอง

**ตัวอย่าง:**
```bash
# CI/CD safe — ไม่โดน hook/plugin ส่วนตัว interfer
claude --bare -p "lint the code" --output-format json
```

> 💡 **เปรียบเทียบ:** เหมือน Chrome Incognito + ปิด extensions ทุกตัว — สะอาดเป็นค่า default

> ⚠️ **Gotcha:** `--bare` ≠ `-p` — `-p` คือ "ตอบครั้งเดียวจบ" ส่วน `--bare` คือ "ไม่โหลด customization" ใช้คู่กันได้

#### `--max-turns <n>` — จำกัดจำนวนรอบ

**ทำอะไร:** ห้าม Claude ทำงานเกิน `n` รอบ (1 รอบ = 1 ครั้งที่ Claude คิด+ใช้ tool)

**ใช้เมื่อ:** กลัว Claude ติด loop หรืองานบาน — บังคับให้จบใน N step

**ตัวอย่าง:**
```bash
claude -p "fix this bug" --max-turns 10
# Claude จะพยายามจบใน 10 turn ถ้าเกิน → stop พร้อมรายงาน
```

#### `--max-budget-usd <จำนวน>` — จำกัดงบ

**ทำอะไร:** ตัดจบเมื่อ token cost ถึงจำนวน USD ที่กำหนด

**ใช้เมื่อ:** กลัวเงินไหล โดยเฉพาะใน CI/CD หรือ batch job ใหญ่

**ตัวอย่าง:**
```bash
claude -p "refactor whole codebase" --max-budget-usd 5
# ถ้าใช้เงินถึง $5 → หยุดทันที
```

> 💡 **เคล็ดลับ:** ใช้คู่กับ `--max-turns` เพื่อกัน 2 ชั้น

#### `--config <file>` — โหลด MCP Config

**ทำอะไร:** ใช้ MCP config file พิเศษแทน default

**ใช้เมื่อ:** มี MCP servers หลายชุด สลับใช้ตามงาน

#### `--add-dir <path>` — เพิ่ม directory

**ทำอะไร:** ขยาย working directory ให้ Claude อ่าน/เขียนใน folder อื่นได้ด้วย

**ใช้เมื่อ:** ทำงานข้าม monorepo, อยากให้ Claude ดู code ของอีก project ประกอบ

**ตัวอย่าง:**
```bash
cd ~/my-app
claude --add-dir ../shared-lib --add-dir ~/docs
```

#### `--agent <name>` — ระบุ Subagent

**ทำอะไร:** เริ่มเซสชันด้วย subagent เฉพาะ (เช่น code-reviewer, security-auditor)

**ใช้เมื่อ:** อยากใช้ persona พิเศษทันที ไม่ต้อง spawn จาก main session

**ตัวอย่าง:**
```bash
claude --agent code-reviewer -p "review this PR"
```

#### `--init` — รัน Initialization Hooks

**ทำอะไร:** รัน init hooks ก่อนเริ่ม session (เช่น load environment, fetch data)

#### `--bg` / `--bg --exec "<cmd>"` — Session เบื้องหลัง

**ทำอะไร:** เปิด session เบื้องหลัง หรือรันคำสั่ง shell เบื้องหลัง (หรือพิมพ์ `! <command>` ใน session) — `--bg --name <name>` ตั้งชื่อได้

**ตัวอย่าง:**
```bash
claude --bg --name nightly --exec "npm run build"
```

#### `--plugin-url <url>` — ติดตั้ง Plugin จาก URL

**ทำอะไร:** ติดตั้ง plugin จาก URL ตรงๆ — `--plugin-dir` รับไฟล์ `.zip` ได้แล้ว

#### `--from-pr <url>` — เริ่มจาก Pull Request

**ทำอะไร:** รองรับ GitHub, **GitHub Enterprise, GitLab MR, Bitbucket** แล้ว

#### `--version` — แสดงเวอร์ชัน

**ตัวอย่าง:**
```bash
$ claude --version
2.1.191
```

---

### คำสั่งอื่น ๆ

```bash
claude auth login          # ล็อกอิน
claude auth logout         # ล็อกเอาท์
claude auth status         # ตรวจสอบสถานะ
claude setup-token         # สร้าง Token สำหรับ CI
claude mcp                 # จัดการ MCP Servers
claude plugin              # จัดการ Plugins
claude update              # อัปเดตเวอร์ชันล่าสุด
claude agents              # ดูรายการ Subagents
claude remote-control      # เริ่ม Remote Control Server
claude ultrareview [target]   # review โค้ดแบบ non-interactive สำหรับ CI/สคริปต์ พิมพ์ผลออก stdout (--json = raw) exit 0 เมื่อสำเร็จ / 1 เมื่อ fail
claude purge [path]           # ลบ state ทั้งหมดของโปรเจกต์ flags: --dry-run, -y, -i, --all (เดิมชื่อ `claude project purge` ยังใช้ได้แต่จะขึ้น notice)
claude plugin prune        # ลบ plugin dependency ที่ค้าง (claude plugin uninstall --prune ลบแบบ cascade)
```

### 🆕 ใหม่ใน v2.1.191

- `claude mcp login <name>` / `claude mcp logout <name>` — login/logout เข้า MCP server จาก CLI ได้เลยโดยไม่ต้องเปิดเมนู `/mcp` ใส่ `--no-browser` เพื่อทำ OAuth ผ่าน SSH ด้วยการ paste URL
- `claude plugin init <name>` — สร้างโครง plugin ใหม่ใต้ `.claude/skills` (ไม่ต้องผ่าน marketplace)
- `--safe-mode` (env `CLAUDE_CODE_SAFE_MODE=1`) — เปิด Claude Code โดยปิด customization ทั้งหมด (CLAUDE.md, plugins, skills, hooks, MCP) ไว้สำหรับ debug
- `--agent <name>` — เลือกว่า session ที่ dispatch/background จะรันเป็น agent ตัวไหน (override ค่า `agent` ใน `settings.json`)
- `--fallback-model <model>` — ใช้กับ interactive session ได้แล้ว คู่กับ setting `fallbackModel` (ลองได้สูงสุด 3 รุ่นตามลำดับเมื่อ overload)

### 🆕 ใหม่ใน v2.1.208

- `--ax-screen-reader` — **โหมด screen reader** (opt-in) แสดงผลเป็น plain text; เปิดผ่าน `CLAUDE_AX_SCREEN_READER=1` หรือ `"axScreenReader": true` ใน settings ก็ได้

### 🆕 ใหม่ใน v2.1.211

- `--forward-subagent-text` — รวมข้อความและ thinking ของ subagent ลงใน output แบบ `stream-json`; เปิดผ่าน `CLAUDE_CODE_FORWARD_SUBAGENT_TEXT=1` ก็ได้

### 🆕 ใหม่ใน v2.1.212

- `claude auto-mode reset` — คืนการตั้งค่า auto-mode กลับเป็น default โดยมีถามยืนยันก่อน (ใส่ `--yes` เพื่อข้าม)

### 🆕 ใหม่ใน v2.1.223

- `claude --teleport <session id>` — session บน cloud จะมี hint `/teleport` บอกวิธีทำงาน session นั้นต่อบนเครื่องเราเอง

### 🆕 ใหม่ใน v2.1.224

- `claude self-hosted-runner` — เปลี่ยนเครื่องหรือ container ของเราเองให้เป็น **self-hosted environment** คือที่ที่ session ของ Claude Code ฝั่งเว็บ/มือถือ/เดสก์ท็อปจะไปรัน (แพลน Team และ Enterprise)

### 🆕 ใหม่ใน v2.1.226

- `claude agents` ขึ้น **prompt ยืนยันความไว้ใจ workspace** เมื่อเปิดในไดเรกทอรีที่ยังไม่ได้ trust แล้ว เหมือนที่ `claude` ทำอยู่เดิม *(v2.1.225)*

### 🆕 ใหม่ใน v2.1.229

- `claude remote-control --continue` — ต่อ session Remote Control ล่าสุดได้เลย แทนที่จะเริ่ม session ใหม่
- **`claude self-hosted-runner` บน Windows ต้องใส่ `--base-dir`** — ตอนเริ่มบน Windows ไม่มีไดเรกทอรี checkout ค่าเริ่มต้นให้แล้ว ต้องระบุ base directory เองทุกครั้ง

### 🆕 ใหม่ใน v2.1.233

- **GitLab merge request ใน `--worktree` และ `claude agents`** — flag `--worktree` รับ URL ของ merge request บน GitLab ได้แล้ว และหน้า `claude agents` แสดง merge request เป็น `!N`
- **print mode มี diagnostic `[claude-code:unrecognized_model]`** — เมื่อยิง request ด้วย model ID ที่ Claude Code ไม่รู้จัก print mode จะเขียนบรรทัด `[claude-code:unrecognized_model]` ลง stderr; แมป ID นั้นด้วย `modelOverrides` เพื่อปิดข้อความนี้
- **`claude self-hosted-runner` เริ่ม session เร็วขึ้น** — สร้าง branch ของ session โดยไม่ต้องเขียน working tree ใหม่ และไม่มี round trip ไปเซิร์ฟเวอร์ 2 รอบมาขวางตอน agent เริ่มทำงานแล้ว

### 🆕 ใหม่ใน v2.1.234

- **`claude setup-token` ไม่รับ argument เกินมาแล้ว** — ใส่ argument แปลกปลอมเข้าไปจะขึ้น error แทนที่จะเงียบแล้วข้ามไปเฉย ๆ

### 🆕 ใหม่ใน v2.1.235

- **`claude rc` เช็ก enterprise gateway ด้วยแล้ว** — Remote Control ใช้การเช็กความพร้อมของ enterprise gateway ชุดเดียวกับตอนเปิด session แบบ interactive

### 🆕 ใหม่ใน v2.1.238

- **`claude self-hosted-runner --defer-shutdown-max-min <นาที>`** — เมื่อโดน `SIGTERM` runner จะยังเสิร์ฟ session ที่ยัง attach อยู่ต่อ พอครบจำนวนนาทีที่กำหนดก็ park ส่วนที่เหลือแล้วค่อยปิดตัว
- **`claude self-hosted-runner --proxy-authorization-command` / `--proxy-authorization-file`** — สำหรับ egress proxy ที่ต้องการ header `Proxy-Authorization` ที่ออกใหม่สด ๆ ทุกการเชื่อมต่อ
- **`claude plugin install` / `claude plugin update` ถามยืนยันก่อน** — ทั้งสองคำสั่งขึ้น prompt `[y/N]` แล้ว โดยโชว์คำสั่ง `headersHelper` ของ catalog entry ให้ดูก่อนรัน; ใส่ `-y` เพื่อข้ามการถาม ดูที่ [[18-plugins]]

### 🆕 ใหม่ใน v2.1.246

- **Session แบบ non-interactive ไปต่อเองเมื่อ stream ขาด** — `claude -p`, SDK และ cloud session จะ continue คำตอบที่ถูกตัดกลางทางจาก server error, การเชื่อมต่อหลุด หรือ stall ให้อัตโนมัติ แทนที่จะจบด้วย error

### 🆕 ใหม่ใน v2.1.248

- **flag `--restricted`** — ถอด tool ในตัวที่รันคำสั่งหรือโค้ดและ `WebFetch` ออก (เว้นแต่ระบุชื่อไว้ใน `--tools`), จำกัด file tools ให้อยู่ใน working directory, ปฏิเสธ `bypassPermissions` และไม่อ่านไฟล์ settings ระดับ user, project, local ทั้งหมด · ตั้งผ่าน env var `CLAUDE_CODE_RESTRICTED=1` ก็ได้ — ดู [[23-environment-variables]]
- **`claude self-hosted-runner --client-label <label>`** — กำหนด label ที่ runner ใช้ลงทะเบียนเอง (ค่าเริ่มต้น: hostname ของเครื่อง) · ตั้งผ่าน `SELF_HOSTED_RUNNER_CLIENT_LABEL` ก็ได้

### 🆕 ใหม่ใน v2.1.251

- **คำสั่ง background session โผล่ใน `claude --help` แล้ว** — `attach`, `logs`, `stop`, `respawn` และ `rm` แสดงใน help text แล้ว และข้อความของ `--resume` สำหรับ background session ที่กำลังรันอยู่จะบอกคำสั่ง `claude attach <id>` ที่ต้องใช้ให้เป๊ะ ๆ ดู [[41-background-agents]]

### 🆕 ใหม่ใน v2.1.257

- **`--effort` ไม่ปลด default-effort hold ถาวรแล้ว** — ใช้กับโมเดลที่ยังติด default-effort hold จะมีผลเฉพาะ session นั้น · effort ที่เลือกบน claude.ai สำหรับ session Remote Control ก็มีผลระหว่าง hold ด้วย
- **`claude --resume <session-id> --bg` ต่อ session เดิม** — ถ้าไม่มีอะไรรัน session นั้นอยู่ จะ resume ต่อภายใต้ ID เดิมแทนการแอบเปิดสำเนาใหม่ · ถ้าจำเป็นต้องเปิดสำเนา จะแจ้งให้รู้ ดู [[41-background-agents]]
- **ไม่รับ network path เป็นไดเรกทอรีเพิ่ม** — `--add-dir`, `/add-dir` และ setting `additionalDirectories` ปฏิเสธ UNC share และ automount `/net/<host>` พร้อมข้อความแจ้งก่อนแตะ path นั้น — บน Windows ให้ map drive letter แทน

### 🆕 ใหม่ใน v2.1.259

- **`--permission-prompts none` สำหรับ headless host ที่ไม่มีคนเฝ้า** — อะไรก็ตามที่ปกติจะขึ้น permission prompt จะถูกปฏิเสธอัตโนมัติ ส่วน permission mode ที่ใช้อยู่ (รวมถึง auto mode) ยังเป็นคนตัดสินใจส่วนที่เหลือเหมือนเดิม ดู [[05-permissions]]

### 🆕 ใหม่ใน v2.1.261

- **`--append-subagent-system-prompt-file`** — อ่าน system prompt ของ subagent จากไฟล์ สำหรับ prompt ที่ยาวเกินกว่าจะส่งผ่าน command line ดู [[12-subagents]]

### 🆕 ใหม่ใน v2.1.265

- **`--worktree` เริ่มงานเร็วขึ้นบน repo ใหญ่** — checkout worktree ใหม่แบบขนาน (ต้องใช้ git 2.32+)

### 🆕 ใหม่ใน v2.1.267

- **`--system-prompt-snapshot off`** — สร้าง system prompt ขึ้นใหม่ทุก request แทนการใช้ prompt ที่บันทึกไว้กับบทสนทนา เหมาะกับตอนไล่ปรับข้อความ prompt

### 🆕 ใหม่ใน v2.1.268

- **`--json` บนคำสั่งกลุ่ม `claude plugin`** — `install`, `uninstall`, `update`, `enable` และ `disable` รับ `--json` ได้แล้ว ส่วน `claude plugin list --json` เพิ่มฟิลด์ `errorDetails` และ `noteDetails` ในทุกแถว ดู [[18-plugins]]
- **`claude self-hosted-runner --remove-session-state`** — ปิดเป็นค่าเริ่มต้น; ถ้าเปิด จะลบไดเรกทอรีของแต่ละ session ใต้ `<base-dir>/_sessions/` เมื่อ session นั้นจบ
- **`configDirectory` ใน `claude auth status --json`** — output แบบ JSON บอก config directory ที่ session ใช้อยู่ด้วยแล้ว

### 🆕 ใหม่ใน v2.1.269

- **`claude plugin eval`** — รัน eval suite ของ plugin กับ Claude Code แล้วได้ผลแบบให้คะแนนและทำซ้ำได้ ออกมาเป็น JSON พร้อมรายงาน HTML ดูรายละเอียดที่ `claude plugin eval --help` และ [[18-plugins]]

### 🆕 ใหม่ใน v2.1.271

- **`--accept-command <sha256>` บน `claude plugin install` / `claude plugin update`** — ยอมรับเฉพาะคำสั่งที่ `--json` รอบก่อนแสดงไว้เป๊ะ ๆ แทนการอนุมัติเหมารวมด้วย `-y` ดู [[18-plugins]]
- **`claude self-hosted-runner --drain-marker-file <path>`** — ถ้ามีไฟล์นั้นอยู่ตอน drain ด้วย SIGTERM ตัว runner จะรายงาน exit กลับไปที่ server ว่าเป็น host drain (มีผลกับ telemetry เท่านั้น)
- **`claude self-hosted-runner --host-config-snapshot disk|memory`** — สำหรับ host ที่ config directory ใหญ่เกิน 64 MiB ซึ่งแต่เดิมทำให้ session ของ runner สูญ config ของ host ทั้งหมดแบบเงียบ ๆ (settings, skills, plugins, MCP server)

### 🆕 ใหม่ใน v2.1.281

- **`--agents` รับ path ของไฟล์ JSON ได้แล้ว** — เมื่อใช้คู่กับ `-p` ตัว `--agents` รับได้ทั้ง path ของไฟล์ JSON และ JSON แบบ inline และ `prompt` ของ agent เว้นว่างได้ ดู [[12-subagents]]
- **`claude --bg` ถามเรื่อง workspace trust ก่อน** — background session (รวมถึง project hook ของมัน) จะไม่เริ่มในโฟลเดอร์ที่ยังไม่ผ่านหน้าถาม workspace trust อีกต่อไป ถ้าไม่ได้รันแบบ interactive จะ exit แทน ดู [[41-background-agents]]
- **self-hosted runner ส่ง system prompt เป็นไฟล์** — `claude self-hosted-runner` ส่ง system prompt ให้ Claude Code เป็นไฟล์ส่วนตัวแทนข้อความบน command line ทำให้ prompt ใหญ่ ๆ ไม่ทำให้การเปิด session ล้มอีก · wrapper หรือ hook ชนิด `command` ที่ต่อท้าย `--system-prompt` หรือ `--append-system-prompt` ต้องเปลี่ยนไปใช้ `--system-prompt-file` หรือ `--append-system-prompt-file`

### 🆕 ใหม่ใน v2.1.283

- **`--system-prompt` / `--append-system-prompt` ใช้คู่กับแบบ `-file` ได้** — ส่ง flag แบบข้อความพร้อม flag `-file` ของมันได้ในคราวเดียว โดยข้อความจากไฟล์จะมาก่อน
- **`--plugin-dir` ที่โหลดไม่ขึ้นบอกชื่อโฟลเดอร์** — รายการ `plugin_errors` ใน message `system/init` ของ stream-json มีช่อง `path` บอกโฟลเดอร์ที่โหลดไม่ขึ้นแล้ว ดู [[18-plugins]]
- **`claude -p` เริ่มเร็วขึ้น** — ไม่โหลด UI แบบ interactive อีกต่อไป

### 🆕 ใหม่ใน v2.1.285

- **`claude --desktop`** — เปิดแอป Claude desktop ที่โฟลเดอร์ปัจจุบัน หรือเปิด session เดิมด้วย `--continue` / `--resume <id>`
- **`claude plugin configure <plugin>`** — แสดง option ของ plugin และบอกว่าตัวไหนยังไม่ได้ตั้ง หรือบันทึกค่าใหม่ที่อ่านจาก stdin ด้วย `--values-stdin` ดู [[18-plugins]]
- **`claude plugin install --config <server>.<key>=<value>`** — ตั้งค่าของ MCP server แบบ `.mcpb` ที่มากับ plugin ได้ตั้งแต่ตอนติดตั้ง ทำให้ server เริ่มทำงานได้เลยโดยไม่ต้องเข้า `/plugin` → Configure

### 🆕 ใหม่ใน v2.1.286

- **`--bare` เบาลงอีก** — เชื่อมต่อเฉพาะ MCP server ที่ระบุใน command line, ไม่ส่ง system reminder ให้โมเดล และไม่เริ่ม background task ใด ๆ · ภายใต้ `--bare` คำสั่ง shell ที่ถึง timeout จะหยุดทันทีแทนที่จะย้ายไปรันเบื้องหลัง
- **`claude auth status` รายงาน `api_key` สำหรับการ sign-in ผ่าน Console** — เดิม API key ที่เก็บไว้จากการ sign-in ผ่าน Console ถูกรายงานเป็น `claude.ai` ตอนนี้รายงานเป็น `api_key` แล้ว
- **`claude ultrareview` ไม่แสดงลิงก์เบราว์เซอร์แล้ว** — `/ultrareview` ก็เช่นกัน

### 🆕 ใหม่ใน v2.1.288

- **`claude project purge` → `claude purge`** — เปลี่ยนชื่อคำสั่ง · ชื่อเดิมยังใช้ได้และจะพิมพ์ notice บอก
- **เวลาจำกัดของ background command ใช้เฉพาะ session ที่ไม่มีคนเฝ้า** — มีผลแค่ `-p`, Agent SDK, CI และ cloud · session ใน terminal, desktop app และ VS Code ไม่มีเวลาจำกัดแล้ว
- **กด Up เรียก prompt ที่ล้างด้วย Ctrl+C กลับมาได้** — กด Up ตอน prompt ว่างจะได้ draft คืน รวมข้อความและรูปที่ paste ไว้

### 🆕 ใหม่ใน v2.1.290

- **`claude attach <name>` / `claude logs <name>`** — ใส่ชื่อ session แค่บางส่วนแทน session id ได้แล้ว ดู [[41-background-agents]]

### 🆕 ใหม่ใน v2.1.292

- **`claude plugin install --marketplace <source>`** — เพิ่ม marketplace ให้เองถ้ายังไม่มี (ผ่าน policy check ชุดเดียวกับ `claude plugin marketplace add`) แล้วติดตั้ง plugin จาก marketplace นั้น ดู [[18-plugins]]

### 🆕 ใหม่ใน v2.1.293

- **`claude purge` บอกว่าลบอะไรไม่ได้** — ถ้ามีไฟล์หรือโฟลเดอร์ที่ลบไม่ได้ จะลบที่เหลือต่อจนครบ แสดงรายการที่ลบไม่ได้ และจบด้วย exit 1 แทนที่จะหยุดเงียบ ๆ

### 🆕 ใหม่ใน v2.1.295

- **`claude -p` บอกว่ากำลังรออะไร** — ถ้า run แบบ print mode ยังค้างเปิดอยู่หลัง turn สุดท้าย และ stderr เป็น terminal จะมีบรรทัดบน stderr บอกว่า run นั้นกำลังรออะไรอยู่

### 🆕 ใหม่ใน v2.1.299

- **คำสั่ง resume ที่พิมพ์ตอนออกอ้าง session ด้วย ID** — บรรทัดที่พิมพ์ตอนออกไม่ใช้ชื่อ session แล้ว เพื่อไม่ให้มีอะไรในชื่อถูกรันตอน paste บรรทัดนั้น · session แบบ worktree จะใช้ `-w` และ `-r` ถ้า flag แบบยาวไม่พอดีกับ terminal
- **`--shutdown-drain-sec` สำหรับ `claude self-hosted-runner orchestrator`** — เมื่อได้รับ SIGTERM จะหยุด poll แล้วให้เวลา poll ที่ค้างอยู่และ spawn hook ที่กำลังรันได้ทำงานให้เสร็จไม่เกินจำนวนวินาทีที่กำหนด

### 🆕 ใหม่ใน v2.1.300

- **`claude remote-control` ถอด `--sandbox` และ `--no-sandbox`** — สอง flag นี้ไม่เคยมีผลอะไร ตอนนี้ใส่ตัวไหนก็จะ exit พร้อม error · ถ้าจะ sandbox session ให้ตั้ง `sandbox.enabled` ใน settings ดู [[05-permissions]]
- **ตอนออก force-kill background command ที่ค้าง** — background command ที่ยังรันอยู่ 1.5 วินาทีหลังถูกสั่งหยุดจะถูก force-kill · เดิมในโหมด fullscreen คำสั่งพวกนี้อาจค้างรันต่อ ดู [[41-background-agents]]

### 🆕 ใหม่ใน v2.1.307

- **checkout hook ของ self-hosted runner timeout ที่ 30 นาที** — ค่า default ตอนนี้ checkout hook ที่รันเกิน 30 นาทีจะถูกหยุด และการ setup ของ session จะล้มเหลว · ถ้า hook ของคุณต้องใช้เวลานานกว่านั้น ให้เพิ่มค่า `--checkout-hook-timeout-min` หรือตั้งเป็น `0` ดู [[41-background-agents]]

### 🆕 ใหม่ใน v2.1.309

- **`claude ultrareview` ต้องผ่าน workspace trust** — ถ้ารันบน terminal จะถามก่อน ไม่งั้นจะปฏิเสธ · สคริปต์ให้ใส่ `--trust-workspace` (flag นี้ไม่รับค่า — ให้ใส่เลข PR หรือ base branch ไว้ก่อนหน้า) หรือตั้ง `CLAUDE_CODE_DISABLE_ULTRAREVIEW_TRUST_CHECK=1` ดู [[23-environment-variables]]

### 🆕 ใหม่ใน v2.1.311

- **`claude self-hosted-runner --hold-idle-file` / `--max-hold-min`** — คง session ที่ idle ไว้ ระหว่างที่ host ยังรายงานว่ามี process ที่ session ทิ้งไว้รันอยู่ ดู [[41-background-agents]]
- **`ultrathink` รันที่ effort xhigh** — ใน terminal แบบ interactive คำว่า `ultrathink` จะรัน turn นั้นที่ effort xhigh บน Opus 5.5, Sonnet 5.5, Haiku 5.5 และ Fable 5.1 ผ่าน API ของ Anthropic · ถ้าพิมพ์ระหว่างที่ Claude ทำงานอยู่ จะยก effort ให้ส่วนที่เหลือของ turn นั้น · ไฮไลต์สีรุ้งจะขึ้นเฉพาะจุดที่คำนี้ยก effort ได้จริง (ไม่ขึ้นเมื่ออยู่ในเครื่องหมายคำพูดหรือเป็นส่วนของ file path)
- **ตัด suffix `[1m]` ในจุดที่ไม่มีผล** — ชื่อและ ID ของโมเดลไม่แสดง suffix `[1m]` และ label ของมันแล้วบนโมเดลที่ suffix นี้ไม่เปลี่ยนอะไร · ยังพิมพ์ suffix นี้ได้เหมือนเดิม
- **การ escape ใน `--output-format json` / `stream-json`** — ตัวอักษร DEL, C1 control และ Unicode format ภายใน string จะถูกเขียนเป็น `\uXXXX` · ค่าหลัง parse เหมือนเดิม

### 🆕 ใหม่ใน v2.1.318

- **วันหมดอายุของ sign-in** — `claude auth status` แสดงวันที่ sign-in claude.ai ที่เก็บไว้จะหมดอายุ (`loginExpiresAt`) และผลลัพธ์ JSON ของ `claude -p` มีค่านี้ในชื่อ `credential_expires_at`
- **คำเตือนใกล้หมดอายุใน text output ของ `claude -p`** — มีคำเตือน 1 บรรทัดทาง stderr เริ่มตั้งแต่ 10 วันก่อน sign-in claude.ai ที่เก็บไว้จะหมดอายุ · เมื่อ login ถึงเวลาหมดจริง error จะบอกตรง ๆ และแนะนำ `claude auth login` กับ `claude setup-token`

### 🆕 ใหม่ใน v2.1.321

- **`claude remote-control --settings <file>`** — ใช้ settings file ที่ระบุกับทุก session ที่มันเปิด · ถ้าไฟล์เปลี่ยน จะไม่เปิด session ใหม่จนกว่าจะ restart `claude remote-control`
- **session ของ Remote Control อยู่ในโฟลเดอร์เดิม** — session อยู่ในโฟลเดอร์ที่เริ่มไว้ตลอด · client ที่เชื่อมต่ออยู่ย้าย session ไปโฟลเดอร์อื่นไม่ได้แล้ว

### 🆕 ใหม่ใน v2.1.326

- **เตือนตอนเริ่มเมื่อ tool rule ไม่ครบ** — entry ใน `--allowedTools`, `--disallowedTools` หรือ `--tools` ที่ดูไม่เหมือน rule ที่สมบูรณ์จะมีคำเตือนตอน start-up
- **`--add-dir` และ `/add-dir` ขึ้น trust prompt** ใน session terminal แบบ local สำหรับโฟลเดอร์ที่ยังไม่เคย trust · `claude --bg` จะปฏิเสธโฟลเดอร์แบบนั้น
- **`--await-initialize` ถูกปฏิเสธเมื่อใช้คู่ `--bg` หรือ `--worktree --tmux`** — สองโหมดนี้ไม่อ่าน initialize request อยู่แล้ว จึงไม่เริ่มทำงานโดยขาด field ที่ request นั้นพามาอีก
- **`claude --bare --bg` กับ API key ที่ยังไม่อนุมัติ** จะออกพร้อม error ถ้า background service ไม่มี key นั้น · การย้าย session `--bare` แบบนี้ไป background ถูกปฏิเสธในเกือบทุก setup
- **Ctrl+O แสดง startup notice ที่ซ่อนอยู่**

### 🆕 ใหม่ใน v2.1.328

- **Self-hosted runner `--repository-folder`** — ตั้งชื่อโฟลเดอร์ที่ session ใช้กับ repository เมื่อ `--capacity 1` แทน path ใต้ base folder (ซึ่งเป็น symbolic link ไม่ได้)
- **label สำหรับ hook `spawn-runner`** — `claude self-hosted-runner orchestrator --hook-label` ส่ง label ของ session ที่เลือกให้ hook และ `claude --environment --metadata key=value` ติด label ให้ session สำหรับ hook นั้น
- **metric ใหม่ของ orchestrator ใน `/metrics`** — `claude_code_self_hosted_orchestrator_session_queue_wait_by_reason_seconds` (แยกเวลารอของ session ที่เปิดซ้ำออกจาก session ใหม่) และ `claude_code_self_hosted_orchestrator_sessions_given_up_total` (นับตามสาเหตุว่า Anthropic เลิกพยายามเริ่ม runner บ่อยแค่ไหน)
- **ค่าเริ่มต้นของ self-hosted runner** — เตือนตอนเริ่มเมื่อ settings.json ของเครื่อง host ตั้ง default permission mode ที่ session เมิน · `gh api` ในตัวปิดเป็นค่าเริ่มต้นเมื่อ settings คุม GitHub tool ของ Claude ด้วยชื่อ (เปิดด้วย `--use-anthropic-gh true`) · ตั้งทั้ง `CLAUDE_RUNNER_SESSION_UUID` และ `CLAUDE_CODE_REMOTE_SESSION_UUID` ให้ session และ hook `checkout`, `post-session`, `spawn-runner`

### 🆕 ใหม่ใน v2.1.330

- **sign in เข้าองค์กรที่จัดการผ่าน Enterprise Admin Console ของ Anthropic** — หลัง `claude auth login` Claude Code จะใช้ settings ขององค์กรนั้น และใช้ cloud provider หรือ gateway ขององค์กร
- **ลิงก์ sign-in สั้นลง** — `/login`, `claude auth login` และ `claude setup-token` แสดงลิงก์ claude.ai ที่สั้นลงมาก · ตั้ง `CLAUDE_CODE_FULL_SIGN_IN_LINK=1` เพื่อพิมพ์ลิงก์เต็ม ถ้าลิงก์สั้นขึ้น error หรือมีสคริปต์อ่านค่าจากลิงก์ ดู [[23-environment-variables]]
- **`claude --teleport` อาจพิมพ์คำสั่ง git ออกมาแทน** — ใน setup บางแบบจะพิมพ์คำสั่งสำหรับสลับ branch แทนการรันให้ · ถ้าใช้คู่ `-p` จะ exit 1 จนกว่าจะสลับ branch เอง
- **Self-hosted runner `--start-dir`** (หรือ `SELF_HOSTED_RUNNER_START_DIR`) — ให้ Claude เริ่มทำงานในโฟลเดอร์ย่อยของ repository โดย settings และ hooks ยังโหลดเหมือนไม่ได้ตั้ง
- **hook `spawn-runner` รันพร้อมกันได้** — สูงสุด `--hook-concurrency` ต่อ orchestrator (ค่าเริ่มต้น 4) · ตั้งเป็น 1 ถ้า hook ของเรารันคู่กับตัวอื่นไม่ได้ · checkout hook ที่ exit ด้วย status 108 จะหยุดการเริ่ม session ทันทีโดยไม่ลอง runner อื่น
- **metric ใหม่ของ runner ใน `/metrics`** — `claude_code_self_hosted_runner_order_to_registered_seconds` (เวลาจากออก work order ถึงลงทะเบียนสำเร็จ บน runner ที่ orchestrator spawn) และ `claude_code_self_hosted_runner_order_to_first_session_seconds` (เวลาจาก work order ถึงได้ session แรก บน runner ที่เริ่มเพื่อ session นั้น)

### 🆕 ใหม่ใน v2.1.331

- **ส่วน API connectivity ใน `claude doctor`** — บอกว่าเชื่อมต่อ API ได้หรือไม่ พร้อม HTTP status หรือ error หรือบอกเหตุผลที่ไม่ได้ทดสอบ

### 🆕 ใหม่ใน v2.1.333

- **`--allowedTools` / `--tools` รับรายการเป็นค่าเดียว** — รายการบางแบบที่ส่งเป็นหลายค่าจะหยุดการเปิดใช้งานแล้ว · ให้เขียนรายการในค่าเดียว เช่น `--allowedTools "Read,Edit,Write"`
- **SDK session ปิดงาน background เมื่อ host หายไป** — background command, monitor และ wakeup จะจบเมื่อ host หายไปแล้วและไม่มี subagent รันอยู่ · ตั้ง `CLAUDE_CODE_PRINT_BG_WAIT_CEILING_MS=0` เพื่อไม่ใช้พฤติกรรมนี้ และ output แบบ stream-json จะมีบรรทัด `keep_alive` เพิ่ม ดู [[23-environment-variables]]

### 🆕 ใหม่ใน v2.1.334

- **`claude --desktop` และ `/desktop` บน Windows Arm** — ใช้ได้แล้วบนเครื่อง Arm ที่รัน Windows
- **dynamic boundary ของ `--system-prompt` บน provider อื่นเพิ่มขึ้น** — บน Bedrock, Agent Platform, Foundry, gateway หรือเมื่อปิด experimental beta ข้อความเหนือบรรทัด `__SYSTEM_PROMPT_DYNAMIC_BOUNDARY__` จะได้ cache breakpoint ของตัวเอง
- **`claude gateway --config <file> --check config`** — ตรวจไฟล์ config ของ gateway โดยไม่ต้องสตาร์ต · และตอนสตาร์ตจะรายงาน managed policy ที่ผิดก่อนเชื่อมต่อ Postgres

### 🆕 ใหม่ใน v2.1.335

- **`claude --desktop` และ `/desktop` บน Linux** — ใช้ได้แล้วบน Linux desktop
- **`claude mcp add --web`** — เพิ่ม remote MCP server เป็น claude.ai connector ได้จาก terminal (เฉพาะ plan แบบเสียเงิน) ดู [[09-mcp-servers]]

### 🆕 ใหม่ใน v2.1.336

- **ตอบ No ที่ trust prompt ของ `--add-dir` ตอนเริ่ม** — ส่วนใหญ่จะเริ่ม session โดยไม่มีโฟลเดอร์นั้นแทนการออกจากโปรแกรม · กด Esc ยังออกเหมือนเดิม

### 🆕 ใหม่ใน v2.1.339

- **prompt เมื่อสลับบัญชี** — ก่อนบทสนทนาจะทำต่อบนบัญชีหรือองค์กรที่ต่างจากตอนเริ่ม terminal จะถามว่าจะออก เปลี่ยน login หรือทำต่อในสำเนา · dialog "This session belongs to another account" มีตัวเลือก "don't ask again" และ `CLAUDE_CODE_DISABLE_ACCOUNT_DIALOG=1` ใช้ปิด dialog นี้

### 🆕 ใหม่ใน v2.1.341

- **`--allow-account-switch`** — `claude -p` จะหยุดก่อนทำ session ของบัญชีหรือ API key อื่นต่อ (ทยอยเปิดใช้) · ใส่ `--allow-account-switch` หรือ `CLAUDE_CODE_DISABLE_ACCOUNT_DIALOG=1` เพื่อให้ทำต่อได้
- **`--callback-port` สำหรับ MCP sign-in** — MCP sign-in เลือก local port ด้วยวิธีใหม่ · ถ้า provider รับ port เดียว ให้กำหนดด้วย `--callback-port`

### 🆕 ใหม่ใน v2.1.345

- **`claude login` / `claude logout` ชี้ไปที่ `claude auth login` / `claude auth logout`** — แทนที่จะเปิด session

### 🆕 ใหม่ใน v2.1.346

- **`claude -p` จบด้วย exit status 1 เมื่อ skill หรือ custom command สร้าง prompt ไม่ได้** — เช่นเมื่อ shell command ของมันล้มเหลว · เดิม output แบบ text/JSON จบด้วย 0

### 🆕 ใหม่ใน v2.1.347

- **`claude --desktop` สำหรับบัญชี API key และ Console** — `/desktop` และ `claude --desktop` ใช้ได้แล้วสำหรับคนที่ sign in ด้วย API key หรือบัญชี Console · `/desktop` จะถามก่อน copy session ไป Claude Desktop
- **`claude auth status` แสดงวันที่ sign-in ของ Enterprise Admin Console หมดอายุ** — ในช่วง 7 วันสุดท้ายก่อนหมดอายุ จะมีคำเตือนตอน startup และบน stderr ใน `claude -p` ด้วย
- **`claude auth logout` ขอให้ MCP server เพิกถอน login ที่เพิ่งใช้** — เท่าที่ทำได้ (บาง server จะ sign out คุณจากเครื่องอื่นด้วย) · มีคำเตือนบอกชื่อ login ของ MCP server ที่เพิกถอนไม่ได้ · `/logout` ทำแบบเดียวกัน
- **`--rewind-files` จบด้วย exit status 1 เมื่อไม่มีอะไรถูกกู้คืน** — เมื่อไฟล์ไม่มี backup ที่ใช้ได้จนไม่มีอะไรถูกกู้คืนเลย
- **prompt ก่อนบทสนทนาจะทำต่อบนบัญชีหรือองค์กรอื่นใน VS Code และ background session** — คนละบัญชี/องค์กรกับตอนเริ่ม (ทยอยเปิดใช้)

### 🆕 ใหม่ใน v2.1.348

- **`claude -p` กู้คืน `~/.claude.json` ที่เสียหายได้** — ตั้ง `CLAUDE_CODE_RESTORE_CONFIG_FROM_BACKUP` แล้วจะกู้ไฟล์จาก backup ล่าสุดที่ยังใช้ได้ แทนที่จะจบการทำงาน
- **`claude -p` เตือนบน stderr เมื่อทำงานต่อทั้งที่ managed hook ล้มเหลว** — คือ hook รันไม่ได้, timeout หรือคืน JSON ที่ไม่ถูกต้อง (บน Windows เฉพาะเมื่อใช้ text output ใน terminal)
- **`claude -p` และ VS Code หยุดก่อนที่บทสนทนาของ Claude plan จะทำต่อด้วย Console API key** — ถ้าจะไปต่อ ใช้ `--fork-session` หรือ `--allow-account-switch` กับ `claude -p` หรือใช้ `/fork` ใน VS Code

### 🆕 ใหม่ใน v2.1.349

- **คำสั่ง background ที่ครบขีดจำกัดสองชั่วโมง** — ใน session แบบ cloud, `claude -p` และ Agent SDK ตอนนี้ Claude รองานที่รันนานต่อได้ หรือสั่งให้งานทำต่อได้
- **Self-hosted runner: agent ใน repository ที่ชื่อซ้ำกับ agent ที่มากับระบบจะถูกเมินเมื่อไม่มี workspace trust (breaking)** — เช่น `Explore` รวมถึงขีดจำกัด tool และ turn ของมัน · ให้เปลี่ยนชื่อ agent
- **Self-hosted runner: `--release-idle-session-min` ปล่อย session ที่ค้างรอ permission prompt ของ subagent ที่ซ้อนอยู่ด้วย** — ให้บันทึกงานที่ยังไม่ commit ใน hook `post-session`

### 🆕 ใหม่ใน v2.1.352

- **คำถาม folder trust ของ `claude remote-control` และ `claude ultrareview`** — เปลี่ยนเป็นเมนูที่เริ่มต้นที่ No
- **Self-hosted runner (breaking)** — ข้อความ log เปลี่ยน: `may be severed` และ `NOT reaching the child` หายไปแล้ว ให้ดูบรรทัด `WARNING` ที่มี `NOT delivered` หรือ `never acked` แทน · `EnterWorktree` (เมื่อมี workspace trust) ปฏิเสธ submodule หรือ repository ที่ session ไม่ได้เริ่มด้วย ให้ใช้ `cd` หรือเพิ่ม `--add-dir <path>` ใน wrapper · มี log warning ใหม่สำหรับ `managed-mcp.json` ที่พัง, managed settings ที่ไม่ถูกต้อง, `mcpServers` ใน `settings.json` (ถูกเมินที่นั่น) และ MCP server ของ host ที่ล้มหรือต้อง sign-in

### 🆕 ใหม่ใน v2.1.353

- **`earlier_results` ใน `claude -p --output-format json`** — คำตอบของ turn ก่อนหน้า เมื่องานเบื้องหลังเริ่ม turn ใหม่
- **`claude doctor` ตรวจเพิ่ม** — มีส่วน Claude in Chrome ที่บอกเมื่อนโยบายองค์กรปิดใช้งานพร้อมชื่อ policy key; บน macOS และ Linux เตือนเมื่อ settings ของคุณมี path sandbox แบบ Windows และเมื่อ managed `sandbox.enabled: false` ปิดค่า sandbox ของคุณเอง
- **`claude plugin disable --all` ไม่แตะ built-in plugin ที่เปิดเป็นค่าเริ่มต้น** — ถ้ารอบก่อนปิดไปแล้ว ให้รัน `claude plugin enable cc-plugin-<name>@builtin`
- **native install กับ release channel ที่ถอยเวอร์ชัน** — ตั้งแต่ 6 มกราคม 2027 native install จะคงเวอร์ชันเดิมไว้เมื่อ release channel ถอยกลับไปเวอร์ชันก่อน 2.1.353; `claude install <version>` ยังติดตั้งเวอร์ชันนั้นได้
- **Self-hosted runner** — `claude self-hosted-agent-proxy` รองรับ Claude Tag configuration บน self-hosted environment (public beta, Linux); `--hide-token-from-sandbox` (ไม่มีบน Windows) ให้คำสั่งใน Bash sandbox ได้ token ตัวแทนแทน session token จริง; (breaking) การอ่าน git โดยไม่มี workspace trust จะล้มเหลวเมื่อเจอ split index (แก้ด้วย `git update-index --no-split-index`) และไม่ค้นใน submodule

---

## 🎯 ตัวอย่างจริง (พร้อม Output)

### ตัวอย่าง 1: ถามเร็ว ๆ ไม่เปิด session

```bash
$ claude -p "JavaScript กับ TypeScript ต่างกันยังไง สั้นๆ"
```

**Output:**
```
TypeScript = JavaScript + Type System
- JavaScript: dynamic typing, ตรวจ type ตอน runtime
- TypeScript: static typing, ตรวจ type ตอน compile
- TypeScript ต้อง compile เป็น JavaScript ก่อนรัน
- TypeScript จับ bug ได้เร็วกว่า แต่เขียนเยิ่นกว่า
```

---

### ตัวอย่าง 2: วิเคราะห์ git log

```bash
$ git log --oneline -10 | claude -p "สรุปว่ารอบนี้พัฒนาอะไรบ้าง"
```

**Output:**
```
สัปดาห์ที่ผ่านมาทีมโฟกัสที่:
1. แก้ bug login (3 commits) — fix session timeout, OAuth refresh
2. เพิ่ม payment integration (5 commits) — Stripe + PromptPay
3. Refactor user service (2 commits) — แยก repository pattern
```

---

### ตัวอย่าง 3: ใช้ Plan Mode ก่อนลงมือ

```bash
$ claude --permission-mode plan "ช่วย refactor ระบบ auth ให้รองรับ OAuth"
```

**Output (สรุป):**
```
[Plan Mode] ผมวางแผนไว้แบบนี้:

Step 1: แยก auth logic ออกจาก user.service.ts → auth.service.ts
Step 2: สร้าง OAuth provider interface
Step 3: implement Google + GitHub providers
Step 4: เพิ่ม middleware สำหรับ token validation
Step 5: เขียน test ครอบคลุม OAuth flow

จะลงมือเลยไหม? [Approve / Modify / Cancel]
```

---

### ตัวอย่าง 4: รัน CI/CD

```bash
# .github/workflows/ai-review.yml
- run: |
    git diff origin/main | \
    claude --bare -p "Review this diff. Output JSON: {issues: [], suggestions: []}" \
           --output-format json \
           --max-budget-usd 1 \
           --allowedTools "Read,Grep,Glob" \
           --dangerously-skip-permissions \
    > review.json
```

**Output (`review.json`):**
```json
{
  "issues": [
    {"file": "src/auth.ts:42", "severity": "high", "msg": "Missing input validation"}
  ],
  "suggestions": [
    {"file": "src/utils.ts", "msg": "Consider extracting helper function"}
  ]
}
```

---

### ตัวอย่าง 5: Batch รันหลายงาน

```bash
# วิเคราะห์ทุกไฟล์ใน src/ ทีละไฟล์
for f in src/*.ts; do
  echo "=== $f ==="
  cat "$f" | claude -p "หา code smell" --model sonnet --max-budget-usd 0.10
done
```

---

### ตัวอย่าง 6: ทำงานคู่ขนานด้วย Worktree

```bash
# Terminal 1: Claude แก้ feature ใหญ่
claude -w refactor-auth "refactor auth ทั้งหมดเป็น OAuth"

# Terminal 2: ตัวเองแก้ bug ด่วน
git checkout main
git pull
# แก้ bug, commit, push

# Terminal 3: เช็คงานของ Claude
cd ../my-project-refactor-auth
git log
```

---

### ตัวอย่าง 7: ผูก subagent + plan mode

```bash
$ claude --agent security-auditor \
         --permission-mode plan \
         --append-system-prompt "Focus on OWASP Top 10" \
         -p "audit this codebase"
```

**Output:**
```
[Security Auditor — Plan Mode]

ผมจะตรวจ:
✓ Injection vulnerabilities (SQL, NoSQL, Command)
✓ Broken authentication
✓ Sensitive data exposure
✓ XXE
✓ Broken access control
... [OWASP Top 10 ทั้งหมด]

คาดว่าจะใช้ ~50 turns และ ~$2 ดำเนินการต่อไหม?
```

---

## 🔧 Combo Patterns ใช้บ่อยในชีวิตจริง

### Pattern 1: CI/CD Code Review (ปลอดภัย + ราคาถูก)

```bash
claude --bare \
       -p "$REVIEW_PROMPT" \
       --output-format json \
       --max-budget-usd 1 \
       --max-turns 20 \
       --allowedTools "Read,Grep,Glob" \
       --dangerously-skip-permissions \
       --model sonnet
```

**ทำไม:** `--bare` กัน plugin เพี้ยน, `--max-budget-usd` กันเงินไหล, `--allowedTools` จำกัด tool ให้แค่อ่าน, `sonnet` ราคาถูก, `--dangerously-skip-permissions` ใช้ได้เพราะอยู่ใน VM ใช้แล้วทิ้ง

---

### Pattern 2: Long-running Refactor (งานใหญ่ ปลอดภัย)

```bash
claude --model opus \
       --effort high \
       --permission-mode plan \
       --max-budget-usd 20 \
       --fallback-model sonnet \
       "refactor entire payment module"
```

**ทำไม:** Opus + effort high = ฉลาดสุด, plan mode = เห็นแผนก่อน, fallback = ไม่ขาดตอน, max-budget = กันเงินบาน

---

### Pattern 3: Quick Q&A (เร็ว + ถูก)

```bash
alias ask='claude -p --model haiku --max-budget-usd 0.05'

ask "ความแตกต่างของ let, const, var"
ask "อธิบาย closure ใน 1 ประโยค"
```

**ทำไม:** Haiku = เร็ว+ถูก, max-budget นิดเดียว = ไม่เปลือง, alias = เรียกง่าย

---

### Pattern 4: Multi-project Analysis

```bash
cd ~/main-app
claude --add-dir ~/api-server \
       --add-dir ~/shared-types \
       "หา type mismatch ระหว่าง 3 projects นี้"
```

**ทำไม:** Claude เห็นทั้ง 3 repo พร้อมกัน → cross-reference type ได้

---

### Pattern 5: Structured Output for Pipeline

```bash
cat error.log | \
  claude -p "categorize errors" \
         --json-schema '{"type":"array","items":{"type":"object","properties":{"category":{"type":"string"},"count":{"type":"number"}}}}' \
         --output-format json | \
  jq 'sort_by(.count) | reverse | .[0:5]' | \
  curl -X POST https://slack.webhook -d @-
```

**ทำไม:** json-schema = output predictable, pipe กับ jq + curl = ส่งผลเข้า Slack

---

### Pattern 6: Safe Sandbox Exploration

```bash
claude --bare \
       --disallowedTools "Bash(rm *),Bash(git push *),Bash(npm publish *)" \
       --max-turns 30 \
       --append-system-prompt "Read-only exploration. Don't modify anything."
```

**ทำไม:** `--bare` = clean state, `--disallowedTools` = กันคำสั่ง destructive, prompt = ตอกย้ำ behavior

---

### Pattern 7: Headless Cron Job

```bash
# crontab: 0 */6 * * *
0 */6 * * * cd /var/myapp && \
  claude --bare -p "check logs and alert if errors > 100" \
                --max-budget-usd 0.50 \
                --output-format json \
                --allowedTools "Read,Bash(grep *)" \
                --dangerously-skip-permissions \
  | mail -s "Claude Health Report" admin@example.com
```

**ทำไม:** ทุก 6 ชม. Claude เช็ค log + ส่งเมล — ครบจบในคำสั่งเดียว

---

## ⚠️ Common Pitfalls (กับดักที่คนเริ่มใช้ติดบ่อย)

### Pitfall 1: สับสน `-p` กับ `--bare`

| | `-p` | `--bare` |
|---|------|----------|
| **ทำอะไร** | ตอบครั้งเดียวจบ ไม่เปิด session | ปิด customization (Hooks/Skills/MCP/Memory) |
| **เปิด session ต่อได้ไหม** | ❌ ไม่ได้ | ✅ ได้ (ถ้าไม่ใส่ `-p`) |
| **โหลด CLAUDE.md ไหม** | ✅ โหลด | ❌ ไม่โหลด |

**ใช้คู่กันได้:** `claude --bare -p "..."` = ตอบครั้งเดียว + ไม่โหลด customization (CI/CD ชอบมาก)

---

### Pitfall 2: ใช้ `--dangerously-skip-permissions` ในเครื่องตัวเอง 💀

❌ **ห้ามทำ:**
```bash
# บนเครื่อง MacBook ส่วนตัว
claude --dangerously-skip-permissions "fix the build"
# Claude อาจรัน rm -rf, curl | bash, อะไรก็ได้!
```

✅ **ทำได้:**
- ใน Docker container ที่ throw away ได้
- ใน GitHub Actions VM
- ใน VM ที่ snapshot ก่อนรัน

> 💡 **Rule of thumb:** ถ้าเครื่องเสียแล้วเสียดาย → **ห้ามใช้**

---

### Pitfall 3: ลืมใส่ quote รอบ prompt มี space

❌ **ผิด:**
```bash
claude -p ช่วย refactor ฟังก์ชัน calculateTotal
# Shell แตก argument → Claude เห็นแค่ "ช่วย"
```

✅ **ถูก:**
```bash
claude -p "ช่วย refactor ฟังก์ชัน calculateTotal"
```

---

### Pitfall 4: Pipe binary file เข้า Claude

❌ **ทำไม่ได้:**
```bash
cat image.png | claude -p "analyze this"
# Binary → Claude อ่านไม่ออก crash หรือผิด
```

✅ **ใช้ Read tool ใน session แทน:**
```bash
claude
> อ่านไฟล์ image.png ให้หน่อย   # Claude จะใช้ Read tool ที่รองรับ binary
```

---

### Pitfall 5: คาดหวัง `-c` ทำงานข้าม folder

❌ **ผิด:**
```bash
cd ~/project-a && claude   # คุยอะไรไป
cd ~/project-b && claude -c   # ❌ ไม่เจอ session ของ project-a!
```

✅ **ถูก:** `-c` ผูกกับ working directory เสมอ ต้อง `cd` กลับมา folder เดิม

---

### Pitfall 6: ใช้ `--model opus --effort max` กับงานง่าย

❌ **เปลือง:**
```bash
claude --model opus --effort max -p "What is 2+2?"
# จ่ายแพงสุดเพื่อตอบคำถามที่ Haiku ก็ตอบได้
```

✅ **เลือก model ตามความยาก:**
- คำถามทั่วไป → `haiku`
- coding ปกติ → `sonnet`
- task ซับซ้อน + เลือก approach → `opus`

---

### Pitfall 7: คิดว่า `--max-budget-usd` รวม cache hit

⚠️ **ระวัง:** budget นับ token ทุกตัวที่ส่ง (รวมที่อยู่ใน cache) — ไม่ใช่แค่ "cost จริง"

ถ้าใช้ caching เยอะ จริงอาจถูกกว่า budget ที่ตั้ง — ดีสำหรับเรา แต่อย่าตั้ง budget ต่ำเกินจน hard fail บ่อย

---

### Pitfall 8: `--allowedTools` กับ Bash ต้องระบุ pattern

❌ **กว้างไป (อันตราย):**
```bash
claude --allowedTools "Bash"
# Bash อะไรก็ผ่าน รวมถึง rm -rf!
```

✅ **เฉพาะเจาะจง:**
```bash
claude --allowedTools "Bash(git *),Bash(npm test),Bash(npm run *)"
# เฉพาะ git, npm test, npm run xxx เท่านั้น
```

---

### Pitfall 9: ใช้ `claude update` ใน CI/CD

❌ **อย่าทำ:**
```yaml
# CI workflow
- run: claude update   # ❌ จะติดตั้งเวอร์ชันใหม่ทุกรอบ → reproducibility พัง
```

✅ **Pin version ใน setup:**
```yaml
- run: npm install -g @anthropic-ai/claude-code@2.1.354
```

---

### Pitfall 10: คาดหวัง `--bare` ปิด **เครือข่าย** ด้วย

❌ **เข้าใจผิด:** `--bare` = ตัด internet
✅ **จริง:** `--bare` ตัด **customization local** (Hooks/Skills/MCP/Memory) เท่านั้น — ยังต่อ Anthropic API ผ่าน internet ปกติ

---

## 📌 Cheat Sheet สำหรับมือใหม่

**3 คำสั่งที่ใช้ 80% ของเวลา:**
```bash
claude                       # เริ่มทำงาน
claude -c                    # ทำต่อจากเมื่อกี้
claude -p "..."              # ถามเร็ว ๆ
```

**3 Flag ที่ควรรู้ก่อนเปิดใจให้ Claude:**
```bash
--permission-mode plan       # ขอเห็นแผนก่อน
--max-budget-usd 5           # กันเงินไหล
--model sonnet               # ประหยัด
```

**3 Flag สำหรับ CI/CD:**
```bash
--bare                       # ปิด customization
--output-format json         # script อ่านง่าย
--allowedTools "..."         # จำกัด tool
```

---

---

## Navigation

- ⬅️ Previous: [[01-installation]]
- ➡️ Next: [[03-slash-commands]]
- 🏠 Index: [[README]]
- 🌐 Other language: [[../en/02-cli-commands]]
