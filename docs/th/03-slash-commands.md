---
title: "Slash Commands (คำสั่งลัด)"
section: 3
lang: th
tags:
  - claude-code
  - slash-commands
  - commands
aliases:
  - "Slash Commands"
related:
  - "[[02-cli-commands]]"
  - "[[11-skills]]"
  - "[[04-keyboard-shortcuts]]"
---

# Slash Commands (คำสั่งลัด)

### ประโยชน์และ Use Cases

> **ทำไมต้องใช้ Slash Commands?**
>
> Slash Commands คือ **ทางลัดสำหรับงานที่ทำบ่อย** เพียงพิมพ์ `/` ตามด้วยชื่อคำสั่ง Claude จะทำงานตามขั้นตอนที่กำหนดไว้โดยอัตโนมัติ ลดเวลาพิมพ์คำสั่งยาว ๆ และลดโอกาสผิดพลาด

**Use Cases:**

| สถานการณ์ | Slash Command | คำอธิบาย |
|----------|--------------|----------|
| **เขียนโค้ดเสร็จ อยากคอมมิท** | `/commit` | Claude วิเคราะห์ Diff, เขียน Commit Message ที่สื่อความหมาย, Stage ไฟล์ที่ถูกต้อง แล้ว Commit ให้ — ไม่ต้องคิด Message เอง |
| **อยากส่ง PR ให้ทีมรีวิว** | `/pr` | Claude สรุปการเปลี่ยนแปลงทั้งหมด, เขียน Title/Description, Push แล้วสร้าง PR ให้ — ได้ PR ที่อธิบายงานชัดเจน |
| **ต้องการให้ AI รีวิวโค้ดก่อน** | `/review` | Claude อ่านโค้ดที่เปลี่ยนแปลง ตรวจหา Bug, Security Issue, Code Smell แล้วให้คำแนะนำ |
| **โค้ดซับซ้อน ต้องวางแผนก่อน** | `/plan` | Claude วิเคราะห์โจทย์ เสนอแผนทีละขั้นตอนก่อนลงมือทำ ลดความเสี่ยงแก้ผิดทาง |
| **ปัญหายากมาก ต้องคิดลึก** | `/think` | Claude ใช้ Extended Thinking คิดวิเคราะห์อย่างละเอียดก่อนตอบ เหมาะกับ Bug ที่ซับซ้อน |
| **บทสนทนายาวมาก Context ใกล้เต็ม** | `/compact` | สรุปบทสนทนาให้สั้นลง เปิดพื้นที่ให้ทำงานต่อได้ |
| **อยากถามนอกเรื่องเร็ว ๆ** | `/btw ชื่อ Config File คืออะไร?` | ถามคำถามเล็ก ๆ โดยไม่ให้ Claude ใช้เครื่องมือ ไม่เปลือง Context |
| **ต้องการตรวจสอบระบบซ้ำ ๆ** | `/loop 5m "ตรวจ Error Log"` | Claude ทำงานซ้ำทุก 5 นาที เหมาะกับงาน Monitor |
| **แก้ไฟล์เยอะมาก อยากทำพร้อมกัน** | `/batch` | Claude แบ่งงานเป็นชิ้น ๆ รันแบบ Parallel เร็วกว่าทำทีละไฟล์มาก |
| **เข้าโปรเจกต์ใหม่ ไม่มี CLAUDE.md** | `/init` | Claude วิเคราะห์โปรเจกต์แล้วสร้าง CLAUDE.md ที่มีคำสั่ง Build, Naming Convention, Architecture |

กด `/` ในเซสชันเพื่อดูคำสั่งทั้งหมด

### การจัดการเซสชัน

| คำสั่ง | อธิบาย |
|-------|--------|
| `/help` | แสดงวิธีใช้งาน |
| `/clear` | เริ่มเซสชันใหม่ (ล้าง Context) |
| `/compact` | สรุปบทสนทนาเพื่อประหยัด Context |
| `/memory` | ดูและแก้ไข CLAUDE.md และ Auto Memory |
| `/config` | เปิดหน้าตั้งค่า |
| `/doctor` | วินิจฉัยปัญหาเบื้องต้น |
| `/keybindings` | ตั้งค่าคีย์ลัด |
| `/rename` | เปลี่ยนชื่อเซสชัน |
| `/resume` | เลือกเซสชันเก่ามาต่อ |

### โค้ดและ Git

| คำสั่ง | อธิบาย |
|-------|--------|
| `/commit` | Stage และ Commit การเปลี่ยนแปลง |
| `/pr` | สร้าง Pull Request |
| `/review` | รีวิวโค้ด |
| `/code-review` | review diff หา bug/คุณภาพ ตาม effort level; `--fix` แก้ให้เลย, `--comment` โพสต์คอมเมนต์ inline ใน PR (เปลี่ยนชื่อจาก `/simplify` เดิม) |
| `/simplify` | กลับมาใหม่เป็น review เน้น **cleanup อย่างเดียว** (reuse/simplify/efficiency) แล้วแก้ให้ |
| `/init` | สร้าง CLAUDE.md จากการวิเคราะห์โปรเจกต์ |

### เวิร์คโฟลว์และการควบคุม

| คำสั่ง | อธิบาย |
|-------|--------|
| `/plan` | เข้าสู่โหมดวางแผน |
| `/think` | เปิด Extended Thinking (คิดลึกขึ้น) |
| `/debug` | เปิด Debug Logging |
| `/btw` | ถามคำถามข้างเคียงโดยไม่กระทบ Context |
| `/loop 5m "คำสั่ง"` | ทำซ้ำคำสั่งทุก ๆ เวลาที่กำหนด |
| `/batch` | ทำงานขนาดใหญ่แบบ Parallel |
| `/schedule` | สร้างงานตั้งเวลา |
| `/goal` | ตั้งเงื่อนไข "งานเสร็จเมื่อไหร่" ให้ Claude ทำต่อข้ามหลาย turn |
| `/reload-skills` | re-scan โฟลเดอร์ skills โดยไม่ต้องรีสตาร์ท |

### ส่วนขยายและการตั้งค่า

| คำสั่ง | อธิบาย |
|-------|--------|
| `/agents` | ~~ดูและตั้งค่า Subagents~~ **ถูกถอดใน v2.1.198** — สั่ง Claude สร้าง/จัดการ subagent เป็นภาษาคน หรือแก้ `.claude/agents/` ตรง ๆ |
| `/mcp` | ตั้งค่า MCP Servers |
| `/permissions` | ดูและจัดการสิทธิ์เครื่องมือ |
| `/plugins` | เรียกดูและจัดการ Plugins |
| `/claude-api` | ช่วยสร้างแอปด้วย Claude API |
| `/scroll-speed` | ปรับความเร็ว scroll พร้อม preview สด |
| `/chrome` | เลือก browser สำหรับ "Claude in Chrome" |
| `/usage-credits` | ดูเครดิตการใช้งาน (เปลี่ยนชื่อจาก `/extra-usage`; ชื่อเดิมยังใช้ได้). `/usage` แสดง breakdown รายหมวด (skills, subagents, plugins, MCP) |

> หมายเหตุ: ป้าย slider `/effort` ตอนนี้เป็น **"Faster" / "Smarter"** (เดิมคือ Speed/Intelligence)

### 🆕 ใหม่ใน v2.1.191

| คำสั่ง | คำอธิบาย |
|--------|----------|
| `/rewind` | กู้ conversation กลับไปยังจุด **ก่อนรัน `/clear`** |
| `/cd <dir>` | ย้าย working directory ของ session โดยไม่ทำลาย prompt cache |
| `/config key=value` | ตั้งค่าใด ๆ จาก prompt (เช่น `/config thinking=false`); `/config --help` ดูคีย์ย่อทั้งหมด ใช้ได้ทั้ง interactive, `-p`, Remote Control |
| `/plugin list` | list plugin ที่ติดตั้ง (filter `--enabled` / `--disabled`) |

หมายเหตุ: `!<cmd>` ตอนนี้ทำให้ Claude **ตอบ output ของคำสั่งให้อัตโนมัติ**; ตั้ง `respondToBashCommands: false` ใน `settings.json` เพื่อคงพฤติกรรมเดิม (เก็บเป็น context เฉย ๆ)

- **Bash mode (`!`)** มี autocomplete ของ path ไฟล์แบบ live แล้ว *(v2.1.193)*

### 🆕 ใหม่ใน v2.1.198

| คำสั่ง | คำอธิบาย |
|--------|----------|
| `/dataviz` | แนวทางออกแบบ chart/dashboard พร้อมตัวเช็ก color palette ที่รันได้จริง |

### 🆕 ใหม่ใน v2.1.201
- **เรียก skill ซ้อนกันได้** — `/skill-a /skill-b ทำ XYZ` โหลด skill ที่นำหน้า *ทุกตัว* (สูงสุด 5) ไม่ใช่แค่ตัวแรก *(v2.1.199)*

### 🆕 ใหม่ใน v2.1.205
- **`/doctor` กลายเป็น checkup เต็มรูปแบบ** — วินิจฉัย *และซ่อม* ปัญหา setup ให้เลย; มี alias `/checkup`
- `/review <pr>` กลับเป็น review เร็วรอบเดียว — งานละเอียดใช้ `/code-review <level> <pr#>` เลือก effort ได้ *(v2.1.202)*

### 🆕 ใหม่ใน v2.1.207
- `/cd` มี suggestion ของ path ให้เลือกขณะพิมพ์แล้ว แบบเดียวกับ `/add-dir` *(v2.1.206)*
- `/doctor` เพิ่มเช็กที่เสนอ "ตัดทอน" ไฟล์ `CLAUDE.md` ใน repo โดยตัดส่วนที่ Claude อ่านได้จากโค้ดเองอยู่แล้ว *(v2.1.206)*

### 🆕 ใหม่ใน v2.1.211
- `/usage-credits` จะถามยืนยันก่อนส่งคำขอไปยัง admin ขององค์กร

### 🆕 ใหม่ใน v2.1.212
- `/fork` เปลี่ยนพฤติกรรม — คัดลอก conversation ไปเป็น **background session ใหม่** (มีแถวของตัวเองใน `claude agents`) โดยเราทำงานใน session เดิมต่อได้; แบบเดิมที่เปิด subagent ใน session ย้ายไปเป็นคำสั่งใหม่ **`/subtask`**
- พิมพ์ `/resume` ใน agent view จะเปิด picker ให้เลือก session เก่า (รวมที่ถูกลบออกจาก list แล้ว) แล้ว resume ตัวที่เลือกเป็น background session
- `/btw` เปล่า ๆ เปิด panel คำถามข้างเคียงของ exchange ล่าสุดขึ้นมาอีกครั้ง ไว้ไล่ดูคำตอบก่อนหน้าได้

### 🆕 ใหม่ใน v2.1.215
- **`/verify` กับ `/code-review` ต้องสั่งเองแล้ว** — Claude จะไม่รัน skill สองตัวนี้เองอีกต่อไป อยากใช้เมื่อไหร่ให้พิมพ์ `/verify` หรือ `/code-review` เอง

### 🆕 ใหม่ใน v2.1.218
- **`/code-review` รันเป็น background subagent แล้ว** — งานรีวิวไม่กินพื้นที่ conversation ของเราอีกต่อไป และ slash command ที่ stack ต่อกันยังคงเป็นเป้าหมายของการรีวิวเหมือนเดิม
- **`/deep-research` ต้องสั่งเองแล้ว** — เริ่มทำงานเฉพาะตอนเราเรียกใช้เอง Claude จะไม่เปิดเองอีกต่อไป

### 🆕 ใหม่ใน v2.1.221
- **`/status` บอกชนิดของ session แล้ว** — `interactive` หรือถ้าเป็น background job ก็บอกว่า `attached` หรือ `unattended`
- **`/fork` สร้าง worktree ของตัวเอง** — session ที่ fork ออกมาทำงานใน worktree ใหม่ ไม่ใช้ checkout เดิมของ session ต้นทางอีกต่อไป
- **`/plugin install` ลองใหม่เมื่อ catalog เก่า** — จะรีเฟรช catalog ของ marketplace แล้วลองอีกครั้งก่อนแจ้งว่าหา plugin ไม่เจอ; plugin ที่ติดตั้งผ่าน `/plugin` ยังเริ่มทำงานทันทีถ้าปลอดภัย ไม่ต้องสั่ง `/reload-plugins` ทุกครั้งแล้ว

### 🆕 ใหม่ใน v2.1.222
- **diff อ่านจาก git blob ดิบแล้ว** — หน้า `/diff`, diff ของ workspace ใน Remote Control และ diff ของการแก้ไฟล์ใน Claude Code บนเว็บ ใช้เนื้อหา git blob ดิบ ๆ โดยไม่สนใจ diff driver และ `textconv` ที่ตั้งไว้ใน workspace
- **ถอด ultraplan ออกแล้ว** — ฟีเจอร์ ultraplan (`/ultraplan` และ "Refine with Ultraplan" ใน plan mode) ถูกถอดออกจาก Claude Code

### 🆕 ใหม่ใน v2.1.223
- **`/review` กลายเป็น alias ของ `/code-review`** — เหลือคำสั่งเดียวที่รีวิว diff ปัจจุบันหรือรีวิว PR (`/code-review <level> <pr#>`); อยากได้รีวิวลึกบน cloud ใช้ `/code-review ultra`
- **`/code-review` จำ effort level ล่าสุด** — เรียกเปล่า ๆ จะใช้ level ที่พิมพ์ไว้ครั้งก่อน ถ้าจะเปลี่ยนก็พิมพ์ level ไปด้วย เช่น `/code-review high`

### 🆕 ใหม่ใน v2.1.229
- **`/commit-push-pr` ไม่ auto-approve คำสั่งที่มี flag อันตรายแล้ว** — คำสั่ง git/gh ที่ติด flag อย่าง `--force`, `--amend` หรือ `--no-verify` จะขึ้น permission prompt ตามปกติ แทนที่จะถูกอนุมัติให้อัตโนมัติ
- **`/login` เตือนเรื่อง token override ซ้ำ** — หลัง login สำเร็จ ระบบจะเตือนอีกครั้งว่า `CLAUDE_CODE_OAUTH_TOKEN` จะ override credential ที่เพิ่งสร้างไป

### 🆕 ใหม่ใน v2.1.232
- **Fable 5 กลับมาเป็นตัวเลือกใน `/advisor`** — องค์กรที่มีสิทธิ์ใช้ Fable เลือก Fable 5 เป็น advisor ได้อีกครั้ง โดยตั้งค่ายินยอมเรื่อง usage credit ผ่าน `/model fable`
- **`/feedback` และ `/bug` เปิดทันที** — เรียกระหว่างที่ Claude กำลังตอบอยู่ก็เปิดให้เลย ไม่ต้องรอ turn จบก่อนแล้ว
- **`/plugin install plugin@marketplace` refresh marketplace ให้ก่อน** — plugin ที่เพิ่งเผยแพร่ติดตั้งได้เลย ไม่ต้องสั่งอัปเดต marketplace เอง
- **`/config` มีแถวใหม่ 2 แถว** — "Dialog expiry" และ "Messages from your other sessions" (ตั้งรับ / กักไว้ / ปฏิเสธ ข้อความข้าม session ที่ส่งเข้ามา) ดูรายละเอียดที่ [[06-configuration]]

### 🆕 ใหม่ใน v2.1.234
- **`/permissions` เปิดระหว่าง Claude ทำงานได้แล้ว** — กฎที่แก้มีผลกับ turn ที่กำลังรันอยู่เลย ดูที่ [[05-permissions]]
- **dialog อื่น ๆ เปิดกลาง turn ได้เพิ่ม** — `/add-dir <path>` ใช้ระหว่าง Claude ทำงานได้แล้ว และ dialog ของ `/add-dir`, `/autocompact`, `/theme`, `/help`, `/config`, `/advisor` เปิดกลาง turn ได้ในโหมด fullscreen TUI
- **`/goal` เคลียร์ตัวเองเมื่อเจอ error ที่กู้ไม่ได้** — ถ้า turn ตายเพราะสิ่งที่แก้ไม่ได้ (auth ถูกเพิกถอน, credit หมด, context ล้น) goal จะถูกเคลียร์พร้อมแจ้งเตือน แทนที่จะค้างเป็น goal ที่ยัง armed อยู่
- **`/goal` ตามงาน background ที่รอนาน** — ถ้างาน background ทำให้ goal รออยู่เกิน 30 นาที Claude จะเข้าไปเช็กงานนั้นแทนการรอไปเรื่อย ๆ; ตั้ง `CLAUDE_CODE_GOAL_CHECKIN_MINUTES=0` เพื่อปิด ดูที่ [[23-environment-variables]]
- **`/config` เพิ่ม "Continue automatically at usage limit" และถอด "Default teammate model"** — ดูที่ [[06-configuration]]
- **`/tui` ไม่ทำกฎจำกัด tool ตอน launch หายแล้ว** — เดิม restart แล้วกฎ `--allowed-tools` / `--disallowed-tools` หลุด ตอนนี้ถ้า session มีข้อจำกัดที่ restart แล้วพกไปด้วยไม่ได้ มันจะไม่ยอมสลับ พร้อมบอกเหตุผล

### 🆕 ใหม่ใน v2.1.236
- **พิมพ์ชื่อ slash command ผิดจะถูกแจ้ง ไม่ใช่เดาให้** — กด Enter บนคำสั่งที่สะกดผิดหรือคำสั่งที่ session นี้ใช้ไม่ได้ ระบบจะบอกตรง ๆ แทนที่จะรันคำสั่งที่ใกล้เคียงที่สุดแบบ fuzzy match ให้ · ส่วนการพิมพ์แบบย่อ (prefix) และ alias ยังรันได้เหมือนเดิม
- **`/goal` เช็กงานเองระหว่างจอดรอ** — session ที่ idle และมี goal ค้างรองาน background ที่รันยาว จะเข้าไปเช็กงานให้อัตโนมัติเมื่อครบ 30 นาที แล้ว 1 ชั่วโมง แล้ว 2 ชั่วโมง แทนที่จะรอจนกว่าเราจะกลับมา ดูที่ [[23-environment-variables]]
- **`/usage` แสดงยอดใช้ usage credits ของ Team และ Enterprise** — แถวยอดใช้จ่ายโผล่ให้สมาชิกแพลน Team และ Enterprise ด้วยแล้ว และแสดงแถวเพดานที่ 0% ตั้งแต่ยังไม่มีการใช้จ่าย

### 🆕 ใหม่ใน v2.1.239
- **`/claude-api upgrade`** — migrate โปรเจกต์ Python จาก `anthropic` SDK 0.x ไป 1.x ให้ พร้อมอัปเดต Python reference ของ skill เป็น 1.x แล้ว (timeout ใช้ `anthropic.Timeout` ไม่ใช่ `httpx.Timeout`)
- **`/goal` เว้นช่วงการเช็กงานให้ห่างขึ้น** — การเช็กงาน background ที่รันยาวซ้ำ ๆ จะเว้นช่วง 30 นาที แล้ว 1 ชั่วโมง แล้วทุก 2 ชั่วโมง แทนที่จะถามซ้ำทุก 30 นาที
- **`/goal` รอดข้ามหน้า resume** — resume session จากหน้าเลือกของ `claude --resume` แล้ว goal ที่ active อยู่จะกลับมาทำงานต่อด้วย

### 🆕 ใหม่ใน v2.1.243
- **`/usage` มี breakdown ของ Loops** — บอกจำนวนรอบต่อ loop, token รวม, token ต่อรอบ และรอบล่าสุด ทำให้จับ task `/loop` ที่หลุดคุมหรือกินเปลืองผิดปกติได้ง่าย ดูที่ [[31-cost-management]]
- **`/login` เข้าด้วยบัญชี Console ได้โดยไม่ต้องสร้าง API key** — เส้นทาง Anthropic Console เพิ่มตัวเลือก "Sign in with your Console account" (แนะนำ) คู่กับการสร้าง API key องค์กรที่ไม่อนุญาตให้ใช้ API key ก็ sign in ได้แล้ว
- **`/status` บอกมากขึ้น** — เพิ่มบรรทัด `Skipped sources` แสดง managed settings source ที่มีอยู่แต่ไม่ถูกใช้เพราะมี source ลำดับสูงกว่า active อยู่ และเพิ่มบรรทัดบอกว่าเชื่อม GitHub สำหรับ Claude Code on the web แล้วหรือยัง (Pro/Max) พร้อมชี้ไป `/web-setup` ถ้ายังไม่เชื่อม
- **`/model`, `/fast` และ `/effort` มีผลทันทีทุกที่** — บน Bedrock, Vertex, Foundry และตอนที่ปิด telemetry ก็รันทันทีแล้ว แทนที่จะเข้าคิวรอจนจบ turn

### 🆕 ใหม่ใน v2.1.246
- **`/cd` ใช้ของใน directory ใหม่ทันที** — project settings, hooks, `.mcp.json` servers (ผ่าน prompt ขออนุมัติตามปกติ), skills และ agents มีผลทันทีหลังย้าย ไม่ต้องรอ `--resume` แล้ว
- **Claude เริ่ม `/code-review` เองได้ทุกที่** — รวมถึงบน Bedrock, Vertex AI, Foundry, ผ่าน Claude apps gateway และตอนที่ปิด telemetry หรือ traffic ที่ไม่จำเป็น
- **`/goal` จำกัดจำนวน check-in** — session ที่ idle จะเริ่ม check-in งาน background ที่รันยาวได้ไม่เกิน 3 ครั้งต่อ goal ส่งข้อความถัดไปเมื่อไหร่จะปลดล็อกให้อีก 3 ครั้ง

### 🆕 ใหม่ใน v2.1.247
- **Claude ร่างรายงาน feedback ให้ได้** — เวลามีอะไรพังใน session Claude ใช้เครื่องมือใหม่ `SendFeedback` ร่างรายงาน feedback ไว้ให้เราตรวจแล้วส่งเองจาก `/feedback` ได้ ปิดได้ด้วย setting `feedbackDrafts` (ดู [[06-configuration]])
- **`/claude-api cost-optimize`** — วิเคราะห์ค่าใช้จ่าย Claude API ของโปรเจกต์ที่มีอยู่ แล้วไล่ปรับตัวช่วยลด cost (caching, token hygiene, batch, effort, การเลือกโมเดล) ทีละอย่างแบบวัดผลได้ · skill `/claude-api` ยังเพิ่มเนื้อหา Admin API ด้วย (สมาชิกองค์กร, invite, workspace, API key, rate limit report, workload identity federation, CMEK)

### 🆕 ใหม่ใน v2.1.248
- **`/usage-credits`** — สำหรับองค์กร Enterprise ที่จ่ายผ่าน AWS Marketplace, Enterprise แบบ self-serve และ Enterprise trial — สมาชิกใช้ขอเพิ่ม usage limit จาก admin ได้
- **`/loop` โหมด self-paced ใช้ได้ทุกที่แล้ว** — dynamic mode แบบกำหนดจังหวะเองและโหมด autonomous แบบไม่ใส่ prompt ใช้ได้บน Bedrock, Vertex และ Foundry ด้วยแล้ว
- **`/doctor` และ `/status` อธิบายเรื่อง server-managed settings** — มีคำเตือนตอนเปิดโปรแกรมเมื่อ settings โหลดไม่สำเร็จ และมีบรรทัดอธิบายสาเหตุที่โหลดพังหรือทำไมไม่ได้ fetch (Bedrock/Vertex/third-party provider, `ANTHROPIC_BASE_URL` แบบ custom)

### 🆕 ใหม่ใน v2.1.251
- **`/usage` มีแถบ Spend limit** — สำหรับ developer ที่ใช้งานผ่าน Claude apps gateway ที่ตั้ง spend limit ไว้ · status line script ได้ field `rate_limits.spend_limit` เพิ่มมาคู่กัน
- **`/cost` แสดงสถิติ prompt-cache ราย session** — hit ratio, จำนวน miss, token ที่ re-cache และสถานะ warm/cold พร้อม object `prompt_cache` สำหรับ status line script ดู [[31-cost-management]]
- **`/effort` จำค่า default แยกตามโมเดล** — สลับโมเดลไปมาแล้วแต่ละโมเดลเก็บ effort level ของตัวเองไว้
- **`/radio` ใช้ได้ทุกที่แล้ว** — บน Bedrock, Vertex AI, Foundry และ Claude Platform on AWS รวมถึงตอนปิด telemetry

### 🆕 ใหม่ใน v2.1.257
- **`s` ใน `/effort`** — เปลี่ยน effort level เฉพาะ session ปัจจุบัน แบบเดียวกับ `/model`
- **`/btw` เปลี่ยนปุ่มไล่ดูประวัติ** — ไล่ดูคำถามข้างเคียงล่าสุดด้วย `Shift+←`/`Shift+→` (หรือ `[`/`]`) แล้วก้าวกลับมาที่คำตอบสด — `←`/`→` เปล่า ๆ ไม่ใช้ไล่ประวัติแล้ว

### 🆕 ใหม่ใน v2.1.260
- **panel `/diff`** — ในโหมด fullscreen ใช้ `/diff` เปิด/ปิด panel แสดง diff ข้างบทสนทนา เห็น uncommitted changes สด ๆ ระหว่างที่ Claude แก้ไฟล์
- **`/advisor` แบบพิมพ์ข้อความ** — `/advisor`, `/advisor <model>` และ `/advisor off` ใช้เป็นคำสั่งข้อความได้ใน desktop app, Remote Control และ session แบบ headless (`-p`/Agent SDK) ดู [[16-headless-mode]]
- **`/cost` บอกสาเหตุ prompt-cache miss** — `/cost` และ field `prompt_cache` ของ status line บอกสาเหตุที่น่าจะเป็นของ cache miss ให้ด้วย (เช่น tool definition หรือ system prompt เปลี่ยน, idle เกิน TTL) ดู [[31-cost-management]]

### 🆕 ใหม่ใน v2.1.261
- **`/skill-doctor`** — แสดงว่า skill ที่โหลดอยู่ตัวไหนไม่ถูกเรียกใช้ และแต่ละตัวกิน context ไปเท่าไหร่ จะได้ตัด (prune) ได้ถูกตัว ดู [[11-skills]]
- **บรรทัด "Organization policy" ใน `/status` และ `claude doctor`** — บอกสาเหตุที่โหลด policy ขององค์กรไม่สำเร็จ เช่น proxy ไม่ยอมปล่อย endpoint ให้ผ่าน
- **`/context` นับ token แบบ local เมื่อ token-counting API ใช้ไม่ได้** — ใช้การประมาณในเครื่องแทนการยิง request เพิ่มไปหาโมเดลเล็ก ดู [[14-context-management]]

### 🆕 ใหม่ใน v2.1.265
- **พิมพ์ slash command กลางประโยคแล้วขึ้นเป็นรายการที่ตรงกัน** — แสดงหลายตัวเลือกเป็นรายการแทนคำแนะนำอันเดียว (นอกโหมด fullscreen กด `Tab` เพื่อเปิดรายการ) และค้น skill ของ plugin ด้วยชื่อเปล่า ๆ ได้แล้ว ดู [[18-plugins]]

### 🆕 ใหม่ใน v2.1.269
- **`/output-style [name]`** — แสดงรายการ output style ที่มีและสลับไปใช้ตัวที่ระบุ ใช้ได้ทั้งผ่าน Remote Control, session บน cloud และ session headless อื่น ๆ ไม่ใช่เฉพาะโหมด interactive ดู [[16-headless-mode]]
- **`/ultrareview --post` โพสต์คอมเมนต์ลง PR เอง** — พอผลรีวิวมาถึงก็โพสต์ลง PR แล้วพิมพ์ลิงก์คอมเมนต์ให้เลย แทนการเปิด cloud session อีกตัวมาโพสต์

### 🆕 ใหม่ใน v2.1.271
- **`/desktop`** — เสนอให้ดาวน์โหลด Claude desktop app โดย tip ใน spinner ของผู้ใช้ claude.ai desktop จะแนะนำคำสั่งนี้ และผู้ใช้ Bedrock, Vertex AI, Foundry และ LLM gateway ก็ได้ tip ชี้ไปที่ desktop app เช่นกัน
- **`/fast` ใช้ได้ใน session แบบ Claude Code Remote** — fast mode มีผลใน session บน cloud และ self-hosted runner แล้ว ไม่ว่าจะมาจากค่า fast-mode ของ host หรือพิมพ์ `/fast` ใน session เอง เท่าที่องค์กรอนุญาต ดู [[41-background-agents]]

### 🆕 ใหม่ใน v2.1.273
- **`/bug` กับ `/feedback` ส่งเฉพาะพารามิเตอร์ที่มีผลต่อพฤติกรรมโมเดล** — รายงานแนบแค่ model, system prompt และ tools จาก API request ล่าสุด ส่วน metadata ของ request และฟิลด์จาก `CLAUDE_CODE_EXTRA_BODY` ไม่ถูกส่งไปด้วยแล้ว

### 🆕 ใหม่ใน v2.1.275
- **`/status` บอกบัญชีที่ sign in ผ่าน gateway** — เมื่อ Claude apps gateway ระบุบัญชีที่ sign in อยู่มาให้ตอน sign in เราต้องยืนยันบัญชีนั้นก่อน credential จะถูกบันทึก แล้ว `/status` จะแสดงบัญชีนั้นให้เห็น
- **`/plugin install <plugin> --marketplace <source>`** — ติดตั้ง plugin จาก marketplace ที่ระบุ ถ้ายังไม่ได้เพิ่ม marketplace นั้นไว้ Claude Code จะเสนอให้เพิ่มก่อน ดู [[18-plugins]]

### 🆕 ใหม่ใน v2.1.277
- **`/config` → "Project instructions"** — เลือกว่าโปรเจกต์นี้ใช้ไฟล์คำสั่งตัวไหน · โปรเจกต์ที่ไม่มี CLAUDE.md จะอ่าน `AGENTS.md` แทนแล้ว และตั้งค่านี้คือจุดที่เปลี่ยนได้ · ยังไม่รองรับบน Bedrock, Vertex และ Foundry ดู [[07-claude-md]]

### 🆕 ใหม่ใน v2.1.278
- **`/status` มีแถว "Auto mode server"** — บอกว่า classifier ของ auto mode ใน session นี้ทำงานฝั่ง server หรือทำงานในเครื่อง ดู [[05-permissions]]

### 🆕 ใหม่ใน v2.1.280
- **`/effort` ไม่ลากค่าเก่าที่บันทึกไว้ไปใช้กับโมเดลใหม่แล้ว** — ระดับที่บันทึกไว้ก่อนที่ `/effort` จะแยกตามโมเดล จะไม่ถูกใช้กับโมเดลที่เพิ่งออกอย่าง Opus 5.5 โมเดลใหม่แต่ละตัวเริ่มที่ค่า default ของตัวเองจนกว่าเราจะเลือกระดับให้
- **Opus 4.7, Opus 4.8 และ Fable 5 เคารพระดับที่เราตั้ง** — เลิกยึดค่า effort default ตอนเปิดตัวมาทับ `/effort` ใน `-p` หรือ Agent SDK, ทับ `effortLevel` จาก project/managed/`--settings` และทับค่าที่ตั้งแยกรายโมเดล ดู [[06-configuration]]
- **`/autocompact` กับ `/fast` บอกปุ่มที่ใช้ชัดขึ้น** — footer ของ `/autocompact` ระบุปุ่ม ←/→ ซึ่งเป็นปุ่มปรับค่าที่เรียงลำดับตัวอื่นๆ ส่วน footer ของ `/fast` ระบุว่า Space คือปุ่มสลับ
- **`/cost` อธิบายสาเหตุ cache miss ได้ครอบคลุมขึ้น** — รวมกรณีที่เกิดจากการเปลี่ยน thinking mode และการเปลี่ยนการแสดงผล thinking ด้วยแล้ว

### 🆕 ใหม่ใน v2.1.281
- **`/insights` แนะนำ auto mode** — ประเมินให้ว่าใน session ช่วงหลังของเรา auto mode น่าจะรับมือ permission prompt แทนเราได้กี่ครั้ง ดู [[05-permissions]]
- **ลิงก์ artifact รวมเป็นปุ่มเดียวที่ footer** — ลิงก์ artifact ของ session ใต้ช่อง prompt ถูกรวมเป็นปุ่มเดียว (`⧉ name` หรือ `⧉ N`) กดแล้วเปิด `/artifacts` ซึ่งตอนนี้แสดง artifact ของ session นี้ขึ้นก่อน
- **`/batch` ใช้กับ WorktreeCreate hook ได้** — รันได้ทุกที่ที่มี WorktreeCreate hook สร้าง worktree ให้ agent ไม่ต้องอยู่ใน git repo อย่างเดียวแล้ว ดู [[10-hooks]]
- **ส่งทันทีไม่ตัดเครื่องมือที่รันอยู่** — send now (`Ctrl+Enter` หรือ `Ctrl+X Ctrl+S`) ย้ายเครื่องมือที่กำลังรันไปทำงานเบื้องหลัง แทนที่จะยกเลิกเทิร์น
- **ลบรายการ `/agents` ที่ค้างอยู่** — รายการ "(removed)" ของ `/agents` หายไปจากเมนูคำสั่งและ `/help` แล้ว แต่พิมพ์ `/agents` ก็ยังบอกว่า wizard ย้ายไปไหน
- **`/tasks` ถามก่อนหยุด `/ultrareview`** — กด `x` บน `/ultrareview` ที่กำลังรันจะขึ้นยืนยันก่อนหยุดรีวิว

### 🆕 ใหม่ใน v2.1.283
- **`/doctor prompt-audit`** (หรือ `/checkup prompt-audit`) — ตรวจไฟล์ CLAUDE.md, skill, agent และ command ของเราว่ามีแพทเทิร์นการเขียน prompt ที่เขียนไว้สำหรับโมเดลรุ่นเก่าหรือเปล่า · path ที่เลิกใช้, คำสั่งที่เลิกใช้ และไฟล์คำสั่งที่ขัดกันเองจะขึ้นก่อนในรายงาน ดู [[07-claude-md]]
- **`/context` นับ instructions ของ MCP server แล้ว** — แสดงเป็นแถวของตัวเองและนับรวมใน total ดู [[09-mcp-servers]]
- **`/ultrareview` เตือนเรื่องการอัปโหลด** — หน้าเปิดรีวิวบอกว่าการรีวิว branch ในเครื่องอาจอัปโหลดการแก้ที่ยังไม่ commit ในไฟล์ที่ track อยู่ขึ้นไปด้วย
- **`/model` ตัดคำว่า "(1M context)" ออก** — แถว Opus และชื่อของ Default model ไม่แสดงคำนี้แล้วในกรณีที่ Opus มี context 1M อยู่แล้ว · ขนาด context ไม่เปลี่ยน
- **`/rewind` และ `/diff` ใช้ keybinding ของ list ร่วมกับที่อื่น** — เลื่อนด้วย action `select:*` เหมือนทุก list · rebind แบบ `messageSelector:*`/`diff:*` เดิมยังใช้ได้ ดู [[04-keyboard-shortcuts]]

### 🆕 ใหม่ใน v2.1.284
- **Ultracode แยกเป็น toggle ของตัวเองใน `/effort`** — กด Tab ใน slider หรือพิมพ์ `/effort ultracode [on|off]` · ไม่บังคับ effort เป็น xhigh อีกต่อไป และเปิดค้างได้ที่ effort ทุกระดับ ดู [[39-dynamic-workflows]]
- **rebind ปุ่มของ slider `/effort` ได้** — มี keybinding action ใหม่ `effortSlider:decreaseEffort`, `increaseEffort` และ `toggleUltracode` ให้ rebind ปุ่มลูกศรและ Tab ของ slider ใน `keybindings.json` ได้ ดู [[04-keyboard-shortcuts]]
- **`/mcp reconnect all`** — ใน terminal แบบ interactive สั่งลองต่อใหม่ทุก MCP server ที่ต่อไม่ติดหรือรอ authentication ในทีเดียว ดู [[09-mcp-servers]]
- **`/rate-limit-options` โผล่ในรายการแล้ว** — สมาชิก claude.ai หาเจอได้ใน `/help` และเมนูคำสั่ง ข้อความแจ้งเตือน usage limit ที่อ้างถึงคำสั่งนี้จึงชี้ไปที่คำสั่งที่หาเจอจริง
- **`/usage` แสดงยอดใช้จ่ายของ gateway เป็นดอลลาร์** — spend limit ของ Claude apps gateway ขึ้นแบบ "$271.40 / $500.00 spent this month" เมื่อ gateway รันเวอร์ชันนี้ขึ้นไป ดู [[06-configuration]]
- **`/recap` ปฏิเสธคำขอที่ถูกส่งต่อมา** — ถ้ามาจาก chat thread (รวมของเราเอง), routine หรือ webhook จะตอบกลับด้วยข้อความสั้น ๆ · ถ้าพิมพ์ใน terminal, Claude apps, Remote Control, `-p` หรือ SDK host ยังทำงานเหมือนเดิม

### 🆕 ใหม่ใน v2.1.288
- **`/code-review --max-findings <n>|all`** — สั่งให้รายงาน finding มากหรือน้อยกว่าลิมิตปกติ · ค่าที่เลือกจะถูกใช้ต่อไปจนกว่าจะสั่ง `--max-findings default`
- **`/autocompact` บันทึกแยกตามโมเดล** — สลับโมเดลแล้วแต่ละโมเดลยังคงหน้าต่าง auto-compact ของตัวเอง ดู [[14-context-management]]

### 🆕 ใหม่ใน v2.1.290
- **`/code-review` ระดับ medium รายงานกว้างขึ้น** — บนโมเดลที่ไม่มีค่า review ที่จูนไว้ รวมถึง Opus 5.5 และ Sonnet 5.5 จะรายงาน finding ด้าน cleanup และ convention ใน CLAUDE.md ด้วย
- **`/claude-api managed-agents-onboard <url>|<quickstart-name>`** — ตั้ง pattern Managed Agents ตามที่หน้าเว็บอธิบายเป็นไฟล์ `ant apply` หรือสร้าง Console quickstart template (เช่น `deep-researcher`) ด้วย `ant` CLI

### 🆕 ใหม่ใน v2.1.299
- **`/effort` และ `/fast` ใน agent view** — ตั้งค่าที่ session ใหม่จะเริ่มด้วย · พิมพ์ `/model`, `/effort` หรือ `/fast` เปล่า ๆ ในนั้นจะเปิด picker
- **`/usage` เตือนรูปแบบที่กินโควตา** — max effort, workflow, context ที่โหลดตลอด และผลลัพธ์ tool ขนาดใหญ่
- **`/reload-skills` ส่งรายการ skill ทั้งหมดให้ Claude ใหม่** — เป็นวิธีเอา skill กลับมาหลัง compaction ดู [[11-skills]]

### 🆕 ใหม่ใน v2.1.300
- **`/advisor` บน Claude Platform on AWS** — จะไม่มี advisor รันจนกว่าจะเลือกเองด้วย `/advisor`, setting `advisorModel` หรือ `--advisor` · ปิดได้ด้วย `CLAUDE_CODE_DISABLE_ADVISOR_TOOL=1` ดู [[23-environment-variables]]
- **ตัวเลือกโหมดของ `/sandbox` เปลี่ยนเป็น "Sandbox commands"** แทน "Sandbox BashTool"

### 🆕 ใหม่ใน v2.1.304
- **`/auto-mode-setup`** — ตัวช่วยตั้งค่าแบบ guided ที่อ่านโปรเจกต์และ session ล่าสุดเพื่อสอน auto mode ให้รู้จัก environment ของเรา · ใช้ได้บน Bedrock, Vertex, Foundry, Claude apps gateway และ session ที่ปิด telemetry ด้วย ดู [[05-permissions]]
- **`/claude-api managed-agents-secure`** — เทียบค่าตั้งของ agent ใน Managed Agents กับ security guide ที่ Anthropic เผยแพร่ โดยไม่แก้อะไรเลย
- **`/reload-skills` ส่งเฉพาะ skill ที่ใหม่หรือเปลี่ยน** — ตอนนี้ compaction ส่งรายการ skill ให้ Claude ใหม่เองอยู่แล้ว ดู [[11-skills]]
- **ยืนยันการลบใน `/artifacts` เป็นตัวเลือกมีเลข** — 1 หรือ Enter เก็บ artifact ไว้ · 2 ลบ · y, n และ Esc ยังใช้ได้
- **`/fast` บน Opus 5.5 ไม่มีป้าย "(research preview)"** ที่หัว dialog แล้ว

### 🆕 ใหม่ใน v2.1.305
- **คำเตือนใน `/usage` เป็นวิธีแก้บรรทัดเดียว** — แต่ละคำเตือนบอกที่มาของมัน และกด `f` เพื่อ apply การแก้ทั้งหมด · การแก้ชุดเดียวกันแสดงใน VS Code และ `/doctor` ด้วย ดู [[17-ide-integration]]
- **ยืนยันการลบใน `/artifacts` ไม่รับ `y`/`n` แล้ว** — 1 หรือ Enter เก็บ artifact ไว้ · 2 ลบ · Esc ยกเลิก

### 🆕 ใหม่ใน v2.1.307
- **`/claude-api api-version`** — ย้ายโค้ดที่เรียก Claude API ไปใช้ API version `2026-10-21` ดู [[11-skills]]

### 🆕 ใหม่ใน v2.1.319
- **`/claude-api latency-optimize`** — หาจุดที่โค้ด Claude API ของเราทำให้คนต้องรอ แล้วลองค่าตั้งที่เร็วกว่ากับ eval ของเรา ดู [[11-skills]]
- **`/tasks` มีแถว "Earlier in this session"** — แสดง subagent ที่ทำงานเสร็จแล้ว เปิดกลับมาแล้วส่งข้อความหาได้ แม้มันจะหลุดจากรายการไปแล้วหรือรีสตาร์ทไปแล้ว
- **`/loop` แบบ self-paced จบเองเมื่อ turn จบโดยไม่ได้นัดรอบถัดไป** — ไม่ตั้ง wakeup สำรองให้อีกแล้ว · อยากได้พฤติกรรมเดิมให้ตั้ง `CLAUDE_CODE_LOOP_KEEPALIVE=1` ดู [[23-environment-variables]]
- **ตัวเลือกใน `/model` รวมโมเดลรุ่นเก่าไว้ใต้แถว "More models"** แทนการเรียงต่อท้ายรุ่นปัจจุบัน

### 🆕 ใหม่ใน v2.1.323
- **`/security-review` ถามก่อน Claude จะรัน** — และคำสั่ง git แบบ inline ใน skill จะหยุดใน worktree ของ bare repository และโฟลเดอร์ทำนองเดียวกันจนกว่าเราจะอนุญาต (ยกเว้นใน auto mode และ bypass) ดู [[11-skills]]

### 🆕 ใหม่ใน v2.1.327
- **`/tui classic`** เป็นชื่อใหม่ของ renderer แบบไม่เต็มจอ · `/tui default` ยังใช้ได้
- **`/status` แสดงรายการ setup ที่พัง** — ไฟล์ agent, skill, command และ output style ที่พัง, error ของ keybinding, sandbox ที่ใช้ไม่ได้, permission settings ที่ถูกเมิน และ hook matcher ที่ไม่มีวัน match
- **`/config` บอกแถวที่ถูก override** — มีหมายเหตุเมื่อ settings อื่นทับค่าของแถวนั้น · `/sandbox` และรายการค่าส่วนใหญ่ใน `/config` ไม่มีเลขกำกับแล้วนอก screen reader mode (ใช้ลูกศรและ Enter)
- **`/install-github-app` ขอยืนยัน** ก่อนแก้ repository
- **`/export` ไม่เขียนทับเงียบ ๆ แล้ว** — dialog ถามก่อนทับไฟล์ที่มีอยู่ และ `/export <name>` จะเก็บไฟล์เดิมไว้แล้วบอกให้รัน `/export`

### 🆕 ใหม่ใน v2.1.328
- **`/code-review` รายงานเฉพาะ bug และการละเมิด CLAUDE.md** บนโมเดลส่วนใหญ่ — งาน cleanup ด้าน reuse, simplification และ efficiency ให้รัน `/simplify` · ทุก finding ติดป้าย Important, Pre-existing หรือ Nit · ทุกสรุปปิดท้ายด้วยวิธีแก้ที่แนะนำ · รีวิวที่ไม่เจออะไรจะขึ้นว่า "Code review found no issues."
- **`/bug` ถาม Yes หรือ No ก่อนส่ง** — กด Enter รัว ๆ จะไม่ส่ง report หรือเปิด GitHub อีก
- **`/list-agents` แสดงรายการให้เราเห็นคนเดียว** — Claude จะ list session เองเมื่อจำเป็น
- **`/status` และ `claude doctor` เตือนเรื่อง OpenTelemetry exporter** — มีหมายเหตุเมื่อ exporter ไม่มี endpoint และข้อมูลน่าจะหาย
- **`/chrome` และหน้า welcome ของ Claude in Chrome** บอกว่า Claude Code จะถามก่อนให้ Claude ทำอะไรบนเว็บ เว้นแต่ permission mode หรือ rule ใน `/permissions` ตอบให้แล้ว

### 🆕 ใหม่ใน v2.1.329
- **`/tasks` แสดงมากขึ้น** — scheduled task ของ session นี้, wakeup ของ `/loop`, goal และ fork ของบทสนทนานี้ · กด `x` เพื่อหยุดรายการนั้น (มีถามยืนยันก่อน)
- **`/status` เพิ่มแถว "Marketplace auto-update"** บอกชื่อ managed marketplace ที่ไม่ได้รับการอัปเดตอัตโนมัติ พร้อมเหตุผล

### 🆕 ใหม่ใน v2.1.330
- **scheduled task แบบวนซ้ำและ `/loop` รันได้นานสุด 30 วัน** (เดิม 7 วัน) ตราบที่ session ยังเปิดอยู่ และบอกเมื่อหมดอายุ · task ที่สร้างก่อน release นี้ยังจบที่ 7 วันเหมือนเดิม ดู [[20-scheduled-tasks]]

### 🆕 ใหม่ใน v2.1.333
- **`/code-review` ทำตาม `REVIEW.md`** — review แบบ local จะทำตาม `REVIEW.md` ที่ root บน default branch ของ repository
- **แท็บ Built-in ใน `/plugin`** — แสดง built-in plugin แยกตามกลุ่มด้วยชื่อที่อ่านง่าย และบอกตัวที่ setting ขององค์กรล็อกเปิดหรือปิดไว้ · มีสวิตช์ "Example prompts" สำหรับปิดตัวอย่าง "Try …" ดู [[18-plugins]]
- **ของเสริมย้ายไปเป็น built-in plugin** — `/stickers`, `/radio`, spinner tip และคำที่มากับตัวโปรแกรม, example prompt, progress bar ของ terminal และเครื่องหมาย busy บน title ของแท็บ ต้องให้ built-in plugin ของมันทำงานอยู่ และปิดได้ใน `/plugin` · tip จาก `spinnerTipsOverride` และ `spinnerVerbs` ยังแสดงเหมือนเดิม · คำสั่งที่ built-in plugin ของมันปิดอยู่หรือไม่ได้รันจะบอกชื่อ plugin ตามที่ `/plugin` แสดง

### 🆕 ใหม่ใน v2.1.334
- **ช่องค้นหาใน `/model`** — เมื่อรายการมีมากกว่า 25 model พิมพ์เพื่อค้นจากชื่อและ ID ของ model ได้ · กด ↓ เพื่อใช้ปุ่ม `s` และปุ่มตัวเลข
- **แถว Auto-compact window ใน `/config`** — ดูและเปลี่ยนขนาดที่ `/autocompact` ตั้งไว้ได้
- **auto-compact ค่าเริ่มต้นราว 400K บน model 1M** — ค่า auto ราย model ตอนนี้อยู่ราว 400K บน model 1M-context ปัจจุบันส่วนใหญ่ รวมถึงตอนรัน `-p` และ SDK (กำลังทยอยเปิด · เปิดแล้วสำหรับ third-party provider หรือเมื่อปิด telemetry) ดู [[14-context-management]]
- **`/code-review` ทำตาม `REVIEW.md` ระดับโฟลเดอร์** — review แบบ local จะทำตามไฟล์ `REVIEW.md` ในโฟลเดอร์ที่อยู่เหนือการเปลี่ยนแปลงที่ commit แล้วด้วย

### 🆕 ใหม่ใน v2.1.335
- **Tab completion สำหรับ argument ของคำสั่ง** — ใช้กับ `/model`, `/effort`, `/mcp`, `/advisor`, `/tui` และ `/color` · ในคำสั่งเหล่านี้และในเมนู `/plugin` กับ `/config` กด Enter จะรันสิ่งที่พิมพ์ไว้ เว้นแต่จะกดลูกศรเลือกแถว
- **`/access`** — ดู verification program ที่บัญชี claude.ai ของเราอยู่ เช่น Cyber Verification Program
- **`/claude-api harness-audit`** — หาโค้ด agent harness ที่เขียนไว้สำหรับ model รุ่นเก่า (loop limit, sub-agent, context management, reminder ที่ฉีดเข้าไป, โค้ดตอนเริ่ม session) แล้วเสนอวิธีแก้เป็น diff
- **sign in gateway ผ่าน `/login`** — ทำการ sign in เข้า gateway ขององค์กรผ่าน identity provider ให้เสร็จได้ แม้อยู่บน SSH หรือ Linux ที่ไม่มี display
- **`/mcp enable` / `/mcp disable` แบบไม่ระบุชื่อ server** — ตอนนี้จะเปิดหน้าจอ MCP ใน terminal · พิมพ์ `all` เพื่อเปลี่ยนทุก server ดู [[09-mcp-servers]]
- **คลิกเพื่อดูไฟล์** — ในโหมด fullscreen นอก VS Code, ใน git repository และหน้าต่างกว้างตั้งแต่ 110 คอลัมน์ คลิก path ของไฟล์ในคำตอบหรือแถวของ tool เพื่อเปิดดูไฟล์ข้าง ๆ แชต ตรงบรรทัดที่ระบุ

### 🆕 ใหม่ใน v2.1.336
- **ค้นหาใน `/help`** — รายการคำสั่งใน `/help` ค้นหาได้แล้ว · ช่องค้นหาเปลี่ยนเป็นบรรทัดเดียวแทนกล่อง
- **แถวใหม่ใน `/status` สำหรับองค์กรที่จัดการผ่าน Enterprise Admin Console** — AWS profile ที่องค์กรเลือก และความสัมพันธ์ระหว่างการ sign in ขององค์กรกับ `ANTHROPIC_BASE_URL` ของเราเอง
- **`/model` ไม่แสดง model ที่ปลดระวางแล้ว** — ยกเว้นตัวที่กำลังใช้อยู่
- **sign in ผ่าน `/login` สำหรับ Amazon Bedrock proxy** — sign in ผ่าน identity provider ในองค์กร Enterprise Admin Console เมื่อ admin ลงทะเบียน address `/gateway-sign-in/callback` แล้ว

### 🆕 ใหม่ใน v2.1.345
- **`/release-notes` เปลี่ยนชื่อเป็น `/changelog`** — แสดงของใหม่ตั้งแต่อัปเดตครั้งล่าสุดและค้นหาได้ · ชื่อเดิมยังใช้ได้

### 🆕 ใหม่ใน v2.1.347

- **`/eval-builder` (beta บน Claude plan แบบเสียเงิน)** — ทดสอบ `/code-review` กับ pull request เก่าของคุณ เพื่อดูว่าการแก้ `REVIEW.md` ช่วยได้ไหม
- **`/desktop` สำหรับบัญชี API key และ Console** — รวมถึง `claude --desktop` · `/desktop` จะถามก่อน copy session ไป Claude Desktop
- **`/remote-control <message>` เปิด Remote Control แล้วส่งข้อความนั้นให้ Claude** — ถ้าจะตั้งชื่อ session ให้ใช้ `/rename` · `/remote-control off` ใช้ปิด
- **`/code-review` แบบไม่ระบุ target จะ review เฉพาะ branch ปัจจุบันของ stack แบบ Graphite หรือ git-town** — ถ้าต้องการทั้งหมด: `/code-review origin/main...HEAD plus uncommitted changes`
- **finding ของ `/code-review` มี label** — finding เรื่อง security หรือ `REVIEW.md` ของคุณจะมี label กำกับ และ "Important" ถูกเอาออก เพราะ finding ที่ไม่มี label ถือว่าสำคัญทั้งหมด
- **`/logout` ขอให้ MCP server เพิกถอน login ที่เพิ่งใช้** — เท่าที่ทำได้ · บอกชื่อ login ของ MCP server ที่เพิกถอนไม่ได้

### 🆕 ใหม่ใน v2.1.348

- **`/code-review` มองหา bug ที่หลุดรอด และซ่อน finding เล็กน้อย** — ใน terminal และ cloud บน Opus 5.5 และ Fable ที่ effort ต่ำกว่า max · ใช้ `--include-nits` หรือ `--include-pre-existing` เพื่อแสดง

### 🆕 ใหม่ใน v2.1.352
- **`/code-review --stack`** — รีวิว branch พร้อม branch ที่มันซ้อนอยู่ในรันเดียว จัดกลุ่ม finding ตาม branch · ใช้คู่ `--comment` แต่ละ finding จะไปลง pull request ของ branch นั้น ๆ
- **`/code-review` ใน `claude -p` และ VS Code** — บน Opus 5.5 และ Fable ที่ effort ต่ำกว่า max จะเน้นหาบั๊กที่หลุดและซ่อน finding เล็ก ๆ · ใช้ `--include-nits` หรือ `--include-pre-existing` เพื่อแสดง
- **`/diff` มีแท็บแยกตาม repository** — แท็บละ repo ของ session (เช่น repo ที่เพิ่มด้วย `/add-dir`) และใช้ได้กับ session ที่เริ่มในโฟลเดอร์ที่มีหลาย repository
- **`/mcp` แสดง server ใน `.mcp.json` ที่รออนุมัติหรือถูกปฏิเสธ** — พร้อมบอกว่าต้องทำอะไรกับแต่ละตัว
- **warning ใหม่ใน `/doctor` และ `claude doctor`** — เมื่อบริการ file-watching ของ macOS ใช้ memory มากเกินไป หรือ shell เริ่มช้าแม้ไม่มีไฟล์ startup

### 🆕 ใหม่ใน v2.1.354

- **`Shift+Up/Down` ปรับ effort** — บน Apple Terminal ใช้ `Ctrl+X` แล้ว `=` หรือ `-` · บน cloud ใช้ได้เฉพาะโมเดลใหม่สุด · ใช้ไม่ได้บน Claude apps gateway หรือ Claude API ที่ปิด telemetry
- **effort เริ่มที่ medium บน Opus 5.6 และ Sonnet 5.6** — ระดับ effort หรือ auto-compact window ที่บันทึกไว้สำหรับ Opus 5.5 หรือ Sonnet 5.5 จะไม่ตามมา ตั้งใหม่ด้วย `/effort` หรือ `/autocompact`
- **`/goal` รับได้ถึง 8,000 ตัวอักษร** (เดิม 4,000) — Claude หยุดเร็วขึ้นเมื่อบรรลุ goal แล้ว และบอกด้วยเมื่อ goal จบเพราะเงื่อนไขจำกัดอย่าง "or stop after 20 turns" เท่านั้น
- **`/rewind` คง permission mode ปัจจุบันไว้** เมื่อเลือก prompt จากก่อนการ resume หรือ `/branch` · ถ้าเป็น prompt ใน plan mode ยังเปิด plan mode ให้เหมือนเดิม
- **`/fast` บน Google Cloud's Agent Platform** — ใน terminal จะสลับไป Opus 5.6 ในที่ที่รัน fast ได้
- **`/doctor prompt-audit` ตรวจ memory ที่บันทึกไว้ด้วย** — และหากฎสไตล์การเขียนอย่าง "sacrifice grammar" ที่ทำให้งานเขียนของ Claude แย่ลง
- **`/status` เตือนเมื่อ `MEMORY.md` ใหญ่เกิน** — มีคำเตือนตอนเริ่มและบรรทัดใน `/status` เมื่อ `MEMORY.md` ของ auto memory เกินเพดานโหลด 200 บรรทัดหรือ 25KB

---

---

## Navigation

- ⬅️ Previous: [[02-cli-commands]]
- ➡️ Next: [[04-keyboard-shortcuts]]
- 🏠 Index: [[README]]
- 🌐 Other language: [[../en/03-slash-commands]]
