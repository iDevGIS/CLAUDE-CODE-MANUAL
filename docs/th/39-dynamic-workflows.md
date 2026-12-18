---
title: "Dynamic Workflows & ultracode (เจาะลึก)"
section: 39
lang: th
tags:
  - claude-code
  - workflows
  - ultracode
  - agent-teams
  - deep-dive
aliases:
  - "Dynamic Workflows"
  - "ultracode"
related:
  - "[[13-agent-teams]]"
  - "[[12-subagents]]"
  - "[[31-cost-management]]"
  - "[[41-background-agents]]"
---

# Dynamic Workflows & ultracode (เจาะลึก)

> **เป้าหมาย:** สั่ง agent หลักสิบถึงหลักร้อยตัวจากสคริปต์เดียว — เมื่อไหร่ควรใช้ เขียนยังไง และระวังอะไร

## Dynamic Workflows คืออะไร?

**Dynamic Workflows** คือการ orchestrate subagent **หลักสิบถึงหลักร้อยตัว** แบบ deterministic จากสคริปต์ JavaScript ไฟล์เดียว — จะ fan-out, ต่อเป็น pipeline, รันเป็น parallel stage, หรือวน loop-until-done ก็ได้ ต่างจากการ spawn subagent ทีละตัวตรงที่ *สคริปต์* เป็นตัวกำหนดลำดับงาน ไม่ใช่ปล่อยให้โมเดลตัดสินใจเองระหว่างทาง ตัว Workflow รันเบื้องหลัง (background) แล้วรายงานกลับมาเมื่อเสร็จ

**เหมาะกับ:**

- กวาดรีวิวให้ครบทั้งโปรเจกต์ (หา issue → verify แบบ adversarial)
- Migration ใหญ่ (ค้นหาจุดที่ต้องแก้ → แปลงทีละจุดใน worktree → verify)
- Deep research แบบ fan-out หลายสิบหัวข้อพร้อมกัน
- งานอะไรก็ตามที่ context window เดียวเก็บไม่ไหว

**ไม่เหมาะกับ:** งานง่าย ๆ — session เดียวหรือ subagent ตัวเดียวถูกกว่าและง่ายกว่าเสมอ

## เปิดใช้ยังไง

- พิมพ์ keyword **`ultracode`** ลงในพรอมป์ต (ขึ้นไฮไลต์สีม่วง) — เปลี่ยนชื่อมาจาก `workflow` ตั้งแต่ v2.1.160 คำว่า "workflow" เดี่ยว ๆ **ไม่ trigger แล้ว**
- หรือพิมพ์เป็นภาษาคนก็ได้ เช่น "run a workflow"
- กด **Backspace** ทันทีหลังพิมพ์ keyword = ยกเลิกการ trigger
- ปิด/เปิด keyword ได้ที่ `/config` → สวิตช์ **"Workflow keyword trigger"**
- `/effort ultracode [on|off]` (หรือกด **Tab** ใน slider ของ `/effort`) = เปิด/ปิด Ultracode — ตั้งแต่ v2.1.284 เป็น toggle แยกของตัวเอง ไม่บังคับ effort เป็น xhigh แล้ว และเปิดค้างได้ที่ effort ทุกระดับ

## โครงสคริปต์

สคริปต์เป็น **JavaScript ธรรมดา (ไม่ใช่ TypeScript)** ต้องเริ่มด้วย `export const meta = { name, description, phases }` ที่เป็น **literal ล้วน** (ห้ามมีการคำนวณ) จากนั้นใช้ hook เหล่านี้ได้:

| Hook | ทำอะไร |
|------|--------|
| `agent(prompt, opts)` | spawn subagent 1 ตัว — `opts` มี `label`, `phase`, `schema` (JSON Schema → คืน object ที่ validate แล้ว), `model`, `effort`, `isolation: 'worktree'` (ได้ git worktree ของตัวเอง ไว้แก้ไฟล์ขนานกัน), `agentType` |
| `parallel([...thunks])` | รันพร้อมกันแล้ว **รอครบทุกตัว** (barrier) — thunk ที่ fail คืนค่า `null` |
| `pipeline(items, stage1, stage2, ...)` | แต่ละ item ไหลผ่าน stage ของตัวเองอิสระ **ไม่มี barrier ระหว่าง stage** — ตัวเลือกแรกสำหรับงานหลาย stage |
| `phase(title)` / `log(message)` | จัดกลุ่มความคืบหน้า / ส่งข้อความ progress |
| `args` | input ที่ส่งเข้ามาให้ workflow |
| `budget` | ตัวช่วยงบ token — `budget.total`, `budget.remaining()` |

> ⚠️ **ใช้ `Date.now()` / `Math.random()` ในสคริปต์ไม่ได้** — สองตัวนี้ทำให้การ resume แบบ deterministic พัง

**ตัวอย่าง — review 2 phase: หาแบบขนาน แล้ว verify ทีละ finding**

```js
export const meta = {
  name: 'review-sweep',
  description: 'Parallel finders, then adversarial verify per finding',
  phases: ['find', 'verify'],
};

// Phase 1 — fan-out finders (parallel = barrier: waits for all)
phase('find');
const modules = args.modules ?? ['auth', 'payments', 'api'];
const found = await parallel(modules.map((m) => () =>
  agent(`Review the ${m} module for correctness bugs. Report file:line and a one-line description per finding.`, {
    label: `find-${m}`,
    phase: 'find',
    schema: {
      type: 'object',
      properties: { findings: { type: 'array', items: { type: 'string' } } },
      required: ['findings'],
    },
  })
));

// Phase 2 — each finding flows through verify on its own (no barrier)
phase('verify');
const findings = found.filter(Boolean).flatMap((r) => r.findings); // failed finders resolved to null
log(`Verifying ${findings.length} findings — budget left: ${budget.remaining()}`);

const results = await pipeline(findings, (f) =>
  agent(`Try to DISPROVE this finding; confirm only if reproducible from the code: ${f}`, {
    phase: 'verify',
    schema: {
      type: 'object',
      properties: { confirmed: { type: 'boolean' }, reason: { type: 'string' } },
      required: ['confirmed', 'reason'],
    },
  })
);

log(`Done — ${results.filter((r) => r && r.confirmed).length} confirmed issues`);
```

## แพตเทิร์นหลัก

| แพตเทิร์น | สูตร |
|-----------|------|
| **Fan-out** | แตกงานเป็น N ชิ้น → `parallel(items.map((x) => () => agent(...)))` — รอครบทุกตัวก่อนไปต่อ |
| **Pipeline** | `pipeline(items, find, fix, verify)` — แต่ละชิ้นไหลไป stage ถัดไปทันทีที่เสร็จ ไม่ต้องรอเพื่อน |
| **Adversarial verify** | ส่งผลจาก agent "ผู้หา" ให้ agent ตัวใหม่พยายาม **หักล้าง** — เหลือเฉพาะ finding ที่ยืนยันได้จริง |
| **Loop-until-done** | วน `while` เรียก `agent()` ซ้ำ จนผลลัพธ์ (validate ผ่าน `schema`) บอกว่าผ่านเงื่อนไขแล้ว |

## ดูความคืบหน้า

- Workflow รันเบื้องหลัง — ใช้ session ต่อได้ตามปกติ เสร็จแล้วมันรายงานเอง
- `/workflows` — ดู progress สด ในหน้า agent detail กด `f` เพื่อ filter ตามสถานะ (v2.1.186)
- **ขนาด workflow** — setting "Dynamic workflow size" ใน `/config` กำหนดแนวโน้มขนาด workflow (จำนวน agent เล็ก/กลาง/ใหญ่) เป็น guideline ไม่ใช่เพดานบังคับ (v2.1.202)
- **Resume ได้:** แก้สคริปต์แล้วสั่งรันต่อจาก run ID เดิม — agent call ที่เสร็จไปแล้ว replay จาก cache ไม่เผา token ซ้ำ (นี่คือเหตุผลที่ `Date.now()` / `Math.random()` ถูกห้าม)

## ข้อจำกัด & ค่าใช้จ่าย

> ⚠️ **อ่านก่อนกดรัน**
>
> - Agent ที่รันพร้อมกันถูก cap ราว ๆ **min(16, จำนวน CPU core − 2)** ต่อ workflow — ตัวที่เกินเข้าคิวรอ
> - เพดานตลอดอายุของ run เดียว: **1,000 agents**
> - Workflow spawn agent เป็นสิบเป็นร้อยตัว → **token คูณเร็วมาก** — เริ่มจากชุดเล็ก ๆ ก่อน คอยเช็ค `/usage` และเลือก `pipeline()` แทนการเพิ่ม stage แบบ barrier โดยไม่จำเป็น

## ใช้คู่กับ

- [[13-agent-teams]] — ทีม agent แบบโต้ตอบที่แชร์ task list และให้โมเดลประสานกันเอง เหมาะกับงานที่ต้อง "คุยกัน" ส่วน workflow เหมาะกับงานปริมาณมากที่กำหนดลำดับล่วงหน้าได้
- [[41-background-agents]] — งานเบื้องหลังรูปแบบอื่นของ Claude Code (workflow เองก็เป็น background run แบบหนึ่ง)

### 🆕 ใหม่ใน v2.1.219

- **ขนาด default เป็น "medium" แล้ว** — dynamic workflow ตั้งเป้าใช้ agent ไม่เกิน ~15 ตัวโดย default; เปลี่ยนขนาด (หรือปลดเป็น unrestricted) ได้ที่ **Dynamic workflow size** ใน `/config` หรือตั้งผ่าน settings key ใหม่ `workflowSizeGuideline` จาก settings ไฟล์ไหนก็ได้ (ระหว่างที่ตั้งไว้ แถวใน `/config` จะถูกซ่อน)
- **status line บอกขนาด** — status line ของ workflow ที่กำลังรันแสดงขนาด default ปัจจุบัน พร้อมชี้ไปที่ `/config`

### 🆕 ใหม่ใน v2.1.229

- **หน่วงเวลา agent พี่น้องเพื่อใช้ prompt cache** — ตอน fan-out ระบบจะทยอยปล่อย agent พี่น้องที่ใช้ prompt prefix เดียวกัน เพื่อให้ตัวหลัง ๆ อ่าน prefix จาก cache แทนที่จะจ่ายค่า token ซ้ำ; ปิดพฤติกรรมนี้ด้วย `CLAUDE_CODE_WORKFLOW_PREFIX_STAGGER_MS=0`
- **นับ CPU ตามลิมิตของ container แล้ว** — เมื่อรันใน container ที่จำกัด CPU เพดานจำนวน agent ที่รันพร้อมกันจะยึดลิมิต CPU ของ container แทนจำนวนคอร์ของเครื่อง host

### 🆕 ใหม่ใน v2.1.248

- **Workflow tool กิน prompt น้อยลง** — คำอธิบายของ tool เหลือราว 1K token จากเดิม 5.7K โดยย้าย reference สำหรับเขียนสคริปต์ไปไว้ใน skill `workflow-authoring` ที่มากับตัว ให้ Claude โหลดก่อนลงมือเขียนสคริปต์ workflow

### 🆕 ใหม่ใน v2.1.269

- **`CLAUDE_CODE_WORKFLOW_MAX_CONCURRENT_AGENTS`** — ดันเพดานจำนวน agent ที่รันพร้อมกันต่อหนึ่ง run ขึ้นได้ (1–256) เหมาะกับงาน fan-out ที่คอขวดอยู่ที่ inference ไม่ใช่ CPU ดู [[23-environment-variables]]

### 🆕 ใหม่ใน v2.1.271

- **ชน usage limit แล้ว workflow พักแทนที่จะทิ้ง agent** — dynamic workflow ที่ชนเพดานการใช้งานจะรอ แล้วทำงานต่อเองเมื่อเพดานรีเซ็ต
- **ขนาด workflow default เล็กลง** — แพลน Pro ใช้ค่า default เป็น small และไกด์ไลน์ขนาด medium ลดจาก 15 agent เหลือ 10

### 🆕 ใหม่ใน v2.1.296

- **`CLAUDE_CODE_WORKFLOW_SUBAGENT_MODEL`** — ให้ทุก agent ใน workflow รันบนโมเดลเดียว ขณะที่ subagent อื่นยังใช้โมเดลของตัวเอง ดู [[23-environment-variables]]

### 🆕 ใหม่ใน v2.1.333

- **หยุด agent ตัวเดียวใน workflow** — Claude หยุด agent ที่กำลังรันอยู่ตัวหนึ่งของ workflow ได้ ขณะที่ตัวอื่นยังทำงานต่อ

### 🆕 ใหม่ใน v2.1.345

- **รัน workflow ที่ล้มเหลวหรือถูกหยุดต่อได้** — กด `p` ใน `/workflows` · agent ที่เสร็จไปแล้วจะไม่รันซ้ำ

### 🆕 ใหม่ใน v2.1.353

- **workflow ไปต่อเองหลัง restart ใน cloud และ Remote Control session** — และ workflow ที่ resume จะไม่รัน agent ที่เสร็จไปแล้วแบบไม่เรียงลำดับซ้ำอีก

---

---

## Navigation

- ⬅️ Previous: [[38-cheat-sheet]]
- ➡️ Next: [[40-claude-in-chrome]]
- 🏠 Index: [[README]]
- 🌐 Other language: [[../en/39-dynamic-workflows]]
