---
title: "ระบบ Permission (สิทธิ์การเข้าถึง)"
section: 5
lang: th
tags:
  - claude-code
  - permissions
  - security
aliases:
  - "ระบบ Permission"
related:
  - "[[06-configuration]]"
  - "[[23-environment-variables]]"
---

# ระบบ Permission (สิทธิ์การเข้าถึง)

**ภาพรวม: คำสั่งหนึ่ง ๆ ถูกตัดสินยังไง**

```mermaid
flowchart TD
    T["Claude ขอใช้ tool"] --> D{"ตรง deny rule?"}
    D -- "ใช่" --> X["บล็อกทันที"]
    D -- "ไม่" --> A{"ตรง allow rule?"}
    A -- "ใช่" --> R["รันได้เลย"]
    A -- "ไม่" --> M{"Permission mode"}
    M -- "default" --> P["ถามคุณ (y / n / a)"]
    M -- "acceptEdits" --> E["แก้ไฟล์อัตโนมัติ<br/>อย่างอื่นยังถาม"]
    M -- "plan" --> PL["อ่านอย่างเดียว"]
    M -- "bypassPermissions" --> R
    M -- "auto" --> C{"Auto-mode classifier"}
    C -- "ปลอดภัย" --> R
    C -- "เสี่ยง" --> P
```

### ประโยชน์และ Use Cases

> **ทำไมต้องมี Permission?**
>
> Claude Code สามารถรันคำสั่ง Shell, แก้ไขไฟล์, ลบข้อมูล — ระบบ Permission ป้องกันไม่ให้ Claude ทำสิ่งที่คุณ **ไม่ได้ตั้งใจให้ทำ** คุณเลือกระดับความอิสระได้ตั้งแต่ "ถามทุกอย่าง" ไปจนถึง "ทำได้เลยทุกอย่าง"

**Use Cases ตามบทบาท:**

| บทบาท/สถานการณ์ | โหมดที่แนะนำ | เหตุผล |
|----------------|------------|--------|
| **นักพัฒนามือใหม่** | `default` | ถามทุกอย่างก่อนทำ ได้เรียนรู้ว่า Claude ทำอะไร |
| **เขียนโค้ดทั่วไป** | `acceptEdits` | อ่าน/แก้ไขไฟล์ได้เลย ถามเฉพาะคำสั่ง Shell ที่อาจเสี่ยง ทำงานได้ลื่นโดยไม่ต้องกด Approve ทุกขั้นตอน |
| **สำรวจโปรเจกต์ก่อนแก้ไข** | `plan` | Claude อ่านได้อย่างเดียว เสนอแผนแต่ไม่แก้ไขจริง เหมาะกับการทำความเข้าใจ Codebase ก่อนลงมือ |
| **งานระยะยาว ปล่อยให้ทำเอง** | `auto` | Claude ตัดสินใจเอง มี Safety Check อัตโนมัติ เหมาะเวลาให้ Claude ทำงานใหญ่ ๆ แล้วกลับมาดูผลทีหลัง |
| **CI/CD Pipeline** | `dontAsk` | ล็อกเฉพาะเครื่องมือที่อนุมัติ ไม่มี Prompt ระหว่างทาง รันได้โดยไม่ต้องมีคนกดอนุญาต |
| **Container/VM ที่ปลอดภัย** | `bypassPermissions` | ทำได้ทุกอย่าง ใช้เฉพาะสภาพแวดล้อมที่แยกจาก Production |
| **ทำงานกับข้อมูลลูกค้า** | `default` + `deny` rules | บล็อกคำสั่งอันตราย เช่น `rm -rf`, `curl` ป้องกันข้อมูลรั่วไหล |

**ตัวอย่างสถานการณ์จริง:**

```
สถานการณ์: คุณกำลังแก้ Bug ใน Production Code
แนะนำ: เริ่มด้วย "plan" เพื่อวิเคราะห์ → สลับเป็น "acceptEdits" เมื่อพร้อมแก้ไข
วิธี: กด Shift+Tab เพื่อสลับโหมดได้ทันที

สถานการณ์: ให้ Claude รีแฟคเตอร์โค้ด 50 ไฟล์
แนะนำ: ใช้ "auto" mode เพราะต้องแก้ไฟล์เยอะ ถ้าใช้ default จะต้องกด Approve หลายร้อยครั้ง
วิธี: claude --permission-mode auto

สถานการณ์: รัน Claude ใน GitHub Actions
แนะนำ: ใช้ "dontAsk" + allowedTools เพื่อล็อกเฉพาะคำสั่งที่ปลอดภัย
วิธี: claude --permission-mode dontAsk --allowedTools "Read,Bash(npm test)"
```

### โหมด Permission

| โหมด | สิ่งที่รันได้โดยไม่ต้องถาม | เหมาะสำหรับ |
|------|--------------------------|------------|
| `default` | อ่านไฟล์เท่านั้น | เริ่มต้นใช้งาน, งานที่ต้องระวัง |
| `acceptEdits` | อ่าน + แก้ไขไฟล์ + คำสั่ง FS ทั่วไป | เขียนโค้ดทั่วไป |
| `plan` | อ่านเท่านั้น (โหมดวางแผน) | สำรวจก่อนลงมือทำ |
| `auto` | ทุกอย่าง + ตรวจสอบความปลอดภัยอัตโนมัติ | งานระยะยาว (ทดลอง) |
| `dontAsk` | เฉพาะเครื่องมือที่อนุมัติล่วงหน้า | CI/CD ที่ล็อกสิทธิ์ |
| `bypassPermissions` | ทุกอย่างยกเว้น Protected Paths | ใช้ใน Container/VM เท่านั้น |

### วิธีสลับโหมด

- กด `Shift+Tab` ใน Interactive Mode
- ใช้ Flag `--permission-mode <mode>`
- ตั้งค่าใน `settings.json`

**Auto mode** โตเต็มวัยแล้ว: ไม่ต้องกด opt-in ก่อนใช้ และเพิ่ม rule แบบ `autoMode.hard_deny` ใน `settings.json` เพื่อ hard-block การกระทำได้; classifier ตรวจจับรูปแบบ data exfiltration ได้ดีขึ้น

### กฎ Permission

**จับคู่เครื่องมือทั้งหมด:**
```
Bash             # Bash ทุกคำสั่ง
Read             # อ่านไฟล์ทุกอัน
Edit             # แก้ไฟล์ทุกอัน
```

**ระบุเงื่อนไขเพิ่ม:**
```
Bash(npm run build)              # คำสั่งเฉพาะ
Bash(npm run *)                  # Wildcard
Read(./.env)                     # ไฟล์เฉพาะ
Read(src/**)                     # ทุกไฟล์ในไดเรกทอรี
WebFetch(domain:github.com)      # เฉพาะโดเมน
Agent(Explore)                   # Subagent เฉพาะ
Skill(commit)                    # Skill เฉพาะ
```

### ลำดับความสำคัญของกฎ

1. **Deny** (สูงสุด) - บล็อกเสมอ
2. **Ask** - ถามก่อนทำ
3. **Allow** (ต่ำสุด) - อนุญาตเสมอ

### ตั้งค่าใน settings.json

```json
{
  "permissions": {
    "defaultMode": "acceptEdits",
    "allow": ["Bash(npm run *)", "Bash(git *)"],
    "deny": ["Bash(rm -rf *)"],
    "ask": ["Bash"]
  }
}
```

### Protected Paths (ไฟล์/โฟลเดอร์ที่ป้องกันเสมอ)

- `.git/`
- `.claude/` (ยกเว้น commands, agents, skills, worktrees)
- `.vscode/`, `.idea/`, `.husky/`
- `.gitconfig`, `.bashrc`, ไฟล์ Shell Config

⚠️ `--dangerously-skip-permissions` ตอนนี้ข้าม prompt ของ protected paths (`.claude/`, `.git/`, `.vscode/`, ไฟล์ตั้งค่า shell) ด้วย — ถือว่า 'ไม่จำกัดจริงๆ'

### 🆕 ใหม่ใน v2.1.191

- **กฎจับ parameter** — `Tool(param:value)` จับค่า parameter ของ tool ได้ (ใช้ `*` wildcard) เช่น `Agent(model:opus)` เพื่อบล็อก subagent ที่ใช้ Opus
- **Glob ในตำแหน่งชื่อ tool ของ deny** — `"*"` ใน deny rule = บล็อกทุก tool; ชื่อ tool ที่ไม่รู้จักใน deny rule จะเตือนตอน startup
- **เสริมความปลอดภัย cross-session messaging** — ข้อความที่ relay มาผ่าน `SendMessage` จาก session อื่นไม่มี user authority แล้ว; ผู้รับจะปฏิเสธ permission ที่ relay มา และ Auto mode บล็อกให้
- **ความปลอดภัย Auto mode** — Auto mode บล็อกคำสั่ง git อันตราย (`git reset --hard`, `git checkout -- .`, `git clean -fd`, `git stash drop`), `git commit --amend` ของ commit ที่ไม่ได้ทำเองใน session นี้ และ `terraform/pulumi/cdk destroy` เว้นแต่สั่งเอง; ใช้บน Bedrock/Vertex/Foundry ได้ (opt-in `CLAUDE_CODE_ENABLE_AUTO_MODE=1`)

### 🆕 ใหม่ใน v2.1.195

- **`autoMode.classifyAllShell`** — ส่งคำสั่ง Bash/PowerShell *ทุกคำสั่ง* ผ่าน Auto-mode classifier (ไม่ใช่แค่ pattern ที่รันโค้ดอิสระ)
- **เหตุผลที่ Auto mode ปฏิเสธ** แสดงใน transcript, toast ตอน deny, และ `/permissions` → รายการ deny ล่าสุด แล้ว

### 🆕 ใหม่ใน v2.1.201
- **โหมด permission "default" เปลี่ยนป้ายเป็น "Manual"** ทั้งใน CLI, `--help`, VS Code, JetBrains — ใช้ได้ทั้ง `--permission-mode manual` และค่า `default` เดิม (`"defaultMode": "manual"` ก็ได้) *(v2.1.200)*
- กล่อง `AskUserQuestion` ไม่ auto-continue เองแล้ว — เปิด idle timeout ได้ผ่าน `/config` *(v2.1.200)*

### 🆕 ใหม่ใน v2.1.205
- มี **badge ⏸ สีเทา** ที่ footer ตอนอยู่โหมด **Manual** — เห็นตลอดว่ากำลังใช้โหมดไหน *(v2.1.203)*
- **Auto mode เข้มขึ้น** — บล็อกการแก้ไฟล์ transcript ของ session และถามก่อนรัน `rm -rf` กับตัวแปรที่เดาค่าไม่ได้จาก context

### 🆕 ใหม่ใน v2.1.207
- **Auto mode เปิดใช้บน Bedrock, Vertex AI, Foundry ได้เลยโดยไม่ต้อง opt-in** — ไม่ต้องตั้ง `CLAUDE_CODE_ENABLE_AUTO_MODE` แล้ว; ถ้าอยากปิดใช้ setting `disableAutoMode`
- ค่า `autoMode` ไม่ถูกอ่านจาก `.claude/settings.local.json` ในตัว repo อีกต่อไป — ให้ตั้งใน `~/.claude/settings.json` แทน

### 🆕 ใหม่ใน v2.1.208
- **คำสั่งลบล้างระบบที่ซ่อนมาก็ถูกถามเสมอ** — คำสั่งที่ซ่อนการลบร้ายแรง (เช่น `rm -rf ~`) ไว้ใน `$(…)`, backtick หรือ `<(…)` จะขึ้นถามยืนยันแม้อยู่ใน `--dangerously-skip-permissions` หรือ Auto mode — เหมือนตอนพิมพ์ตรง ๆ

### 🆕 ใหม่ใน v2.1.210
- **เตือนตอน startup ถ้าเขียน permission rule ผิดชื่อ tool** — rule แบบ `Write(path)`, `NotebookEdit(path)` และ `Glob(path)` จะมีคำเตือนตอนเปิดโปรแกรม — ให้ใช้ `Edit(path)` หรือ `Read(path)` แทน
- **Auto mode ใช้ Sonnet 5 เป็น classifier โดย default** — สำหรับ external session ตัว permission classifier จะใช้ Sonnet 5 โดย validate ตอน request แรกของ session แล้ว pin ไว้ตลอด session

### 🆕 ใหม่ใน v2.1.211
- **rule "always allow" ถูกบันทึกที่ root ของ repository** — การอนุมัติที่กดไว้ใน git worktree จะติดตัวข้าม session และ worktree อื่นของ repo เดียวกัน

### 🆕 ใหม่ใน v2.1.214
- **คำสั่ง `docker` ที่ redirect ไป daemon อื่นต้องขอ permission แล้ว** — คำสั่ง `docker` (รวม shim `docker` ของ Podman) ที่มี flag `--url`, `--connection`, `--identity` หรือ remote mode ของ Podman จะขึ้นถาม permission แทนที่จะรันผ่านโดยไม่ถาม
- **`file` กับ flag พิเศษต้องขอ permission** — `file` ที่ใช้ `-m`/`--magic-file` หรือ `-f`/`--files-from` ไม่ถูก auto-allow เป็น read-only แล้ว

### 🆕 ใหม่ใน v2.1.218
- **Auto mode เปิด dialog น้อยลง** — เช็ค dangerous-rm, background-`&` และ path Windows น่าสงสัย ไม่เปิด permission dialog แล้ว ให้ classifier ของ auto mode เป็นคนตัดสินแทน
- **Plan mode + auto ถามน้อยลง** — คำสั่ง Bash ที่ static analyzer พิสูจน์ไม่ได้ว่า read-only จะไม่ขึ้นถามแล้ว ให้ classifier ของ auto mode ตัดสินแทน

### 🆕 ใหม่ใน v2.1.221
- **คำสั่งที่ซ่อนใน zsh ต้องขอ permission แล้ว** — คำสั่งที่แอบรันใน regex conditional `[[ ]]` เคยเล็ดลอดการเช็ค permission ของ Bash tool ตอนนี้ต้องขึ้นถามก่อนเสมอ
- **path ที่มีเครื่องหมายคำพูดบน Windows ต้องขอ permission แล้ว** — การเช็ค permission ฝั่ง PowerShell เคยอ่าน path ที่มี quote ผิด ตอนนี้ path แบบนี้จะขึ้นถามอนุมัติ
- **mask ไฟล์ credential ใน sandbox ได้แล้ว** — `sandbox.credentials` มี `mode: "mask"` ให้คำสั่งใน sandbox อ่านไฟล์ฉบับ sentinel ส่วนค่าจริงถูกสลับกลับเข้าไปตอนส่งออก (ใช้ได้บน Linux/WSL ส่วน macOS จะถอยไปเป็น `deny`) ดู [[06-configuration]]
- **Auto mode ถูกลงและคาดเดาง่ายขึ้น** — การเช็ค permission ของ tool call ที่รันขนานกันใช้ prefix ของ conversation ที่ cache ไว้ซ้ำ และถ้าสลับ permission mode ระหว่างที่การเช็คค้างอยู่ ระบบจะขึ้นถามใหม่แทนที่จะใช้ผลเก่า

### 🆕 ใหม่ใน v2.1.222
- **Auto mode ตรวจข้อความที่ส่งหา agent ตัวอื่นแล้ว** — ข้อความที่ส่งไปยัง agent session อื่นผ่าน `SendMessage` ต้องผ่าน permission classifier ก่อนถูกส่งออกไป

### 🆕 ใหม่ใน v2.1.224
- **เห็นรายละเอียดตอนโดน sandbox บล็อกใน Bash แล้ว** — คำสั่งที่ถูกปฏิเสธจะรายงานว่าไฟล์ไหนหรือการต่อเน็ตแบบไหนถูกบล็อกและเพราะอะไร จากเดิมที่รายละเอียดนี้ไม่เคยไปถึงผลลัพธ์ของ tool เลย
- **ตัวเลือก mask credential แบบมีโครงสร้างเพิ่มขึ้น** — การ mask ของ `sandbox.credentials` รองรับค่า env ที่มีโครงสร้าง, claim ใน JWT และการเซ็น AWS SigV4 ใหม่แล้ว; ตัวเลือกใหม่ทั้งหมดต้องเปิด `network.tlsTerminate` และมีผลเฉพาะเมื่อตั้งใน user settings, managed settings หรือ `--settings` ดู [[06-configuration]]

### 🆕 ใหม่ใน v2.1.228
- **โมเดลรุ่นใหม่ใช้ `Write` ทับไฟล์เดิมได้โดยไม่ต้องอ่านก่อน** — tool `Write` ยอมให้โมเดลรุ่นใหม่เขียนทับไฟล์ที่ยังไม่ได้อ่านใน session นี้ ให้เป็นกติกาเดียวกับ tool `Edit`; ส่วนโมเดลรุ่นเก่ายังต้องอ่านไฟล์ก่อนเหมือนเดิม

### 🆕 ใหม่ใน v2.1.229
- **รายการโดเมนเครือข่ายของ sandbox เข้มขึ้น** — IPv6 แบบระบุเลขตรง ๆ ต้องใส่วงเล็บเหลี่ยม (`[::1]:443`) และการเขียนที่กำกวมจะถูกบังคับแบบ fail-closed พร้อมถูก `/doctor` ชี้ให้เห็น

### 🆕 ใหม่ใน v2.1.232
- **redact ความลับของ GitLab แล้ว** — token ตระกูล `glrt-`, `gloas-`, `glptt-`, `glagent-`, `glimt-`, `glsoat-`, `glcbt-`, `glft-` และ `glffct-` ถูก redact ส่วน token `glpat-` / `gldt-` ที่ routable จะถูก redact ทั้งก้อน
- **`glab` ได้การป้องกันเท่ากับ `gh`** — config store ของ GitLab CLI ได้การป้องกันระดับ sandbox และ credential path แบบเดียวกับของ GitHub CLI แล้ว
- **override binary ของ sandbox จากฝั่ง server ต้องขออนุมัติ** — `sandbox.bwrapPath`, `sandbox.socatPath` และ `sandbox.ripgrep` ที่ส่งมาทาง managed settings ต้องให้เรากดอนุมัติก่อน ไม่ถูกใช้แบบเงียบ ๆ อีกต่อไป

### 🆕 ใหม่ใน v2.1.235
- **dialog permission ตรงกับสิทธิ์ที่ให้จริง** — ข้อความที่แสดงและตัวเลือก "don't ask again" จะบอกตรงกับสิ่งที่การกดอนุมัติครอบคลุมจริง ๆ เสมอ และถ้าแสดงเนื้อหาได้ไม่ครบ จะไม่ยื่นตัวเลือก "don't ask again" ให้

### 🆕 ใหม่ใน v2.1.236
- **กฎ deny แบบ wildcard ชนะในเขตที่อนุญาตให้อ่าน (sandbox บน macOS)** — กฎอย่าง `**/.env` มีลำดับเหนือกว่าแม้อยู่ในเขตที่ sandbox อ่านได้ · ครอบคลุมถึงไฟล์ข้างในไดเรกทอรีที่ match ด้วย · และเลี่ยงด้วยการเปลี่ยนชื่อไฟล์ที่ถูก deny ไม่ได้แล้ว
- **auto mode ตรวจ `Monitor` เหมือน Bash** — ระหว่างที่ auto mode ทำงาน กฎ allow ของ `Monitor` จะถูกพักไว้ คำสั่ง Monitor จึงถูกรีวิวด้วยมาตรฐานเดียวกับคำสั่ง Bash
- **classifier ของ auto mode ทำงานเหมือนกันแม้ไม่ได้อยู่บน Claude API** — บน Bedrock, Vertex AI, Foundry และตอนที่ปิด telemetry ใช้ค่าเริ่มต้นชุดเดียวกับ Claude API แล้ว รวมถึงการให้คะแนนความรุนแรง (severity-scored classification)
- **การเช็ก git status ของ auto mode ถูกหลอกไม่ได้แล้ว** — repo ที่ตั้ง `status.showUntrackedFiles=no` ไม่ทำให้ระบบรายงานว่า working tree สะอาดอีกต่อไป

### 🆕 ใหม่ใน v2.1.243
- **prompt ของ Bash แบบ sandbox เลิกแจกรายชื่อ network host ที่อนุญาต** — Claude จะลองยิง request เองก่อน (แล้วเราค่อยกดอนุมัติ host ใหม่ได้) แทนที่จะเหมาเอาเองว่า host ที่ไม่อยู่ในรายชื่อถูกบล็อก

### 🆕 ใหม่ใน v2.1.246
- **เตือนตอน start ถ้า Bash allow rule มี wildcard ก่อน subcommand** — rule แบบ `Bash(git * main)` จะโดนเตือนตอนเปิดโปรแกรม เพราะมัน match option ที่แทรกมาก่อน subcommand ด้วย
- **`/permissions` มีแท็บ Auto mode** — ดูและแก้ rule ของ auto mode classifier ได้จาก dialog โดยตรง

### 🆕 ใหม่ใน v2.1.247
- **prompt ขอสิทธิ์ Bash แนะนำ auto mode** — มี tip อธิบาย auto mode อยู่บน prompt พร้อมตัวเลือก "Yes, and switch to auto mode" กดปุ่มเดียวทั้งอนุมัติทั้งสลับโหมด

### 🆕 ใหม่ใน v2.1.251
- **server-managed settings ที่เสี่ยงต้องขออนุมัติก่อน** — settings จาก server ที่สั่ง terminate TLS ของ sandbox, เปลี่ยนเส้นทาง traffic ของ sandbox ผ่าน proxy ขององค์กร, inject credential หรือลดระดับ isolation ของ sandbox ต้องได้รับอนุมัติจากเราก่อนถึงจะมีผล · `ANTHROPIC_CUSTOM_HEADERS` จาก managed หรือ project settings ก็ต้องขออนุมัติเมื่อตั้ง header ด้าน credential, org/tenant, routing หรือ API behavior (เช่น `Authorization`, `Host`) ดู [[23-environment-variables]]
- **การกระทำในเบราว์เซอร์ผ่าน permission check ของ Claude Code เสมอ** — รวมถึง session ที่ปิด telemetry ซึ่งเดิมใช้ prompt ของ Chrome extension เอง ดู [[40-claude-in-chrome]]

### 🆕 ใหม่ใน v2.1.257
- **กฎ Containment Escape ใน auto mode** — การดึง credential จาก cloud metadata, การหลบ egress control และการข้ามไปแตะ tenant อื่น ไม่ถูก auto-approve แล้ว เว้นแต่ environment ระบุว่าเป็นพฤติกรรมที่คาดหมาย
- **ถามครั้งเดียวก่อนอ่านไฟล์นอก working directory** — auto mode จะถามก่อนการอ่านไฟล์นอก working directories ครั้งแรก พร้อมตัวเลือกบล็อกการอ่านแบบนี้ (`permissions.blockReadsOutsideWorkingDirectories`)
- **`defaultMode: "bypassPermissions"` ระดับ project ถูกเมิน** — เหมือน `"auto"` คือใส่ใน `.claude/settings.json` หรือ `.claude/settings.local.json` ไม่มีผลแล้ว — ให้ตั้งใน user/managed settings หรือใช้ `--permission-mode` แทน

### 🆕 ใหม่ใน v2.1.260
- **กฎ permission ที่มีข้อความห้อยท้ายถือว่า invalid** — กฎที่มีข้อความต่อจากวงเล็บปิด (เช่น `Bash(ls) x`) ซึ่งไม่เคย match อะไรเลย ตอนนี้ถูกรายงานเป็น setting ที่ invalid แทนการถูกเมินเงียบ ๆ
- **คำสั่งใน `!` bash-mode รันนอก sandbox เสมอ** — แม้เปิด strict sandbox mode (`sandbox.allowUnsandboxedCommands: false`) อยู่ก็รันนอก sandbox เหมือนพิมพ์ใน terminal ของเราเอง

### 🆕 ใหม่ใน v2.1.261
- **auto mode ถือว่า link แบบ diagram renderer เป็นการ upload** — link ที่อัดเนื้อหาลงใน URL ของเว็บ render diagram สาธารณะ ถูกนับเป็นการ upload ขึ้นเว็บนั้น จึงไม่ถูก auto-approve แล้ว เว้นแต่เราขอเอง

### 🆕 ใหม่ใน v2.1.268
- **กฎ `WebFetch` เปล่า ๆ ไม่ครอบ Artifact tool อีกแล้ว** — deny/ask rule ของ `WebFetch` ไม่มีผลกับการอ่านและการอัปเดตผ่าน Artifact tool — ถ้าจะบล็อกหรือขอสิทธิ์ก่อน ให้เขียนเป็นกฎ `Artifact` (หรือ `WebFetch(domain:claude.ai)`) แทน
- **artifact อยู่ในโฟลเดอร์ของ session เท่านั้นเมื่อข้ามการอนุมัติ** — ใน local Cowork session ที่ตั้งให้ข้ามการอนุมัติทั้งหมด Artifact tool จะปฏิเสธไฟล์ในเครื่องที่อยู่นอกโฟลเดอร์ของ session หรืออยู่หลัง symlink แทนที่จะอ่านโดยไม่ถาม

### 🆕 ใหม่ใน v2.1.269
- **กฎ deny/ask ที่ขึ้นต้นด้วย `!` มีผลเฉพาะใน settings source ของตัวเอง** — กฎแบบนี้ไม่ข้ามไปมีผลนอกไฟล์ settings ที่เขียนมันอีกแล้ว และการ negate ด้วย `!` เปล่า ๆ จะถูกเมิน
- **กฎฝั่งเขียนไฟล์ตามไปถึงปลายทางของ `tee`** — deny rule ของ `Edit()` และการตรวจ write path มีผลกับไฟล์ที่คำสั่ง `tee` เขียนด้วยแล้ว ดังนั้น allow rule `Bash(tee:*)` ไม่ครอบปลายทางที่อยู่นอก working directory อีกต่อไป

### 🆕 ใหม่ใน v2.1.271
- **`allowed_domains` ระดับคำสั่งสำหรับ Bash, PowerShell และ Monitor** — ใน auto mode ที่เปิด sandbox คำสั่งจะประกาศ host ที่ตัวเองต้องใช้ แล้ว host เหล่านั้นถูกตรวจไปพร้อมกับคำสั่งและเปิดให้เฉพาะคำสั่งนั้น ส่วน host อื่นถูกปฏิเสธ
- **คำสั่ง shell แบบ inline `!` ใน skill/slash command ใช้กฎแบบ default mode** — ใน auto mode คำสั่งพวกนี้ผ่านกฎ permission ปกติแทนการให้ classifier ตัดสิน และคำสั่งที่ไม่มีกฎไหนตัดสินจะถูกรันเป็น tool call ที่ผ่านการรีวิว ดู [[11-skills]]
- **subagent ส่งผลกลับผ่าน call ที่ถูกรีวิว** — ใน auto mode subagent รายงานกลับหาผู้เรียกผ่าน hand-back call เฉพาะที่ safety classifier ตรวจ แทนการเอาข้อความสุดท้ายของมันมาตรวจย้อนหลัง ดู [[12-subagents]]

### 🆕 ใหม่ใน v2.1.273
- **auto mode บน Bedrock, Vertex และ Foundry ตัดสินด้วย classifier ในเครื่อง** — แพลตฟอร์มกลุ่มนี้ใช้ local classifier เป็นค่าเริ่มต้นแล้ว ถ้าอยากใช้ server-side classifier ของแพลตฟอร์มให้ตั้ง `CLAUDE_CODE_AUTO_MODE_SERVER=1` ดู [[23-environment-variables]]
- **บรรทัด Bash ที่ตัวตรวจ permission อ่านไม่ออกกลับมาถามก่อน** — การเปลี่ยนใน v2.1.268 ที่เอา deny rule ของ Read/Edit ไปตรวจบรรทัดแบบนั้น (`eval`, `env -C`) ถูกย้อนกลับ คำสั่งอย่าง `time -p make build` จึงถามขออนุมัติแทนที่จะถูกปฏิเสธ

### 🆕 ใหม่ใน v2.1.278
- **auto mode ใช้ server-side classifier เป็นค่าเริ่มต้น** — ผู้ใช้ Claude API และ Enterprise รวมถึง session บน Bedrock, Vertex, Foundry และ gateway ให้ server-side classifier ตัดสิน auto mode แล้ว ซึ่งไม่คิดเงินค่า overhead ของตัว classifier เอง · อันนี้กลับทางจากค่าเริ่มต้นของ v2.1.273 บน Bedrock/Vertex/Foundry ถ้าไม่อยากใช้ให้ตั้ง `CLAUDE_CODE_AUTO_MODE_SERVER=0` เพื่อกลับไปตัดสินในเครื่อง ดู [[23-environment-variables]]
- **เตือนเมื่อ auto mode ต้องถอยไปใช้ classifier ที่คิดเงิน** — ถ้า session ใช้ตัวฝั่ง server ไม่ได้แล้วต้องถอยไปใช้ตัวที่คิดเงิน Claude Code จะเตือนให้รู้ ไม่ใช่เงียบๆ แล้วคิดเงิน · ดูได้จากแถว "Auto mode server" ใน `/status` ว่า session นี้ใช้ตัวไหน ดู [[03-slash-commands]]

### 🆕 ใหม่ใน v2.1.281
- **`rm` แบบ recursive ที่เป้าหมายมาจาก command substitution ต้องถามก่อน** — `rm` แบบ recursive ที่เป้าหมายมีแค่ผลของ command substitution เช่น `rm -rf "$(pwd)"` จะไม่รันเองเงียบ ๆ ใน auto mode หรือ `--dangerously-skip-permissions` อีกต่อไป · ถามแม้จะมี Bash allow rule ครอบอยู่ เว้นแต่ตั้ง `CLAUDE_CODE_DISABLE_SUBSTITUTION_RM_PROMPT=1` ดู [[23-environment-variables]]
- **prompt ของ `rm` อันตรายมี timeout ในโหมดที่ไม่มีคนเฝ้า** — ใน `--dangerously-skip-permissions` และ auto mode จะรอคำตอบ 2 นาที แล้วปฏิเสธคำสั่งพร้อมคำแนะนำให้เขียนใหม่ เพื่อให้ session ที่ไม่มีคนเฝ้าเดินต่อได้ · ปิดได้ด้วย `CLAUDE_CODE_DISABLE_DANGEROUS_RM_TIMEOUT=1`
- **ตรวจ `rm` อันตรายกว้างขึ้น** — จับการลบที่เป้าหมายเป็นตัวแปร shell ตามด้วยชื่อไดเรกทอรีระดับบนสุด, ตัวแปรที่ได้มาจาก working directory หรือเป้าหมายที่มีแต่ backslash ด้วย
- **auto mode ฝั่ง server ตรวจคำสั่ง read-only และคำสั่งใน sandbox ด้วย** — ถ้า classifier review รันฝั่ง server คำสั่ง shell แบบ read-only และแบบ sandbox ก็ต้องรอผล review และจะถูกบล็อกถ้าโดน flag
- **`CLAUDE_CODE_AUTO_MODE_SERVER` ใช้กับการต่อ Anthropic API ตรงได้แล้ว** — `0` = ไม่ใช้ server-side classifier (classifier ในเครื่องจะถูกนับเป็น usage) · `1` = ใช้
- **permission rule ที่มี NUL byte จะไม่ match อะไรเลย** — เลิกถูกขยายกลายเป็น wildcard แล้ว

### 🆕 ใหม่ใน v2.1.282
- **ปิด telemetry แล้ว auto mode ใช้ server-side classifier เป็นค่าเริ่มต้น** — บนการต่อ Anthropic API ตรงที่ปิด telemetry ไว้ auto mode จะใช้ classifier ฝั่ง server เป็นค่าเริ่มต้นแล้ว · ไม่เอาให้ตั้ง `CLAUDE_CODE_AUTO_MODE_SERVER=0` ดู [[23-environment-variables]]
- **`sandbox.excludedCommands` จาก project/local settings อาจถูกเมิน** — ถ้า managed settings หรือ `--settings` ตั้ง `allowUnsandboxedCommands: false` หรือ managed settings ตั้ง `allowManagedDomainsOnly: true` รายการ `excludedCommands` จาก project และ local settings จะไม่มีผล
- **Bash rule ที่มี `:*` กลาง pattern ใช้ได้จากทุกแหล่งแล้ว** — เดิมถูกข้ามเมื่ออยู่ในไฟล์ settings ขณะที่ `--allowedTools` ยอมรับ · ตอนเริ่ม session จะมีคำเตือนบอกว่า rule แบบนี้ match อย่างไร
- **`Skill(anthropic-skills:*)` / `Skill(claude-ai:*)` ครอบเฉพาะ skill ที่ sync จาก claude.ai** — plugin หรือ skill อื่นที่แค่ใช้ชื่อเดียวกันจะไม่ถูกครอบอีกต่อไป ดู [[11-skills]]

### 🆕 ใหม่ใน v2.1.283
- **บน third-party provider หรือเมื่อปิด telemetry จะเริ่มด้วย auto mode** — session แบบ interactive ในกรณีนี้เริ่มใน auto mode ถ้าไม่ได้ตั้ง permission mode ไว้ · `permissions.defaultMode` ยัง override ได้เหมือนเดิม
- **deny rule ของ `Skill(...)` ครอบกว้างขึ้น** — deny `Skill(anthropic-skills:<name>)` กัน skill นั้นด้วยแม้ Claude Desktop ส่งมาในรูป plugin และ deny `Skill(skill:<name>)` match ทั้ง alias และ display name ของ skill ดู [[11-skills]]
- **ยกเลิกการสงวนชื่อ `claude-ai`** — rule `Skill(claude-ai:*)` กลับเป็น prefix rule ธรรมดาแล้ว
- **managed `sandbox` ที่มีค่าผิดปิดทางเฉพาะจุด** — ค่าที่ไม่ถูกต้องตัวเดียวไม่ทำให้ทั้งบล็อก managed `sandbox` ถูกเมินอีกต่อไป · ค่าที่ผิดจะปิดทาง (fail closed) ส่วนค่าที่เหลือยังมีผล

### 🆕 ใหม่ใน v2.1.284
- **auto mode เป็นโหมดเริ่มต้นทุกที่แล้ว** — session แบบ interactive ใน terminal และ VS Code เริ่มใน auto mode ถ้าไม่ได้ตั้ง permission mode ไว้ ครอบทุก plan และทุก provider (v2.1.283 ทำแค่บน third-party provider หรือตอนปิด telemetry) · `permissions.defaultMode` ยัง override ได้เหมือนเดิม
- **"Yes, but ask again next time"** — ตัวเลือกใหม่ใน prompt ของ auto mode ก่อนอ่านไฟล์นอก working directory: อนุญาตการอ่านครั้งนั้นครั้งเดียว แล้วครั้งต่อ ๆ ไปยังถามอีก

### 🆕 ใหม่ใน v2.1.286
- **prompt ขอ permission ที่ซ้อนกันมีตัวนับ** — เมื่อมี permission request ค้างซ้อนกันหลายอัน prompt จะแสดงตัวนับอย่าง "2 of 5"
- **ลิงก์ artifact ของ claude.ai ใน WebFetch ถามแบบเดียวกับ Artifact tool** — ไม่ถามเลยถ้า session เปิด network access อยู่ และถามหนึ่งครั้งต่อ artifact ถ้าปิดอยู่ · การกด yes ของ auto mode ไม่นับแล้วในจุดที่มีแต่เราเท่านั้นที่ตอบได้

### 🆕 ใหม่ใน v2.1.287
- **allow rule แบบทั้ง tool ของ `Bash` ไม่ครอบการเขียนไฟล์ต้องห้ามแล้ว** — allow rule ที่อนุญาต `Bash` ทั้ง tool หรือ hook ที่ตอบอนุญาต จะถามก่อนแทนที่จะรันเลย เมื่อคำสั่ง shell จะเขียนลงไฟล์ที่ file tool ของ Claude Code ปฏิเสธเด็ดขาด (เช่น profile store ของ Anthropic หรือไฟล์ credential ของเครื่อง)
- **การเขียนผ่าน symlink บอกปลายทาง** — คำสั่ง shell ที่เขียนผ่าน symlink ที่ commit ไว้ใน repo ไปลงไฟล์สำคัญหรือออกนอก working tree จะบอกว่าไปลงที่ไหนแล้วรอคนตัดสิน รวมถึงบรรทัดที่มีปลายทางเป็น `~` ด้วย
- **prompt ที่รออยู่เรียงจากเก่าสุดก่อน** — prompt ใหม่ไม่บังอันที่เรากำลังอ่านอยู่อีก · prompt ที่มีนับถอยหลังยังเด้งขึ้นบนสุดเหมือนเดิม
- **Windows: เตือนเมื่อ deny Bash แล้ว PowerShell ปิดตามไปด้วย** — ตอนเปิดโปรแกรม Claude Code จะเตือนถ้าการ deny tool Bash ทำให้ tool PowerShell ถูกปิดไปด้วย จน Claude ไม่เหลือ shell tool ให้ใช้

### 🆕 ใหม่ใน v2.1.288
- **auto mode compact ให้แทนที่จะล้มเมื่อบทสนทนายาวเกิน** — ถ้าบทสนทนายาวเกินกว่าที่ safety classifier ฝั่ง client จะรีวิวไหว ตอนนี้จะ compact ให้ แทนที่จะถามหรือ fail ทุก tool call
- **classifier ของ auto mode ไม่สน pin Sonnet 5.5 / Opus 5.5** — classifier ฝั่ง client จะข้าม `ANTHROPIC_DEFAULT_SONNET_MODEL` ที่ pin เป็น Claude Sonnet 5.5 หรือ Opus 5.5 แล้วใช้ Claude Sonnet 5 แทน
- **`rm` อันตรายใน `bash -c` / `sh -c` ถามก่อนแล้ว** — คำสั่งแบบนี้ (เช่นลบ `/` หรือ home directory) ไม่รันเงียบ ๆ อีกต่อไปในโหมด `bypassPermissions` หรือภายใต้ shell allow rule

### 🆕 ใหม่ใน v2.1.290
- **`pyright` และ `ps` อีกหลายรูปแบบต้องขออนุญาต** — `pyright` ไม่ถูกนับเป็นคำสั่ง read-only แล้ว และ `ps` หลายรูปแบบเพิ่มเติมจะถามก่อนแทนที่จะรันเลย
- **settings ของ repo เปิด Claude in Chrome หรือตั้ง `CLAUDE_CODE_DISABLE_ATTACHMENTS` ไม่ได้แล้ว** — Chrome ให้ใช้ `--chrome`, `/chrome` หรือ user settings · `CLAUDE_CODE_DISABLE_ATTACHMENTS` ยังตั้งได้จาก shell, user และ managed settings ดู [[40-claude-in-chrome]]

### 🆕 ใหม่ใน v2.1.292
- **strict sandbox อนุญาตคำสั่ง interpreter ที่มี env var นำหน้าให้อัตโนมัติ** — เมื่อตั้ง strict sandbox mode ใน user, managed หรือ `--settings` คำสั่ง interpreter ที่มี env var prefix เช่น `FOO=bar python3 app.py` จะรันได้เลยโดยไม่ถาม

### 🆕 ใหม่ใน v2.1.299
- **allow rule ของ MCP ครอบเฉพาะ server ที่ระบุชื่อ** — `mcp__a` ไม่อนุญาต server ชื่อ `a__b` หรือ `a_` อีกต่อไป · ให้เขียน `mcp__<server>__*` ด้วยชื่อ server แบบ normalize เต็ม ๆ
- **plan mode ไม่รัน write ที่ hook อนุญาตแล้ว** — write (MCP tool, ไฟล์ หรือ shell command) ที่ `PreToolUse` hook หรือ hook `tool.check` ของ mod อนุญาต จะไม่ถูกรันใน plan mode · และมีโน้ตครั้งเดียวบอกเมื่อ plan mode จะไม่ถามก่อนแก้ไฟล์/รันคำสั่งส่วนใหญ่เพราะมี bypass permissions ให้ใช้
- **ถามเรื่อง rm เฉพาะเมื่อสคริปต์ `-c` รัน `rm` จริง** — rm ที่สร้างตอนรันในสคริปต์ที่ Claude Code อ่านไม่ได้จะไม่ถามอีก เว้นแต่ตั้ง `CLAUDE_CODE_STRICT_INLINE_SHELL_RM_PROMPT=1` ดู [[23-environment-variables]]

### 🆕 ใหม่ใน v2.1.302
- **`claude -p` และ Agent SDK เริ่มที่โหมด `default` บน third-party provider** — ถ้าไม่ได้ระบุ permission mode, session บน third-party provider ที่ปิด telemetry หรือเพิ่งติดตั้งใหม่จะเริ่มที่ `default` · ใส่ `--permission-mode auto` ถ้าต้องการคง auto ไว้
- **server-side auto mode compact แทนการ deny** — บทสนทนาที่ยาวเกินกว่า safety check จะรับได้ จะถูก compact แทนที่จะ deny ทุก tool call ที่ต้องตรวจ
- **เลือกโมเดลของ classifier ฝั่ง client ได้** — `CLAUDE_CODE_AUTO_MODE_MODEL` กำหนดโมเดลที่ classifier ของ auto mode ฝั่ง client ใช้ · ไม่เปลี่ยนโมเดลของ server-side auto mode ดู [[23-environment-variables]]

### 🆕 ใหม่ใน v2.1.309
- **`sed -i` ได้ Bash prompt มาตรฐาน** — รันตามที่เขียนจริง แทนการแสดง preview แบบจำลองการแก้ไฟล์ · และเหมือน Bash edit อื่น ๆ คือ `/rewind` จะไม่กู้คืนให้อีก
- **`rm`/`rmdir` อันตรายใน bypass mode ถูก deny ทันทีบน Desktop app และ VS Code** — แทนที่จะขึ้น prompt จะ deny คำสั่งเลยพร้อมคำแนะนำให้เขียนใหม่ เพื่อให้ session ที่ไม่มีคนเฝ้ารันต่อได้
- **คำสั่งที่ settings ยกเว้นจาก sandbox จะถามก่อนเขียนลง path ใน write-list เมื่อ sandbox รันไม่ได้** — ระหว่างที่เปิด sandbox ไว้แต่ sandbox รันไม่ได้ คำสั่งพวกนี้จะถามก่อน · และการ fallback ไปรันแบบไม่ sandbox จะถูกปฏิเสธในกรณีนี้

### 🆕 ใหม่ใน v2.1.314
- **`permissions.blockWritesOutsideWorkingDirectories`** — Write, Edit และ NotebookEdit จะปฏิเสธ path ที่อยู่นอก working directories ในทุก permission mode
- **แท็บ review ของ `/permissions` เปลี่ยนชื่อเป็น "Recently blocked"** — footer บอกว่า Esc จะทำอะไรกับแถวที่ mark ไว้ · และจะไม่ยอมให้อนุมัติ call ที่อ่านไม่ครบทั้งหมด (รวมถึงกรณี terminal เตี้ยเกินจะแสดงได้)

### 🆕 ใหม่ใน v2.1.316
- **`autoMode.allow` ที่ไม่มี `"$defaults"` ยังคงกฎ scheduled-task ไว้** — list แบบนี้จะไม่ถอดกฎ built-in ของ auto mode สำหรับ prompt ของ scheduled task อีกต่อไป

### 🆕 ใหม่ใน v2.1.317
- **เช็กอีเมลบัญชี** — Claude Code จะถามก่อนที่ tool call ประเภท web หรือ shell จะส่งอีเมลบัญชีของคุณออกไปยัง network
- **Notice ของ auto mode สำหรับ subagent** — เมื่อการตรวจของ auto mode ไม่มีคำตอบให้ tool call ของ subagent จะมี notice แสดงใน main view

### 🆕 ใหม่ใน v2.1.319
- **`permissions.denyInsteadOfPrompting`** — tool call ที่ต้องรอ permission prompt จะถูก deny ทันทีแล้ว turn ทำงานต่อ ใช้ได้ทั้ง session ใน terminal, subagent และ teammate
- **auto mode เลิกถอยไปใช้ classifier ในตัวเมื่อปิด telemetry หรือ feature flag** — รวมถึงหลัง LLM gateway ด้วย: call ที่ server ตรวจไม่ได้จะถูกถามหรือ deny · ถ้ายังอยากใช้ classifier ในตัวให้ตั้ง `CLAUDE_CODE_AUTO_MODE_SERVER=0` (Bedrock, Vertex และ Foundry ไม่เปลี่ยน) · หลัง gateway การตั้ง `CLAUDE_CODE_AUTO_MODE_SERVER=1` จะเปิดการตรวจฝั่ง server แม้ตั้ง `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS` ไว้ · ถ้า managed settings ตั้งตัวหลังไว้ ต้องตั้ง `1` ด้วย ดู [[23-environment-variables]]
- **โปรเจกต์และ plugin เปิดการตรวจฝั่ง server ของ auto mode กลับไม่ได้** — ถ้าเราปิดไว้จากนอกโปรเจกต์แล้ว settings file ของโปรเจกต์หรือ plugin จะเปิดกลับเองไม่ได้อีก
- **deny ที่กว้างกว่าชนะ ask แบบ exact** — กฎ ask แบบ exact ของ Bash หรือ PowerShell ใน session จะถูกปฏิเสธเลย (ไม่ถาม) ถ้ามีกฎ deny ที่กว้างกว่าครอบคำสั่งนั้นอยู่
- **`which` ที่ใช้ flag แปลก ๆ ต้องขออนุญาต** — Bash tool จะถามก่อนรัน `which` ที่มี flag นอกกลุ่ม lookup/display

### 🆕 ใหม่ใน v2.1.321
- **`cp` และ `mv` ที่เรียกผ่าน path ถูกตรวจเหมือนกัน** — คำสั่งอย่าง `/bin/cp` และ `/bin/mv` ถูกตรวจ path แบบเดียวกับ `cp` และ `mv` แล้ว
- **mod ที่ Claude เขียนเปิดใช้เองโดยไม่ถามใน auto และ bypass mode** — แม้ managed settings จะตั้ง `allowUnsandboxedCommands: false` หรือ `allowManagedDomainsOnly` ไว้ · ส่วนใน `dontAsk` mode จะไม่โหลด mod เหล่านี้ ดู [[18-plugins]]
- **tool call ของ mod เองไม่ขึ้น permission prompt** — `$.tool.call` และ `$.mcp.call` ของ mod ไม่ถาม แม้มีกฎ ask ของเราเองหรือรันใน `dontAsk` และ `-p` · กฎ deny และ policy ขององค์กรยังมีผลเหมือนเดิม

### 🆕 ใหม่ใน v2.1.323
- **"Don't ask again" เก็บกฎที่ดูเหมือนมี secret ไว้แค่ใน session** — allow rule ที่ดูเหมือนมี secret อยู่ หรือจะถูกบันทึกลง `settings.local.json` ที่ git track อยู่ จะใช้ได้แค่ใน session นั้นและไม่ถูกบันทึก
- **เตือนตอนเริ่มเมื่อมี `*` ในค่าของตัวแปร** — Bash allow rule อย่าง `Bash(PORT=* npm run dev)` จะขึ้นคำเตือนตอนเริ่ม · ส่วนกฎที่ระบุชื่อตัวแปรต่อด้วย wildcard เช่น `Bash(NODE_ENV*)` ตอนนี้จะถาม
- **auto mode ใช้ไม่ได้ → เริ่มใน Manual mode** — `--permission-mode auto` หรือ `defaultMode: auto` ใน settings จะเริ่มใน Manual mode ซึ่งถามก่อน เมื่อ auto mode ใช้ไม่ได้
- **sandbox ไม่นับสิทธิ์เขียนที่ได้ผ่าน symlink** — บน macOS, Linux และ WSL สิทธิ์เขียนที่ได้ผ่าน symlink ในโฟลเดอร์ที่เขียนได้ ซึ่งชี้ไปที่อื่นหรือ path ที่ไม่มีอยู่ จะถูกเมิน · ให้ grant path จริงแทน · บน macOS และ Linux คำสั่ง `git worktree add`, `move` และ `remove` จะล้มแบบ read-only ใน sandbox

### 🆕 ใหม่ใน v2.1.325
- **คำสั่ง Bash ใน sandbox เข้า permission flow ปกติเป็นค่าเริ่มต้น** — ถ้าอยากให้รันต่อโดยไม่ถามให้ตั้ง `sandbox.autoAllowBashIfSandboxed: true` · ถ้า managed settings เป็นตัวเปิด sandbox ให้ตั้งใน managed source ที่ลำดับสูงสุด
- **git คำสั่งอ่านอย่างเดียวจะถามก่อนเมื่ออยู่นอกโปรเจกต์** — ใน repository ที่ไม่ใช่ของโปรเจกต์หรือที่คุณ trust · ระบุด้วย `--add-dir` (ไม่ใช่ setting `additionalDirectories`) เพื่อให้รันได้โดยไม่ถาม
- **scheduled tasks และ `/loop` จะถามก่อนรัน skill ที่ประกาศ `allowed-tools` หรือ hooks** — เพิ่ม `Skill(name)` ใน `permissions.allow` เพื่อให้รันแบบไม่มีคนเฝ้าได้
- **"Always allow" ใน Desktop, IDE และ SDK host** — จะเสนอแค่ตัว rule ก็ต่อเมื่อการบันทึก rule นั้นจะอนุญาตคำสั่งเดิมได้อีกครั้งจริง ๆ ดังนั้น scheduled task ที่เคยพึ่ง rule แบบนี้อาจรอคุณอนุมัติ
- **deny และ ask rule แบบ relative** (เช่น `Read(./.env)`) ยังครอบคลุมโปรเจกต์หลัง `cd` และตอนนี้มีผลใน added directories ด้วย
- **sandbox ปฏิเสธการเขียน settings, skills, agents, commands และ hooks ใน `.claude` ของ added directories** เหมือนที่ทำในโฟลเดอร์ที่เปิด Claude Code
- **Worktree isolation** — session หรือ agent ที่อยู่ใน worktree แบบ isolated จะถูกปฏิเสธ `git bisect run`, `git maintenance register|start` และคำสั่ง set-up ของ `scalar` พร้อมบอกว่าอะไรยังใช้ได้

### 🆕 ใหม่ใน v2.1.326
- **คำสั่งใน sandbox เขียนได้น้อยโฟลเดอร์ลง** — บน macOS, Linux และ WSL จะไม่เขียนลงโฟลเดอร์ sensitive บางตัวใน home เป็นค่าเริ่มต้นอีกต่อไป · บางตัวอนุญาตได้ด้วย `sandbox.filesystem.allowWrite` ใน user หรือ managed settings
- **ไฟล์ sign-in ถูกป้องกัน** — file tool ของ Claude ปฏิเสธการเขียนไฟล์ sign-in ของ Claude Code เช่น `.credentials.json` และ Bash permission check จะถามก่อนเมื่อคำสั่งเข้าถึงไฟล์เหล่านี้ในอีกหลายกรณี
- **bypass permissions mode ถามก่อนสำหรับ tool call บางตัว** — หรือปฏิเสธในที่ที่ถามใครไม่ได้ · PowerShell tool ก็ถามคำสั่งเพิ่มขึ้นแม้อยู่ใน bypass mode และปฏิเสธบางคำสั่ง
- **auto mode กับ wildcard allow rule** — auto mode เมิน wildcard shell allow rule ที่ไม่ระบุโปรแกรมหรือขึ้นต้นด้วย `$HOME` ให้ safety check เป็นคนตัดสินแทน · wildcard rule ที่โปรแกรมเป็น Windows path แบบ backslash ก็ถูกตัดสินด้วยแล้ว (rule แบบ exact ยังอนุญาตเหมือนเดิม)
- **managed `autoMode.environment` ที่ไม่มี `"$defaults"`** จะแทนที่ built-in entry ทั้งหมดใน Claude Desktop และแอป Agent SDK ด้วยแล้ว — ให้เพิ่ม `"$defaults"` หรือคัดลอก entry ที่เป็น sensitive target ไปใส่เอง
- **mode เริ่มต้นเมื่อ policy ยังโหลดไม่เสร็จ** — session ใน terminal และ VS Code ที่ไม่ได้ตั้ง mode จะเริ่มใน auto mode ไม่ใช่ Manual · session ที่เริ่มเป็น auto โดย default จะรับ `defaultMode` ที่ server จัดการเมื่อ settings โหลดเสร็จ · องค์กรที่ใช้ configuration Claude Code + Cowork HIPAA ก็เริ่มใน auto mode เป็นค่าเริ่มต้นด้วย (ปิดด้วย `disableAutoMode`)
- **คำสั่งที่ approver rewrite ยังอยู่ใน sandbox** — คำสั่งที่ permission hook หรือ SDK host rewrite ระหว่างอนุมัติจะยังอยู่ใน sandbox ถ้าคำสั่งเดิมถูกเช็กว่าเป็นแบบ sandboxed · approver เพิ่ม `dangerouslyDisableSandbox: true` ได้
- **เช็กคำสั่ง shell เข้มขึ้น** — `cp` และ `mv` บางแบบถามก่อน · คำสั่งที่มีค่ายาวมากจนเช็กไม่จบจะถามก่อน หรือถูกปฏิเสธในกรณีที่อาจมี deny rule ครอบหรือไม่มีใครตอบได้
- **state ของ sandbox** — Bash sandbox เก็บ state ไว้ในบางกรณีจนกว่าจะรัน `/sandbox` หรือ `/cd` และจะแยก entry ที่ไม่คาดคิดในโฟลเดอร์ `.git` ของ repository ออกไปหลังคำสั่งรันเสร็จ

### 🆕 ใหม่ใน v2.1.327
- **`ExitWorktree` ถามก่อนลบ worktree ที่อาจมีงานยังไม่ save** — ถูกปฏิเสธใน don't-ask mode หรือเมื่อไม่มีใครตอบ เว้นแต่ allow rule, auto mode หรือ bypass permissions mode อนุญาต
- **permission prompt หยุดที่ No** — ปุ่มลูกศรหยุดแทนการวนรอบ · กดเลขเกินคำตอบสุดท้ายจะไปที่ No
- **เช็ก path เข้มขึ้น** — symbolic link บางตัวถูกปฏิเสธ และนิยาม "อยู่ใน working directory" เปลี่ยน ทำให้บาง path ต้องขออนุญาตแล้ว
- **`permissions.blockReadsOutsideWorkingDirectories` เข้มขึ้น** — ถามคำสั่ง Bash มากขึ้นใน bypass และ auto mode (และ deny บางตัวใน auto mode) และปฏิเสธคำสั่ง Bash ที่อ้าง path ใต้ deny rule ของ Read หรือ Edit มากขึ้น จากเดิมที่แค่ถาม
- **auto mode เมิน allow rule ที่รัน package ได้ทุกตัวมากขึ้น** — เช่น `Bash(pnpm dlx *)` รวมถึงรูปแบบ path หรือ version ของ rule ที่เคยเมินอยู่แล้ว (`/usr/bin/npm run:*`) ให้ safety check ตัดสินแทน · ข้อความแจ้ง fallback ไป classifier request แบบคิดเงินบอกแล้วว่า release ถัดไปจะถอด fallback นี้
- **ค่ายาวมากถูกปฏิเสธ** — คำสั่ง Bash ที่ตัวแปรขยายเป็นข้อความยาวมากจะถูก deny พร้อมบอกให้ใช้ค่าสั้นลงหรือใช้ไฟล์ · WebFetch ปฏิเสธ URL ยาวเกิน 2,000 ตัวอักษรก่อนขึ้น permission prompt
- **PowerShell ถามก่อนรันเพิ่มอีกหนึ่งคำสั่ง** — แม้มี rule ระบุชื่อไว้ · ถ้าไม่มีใครตอบจะถูกปฏิเสธ เว้นแต่ rule ทั้ง tool, auto mode หรือ bypass permissions mode อนุญาต
- **Claude in Chrome ไม่อัปโหลดไฟล์ credential บางชนิด** — ให้แนบไฟล์พวกนั้นในหน้าเว็บเอง ดู [[40-claude-in-chrome]]

### 🆕 ใหม่ใน v2.1.328
- **Auto mode สำหรับ Opus 4.6 และ Sonnet 4.6 บน third-party provider** — บน Amazon Bedrock, Google Cloud's Agent Platform, Microsoft Foundry และ Claude apps gateway · session แบบ interactive ที่ไม่ได้ตั้ง permission mode จะเริ่มในโหมดนี้ · plan mode และ Bash prompt ของสองโมเดลนี้ใช้และเสนอ auto mode เหมือนโมเดลรุ่นใหม่ · ปิดทั้งสองอย่างด้วย `disableAutoMode`
- **sandbox ที่เริ่มไม่ได้จะถูกแจ้งตอนคำสั่ง Bash ใน sandbox ถัดไป** — เว้นแต่ตั้ง `sandbox.failIfUnavailable` ไว้ คำสั่งนั้นจะถูกปฏิเสธพร้อมบอกว่า sandbox ปิดอยู่ตลอด session
- **`PermissionRequest` hook ที่ rewrite คำสั่ง shell ให้เป็นคำสั่งที่ถูก exclude จาก sandbox** จะรันคำสั่งนั้นนอก sandbox ดู [[10-hooks]]
- **คำเตือนสำหรับ session ที่ข้าม permission prompt** — ข้อความจาก session แบบนี้อาจถูก cloud session กักไว้แล้วทิ้ง

### 🆕 ใหม่ใน v2.1.330
- **คำสั่ง `rm` ขอ approval มากขึ้น** — ตัวที่เล็งไปที่ root, home, โฟลเดอร์ระดับบนสุด หรือโฟลเดอร์ที่ทำงานอยู่ · ถ้าไม่มีใครตอบได้ (เช่นรันแบบ headless) จะถูกปฏิเสธ

### 🆕 ใหม่ใน v2.1.332
- **`/permissions` ปฏิเสธ rule ที่จะถูกข้ามตอนเริ่มครั้งถัดไป** — เช่น `rm -rf` ที่ไม่มีชื่อ tool — และแสดงเหตุผล
- **session Sonnet 5 / 5.5 บน Bedrock Mantle, Agent Platform และ Foundry เริ่มใน auto mode** — session ใน terminal และ VS Code ที่ถูกย้ายไป Sonnet 5 หรือ 5.5 บน provider เหล่านี้จะเริ่มใน auto mode ถ้ายังไม่ได้ตั้ง mode · ตั้ง `disableAutoMode` เป็น `"disable"` เพื่อหยุด

### 🆕 ใหม่ใน v2.1.335
- **การอนุมัติ computer use มีวันหมดอายุ** — หมดเมื่อไม่ได้ใช้ computer use 2 ชั่วโมง (30 นาทีสำหรับ clipboard และ system shortcut) และหมดเสมอเมื่อครบ 24 ชั่วโมงหลังอนุมัติ
- **การเปิด computer use ใน `/mcp` บน macOS จะถามก่อน** — มี dialog แสดงคำเตือน · คนที่เปิดใช้อยู่แล้วจะไม่ถูกถาม

### 🆕 ใหม่ใน v2.1.336
- **auto mode ตรวจคำสั่ง Bash และ PowerShell มากขึ้น**
- **ตอบ permission prompt ของ agent teammate แบบ in-process ได้จาก Remote Control**

### 🆕 ใหม่ใน v2.1.337
- **รันแบบ headless จะ fail เมื่อ auto mode ตรวจ action ไม่ได้** — `claude -p` และ SDK run จะจบด้วย `is_error: true` และ exit 1 · ตั้ง `CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR=1` เพื่อปิดพฤติกรรมนี้
- **sign-in เข้าองค์กร Enterprise Admin Console ยังคง managed allow rule และ default mode ของเครื่องไว้** — รวมถึง status line และรายชื่อ MCP server ด้วย เว้นแต่ console จะมีของตัวเอง

### 🆕 ใหม่ใน v2.1.339

- **auto mode ถามแทนการปฏิเสธเมื่อ safety check รันไม่ได้** — ทั้งเรื่อง action และ host ใหม่ที่คำสั่งใน sandbox พยายามเข้าถึง
- **ถอดออก: คำถามครั้งเดียวของ auto mode ก่อนอ่านนอก working directory ครั้งแรก** — `permissions.blockReadsOutsideWorkingDirectories` ยังบล็อกการอ่านแบบนั้นได้
- **permission prompt รอถ้ามีข้อความที่ยังไม่ส่ง** — ส่ง ล้าง หรือ stash (Ctrl+S) ก่อนจึงจะตอบได้

### 🆕 ใหม่ใน v2.1.340

- **โหมด accept edits ถามก่อนทุก `mv`** — การรันแบบ headless, background และ scheduled ในโหมดนี้ต้องมี allow rule เช่น `Bash(mv *)`
- **auto mode บล็อก action ของ browser และ simulator จาก MCP server ที่ safety check ตั้งธงไว้** — เช่นการคลิกของ Playwright แม้จะมี rule อนุญาตไว้ก็ตาม

### 🆕 ใหม่ใน v2.1.341

- **คำสั่งใน sandbox ไม่อ่าน login ที่บันทึกไว้ของ SSH, cloud และอื่น ๆ ตาม default อีกต่อไป** — อนุญาตทีละตัวด้วย `sandbox.filesystem.allowRead` หรือทั้งหมดด้วย `sandbox.credentials.preset` เป็น `"none"`
- **auto mode บอกให้ Claude หยุดเฉพาะโปรแกรมที่ตัวเองเริ่ม** — เว้นแต่คุณจะสั่งให้หยุดตัวอื่น
- **Windows: Bash ถามก่อนเขียน ย้าย หรือลบ shortcut (`.lnk`) และไฟล์ระบบ**

### 🆕 ใหม่ใน v2.1.345

- **`permissions.webFetchAllowRulesSkipAsk` (managed)** — Claude ดึงเว็บไซต์ที่คุณอนุญาตไว้ได้โดยไม่ถาม แม้มี rule ที่ให้ถามสำหรับเว็บอื่นทั้งหมด
- **`sandbox.allowManagedExcludedCommandsOnly` (managed)** — ให้เฉพาะ admin เท่านั้นที่ยกเว้นคำสั่งออกจาก sandbox ได้
- **auto mode ไม่รับการอนุมัติจาก hook ของ skill, command และ agent** — hook ใน settings และ plugin ของคุณยังอนุมัติได้
- **auto mode ตรวจคำสั่ง Bash ใน sandbox เหมือนคำสั่งอื่น** — `sandbox.autoAllowBashIfSandboxed` ไม่อนุมัติให้อีกต่อไป และ ask rule ที่ครอบ `Bash` ทั้งหมดจะถามคำสั่งเหล่านี้ด้วย
- **sandbox runtime จาก PATH ของคุณ** — sandbox จะหา `@anthropic-ai/sandbox-runtime` บน PATH · ถ้า Java tool ใช้เครือข่ายไม่ได้ ให้ติดตั้งใหม่ด้วย `--prefix ~/.npm-global`
- **ค่า managed `sandbox` ที่ไม่ถูกต้องไม่ถูกเมินอีกต่อไป (breaking ตั้งแต่ 2.1.283)** — อาจจำกัดคำสั่งหรือทำให้เปิดไม่ขึ้น · `claude doctor` แสดงค่าแบบนี้ส่วนใหญ่

### 🆕 ใหม่ใน v2.1.346

- **`sandbox.allowNewRepositories` (macOS)** — เมื่อเปิด คำสั่งใน sandbox จะ clone หรือสร้าง git repository ภายในโปรเจกต์ได้
- **auto mode ตรวจการแก้ script ที่ hook `PreToolUse` และ `PermissionRequest` ของคุณรันด้วย**
- **โปรแกรม Claude Code เองเป็น read-only ใน sandbox (macOS และ Linux)** — ถ้าโปรเจกต์ติดตั้ง Claude Code หรือ Agent SDK ให้รัน `npm ci` หรืออัปเดต package นั้นนอก sandbox
- **Linux: sandbox เรียก `bwrap` และ `socat` ของระบบ (breaking)** — แม้มีตัวอื่นมาก่อนบน `PATH` · managed `sandbox.bwrapPath` และ `sandbox.socatPath` ใช้เลือกตัวอื่น

### 🆕 ใหม่ใน v2.1.347

- **prompt ให้อนุญาต action ที่ auto mode บล็อก** — แสดงเมื่อ Claude หยุดโดยไม่ได้ทำ action นั้น · สำหรับคำสั่งใน terminal กด `ctrl+x y` เพื่ออนุญาตตลอด หรือ `ctrl+x o` เพื่ออนุญาตครั้งเดียว
- **ตัวตรวจที่ปฏิเสธการ `rm` โฟลเดอร์ home, ทั้งดิสก์ หรือโฟลเดอร์ระบบระดับบนสุด (macOS, Linux และ WSL)** — แม้อยู่ใน script · ไม่ทำงานบน self-hosted runner หรือเมื่อใช้ config folder ชั่วคราว · `PATH` ของ Claude เปลี่ยนเพื่อตัวตรวจนี้: ถ้า Bazel 8 หรือเก่ากว่า rebuild ทุกครั้งที่คุณกับ Claude สลับกันรัน ให้ตั้ง `--action_env=PATH=<your PATH>` และ `--host_action_env=PATH=<your PATH>` ใน config ของมัน
- **Bash allow rule ไม่ครอบคลุมคำสั่งที่ `xargs` รันแล้ว (breaking)** — rule อย่าง `Bash(rm *)` และ `Bash(sed *)` ไม่ครอบคลุมคำสั่งเหล่านั้นเมื่อรันผ่าน `xargs`: จะถามก่อน หรือถูกปฏิเสธใน `claude -p`
- **แอป Agent SDK และ Claude Code GitHub Actions (breaking)** — คำสั่ง Bash แบบ read-only ที่มี shell syntax เช่น `$` หรือวงเล็บ ต้องได้ permission จากแอป หรือมี `Bash` allow rule
- **plan mode ถามคุณบ่อยขึ้นก่อนวางแผน** — ในกรณีที่สิ่งที่คุณต้องการยังไม่ชัดเจน

### 🆕 ใหม่ใน v2.1.348

- **คำสั่งที่มี pipe หรือ `&&` อนุญาตทั้ง session ได้หลัง auto mode บล็อก** — ไม่ใช่แค่ครั้งเดียว
- **Windows: ตัวตรวจที่ปฏิเสธการ `rm` โฟลเดอร์ home** — เมื่อพิมพ์ตรง ๆ ในคำสั่ง Git Bash แต่ไม่ครอบคลุมใน script, `bash -c` หรือ PowerShell
- **`claude -p` และโหมด `dontAsk` รันโปรแกรมโดยตรงเมื่อ rule อนุญาตโปรแกรมนั้นแต่ไม่อนุญาตผ่าน `xargs`** — แทนที่จะเลิกทำ
- **ช่อง note ใน permission prompt ของโหมด screen reader** — เลือกตัวเลือกแล้วกด Tab

### 🆕 ใหม่ใน v2.1.349

- **sandbox ถามเรื่อง network หลังจบ turn** — คำสั่งที่ติดต่อเว็บไซต์ซึ่งยังไม่ได้อนุญาตจะล้มเหลวทันที แล้วมี card ถามหลังจบ turn · `Ctrl+X O` อนุญาตเว็บไซต์นั้นใน session นี้ `Ctrl+X Y` อนุญาตตลอด แล้ว Claude จะลองใหม่
- **`git status`, `git diff` และ `git log` จะถามก่อน เมื่อคุณ trust แค่โฟลเดอร์ย่อยใน repository** — ยกเว้นใน auto mode · ให้ trust โฟลเดอร์บนสุดของ repository หรือใช้ `--add-dir ~` ถ้าโฟลเดอร์นั้นคือ home
- **auto mode ถามคุณเรื่องคำสั่งที่มันบล็อกใน subagent ด้วย** — หลังจาก subagent ทำงานเสร็จ เมื่อเชื่อมต่อกับ Anthropic โดยตรง
- **session แบบ sandbox จะถามก่อนรันคำสั่ง Bash ที่ตั้งค่าตัวแปรนอก sandbox** — ถ้า shell ของคุณอ่านไฟล์ startup อย่าง `.zshenv` ทุกคำสั่ง · ส่วน `claude -p` จะปฏิเสธ
- **path ของ sandbox ที่ลงท้ายด้วยช่องว่าง (macOS, Linux และ WSL)** — `allowRead` และ `allowWrite` เปิดเฉพาะชื่อที่ตรงกันทุกตัวอักษร ให้ลบช่องว่างที่ติดมาโดยไม่ตั้งใจ
- **Windows: auto mode ถือว่าคุณมีงานที่ยังไม่ commit เมื่อ `git` มาจาก Cygwin หรือ MSYS2** — ถ้าต้องการให้ตรวจได้ ให้วาง Git for Windows ไว้เป็นอันดับแรกใน `PATH`

### 🆕 ใหม่ใน v2.1.352

- **กฎ deny และ ask ระดับ parameter เดียวของ MCP tool** — ไฟล์ settings รับกฎแบบ `mcp__github__create_pull_request(repo:acme*)` ได้แล้ว
- **`sandbox.network.allowLocalPorts`** — ให้คำสั่งใน sandbox บน macOS ต่อ localhost port ที่ระบุได้
- **auto mode บล็อก recursive delete ที่ safety check ติดธงแม้มี ask rule ครอบอยู่** — ในที่ที่คุณอนุญาตคำสั่งที่ถูกบล็อกได้ prompt ของ rule จะเปิดขึ้นเมื่อคุณอนุญาตให้ลองใหม่
- **`fetch` และ `https` ของ Node ใน sandbox (macOS และ Linux)** — ถ้าต่อ host ที่อนุญาตไม่ได้ Claude จะถูกบอกให้ลองใหม่ด้วย `NODE_USE_ENV_PROXY=1` ซึ่ง sandbox auto-allow ยอมรับแล้ว

### 🆕 ใหม่ใน v2.1.353

- **`ctrl+x d` ปฏิเสธ site หรือคำสั่งที่ถูกบล็อก** — แล้วไปคำถามถัดไปเลย
- **auto mode เห็นกฎบล็อกของคุณ** — Claude ได้เห็น `permissions.deny`, `autoMode.soft_deny` และ `autoMode.hard_deny` จาก settings ทุก provider จึงชนกฎน้อยลง; ถอดข้อความยาวที่ขึ้นครั้งแรกเมื่อสลับเข้า auto mode
- **dialog folder trust ตอนเปิดสั้นลง** — แสดงแค่โฟลเดอร์หรือ repository ที่จะ trust, คำเตือนเดียว และลิงก์ docs แทนรายการ rules, hooks และไฟล์ settings
- **คำถาม network ของ sandbox** — site ที่ถูกบล็อกแสดงเป็นสองบรรทัดสั้นใต้ call ที่ถูกบล็อก และมีบรรทัดสีเขียวยืนยัน site ที่คุณอนุญาต; "always allow" ของ site สิ้นสุดทันทีเมื่อลบ rule ใน `/permissions` โดยไม่ต้อง restart (session foreground); `/background` ถามก่อนเมื่อคำสั่ง sandbox ที่รันอยู่จะเสีย network access
- **ต้องอนุมัติเมื่อ gateway เปิด `sandbox.autoAllowBashIfSandboxed`** — Claude Code ถามก่อนเมื่อ managed settings ของ gateway เปิดค่านี้
- **ปฏิเสธ `find` ที่ใช้ทั้ง `-prune` และ `-delete`** — ใน Bash tool บน macOS และ Linux เพราะคำสั่งแบบนี้อาจลบไฟล์ในโฟลเดอร์ที่ prune ไว้

### 🆕 ใหม่ใน v2.1.354

- **`sandbox.filesystem.ask`** — path ที่คำสั่งใน sandbox จะเปิดไม่ได้จนกว่าเราจะอนุญาตผ่าน prompt
- **@-mention ไม่รวม symlink บางตัวที่ชี้ออกนอกโปรเจกต์** — ถ้าจะแนบ ให้เพิ่มกฎ `Read` allow ให้ไฟล์ปลายทางที่มันชี้ไป
- **ถอดบรรทัด "Sandbox blocked" เหนือช่องพิมพ์** — site ที่ถูกบล็อกจะแสดงใต้คำสั่งที่ถูกบล็อก และข้อความแจ้งว่า background command จบแล้วจะบอกจำนวนให้
- **prompt ของ sandbox ใน fullscreen คลิกได้** — คลิกตัวเลือกเพื่อตอบได้ นอกเหนือจากกดปุ่ม
- **auto mode สำหรับ session บน Bedrock ที่ย้ายไป Sonnet 5.6** — session ใน terminal และ VS Code จะเริ่มใน auto mode ถ้าไม่ได้ตั้ง mode ไว้ · ตั้ง `disableAutoMode` เป็น `"disable"` เพื่อปิด

### 🆕 ใหม่ใน v2.1.358

- **Windows: auto mode ตรวจ `rm` ที่ไม่ได้ระบุเป้าหมายชัด ๆ** — ใน Git Bash ถ้าเป้าหมายไม่ได้เขียนไว้ตรง ๆ เช่น `cd out && rm -rf *` ตอนนี้ auto mode จะตรวจคำสั่งให้ แทนการถามหรือปฏิเสธ

---

---

## Navigation

- ⬅️ Previous: [[04-keyboard-shortcuts]]
- ➡️ Next: [[06-configuration]]
- 🏠 Index: [[README]]
- 🌐 Other language: [[../en/05-permissions]]
