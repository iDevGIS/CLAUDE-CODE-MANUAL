---
title: "การตั้งค่า (Configuration)"
section: 6
lang: th
tags:
  - claude-code
  - configuration
  - settings
aliases:
  - "การตั้งค่า"
related:
  - "[[05-permissions]]"
  - "[[07-claude-md]]"
  - "[[23-environment-variables]]"
---

# การตั้งค่า (Configuration)

### ประโยชน์และ Use Cases

> **ทำไมต้องตั้งค่า?**
>
> การตั้งค่าช่วยให้ Claude Code **ทำงานตรงกับวิธีการทำงานของคุณและทีม** โดยไม่ต้องบอกซ้ำทุกเซสชัน ตั้งครั้งเดียว ใช้ได้ตลอด

**Use Cases:**

| สถานการณ์ | การตั้งค่า | ผลลัพธ์ |
|----------|----------|--------|
| **ทีม 10 คน ต้องการมาตรฐานเดียวกัน** | `.claude/settings.json` (commit ร่วมกับ Git) | ทุกคนในทีมใช้ Permission, Hooks, MCP เหมือนกัน ไม่ต้องตั้งค่าเอง |
| **คนเดียวชอบโหมด Vim** | `~/.claude/settings.json` | ตั้งค่าส่วนตัว ไม่กระทบคนอื่น ใช้ได้ทุกโปรเจกต์ |
| **โปรเจกต์นี้ต้องใช้ Node 20 เฉพาะ** | `.claude/settings.local.json` | ตั้งค่าเฉพาะโปรเจกต์ gitignored ไม่ปนกับคนอื่น |
| **องค์กรต้องการล็อก Policy** | Managed settings | IT ตั้งค่าให้ทุกคนในองค์กร ห้าม Override |
| **ต้องการให้ Claude รัน Lint อัตโนมัติ** | `hooks.PostEdit` | ทุกครั้งที่ Claude แก้ไฟล์ Lint จะรันอัตโนมัติ |
| **ต้องการเชื่อมต่อ Slack/Notion** | `mcpServers` | Claude เข้าถึง Slack, Notion ได้โดยตรง |
| **ต้องการใช้ Opus สำหรับโปรเจกต์สำคัญ** | `model: "claude-opus-5"` | ล็อกโมเดลเฉพาะโปรเจกต์ |

### ลำดับชั้นของการตั้งค่า (จากสูงไปต่ำ)

1. **Managed** - ระดับระบบ (IT deploy) มีผลกับผู้ใช้ทั้งหมด
2. **User** (`~/.claude/`) - ส่วนตัว ใช้ได้ทุกโปรเจกต์
3. **Project** (`.claude/`) - แชร์ผ่าน Git กับทีม
4. **Local** (`.claude/settings.local.json`) - ส่วนตัวเฉพาะโปรเจกต์ (gitignored)

### ไฟล์ตั้งค่า

| ไฟล์ | ขอบเขต |
|-----|--------|
| `~/.claude/settings.json` | ตั้งค่าส่วนตัวทั่วไป |
| `.claude/settings.json` | ตั้งค่าโปรเจกต์ (commit ร่วมกับทีม) |
| `.claude/settings.local.json` | ตั้งค่าโปรเจกต์ส่วนตัว (gitignored) |

### ตัวอย่าง settings.json

```json
{
  "theme": "dark",
  "model": "claude-opus-5",
  "effort": "high",
  "autoMemoryEnabled": true,

  "permissions": {
    "defaultMode": "acceptEdits",
    "allow": [
      "Bash(npm run *)",
      "Bash(git *)",
      "Read",
      "Edit"
    ],
    "deny": [
      "Bash(rm -rf *)"
    ]
  },

  "mcpServers": {
    "puppeteer": {
      "command": "npx",
      "args": ["-y", "@anthropic-ai/puppeteer-mcp"]
    }
  },

  "env": {
    "NODE_ENV": "development"
  },

  "additionalDirectories": [
    "../shared-lib"
  ]
}
```

### การตั้งค่าสำคัญ

| คีย์ | อธิบาย |
|-----|--------|
| `theme` | ธีม UI (light/dark) |
| `model` | โมเดลที่ใช้ |
| `effort` | ระดับ Effort |
| `autoMemoryEnabled` | เปิด/ปิด Auto Memory |
| `permissions.defaultMode` | โหมด Permission เริ่มต้น |
| `permissions.allow/ask/deny` | กฎสิทธิ์เครื่องมือ |
| `mcpServers` | ตั้งค่า MCP Servers |
| `hooks` | ตั้งค่า Hooks |
| `env` | ตัวแปรสภาพแวดล้อม |
| `additionalDirectories` | ไดเรกทอรีเพิ่มเติม |
| `enabledPlugins` | Plugins ที่เปิดใช้ |
| `codeIntelligence` | เปิด/ปิด Code Intelligence |
| `claudeMdExcludes` | ข้าม CLAUDE.md บางไฟล์ |

### โมเดลที่เลือกได้ (ใหม่สุด → ถูกสุด)

| โมเดล | id | จุดเด่น |
|-------|-----|--------|
| **Fable 5.2** | `claude-fable-5-2` | **default Fable ตัวใหม่** (ตั้งแต่ Claude Code **2.1.321**); context **1M**; ราคา **$8/$40 ต่อ Mtok** + **cache read $0.20 ต่อ Mtok** — เก่งที่สุดที่เปิดให้ใช้ทั่วไป เหมาะกับงานคิดหนักสุด, context ใหญ่ และงาน agentic |
| **Fable 5.1** | `claude-fable-5-1` | default Fable ตัวก่อน (Claude Code **2.1.257–2.1.320**); context **1M**; ราคา **$10/$50 ต่อ Mtok** + **cache read $0.25 ต่อ Mtok** · ค่าที่เคยเลือก Fable 5.1 ไว้จะย้ายไป `fable` — ใช้ `/model claude-fable-5-1` เพื่อสลับกลับ |
| **Fable 5** | `claude-fable-5` | โมเดล **Mythos-class** default Fable รุ่นก่อนหน้านั้น (มาใน Claude Code **2.1.170**) มาพร้อม **context window 1M token เป็นค่าเริ่มต้น** |
| **Opus 5.6** | `claude-opus-5-6` | **default Opus ตัวใหม่**บนแผนและ provider ส่วนใหญ่ (ตั้งแต่ Claude Code **2.1.354**); context **1M**; ราคา **$4/$20 ต่อ Mtok**; effort เริ่มที่ **medium** |
| **Opus 5.5** | `claude-opus-5-5` | default Opus ตัวก่อน (Claude Code **2.1.280–2.1.353**; บน Enterprise ยังเป็น default อยู่ตอนนี้); context **1M**; ราคา **$4/$20 ต่อ Mtok** + **cache read $0.20 ต่อ Mtok** · ค่าที่เคยเลือก Opus 5.5 ไว้จะย้ายไป 5.6 — ใช้ `/model claude-opus-5-5` เพื่อสลับกลับ |
| **Opus 5** | `claude-opus-5` | default Opus ตัวก่อน (Claude Code **2.1.219–2.1.278**); context **1M**; fast mode ราคา **$10/$50 ต่อ Mtok** |
| **Opus 4.8** | `claude-opus-4-8` | เรือธง **Opus** ตัวก่อน; coding และวิเคราะห์บั๊กซับซ้อนเก่งสุด; default เป็น **high effort** กับงานหนัก |
| **Sonnet 5.6** | `claude-sonnet-5-6` | **default Sonnet ตัวใหม่**บนแผนและ provider ส่วนใหญ่ (ตั้งแต่ Claude Code **2.1.354**); context **1M**; ราคา **$2/$10 ต่อ Mtok**; effort เริ่มที่ **medium** |
| **Sonnet 5.5** | `claude-sonnet-5-5` | default Sonnet ตัวก่อน (Claude Code **2.1.284–2.1.353**); context **1M**; ราคา **$2/$10 ต่อ Mtok** + **cache read $0.10 ต่อ Mtok** (ตัวเลขค่าใช้จ่ายของ Claude Code ใช้ค่านี้ตั้งแต่ 2.1.296; เดิม $0.20) |
| **Sonnet 5** | `claude-sonnet-5` | default Sonnet ตัวก่อน (Claude Code **2.1.197–2.1.283**); สมดุล เร็ว, context **1M native** ($2/$10 ต่อ Mtok — เป็นราคา standard ตั้งแต่ 2.1.243) |
| **Haiku 5.5** | `claude-haiku-5-5` | **default Haiku ตัวใหม่**บน Anthropic API (ตั้งแต่ Claude Code **2.1.293**); context **1M**; ราคา **$0.10/$0.50 ต่อ Mtok** ($0.50/$2.50 สำหรับ prompt เกิน 100K) — เร็วสุด ถูกสุด; สำหรับงานง่าย/boilerplate |
| **Haiku 4.5** | `claude-haiku-4-5` | default Haiku ตัวก่อน |

> หมายเหตุ: Fast mode ใช้กับ **Opus 5 และ Opus 4.8** (ถอด Opus 4.7 ออกจาก fast mode ใน 2.1.219; fast mode ของ Opus 4.8 ถูก deprecate ตั้งแต่ 30 ต.ค. 2026 และจะถูกถอด 30 พ.ย. 2026 — ย้ายไป Opus 5.5) · ตั้งแต่ 2.1.354 Opus 5.6 ใช้ fast mode ได้บน Agent Platform (Vertex) ของ Google Cloud และ Claude Models on Google Cloud (Anthropic managed) — Fable 5.2 คือโมเดลที่เก่งที่สุดโดยรวม ส่วน Opus 5.6 คือ **default Opus** ตัวปัจจุบัน

### 🆕 Settings ใหม่ใน v2.1.191

- `fallbackModel` — กำหนด fallback ได้สูงสุด 3 รุ่น ลองตามลำดับเมื่อรุ่นหลัก overload/ใช้ไม่ได้
- `availableModels` + `enforceAvailableModels` (managed) — allowlist รุ่นที่เลือกได้; เมื่อ enforce แม้แต่ Default ก็ fall back เป็นรุ่นแรกที่อนุญาต และ user/project ขยายรายการเองไม่ได้
- `requiredMinimumVersion` / `requiredMaximumVersion` (managed) — ไม่ให้เปิดถ้าเวอร์ชัน Claude Code อยู่นอกช่วงที่กำหนด
- `respondToBashCommands` — กำหนดว่า output ของ `!` จะถูกตอบอัตโนมัติไหม (ค่าเริ่มต้น true)
- `language` — ล็อกภาษาที่ใช้ตั้งชื่อ session
- `attribution.sessionUrl` — ตัดลิงก์ session ของ claude.ai ออกจาก commit/PR
- `disableBundledSkills` — ซ่อน bundled skills/workflows/คำสั่ง built-in
- `teammateMode: "iterm2"`, `footerLinksRegexes`, `wheelScrollAccelerationEnabled` — ตัวเลือก terminal/UX
- `sandbox.credentials` — กันคำสั่งใน sandbox อ่านไฟล์ credential / secret env var
- `sandbox.allowAppleEvents` — เปิดให้คำสั่งใน sandbox ส่ง Apple Events ได้ (macOS)

### 🆕 ใหม่ใน v2.1.198

- **Org default models** — แอดมินตั้งโมเดล default ขององค์กรจาก console ได้; ขึ้นเป็น "Org default" (หรือ "Role default") ใน `/model` จนกว่าคุณจะเลือกเอง
- **Stream watchdog เปิดเป็นค่าเริ่มต้น** — สตรีมที่เงียบเกิน 5 นาทีจะถูกยกเลิกแล้ว retry อัตโนมัติ; ปิดด้วย `CLAUDE_ENABLE_STREAM_WATCHDOG=0`

### 🆕 ใหม่ใน v2.1.208

- `axScreenReader` — เปิดโหมด screen reader (แสดงผลเป็น plain text); เหมือนใช้ `claude --ax-screen-reader` หรือ `CLAUDE_AX_SCREEN_READER=1`
- `vimInsertModeRemaps` — map ปุ่มสองตัวติดกันในโหมด insert ของ vim (เช่น `jj`) ให้เป็น Escape

### 🆕 ใหม่ใน v2.1.216

- `sandbox.filesystem.disabled` — ปิดเฉพาะการแยก filesystem ของ sandbox โดยยังคุมการออกเน็ต (network egress) ตามเดิม

### 🆕 ใหม่ใน v2.1.217

- `emojiCompletionEnabled` — autocomplete emoji shortcode ในช่องพิมพ์ prompt: พิมพ์ `:heart:` เพื่อแทรก ❤️ หรือพิมพ์บางส่วนเช่น `:hea` เพื่อดูตัวเลือก; ตั้ง `false` เพื่อปิด

### 🆕 ใหม่ใน v2.1.218

- **Server-managed settings ถามน้อยลง** — toggle ฟีเจอร์/ค่าใช้จ่ายแบบไม่มีพิษภัยที่องค์กร push มา จะไม่ trigger prompt ขออนุมัติ settings อีกแล้ว

### 🆕 ใหม่ใน v2.1.219

- **Claude Opus 5** (`claude-opus-5`) — **default Opus ตัวใหม่**: context 1M และ fast mode ราคา $10/$50 ต่อ Mtok; fast mode ตอนนี้ใช้กับ Opus 5 และ Opus 4.8 (ถอด Opus 4.7 ออกจาก fast mode แล้ว)
- `sandbox.network.strictAllowlist` — ปฏิเสธ host ที่ไม่อยู่ใน allowlist ของคำสั่งใน sandbox ทันทีโดยไม่ถาม
- `workflowSizeGuideline` — ตั้ง guideline ขนาด Dynamic workflow จาก settings ไฟล์ไหนก็ได้; ระหว่างที่ตั้งไว้ แถวนี้ใน `/config` จะถูกซ่อน

### 🆕 ใหม่ใน v2.1.221

- **`sandbox.credentials` มี `mode: "mask"` แล้ว** (Linux และ WSL) — แทนที่จะปฏิเสธการอ่านไปเลย คำสั่งใน sandbox จะได้อ่านไฟล์ credential ฉบับ **sentinel** ส่วนค่าจริงถูก sandbox proxy สลับกลับเข้าไปตอนส่งออก (egress); เลือก mask ทั้งไฟล์ หรือเฉพาะช่วงที่ regex `extract` จับได้ก็ได้ — บน macOS การ mask ไฟล์จะถอยไปเป็น `deny`

### 🆕 ใหม่ใน v2.1.222

- **auto-start ของ Remote Control ตั้งได้เฉพาะ user scope** — settings ระดับ repo (`.claude/settings.json` และ `.claude/settings.local.json`) **เปิด** auto-start ของ Remote Control ไม่ได้อีกแล้ว (ยัง **ปิด** ได้อยู่); ถ้าจะเปิดต้องตั้งที่ user scope ผ่าน `/config`

### 🆕 ใหม่ใน v2.1.223

- **wildcard ระดับ owner สำหรับนโยบาย marketplace** — managed settings `strictKnownMarketplaces` และ `blockedMarketplaces` รับค่าแบบ `"owner/*"` แล้ว เขียนบรรทัดเดียวก็อนุญาต/บล็อก marketplace repo ทั้งหมดใต้ GitHub org นั้นได้
- **`modelOverrides` ข้าม key ที่ไม่รู้จัก** — key ที่ไม่ใช่ model ID ของ Anthropic จะไม่ถูกตีความเป็น canonical model ID ของ session อีกต่อไป แต่ถูกข้ามไปตามที่เอกสารระบุไว้
- **`env` ของ admin merge ทีละ key** — managed settings ที่ส่งมาจาก server ไม่ล้มบล็อก `env` ของ `managed-settings.json` บนเครื่องหรือ MDM profile อีกแล้ว ทั้งสองฝั่ง merge กันทีละ key

### 🆕 ใหม่ใน v2.1.224

- **ตัวเลือก mask credential ของ sandbox เพิ่ม** — `extract` คู่กับ `onExtractNoMatch` สำหรับค่า env ที่มีโครงสร้าง, `decode: "jwt"` คู่กับ `maskClaims` สำหรับ mask ราย claim ของ JWT และ `awsPairs` / `sigv4` สำหรับเซ็น AWS SigV4 ใหม่หลังสลับค่า ทั้งหมดนี้ต้องเปิด `network.tlsTerminate` และมีผลเฉพาะเมื่อตั้งใน user settings, managed settings หรือ `--settings` เท่านั้น
- **`crossSessionInbound` และ `dialogExpiry`** — ข้อความข้าม session ที่ส่ง **เข้า** session ซึ่งรันแบบ bypass permission จะถูกกักไว้รออนุมัติจากเราก่อน ส่วนข้อความที่ส่ง **ออกไปยัง** session อื่นจะถูกส่งให้อัตโนมัติ
- **prompt อนุมัติ managed settings ไม่ถามซ้ำแล้ว** — ถ้า settings ขององค์กรไม่เปลี่ยน prompt อนุมัติจะไม่โผล่ซ้ำหลัง login ใหม่หรือสลับ organization

### 🆕 ใหม่ใน v2.1.232

- **`/config` มีแถว "Dialog expiry" และ "Messages from your other sessions"** — ตั้งค่า `dialogExpiry` และ `crossSessionInbound` จาก `/config` ได้แล้ว โดยข้อความข้าม session ที่ส่งเข้ามาเลือกได้ว่าจะรับ (accept) / กักไว้ (hold) / ปฏิเสธ (refuse)
- **`additionalMarketplaces` และ `allowedMarketplaces`** — เป็น alias ที่อ่านง่ายกว่าของ `extraKnownMarketplaces` และ `strictKnownMarketplaces` ใช้ได้แล้ว
- **`blockedMarketplaces` แบบ url บล็อกตอน git clone ด้วย** — entry แบบ url ในนโยบายองค์กรที่ชี้ไป repo URL ตรง ๆ ยังบล็อก URL นั้นอยู่ แม้ CLI จะจัดว่าเป็นการ git clone
- **dialog อนุมัติ managed settings ชัดขึ้น** — แสดง URL ของ endpoint, ใช้ถ้อยคำที่ชัดขึ้นกับการเปลี่ยนที่แตะแค่ telemetry, ข้ามตัวเลือก OpenTelemetry ทั่ว ๆ ไป และบังคับให้กดอนุมัติเมื่อ server สั่ง override binary ของ sandbox (`sandbox.bwrapPath`, `sandbox.socatPath`, `sandbox.ripgrep`)

### 🆕 ใหม่ใน v2.1.233

- **`modelOverrides` ปิด diagnostic เรื่อง model ที่ไม่รู้จักได้** — เมื่อยิง request ด้วย model ID ที่ Claude Code ไม่รู้จัก print mode จะเขียนบรรทัด `[claude-code:unrecognized_model]` ลง stderr; แมป ID นั้นไว้ใน `modelOverrides` แล้วข้อความจะหายไป

### 🆕 ใหม่ใน v2.1.234

- **"Continue automatically at usage limit"** — Claude Code จะทำงาน session ต่อให้อัตโนมัติเมื่อ usage limit ของ claude.ai รีเซ็ต; ปิดได้ที่แถวนี้ใน `/config`
- **ถอด "Default teammate model" ออกจาก `/config`** — teammate ใน agent team จะใช้โมเดลเดียวกับ leader เว้นแต่ตอน spawn ระบุโมเดลไว้เอง ดูที่ [[13-agent-teams]]
- **badge ของ GitLab merge request** — repo ที่มี remote เป็น GitLab และ login `glab` CLI ไว้แล้ว จะเห็น `MR !N` ที่ footer และ statusline พร้อมสถานะ draft / pending / green

### 🆕 ใหม่ใน v2.1.235

- **setting `spellcheck`** — setting เสริมที่ขีดเส้นใต้คำสะกดผิดในช่องพิมพ์ prompt ระหว่างที่เราพิมพ์ โดยใช้ `aspell`, `hunspell` หรือ `ispell` ที่ติดตั้งไว้ในเครื่องอยู่แล้ว

### 🆕 ใหม่ใน v2.1.237

- **output style "Concise" ที่มีมาให้ในตัว** — output style สำเร็จรูปที่ทำให้ Claude ตอบด้วยผลลัพธ์ก่อน ตัดคำเกริ่นและการบรรยายระหว่างทางออก แต่ยังทำงานละเอียดเท่าเดิม เลือกได้ที่หัวข้อ **Output style** ใน `/config`

### 🆕 ใหม่ใน v2.1.238

- **setting `keybindingFlavor`** — ตั้งเป็น `"readline"` เพื่อให้ `Ctrl+W` ในช่อง prompt ลบย้อนกลับไปจนถึงช่องว่างก่อนหน้า เหมือนใน Bash ส่วนค่าเริ่มต้น `"classic"` ยังเหมือนเดิมทุกอย่าง ดูที่ [[04-keyboard-shortcuts]]

### 🆕 ใหม่ใน v2.1.243

- **setting `modelPicker`** — จัดรายการใน `/model` picker เองได้ เป็นลิสต์โมเดลเรียงลำดับพร้อมป้ายชื่อ (สะกด id แบบไหนก็ได้ รวมถึง id ของ Vertex/Bedrock) จะเอาไปต่อท้ายหรือแทนที่ lineup ในตัวก็ได้
- **setting `promptCacheTtl` / `subagentPromptCacheTtl`** — ผู้ใช้ API key และ cloud provider ตั้ง prompt cache ของบทสนทนาหลักเป็น 1 ชั่วโมง โดยให้ subagent อยู่ที่ 5 นาทีตามเดิมได้
- **managed setting `modelPricing`** — องค์กรใส่เรตราคาต่อโมเดลตามสัญญาและตัวคูณส่วนลดได้ แล้ว `/cost`, status line และตัวเลข cost ใน telemetry จะใช้เรตนั้นแทนราคา list ดูที่ [[31-cost-management]]
- **ราคา $2/$10 ต่อ Mtok ของ Sonnet 5 เป็นราคา standard แล้ว** — `/model` picker และ skill `claude-api` ที่มากับตัว เลิกแสดงเป็นราคาโปรโมชันแบบจำกัดเวลา

### 🆕 ใหม่ใน v2.1.247

- **setting `feedbackDrafts`** — ปิดไม่ให้ Claude ร่างรายงาน feedback (ผ่านเครื่องมือ `SendFeedback`) ที่ร่างไว้ให้เราตรวจแล้วส่งจาก `/feedback` ดู [[03-slash-commands]]
- **`spinnerTipsOverride` รับ entry แบบละเอียดขึ้น** — ใส่ entry แบบ `{id, text, cooldownSessions, priority}`, path `tipsFile` และ `label` ได้ องค์กรเลยหมุน tip ของตัวเองสลับกับ tip ในตัวได้

### 🆕 ใหม่ใน v2.1.248

- **setting `desktopSessionCleanupPeriodDays`** — การเก็บกวาด transcript จะไม่ลบ session ที่เขียนโดย Claude Desktop ตราบที่ยังอยู่ในแอป (เว้นแต่ policy องค์กรคุม retention เอง); setting นี้กำหนดเพดานว่าข้อยกเว้นนั้นอยู่ได้นานกี่วัน

### 🆕 ใหม่ใน v2.1.251

- **`env` ระดับ project ตั้งที่อยู่ config/temp ไม่ได้แล้ว** — `CLAUDE_CONFIG_DIR`, `CLAUDE_CODE_TMPDIR` และ `TMPDIR`/`TMP`/`TEMP` ที่ตั้งใน block `env` ของ `.claude/settings.json` ระดับ project จะถูกเมิน — ให้ไปตั้งใน shell, user settings หรือ managed settings แทน
- **Enterprise แบบ seat-based ได้ Opus 5 เป็น default** — โมเดลเริ่มต้นของ Enterprise subscription แบบ seat-based เปลี่ยนเป็น Opus 5 เท่าเทียมกับแผนพรีเมียมอื่น

### 🆕 ใหม่ใน v2.1.257

- **Claude Fable 5.1** (`claude-fable-5-1`) — **default Fable ตัวใหม่**: context 1M, ราคา **$10/$50 ต่อ Mtok** และ **cache read $0.25 ต่อ Mtok** · session ผ่าน Claude apps gateway ยัง resolve alias `fable`/`best` เป็น Fable 5 ไปก่อนจนกว่า gateway จะรองรับ 5.1 — เลือก Fable 5.1 ใน `/model` เองได้
- **settings `timeFormat` + `timeZone`** — เลือก 12-hour, 24-hour, 24-hour UTC หรือ pattern แบบ strftime ให้นาฬิกาท้าย turn และ timestamp ใน transcript view

### 🆕 ใหม่ใน v2.1.260

- **CLAUDE.md แบบ managed ไม่ขึ้น dialog ขออนุมัติแล้ว** — server-managed settings ที่ส่ง managed CLAUDE.md (`claudeMd`) มีผลได้เลยโดยไม่ผ่าน security approval dialog ส่วน hooks, shell command, sandbox และ `env` ที่ไม่ปลอดภัยยังต้องขออนุมัติเหมือนเดิม

### 🆕 ใหม่ใน v2.1.261

- **settings `bashOutputMaxChars` + `taskOutputMaxChars`** — ขยายปริมาณ output ของคำสั่งและ background task ที่ Claude ได้รับแบบ inline ก่อนถูกเซฟลงไฟล์ ได้สูงสุด 128K ตัวอักษร
- **`keybindingFlavor` ไม่มีผลอีกต่อไป** — ปุ่มแก้ไขระดับคำในช่อง prompt เป็นแบบ Bash เสมอ ดู [[04-keyboard-shortcuts]]

### 🆕 ใหม่ใน v2.1.265

- **ไฟล์ผลลัพธ์ของ tool ที่เซฟลงดิสก์ถูกจำกัดไว้ที่ 1 GB** — เกินกว่านั้นจะถูกตัด และตัวอย่างผลลัพธ์ในบทสนทนาจะบอกด้วยว่าไฟล์ที่เซฟไว้โดนตัด (ส่วนขีดจำกัดแบบ inline ยังคุมด้วย `bashOutputMaxChars`/`taskOutputMaxChars` เหมือนเดิม)
- **`forceLoginGatewayUrl` ทำให้เครื่องเป็น Claude apps gateway session ตั้งแต่เริ่ม** — พฤติกรรมเหมือน `forceLoginMethod: "gateway"` และจะไม่หยิบ login ของ claude.ai หรือ API key ที่ค้างอยู่ในเครื่องมาใช้

### 🆕 ใหม่ใน v2.1.267

- **setting `maxEffortLevel`** — จำกัดเพดาน effort level กับทุก provider รวมถึง Bedrock, Vertex และ Foundry ตั้งได้ทั้งระดับบนสุดหรือแยกรายโมเดลใต้ `modelSettings` ผู้ใช้ยังเลือกระดับที่ต่ำกว่าเพดานได้อยู่

### 🆕 ใหม่ใน v2.1.268

- **managed setting `gatewayInternalNetworks`** — ให้ผู้ดูแลระบบอนุญาตการ `/login` เข้า Claude apps gateway จากบล็อก public IPv4 ขององค์กรเองได้
- **`pricing:` ของ gateway ส่งถึง client ที่ล็อกอินแล้ว** — ถ้าตั้ง `pricing:` ใน `gateway.yaml` client ของ Claude Code จะได้เรตเดียวกันผ่าน managed settings ทำให้ `/cost` และ telemetry ตรงกับมิเตอร์ค่าใช้จ่าย
- **gateway เตือนเมื่อ access control เปิดโล่ง** — มีคำเตือนตอน start ถ้า `access_control.allow_cidrs` ว่าง และเตือนอีกครั้งเดียวเมื่อมี request จาก public address เข้ามาเป็นครั้งแรก

### 🆕 ใหม่ใน v2.1.269

- **setting `bashEditDiffEnabled`** — เมื่อ Bash tool เป็นตัวจัดการการแก้ไฟล์ ผลลัพธ์ของ tool จะแนบ diff ของไฟล์ที่คำสั่งนั้นเปลี่ยนมาให้ด้วย

### 🆕 ใหม่ใน v2.1.271

- **`multiplier` ใน `modelPricing` และบล็อก `pricing` ของ gateway** — managed setting `modelPricing` และบล็อก `pricing` ของ Claude apps gateway รับค่า multiplier ที่มากกว่า 1 ได้ถึง 10 สำหรับเรตคิดเงินภายในองค์กรที่บวกเพิ่ม

### 🆕 ใหม่ใน v2.1.275

- **`syncClaudeAiSkills` / `syncClaudeAiPlugins`** — session ในเทอร์มินัลที่ sign in ด้วยบัญชี Claude จะ sync skill และ plugin ที่เปิดใช้อยู่ในบัญชี claude.ai นั้นมาให้ ถ้าไม่ต้องการให้ตั้งค่าใดค่าหนึ่งเป็น `false` ดู [[11-skills]] และ [[18-plugins]]
- **`otelHeadersHelper` ที่พังจะเตือนตอนเริ่ม session** — ถ้า helper ที่ตั้งไว้ทำงานล้มเหลว session จะแจ้งตั้งแต่ตอนเปิด แทนที่จะเงียบแล้วไม่ export telemetry เลย ดู [[23-environment-variables]]

### 🆕 ใหม่ใน v2.1.277

- **`headers:` ใน upstream ของ Claude apps gateway** — map ของ static header (ไม่บังคับ) ที่จะแนบไปกับทุก request ที่ส่งไปยัง upstream นั้น สำหรับกรณีที่เราวาง proxy ของตัวเองคั่นหน้า provider
- **"Project instructions" ใน `/config`** — เลือกว่าคำสั่งของโปรเจกต์มาจากไฟล์ไหน · โปรเจกต์ที่ไม่มี CLAUDE.md จะอ่าน `AGENTS.md` แทนแล้ว · ยังไม่รองรับบน Bedrock, Vertex และ Foundry ดู [[07-claude-md]]

### 🆕 ใหม่ใน v2.1.280

- **Claude Opus 5.5** (`claude-opus-5-5`) — **default Opus ตัวใหม่**: context 1M, ราคา **$4/$20 ต่อ Mtok** พร้อม **cache read $0.20 ต่อ Mtok**
- **แผน Pro และ Team Standard ใช้ Opus เป็น default** — เปลี่ยนจาก Sonnet มาเป็น Opus เท่าเทียมกับ Max, Team Premium และ Enterprise
- **ระดับ effort ที่เคยบันทึกไว้จะไม่ตามไปใช้กับโมเดลใหม่** — ค่า effort ที่บันทึกไว้ก่อนที่ `/effort` จะแยกตามโมเดล จะไม่ถูกนำไปใช้กับโมเดลที่เพิ่งออกอย่าง Opus 5.5 อีกต่อไป โมเดลใหม่จะเริ่มที่ค่า default ของตัวเองจนกว่าเราจะเลือกระดับเอง ดู [[03-slash-commands]]
- **Opus 4.7, Opus 4.8 และ Fable 5 เลิก override ค่า effort ที่เราตั้ง** — ไม่ยึดค่า effort default ตอนเปิดตัวมาทับ `/effort` ใน `-p` หรือ Agent SDK, ทับ `effortLevel` จาก project/managed/`--settings` และทับค่าที่ตั้งแยกรายโมเดลอีกต่อไป

### 🆕 ใหม่ใน v2.1.281

- **`"attribution": false`** ใน `settings.json` ซ่อน attribution ทั้งหมดใน commit และ PR · CLI เวอร์ชันเก่าจะข้ามไฟล์ settings ที่มีค่านี้ทั้งไฟล์ ดังนั้นไฟล์ที่ใช้ร่วมกันหลายเวอร์ชันให้คงรูปแบบ object ไว้
- **ของใหม่ของ Claude apps gateway** — block `desktop` ของ policy รับ key ใหม่ของ Claude Desktop เช่น `blockReadsOutsideWorkingDirectories` และ `disableBypassPermissionsMode` · upstream ที่เป็น Bedrock รับ `assume_role` (เรียก Bedrock ในนาม IAM role ที่ assume ผ่าน STS ข้ามบัญชี AWS ได้ถ้าจำเป็น และแยก session ต่อ developer ได้) และ `guardrail: {id, version}` (ใส่ Amazon Bedrock guardrail ให้ทุก request — ต้องตั้งกับ Bedrock upstream ทุกตัวหรือไม่ตั้งเลย) · `telemetry.resource_attributes` ติด label คงที่ให้ telemetry ของ Claude Desktop และ session ที่ `/login`

### 🆕 ใหม่ใน v2.1.282

- **`maxProseWidth`** จำกัดความกว้างของข้อความ prose ที่ Claude ตอบในเทอร์มินัลจอกว้าง · ตารางและ code block ยังกว้างเต็มจอเหมือนเดิม
- **project และ local settings เมินตัวแปร OpenTelemetry ที่เปิด telemetry** — ตัวแปรที่เปิด export, ตั้ง endpoint หรือเก็บ content (เช่น `CLAUDE_CODE_ENABLE_TELEMETRY` และ `OTEL_LOG_*`) จะไม่มีผลเมื่อตั้งในระดับนี้ · มี notice ตอนเริ่ม session และรายการใน `/status` กับ `claude doctor` บอกว่าตัวแปร telemetry ตัวไหนในไฟล์ settings ของ project ถูกเมินหรือเป็นตัวที่ปิด telemetry
- **`allowClaudeInChromeWithManagedMcp`** (managed) ให้ `claude --chrome` รันคู่กับ `managed-mcp.json` แบบ exclusive ได้ ดู [[40-claude-in-chrome]]
- **managed policy บน Windows/WSL ปิดทางเมื่อพัง** — ถ้ามี admin policy (HKLM, `managed-settings.json`) อยู่แต่ไม่ถูกต้องหรืออ่านไม่ได้ จะกัน HKCU ที่ผู้ใช้เขียนได้และ `/etc/claude-code` ของ WSL ไม่ให้มีผล
- **Claude apps gateway: `store.readiness_grace_seconds`** ให้ `/readyz` ยังตอบ ready ได้ช่วง Postgres ล่มสั้น ๆ เช่นตอน failover ฐานข้อมูล

### 🆕 ใหม่ใน v2.1.283

- **`availableModelsMatch`** (managed) — ตั้งเป็น `"exact"` แล้วรายการใน `availableModels` จะอนุญาตเฉพาะเวอร์ชันโมเดลที่ระบุชื่อไว้เท่านั้น โมเดลที่ออกใหม่จะยังถูกบล็อกจนกว่าจะใส่ในรายการ
- **`deniedModels`** (managed) — บล็อกโมเดลที่ระบุ แม้ `availableModels` จะอนุญาตไว้ก็ตาม
- **ของใหม่ใน Claude apps gateway** — บล็อก `load_test_mode` (ต้องเปิดเอง) สร้างและเซ็น request แต่ไม่ส่งขึ้น upstream แล้วตอบกลับเป็นข้อความสำเร็จรูป เอาไว้ load test deployment · upstream provider `mantle` สำหรับ endpoint Mantle ของ Amazon Bedrock
- **permission mode เริ่มต้นบน third-party provider / ตอนปิด telemetry** — session แบบ interactive เริ่มใน auto mode ถ้าไม่ได้ตั้ง permission mode ไว้ · ตั้ง `permissions.defaultMode` เพื่อ override ดู [[05-permissions]]

### 🆕 ใหม่ใน v2.1.284

- **Claude Sonnet 5.5** (`claude-sonnet-5-5`) — **โมเดล Sonnet เริ่มต้นตัวใหม่**บน Anthropic API: context 1M, **$2/$10 ต่อ Mtok** และ cache read **$0.20/Mtok**
- **`rate_limits.spend_limit` ของ status line ได้ฟิลด์ `used_usd`, `limit_usd` และ `period`** — และ `/usage` กับ status line แสดง spend limit ของ Claude apps gateway เป็นดอลลาร์ (เช่น "$271.40 / $500.00 spent this month") เมื่อ gateway รันเวอร์ชันนี้ขึ้นไป
- **ของใหม่ใน Claude apps gateway** — เตือนตอนสตาร์ตเมื่อ `availableModels` ของ managed policy ว่างเปล่า หรือไม่มีโมเดลที่ Claude Code ใช้เริ่มต้นโดยไม่ได้ตั้ง `model` หรือ `enforceAvailableModels` · `auth: { google: {} }` บนปลายทาง `telemetry.forward_to` ส่ง telemetry ตรงเข้า OTLP endpoint ของ Google Cloud ด้วย credential Google Cloud ของ gateway · รองรับ certificate client authentication (`private_key_jwt`) ระหว่าง gateway กับ identity provider
- **การสลับโมเดลด้วยเหตุผลด้านความปลอดภัยไม่ยึด Opus ที่ pin ไว้** — ใน session ที่ pin โมเดล Opus ด้วย `ANTHROPIC_DEFAULT_OPUS_MODEL` หรือ `modelOverrides` บน Anthropic API ตัว API จะเลือกโมเดลที่จะสลับไปเองตามประเภทของ flag แทนโมเดลที่ pin ไว้
- **permission mode เริ่มต้นเป็น auto ทุกที่** — session แบบ interactive ใน terminal และ VS Code เริ่มใน auto mode ถ้าไม่ได้ตั้ง permission mode ไว้ ครอบทุก plan และทุก provider · ตั้ง `permissions.defaultMode` เพื่อ override ดู [[05-permissions]]

### 🆕 ใหม่ใน v2.1.285

- **`allowedProviders`** (managed) — จำกัดว่าเครื่องนี้ใช้ API provider ไหนได้บ้าง: Anthropic API, custom endpoint, Bedrock, Mantle, Vertex AI, Foundry, Claude Platform on AWS หรือ Cloud gateway
- **Bedrock และ Vertex AI ถอยไปโมเดลรุ่นเก่าใน tier เดียวกัน** — เมื่อ admin ถอดสิทธิ์โมเดลเริ่มต้นออก session จะสลับไปใช้โมเดลรุ่นเก่ากว่าที่ยังใช้ได้ใน tier เดียวกันแทนที่จะล้ม · ชื่อ session และสรุป session ก็ถอยตามไปด้วย
- **`CLAUDE_CODE_DISABLE_WEB_FETCH`** และ **`CLAUDE_CODE_NONSTREAMING_TIMEOUT_RETRIES`** — environment variable ใหม่ ดู [[23-environment-variables]]

### 🆕 ใหม่ใน v2.1.286

- **retry มีโควตาเดียวต่อการเรียกโมเดลหนึ่งครั้ง** — ลิมิตเดียวครอบทั้งการเรียกโมเดลครั้งนั้น ถ้าใช้ค่า retry เริ่มต้น การเรียกที่ล้มจะส่ง request ได้มากสุด 14 ครั้ง
- **โมเดลที่ถูกปฏิเสธจะถอยหนึ่งครั้ง** — เมื่อ Anthropic API ปฏิเสธโมเดลที่ค่า default หรือ model alias ชี้ไป Claude Code จะลองใหม่หนึ่งครั้งด้วยโมเดลรุ่นก่อนหน้าใน tier เดียวกัน แทนที่จะล้มทุก turn
- **ข้อความแจ้ง fallback บอกเรื่อง context window** — ข้อความแจ้ง model fallback และ error autocompact-thrashing จะบอกเมื่อการ fallback ทำให้ context window ลดจาก 1M เหลือ 200K token

### 🆕 ใหม่ใน v2.1.287

- **context 1M เป็นค่าเริ่มต้นบน Bedrock, Vertex, Foundry และ Claude apps gateway** — Opus 4.7 ขึ้นไปและ Fable ใช้ context window 1M เป็นค่าเริ่มต้นบน provider เหล่านี้แล้ว โดยไม่ต้องเติม `[1m]` · ตั้ง `CLAUDE_CODE_DISABLE_1M_CONTEXT=1` ถ้าต้องการคงไว้ที่ 200K ดู [[23-environment-variables]]
- **การสลับโมเดลอัตโนมัติคง effort level เดิม** — หลังข้อความถูก flag การสลับโมเดลอัตโนมัติจะคง effort level ปัจจุบันไว้ แทนที่จะใช้ค่าเริ่มต้นของโมเดลใหม่
- **event `user_prompt` ของ OpenTelemetry มี `prompt_text`** — เป็นสำเนาของ `prompt` สำหรับ backend ที่แตก key ที่มีจุดเป็นชั้นซ้อน · ถ้าเคย drop หรือ mask `prompt` ไว้ที่ไหน ให้ทำกับ `prompt_text` ด้วย

### 🆕 ใหม่ใน v2.1.290

- **คำเตือนเรื่อง managed settings** — เตือนเมื่อไฟล์ managed settings เป็น link ไปยังไฟล์นอกโฟลเดอร์ managed settings · `/status` และ doctor เตือนเมื่อ managed settings ไม่สน `allowRead` path หรือ allowed domain ของ sandbox ที่ user ตั้งไว้
- **โควตา WebSearch เติมคืนตามเวลา** — session แบบ interactive ได้โควตา WebSearch เติมคืน 100 ครั้ง/ชั่วโมง แทนที่จะหมดหลัง 200 ครั้ง · ปรับอัตราด้วย `CLAUDE_CODE_WEB_SEARCH_REFILLS_PER_HOUR` (`0` = ปิดการเติม)
- **`CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` ข้ามการ warm-up connection ตอนเริ่มด้วย** ดู [[23-environment-variables]]

### 🆕 ใหม่ใน v2.1.293

- **Claude Haiku 5.5** (`claude-haiku-5-5`) — **default Haiku ตัวใหม่**บน Anthropic API: context 1M, ราคา **$0.10/$0.50 ต่อ Mtok** ($0.50/$2.50 สำหรับ prompt เกิน 100K)
- **เปิดเร็วขึ้นสำหรับองค์กร Team และ Enterprise** — ดึง policy และ managed settings เร็วขึ้น และ retry request ที่ค้างหลัง 3 วินาที
- **OpenTelemetry `claude_code.at_mention` มีเพดาน** — ส่ง event ของ agent ได้ไม่เกิน 100 และของ MCP resource ไม่เกิน 100 ต่อการอ่าน prompt หนึ่งครั้ง

### 🆕 ใหม่ใน v2.1.295

- **ล็อก login ผ่าน gateway จาก user settings ของเราเอง** — `forceLoginMethod: "gateway"` และ `forceLoginGatewayUrl` ใช้ใน user settings ได้แล้วบนเครื่องที่ไม่มี managed settings ทำให้ `/login` เปิดที่ Claude apps gateway นั้น
- **Program Status Protocol (OSC 7501)** — terminal ที่รองรับจะแสดงได้ว่า Claude Code กำลังทำงาน รอเราอยู่ หรือเสร็จแล้ว

### 🆕 ใหม่ใน v2.1.296

- **key `code` ใน `managed.policies[]` ของ Claude apps gateway** — รับ settings ชุดเดียวกับ `cli` และนำไปใช้ใน Code tab ของ Claude Desktop ด้วย · ถ้ามีคู่กับ `desktop` จะเปิด gateway mode ของ Claude Desktop
- **cache read ของ Sonnet 5.5 คิดราคา $0.10/Mtok** (จากเดิม $0.20) ใน `/cost`, status line, `--max-budget-usd` และตัวเลขค่าใช้จ่ายของ SDK

### 🆕 ใหม่ใน v2.1.299

- **Idle compaction** — ใน terminal conversation ที่เกิน 200K token และถูกทิ้งไว้ราว 54 นาทีจะถูก compact ก่อน prompt cache หนึ่งชั่วโมงหมดอายุ ข้อความถัดไปจึงไม่ต้องประมวลผลใหม่ทั้งหมด · ปิดได้ด้วย `"idleCompaction": false` ใน settings.json · เปลี่ยนขั้นต่ำ 200K ได้ด้วย `CLAUDE_CODE_IDLE_COMPACT_MIN_TOKENS` (ทั้งสองอย่างต้องใช้ v2.1.290 ขึ้นไป)
- **`CLAUDE_CODE_DISABLE_FILE_MENTIONS`** — Claude ได้แค่ path ของไฟล์ที่ `@` mention ไว้เพื่อไปอ่านเองด้วย file tool แทนที่จะได้เนื้อหาไฟล์
- **attribution block หลัง Claude apps gateway** — ตั้ง `CLAUDE_CODE_ATTRIBUTION_HEADER=0` เพื่อเอาออก (สำหรับ Code tab ของ Claude Desktop ให้ตั้งใน `env` ของ policy `code` ของ gateway) ดู [[23-environment-variables]]

### 🆕 ใหม่ใน v2.1.300

- **request ขนาดใหญ่ถูกบีบอัดด้วย gzip แม้ปิด telemetry** — ใช้กับ request ไปยัง api.anthropic.com · ปิดได้ด้วย `CLAUDE_CODE_GZIP_REQUEST_BODIES=0` ดู [[23-environment-variables]]
- **session แบบ `CLAUDE_CODE_PROVIDER_MANAGED_BY_HOST` ไม่สนตัวแปรด้านเครือข่ายใน settings** — ตัวแปร CA bundle, tool proxy, git TLS และ git config เช่น `SSL_CERT_FILE` ที่ตั้งไว้ใน settings จะถูกเมิน · ถ้ารันใต้ Claude Desktop จะเมินเฉพาะที่อยู่ใน project settings

### 🆕 ใหม่ใน v2.1.301

- **สลับไปโมเดลที่ context window เล็กกว่า** — ถ้าบทสนทนายาวเกินกว่าโมเดลใหม่จะรับได้ จะถูกสรุปด้วยโมเดลเดิมก่อน และ Claude Code จะถามก่อนใช้ usage credit กับการสรุปนั้น
- **alias `fable` / `best` มี fallback** — บน Anthropic API ถ้าองค์กรยังใช้ Fable ตัวใหม่สุดไม่ได้ Claude Code จะ retry หนึ่งครั้งด้วย Fable ตัวก่อนหน้าแทนการ error

### 🆕 ใหม่ใน v2.1.302

- **แถว `Idle compaction` ใน `/config`** — ปิดหรือเปิด idle compaction กลับได้จาก `/config` · ข้อความแจ้งหลัง idle compaction บอกวิธีปิดไว้ด้วยแล้ว

### 🆕 ใหม่ใน v2.1.305

- **`sandbox.allowNestedUserNamespaces`** — ให้คำสั่งใน sandbox บน Linux สร้าง user namespace ได้ (Chromium, rootless podman) · ข้อควรระวัง: เปิดแล้วคำสั่งเหล่านั้นเลี่ยงการป้องกันไฟล์ของ sandbox ได้ ดู [[05-permissions]]

### 🆕 ใหม่ใน v2.1.307

- **`axScreenReader` / `CLAUDE_AX_SCREEN_READER` รับเฉพาะจาก settings ที่เชื่อถือได้** — ตัว setting และ `CLAUDE_AX_SCREEN_READER` ในบล็อก `env` ของ settings ตอนนี้มีผลเฉพาะเมื่อมาจาก user, managed หรือ `--settings` เท่านั้น (ตั้งแต่ 2.1.305) ดู [[23-environment-variables]]
- **OpenTelemetry `claude_code.safety_event`** — event ใหม่ ส่งทุกครั้งที่ tool call ถูกหยุด ถูกถามยืนยัน หรือถูกตีกลับ โดย permission rule, auto mode, safety check, hook หรือ sandbox ดู [[05-permissions]]

### 🆕 ใหม่ใน v2.1.312

- **เลิกส่ง `claude_code.safety_event`** — Claude Code หยุดส่ง OpenTelemetry event `claude_code.safety_event` แล้ว
- **OpenTelemetry `mcp_server.name` รายงานชื่อจริง** ของ remote MCP server แบบ URL ตายตัวที่ประกาศโดย plugin จาก official Anthropic marketplace แทนคำว่า `custom` ดู [[09-mcp-servers]]
- **ชื่อโมเดลที่ Claude Code ไม่รู้จักบน Bedrock, Vertex, Foundry และ Mantle** — ชื่อที่ไม่รู้จัก (เช่นชื่อ custom deployment, inference profile ARN) ตอนนี้ใช้ system prompt แบบสั้น แม้ด้านหลังจะเป็น Sonnet หรือ Haiku · ตั้ง `CLAUDE_CODE_SIMPLE_SYSTEM_PROMPT=0` เพื่อคง prompt เต็ม · การสลับโมเดลอัตโนมัติหลังข้อความถูก flag ก็ครอบคลุมชื่อเหล่านี้ด้วย · ปิดด้วย `CLAUDE_CODE_DISABLE_REFUSAL_FALLBACK=1` ดู [[23-environment-variables]]
- **"5-hour limit"** — ข้อความ usage limit เรียกหน้าต่าง 5 ชั่วโมงว่า "5-hour limit" แทน "session limit"

### 🆕 ใหม่ใน v2.1.314

- **ส่วนเพิ่มของ upstream ใน Claude apps gateway** — ใส่ list `groups` (ไม่บังคับ) เพื่อส่งเฉพาะ developer ที่อยู่ใน IdP group ที่ระบุไปยัง upstream นั้น (รวมตอน failover ด้วย) · Bedrock upstream รองรับ `guardrail_trace` เพื่อ log ว่า guardrail filter ตัวไหนของ Amazon Bedrock ทำงานกับ request โดยไม่บันทึกข้อความที่ match
- **Idle compaction มาถึง VS Code และแท็บ Code ของ Claude Desktop** — บทสนทนา 200K+ token ที่ทิ้งไว้ idle จะถูกสรุป และใช้สรุปนั้นในข้อความถัดไปถ้า prompt cache หมดอายุแล้ว · ตอนนี้ยังทำงานกับ subscriber ที่ปิด telemetry และบน Bedrock, Vertex, Foundry และ LLM gateway เมื่อเปิด prompt cache แบบหนึ่งชั่วโมงแล้ว

### 🆕 ใหม่ใน v2.1.316

- **Fast mode ของ Opus 4.8 ถูก deprecate** (ตั้งแต่ 30 ตุลาคม 2026) และจะถูกถอดในวันที่ 30 พฤศจิกายน 2026 — หลังจากนั้น request fast mode บน Opus 4.8 จะได้ error แทนการ fallback ไป Opus 4.8 แบบปกติ · ย้ายไป Opus 5.5 เพื่อให้ยังได้ความเร็วนี้
- **ส่วนเพิ่มของ Claude apps gateway** — pooled group budget (งบรายเดือนก้อนเดียวที่สมาชิกในกลุ่มใช้ร่วมกัน ซ้อนบน limit ของแต่ละคน ตั้งด้วย `pooled_budget` ใน spend limits admin API) · `managed.policy_mode: layered` ใช้ทุก policy ที่ match กับ developer โดยแต่ละอัน merge ทับอันที่อยู่ถัดลงไป ไม่ใช่แค่อันแรก · `guardrail.input_tagging` บน Bedrock upstream ห่อ prompt ด้วย input tag ที่ filter prompt attacks ของ Amazon Bedrock guardrail ต้องใช้ (`all_messages_and_system` tag system prompt ด้วย)
- **Server-managed settings สำหรับ login แบบ Team และ Enterprise** — settings ที่ดึงจาก API ของ Anthropic มีผลทันทีโดยไม่ต้องกดอนุมัติ และสำเนาที่เก็บไว้ซึ่ง verify ไม่ผ่านจะถูกปฏิเสธ
- **Env var ใหม่** — `CLAUDE_CODE_DISABLE_ULTRATHINK`, `CLAUDE_CODE_SUBAGENT_EFFORT` และ `CLAUDE_CODE_DISABLE_LOOPED_CROSS_CERT_DROP` ดู [[23-environment-variables]]

### 🆕 ใหม่ใน v2.1.317

- **OTel attribute ใหม่** — เพิ่ม `anthropic.plan`, `anthropic.seat_type`, `anthropic.provider` และ `anthropic.custom_base_url` ใน OTel metrics, events และ spans
- **Effort ของ subagent ที่ใช้โมเดลต่างจากบทสนทนาหลัก** — subagent และ teammate ที่ใช้โมเดลต่างจาก main conversation จะใช้ effort level ที่บันทึกไว้ของโมเดลนั้น (หรือค่า default ของมัน) แทน effort level ของ session
- **Read เลิกคืน stub "unchanged"** — การอ่านไฟล์ที่ไม่เปลี่ยนซ้ำอีกครั้งจะได้เนื้อหาไฟล์กลับมา
- **Cost report ของ Claude apps gateway** — `GET /v1/organizations/analytics/cost` ใน admin API อ่านยอดใช้จ่ายย้อนหลังตามช่วงวันที่ แบบรวม / ราย developer / รายวัน / ราย IdP group · gateway ที่ตั้ง `admin:` จะเก็บบันทึก IdP group ของแต่ละ developer รายวันไว้ตาม `admin.identity_retention_days`
- **Env var ใหม่** — `CLAUDE_CODE_DISABLE_NESTED_SESSION_ID` ดู [[23-environment-variables]]

### 🆕 ใหม่ใน v2.1.321

- **Claude Fable 5.2** (`claude-fable-5-2`) — **default Fable ตัวใหม่**: context 1M, ราคา **$8/$40 ต่อ Mtok** และ **cache read $0.20 ต่อ Mtok**
- **ค่าที่เคยเลือก Fable 5.1 ไว้ย้ายไป `fable`** — บนแพ็กเกจ Pro และ Max ย้ายทันที · บน Team และ Enterprise ย้ายเมื่อองค์กรอนุญาต · ใช้ `/model claude-fable-5-1` เพื่อสลับกลับ
- **ป้าย fast mode บอกชื่อโมเดล** — `/fast`, `/config` และ `/model` แสดงชื่อโมเดลปัจจุบันเมื่อโมเดลนั้นรองรับ fast mode
- **managed `extraKnownMarketplaces` เข้มขึ้น** — ชื่อ marketplace ที่ประกาศไว้จะถูกเพิ่มจากแหล่งอื่นไม่ได้, entry จากที่อื่นถูกซ่อน และ plugin ที่ marketplace ที่ประกาศไว้มีจะถูกติดตั้งใหม่จากแหล่งนั้น · เมื่อชื่อที่ประกาศไว้ยึดมาจากแหล่งที่ไม่ได้ประกาศ ข้อมูลที่บันทึกไว้จะถูกพักไว้ตาม `cleanupPeriodDays` ส่วน options และ secrets พักไว้จนกว่าจะรัน `claude plugin restore-set-aside` ดู [[18-plugins]]

### 🆕 ใหม่ใน v2.1.322

- **Fast mode บน Vertex** — fast mode ใช้บน Vertex AI ได้แล้วใน region `global`, `us` และ `eu` · ถ้า Vertex ปฏิเสธ Claude Code จะ fallback กลับไปใช้ความเร็วปกติ ดู [[21-special-features]]

### 🆕 ใหม่ใน v2.1.323

- **Code Mode (experimental)** — โหมดที่ต้องเปิดเอง ให้ Claude เขียน JavaScript เพื่อเรียก tool ของตัวเอง · ดูวิธีเปิด หรือปิดทั้งองค์กรได้ที่ https://code.claude.com/docs/en/code-mode
- **model ID ที่ไม่รู้จักถูกถือว่ามี context window 1M** (เดิม 200K) — อยาก compact เร็วขึ้นใช้ `/autocompact` หรือคงไว้ที่ 200K ด้วย `CLAUDE_CODE_DISABLE_1M_CONTEXT=1` · session บนโมเดลของ vendor อื่นที่ window เล็กกว่าอาจล้มทุก turn เมื่อเต็มจนกว่าจะ `/clear` จึงควรตั้งไว้ก่อนเต็ม ดู [[23-environment-variables]]
- **`ALL_PROXY` ไม่ครอบคลุม request ของ organization settings และ policy อีกต่อไป** — ถ้าเครือข่ายต้องผ่าน proxy ให้ตั้ง `HTTPS_PROXY`
- **`--settings` ที่ไม่ใช่ JSON ที่ถูกต้องและมี key `sandbox` จะหยุดการเริ่มทำงาน** — แม้ค่านั้นจะเป็นการปิด sandbox ก็ตาม

### 🆕 ใหม่ใน v2.1.325

- **`CLAUDE_CODE_MAX_CONTEXT_TOKENS` ครอบคลุม model ID `claude-` ที่ไม่รู้จักด้วย** — ตอนนี้กำหนด context window ให้ model ID ที่ไม่รู้จักซึ่งขึ้นต้นด้วย `claude-` ได้ เช่น `claude-sonnet-latest` ของ gateway
- **การเรียก model ของ mod นับเข้า cost** — `/cost`, `$.session.usage()`, `--max-budget-usd` และ metric ด้าน cost/token นับการเรียก `$.model.complete` และ `$.model.classify` ของ mod แล้ว
- **allow rule ใน `settings.local.json` ต้อง trust ก่อนในโฟลเดอร์ที่ mount** — การรัน `-p` และ SDK ใน worktree หรือ submodule ที่ mount เข้า container จะใช้ allow rule จาก `.claude/settings.local.json` ก็ต่อเมื่อโฟลเดอร์นั้นถูก trust แล้ว
- **cloud session เริ่มได้แม้ตั้ง `sandbox.failIfUnavailable`** — Claude Code on the web, cloud scheduled tasks และ Cowork cloud sessions · container ที่ host ให้ไม่มี command sandbox
- **`promptSuggestionEnabled` ใน VS Code** — prompt suggestions ขึ้นใน VS Code extension ด้วยแล้ว (กด Tab เพื่อรับ prompt ถัดไปที่แนะนำ) · ตั้ง `promptSuggestionEnabled: false` ใน settings.json เพื่อปิด

### 🆕 ใหม่ใน v2.1.326

- **`/status` บอกเมื่อฟีเจอร์ถูกปิด** — มีแถวบอกเมื่อ provider หรือ environment variable อย่าง `DISABLE_TELEMETRY` ปิดฟีเจอร์ไว้ · คำสั่งที่ถูกปิดด้วยเหตุนี้จะบอกเหตุผลแทนข้อความ "Unknown command"
- **error ของ JSON ที่พังบอกบรรทัดและคอลัมน์** — ทั้งไฟล์ settings และ `.mcp.json`
- **auto-compaction ใน plan mode ใช้ model ที่กำลังตอบ** — เช่น Opus เมื่อใช้ `opusplan` จึงอาจแพงขึ้น
- **`OTEL_RESOURCE_INCLUDE_HOST`** — ใส่ `host.name` และ `host.id` ลงใน resource attribute ของ OpenTelemetry (ปิดเป็นค่าเริ่มต้น) ดู [[23-environment-variables]]
- **self-hosted runner ภายใต้ `--trust-workspace false`** เมิน settings ของ repository มากขึ้น · ค่าพวกนั้นให้ตั้งใน user หรือ managed settings แทน

### 🆕 ใหม่ใน v2.1.327

- **`attributionProject`** — ตั้งชื่อ billing group ของ session สำหรับ Claude apps gateway ที่ตั้ง `admin.billing_group_tag`
- **gateway hint header เพิ่ม `x-claude-code-managed-settings-checksum`** — ส่งเมื่อ managed settings ตั้ง `CLAUDE_CODE_GATEWAY_HINT_HEADERS=1`
- **คำสั่ง Bash แรกเร็วขึ้น** — ไฟล์ start-up ของ shell อาจรันก่อนคำสั่งแรกได้รับอนุมัติ (แม้สุดท้ายจะถูกปฏิเสธ) · ตั้ง `CLAUDE_CODE_DISABLE_SHELL_HEAD_START=1` เพื่อปิด ดู [[23-environment-variables]]
- **cloud session ที่ Anthropic host** เมิน settings ส่ง flag และ plugin ของ repository มากขึ้น · `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` ในนั้นมีผลอย่างมากเท่า `DISABLE_TELEMETRY`

### 🆕 ใหม่ใน v2.1.329

- **เปิด Code Mode ได้แม้เปิด OpenTelemetry events และ metrics อยู่** — ทุก tool call ที่โค้ดเรียกจะส่ง event ของมัน · ถ้าเปิด tracing ไว้ Code Mode ยังคงถูกปิด

### 🆕 ใหม่ใน v2.1.330

- **ชื่อโมเดลที่ไม่รู้จักซึ่งมีคำว่า "sonnet" หรือ "haiku" ใช้ system prompt แบบสั้น** เหมือนชื่อที่ไม่รู้จักอื่น ๆ · ตั้ง `CLAUDE_CODE_SIMPLE_SYSTEM_PROMPT=0` เพื่อให้ทุกโมเดลได้ prompt แบบเต็ม ดู [[23-environment-variables]]

### 🆕 ใหม่ใน v2.1.331

- **Code Mode ใช้ใน terminal session บน provider เพิ่มขึ้น** — Amazon Bedrock, Google Cloud's Agent Platform, Microsoft Foundry และ Claude Platform on AWS
- **attribute `gen_ai.*` ใน trace span `claude_code.llm_request`** — `gen_ai.usage.*`, `gen_ai.response.model` และ `gen_ai.operation.name` · `gen_ai.usage.input_tokens` นับรวม prompt cache token ด้วย ดู [[23-environment-variables]]

### 🆕 ใหม่ใน v2.1.332

- **alias โมเดลบน cloud ขยับขึ้น** — `sonnet` บน Google Cloud's Agent Platform และ Microsoft Foundry หมายถึง Sonnet 5.5 แล้ว และ `opus` ของ Foundry หมายถึง Opus 5.5 · ส่วน `sonnet` บน Amazon Bedrock ยังเป็น Sonnet 4.5 · `sonnet` และ background request บน Agent Platform อ่าน `VERTEX_REGION_CLAUDE_5_5_SONNET` ดู [[23-environment-variables]]
- **โมเดล default บน Microsoft Foundry เป็น Sonnet 5.5** — deploy `claude-sonnet-5-5` หรือตั้ง `ANTHROPIC_DEFAULT_SONNET_MODEL` เป็นโมเดลที่ deploy ไว้ · Claude Sonnet 4, Opus 4 และ Opus 4.1 นับว่า retired แล้วบน Foundry — การ step down จะหยุดเหนือรุ่นเหล่านี้ และถ้า pin ไว้จะมีคำเตือน
- **`--model default` / การเลือก Default จะ step down** ไปโมเดลที่เก่ากว่าเมื่อโมเดลนั้นใช้ไม่ได้ แทนที่จะหยุดพร้อม error · ใน auto mode จะลงไปเฉพาะโมเดลที่ auto mode รับเท่านั้น
- **OpenTelemetry** — event ใหม่ `assistant_response` สำหรับข้อความที่ Claude ส่งผ่าน SendUserMessage หรือ message tool ของ Cowork เมื่อเปิด response logging · `tool_input` ของข้อความนั้นแสดงแค่ความยาว เว้นแต่ตั้ง `OTEL_LOG_ASSISTANT_RESPONSES=1` · session ใน Code tab ของ desktop ใช้ `service.name` default เป็น `claude-code-desktop` (อัปเดต filter ที่อิง `claude-code` หรือตั้ง `OTEL_SERVICE_NAME` เพื่อคงชื่อเดิม)
- **`awsCredentialExport` timeout หลัง 10 นาที** แทนที่จะรอไม่มีที่สิ้นสุด

### 🆕 ใหม่ใน v2.1.333

- **OpenTelemetry** — mod ใดก็ได้ส่ง record ของตัวเองไปยัง collector ได้ในชื่อ `claude_code.plugin_event` · Code Mode ใช้ได้แล้วใน session ที่เปิด OpenTelemetry tracing และทุก tool call ที่โค้ดของมันเรียกจะมี span ของตัวเอง ดู [[18-plugins]]
- **Compaction ไม่แนบไฟล์กลับเข้ามาอีก** — ไฟล์ที่อัปโหลด, ไฟล์ที่ดาวน์โหลด และผลลัพธ์ tool ที่บันทึกไว้ จะไม่ถูกแนบกลับหลัง compaction · Claude จะอ่านใหม่เองเมื่อจำเป็น

### 🆕 ใหม่ใน v2.1.334

- **key ใหม่ใน `modelPricing`** — `cacheWrite5m`, `cacheWrite1h` และ `longPrompt` (สำหรับ Haiku 5.5) · block `pricing.overrides` ของ gateway รับ `cache_write_5m`, `cache_write_1h` และ `long_prompt` · key เดิมยังใช้ได้ ดู [[31-cost-management]]

### 🆕 ใหม่ใน v2.1.335

- **managed setting `disableWindowsBashCommandSplit` (Windows)** — บน Pro และ Max ตั้งเป็น `true` เพื่อเก็บคำสั่ง Bash ไว้เป็น argument เดียวสำหรับ tool ที่ match command line · คำสั่งยาว ๆ อาจล้มเหลว (v2.1.319 ขึ้นไป)
- **dialog อนุมัติ managed settings** — ไม่แสดงแล้วเมื่อองค์กรแค่เปิดใช้ plugin

### 🆕 ใหม่ใน v2.1.336

- **managed setting `allowedAdminConsoleOrgUUIDs`** — ใช้ settings ขององค์กร Enterprise Admin Console หลัง sign in และต่างจาก `forceLoginOrgUUID` ตรงที่ยังใช้ API key และ token ได้
- **settings จาก Enterprise Admin Console รองรับ hook และ status line** — รวมถึง hook ที่บันทึกไว้ใน console แล้ว · การเชื่อมต่อ Amazon Bedrock, Mantle, Agent Platform ของ Google Cloud และ Microsoft Foundry ที่นั่นรับ base URL ได้
- **fix ของ Bash บน Windows ครอบคลุม plan มากขึ้น** — fix เรื่องคำสั่งยาว, path hint และ working folder จาก 2.1.335 ใช้กับ Team, Enterprise และ API key ด้วยแล้ว · `disableWindowsBashCommandSplit` ใช้ปิดการแยกคำสั่ง
- **`used_percentage` / `remaining_percentage` ของ status line** — นับเทียบกับหน้าต่าง auto-compact เหมือน `/context` แล้ว · ถ้าต้องการเทียบทั้งหน้าต่างให้ใช้ `total_input_tokens / context_window_size`

### 🆕 ใหม่ใน v2.1.339

- **Haiku 5.5 ใน `/model` บน Bedrock, Vertex และ Foundry**
- **Remote Control ถามใน terminal ก่อนเปิดเป็น default** — admin ยังเปิดได้ด้วย `remoteControlAtStartup` ใน MDM หรือ `managed-settings.json` · ถ้าต้องการ Remote Control คืนในที่ที่ตอนนี้ปิดอยู่ ให้ลบ `disableRemoteControl: true` ออกจากไฟล์ settings

### 🆕 ใหม่ใน v2.1.340

- **managed setting `lockedEffortLevel`** — ให้ admin ล็อก effort level ขององค์กร
- **Google sign-in ใน `/login` สำหรับ Vertex AI** — สำหรับองค์กรที่จัดการใน Enterprise Admin Console · ใช้แทน gcloud credential ของตัวเอง

### 🆕 ใหม่ใน v2.1.341

- **setting `customHeadersHelper`** — คำสั่งที่เพิ่ม HTTP header ให้ model request สำหรับ gateway ที่ต้องใช้ token อายุสั้น
- **ปิด auto mode ใน managed settings มีผลกับ session ที่รันอยู่ด้วย** — ไม่นานหลังจาก session นั้นเข้า auto mode ครั้งถัดไป

### 🆕 ใหม่ใน v2.1.345

- **fast mode ใช้ usage credit** — ผู้ใช้แบบ subscription จะเห็นข้อความแจ้งตอนเปิดโปรแกรมเมื่อ fast mode เปิดอยู่ และใน `/fast`
- **สลับโมเดลอัตโนมัติเมื่อข้อความถูก flag ว่าเป็น cryptanalysis** — Fable 5.2 สลับไป Fable 5.1 และ Opus 5.5 สลับไป Opus 5
- **sign in แบบ Workforce Identity (Vertex AI) และ Microsoft Entra ID (Foundry) ใน `/login`** — สำหรับองค์กรที่จัดการใน Enterprise Admin Console ของ Anthropic · ใช้แทน gcloud หรือ az · admin ต้องลงทะเบียน redirect address ที่ลงท้ายด้วย `/gateway-sign-in/callback` กับ identity provider ก่อนให้คนอัปเดต
- **`/model` บน Bedrock และ Vertex แสดง version ที่เก่ากว่าตัวที่ pin ไว้ด้วย setting เช่น `ANTHROPIC_DEFAULT_OPUS_MODEL` ด้วย** — ใช้ `modelPicker` เพื่อกำหนดรายการเอง
- **คำเตือนบน Bedrock และ Vertex** — เมื่อ region setting ไม่เข้ากับโมเดล หรือเมื่อ model setting บางตัวมี `[1m]` แต่บางตัวไม่มี
- **OpenTelemetry** — `canonical_model` เรียกชื่อโมเดลแบบเดียวกันทุก provider · cost และขนาด context window ของแต่ละ request · event สำหรับ plugin ที่โหลดไม่ขึ้น
- **macOS managed preferences profile** — `cleanupPeriodDays` และ `desktopSessionCleanupPeriodDays` ที่อยู่ใต้ `Settings` ถูกเมินอีกครั้งเหมือนก่อน 2.1.341 · ให้ตั้งนอก `Settings`

### 🆕 ใหม่ใน v2.1.346

- **`OTEL_LOG_SYSTEM_PROMPTS`** — ใส่ custom และ appended system prompt ลงใน OpenTelemetry trace span ของ terminal และ SDK session · ปิดอยู่ตาม default ดู [[23-environment-variables]]
- **span ของ OpenTelemetry มี `error.type`, request setting และชื่อ tool** — turn ที่ล้มเหลวมีสถานะ error แล้ว ให้เช็ก dashboard และ alert ที่นับค่านี้ · `OTEL_LOG_TOOL_DETAILS` ใส่ชื่อ tool ที่เสนอให้โมเดลลง trace span ด้วย
- **`cc_entrypoint` ใน `metadata.user_id`** — ชื่อแอป Claude Code ที่ใช้อยู่ ใน request ที่ผ่าน LLM gateway · `CLAUDE_CODE_ATTRIBUTION_HEADER=0` ตัดออก

### 🆕 ใหม่ใน v2.1.347

- **sign-in ขององค์กรผ่าน device management** — ตั้ง `inferenceIdpOidc` และ `ANTHROPIC_BASE_URL` ใน managed settings แล้วผู้ใช้ sign in ผ่าน identity provider ขององค์กรได้โดยไม่ต้องมี script `apiKeyHelper`
- **`CLAUDE_CONFIG_DIR` ทำให้ instruction ใน `~/.claude` ไม่ถูกโหลด (breaking)** — เมื่อตั้งค่านี้ · ถ้าจะคงไว้ ให้เพิ่ม `@~/.claude/CLAUDE.md` ใน `CLAUDE.md` ของโฟลเดอร์นั้น และ link `rules` ของมันไปที่ `~/.claude/rules`
- **TLS ปฏิเสธ trusted root และ intermediate certificate ที่ไม่ได้ระบุว่าเป็น certificate authority (breaking)** — หรือที่ถูกจำกัดไว้ใช้งานอย่างอื่น · ให้ออกใบใหม่และลบสำเนาเก่า
- **OpenTelemetry** — export ผ่าน HTTP จะ retry เมื่อติดต่อ collector ไม่ได้ และ endpoint รองรับ IPv6 address กับ `user:password@` · ใน span `claude_code.llm_request` ค่า `gen_ai.request.model` ไม่มี tag `[1m]` แล้ว และ `gen_ai.response.id` เป็น message ID (ไม่มีใน request ที่ล้มเหลว)
- **request ไป Bedrock, Google Cloud และ Claude apps gateway มี beta header เพิ่มอีก 1 ตัว** — ถ้า proxy ปฏิเสธ ให้ปล่อยผ่าน หรือตัดทั้งหมดด้วย `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1`
- **การรอ response แรกจบที่ 5 นาที** — บน custom base URL, gateway, Bedrock, Vertex และ Foundry (เดิม 5 ถึง 6 นาที) · ถ้าจะรอนานกว่านั้นให้เพิ่มค่า `CLAUDE_STREAM_IDLE_TIMEOUT_MS`
- **การกู้คืนจาก error 400 ที่ไม่ทราบสาเหตุ หลัง gateway และบน Bedrock, Vertex, Foundry** — Claude Code retry 1 ครั้ง แล้วปิด API feature ที่เป็น optional จนกว่าจะ `/clear`
- **`/effort` และ `ultrathink` บน Bedrock, Google Cloud และ Claude apps gateway** — กับโมเดลรุ่นใหม่ การเปลี่ยน effort ไม่ทำให้ prompt cache หาย และ `ultrathink` รัน turn นั้นที่ xhigh
- **gateway hint header** — teammate ใน pane ของ tmux หรือ iTerm2 ส่ง `x-claude-code-request-class: subagent` แทน `main`

### 🆕 ใหม่ใน v2.1.348

- **OpenTelemetry ระบุชื่อ plugin ของ third-party และ skill ของมัน** — ในข้อมูล cost, token และ API request เมื่อคุณ sign in กับ Claude · ถ้าไม่ต้องการให้มีชื่อเหล่านี้ ให้ตั้ง `OTEL_LOG_TOOL_DETAILS=0`
- **sign out ใน container ที่ mount `.credentials.json` จะ sign out เครื่อง host ด้วย** — และลบ secret ของ plugin ที่ host บันทึกไว้
- **diff view ไม่แสดงเนื้อหาของไฟล์ที่ git filter ของ repository เองเปลี่ยน** — เช่น notebook ที่ใช้ `nbstripout` ใน session แบบ sandbox, cloud และ Remote Control
- **Artifact tool เผยแพร่หน้าและไฟล์ได้สูงสุด 23 MiB** — จากเดิม 16 MiB สำหรับหน้าและไฟล์ข้อความ และ 15 MiB สำหรับไฟล์อื่น

### 🆕 ใหม่ใน v2.1.349

- **เลือก model สำหรับค้นเว็บได้** — `CLAUDE_CODE_WEB_SEARCH_MODEL` กำหนด model ที่ใช้ค้นเว็บและสรุปผลลัพธ์
- **คำสั่งที่มี `sleep` นาน ๆ รันได้แทนที่จะถูกบล็อก** — ใช้กับทุก provider แล้ว · คำสั่งจะย้ายไป background เมื่อครบ timeout หรือเมื่อคุณส่งข้อความ
- **session แบบ sandbox รันไฟล์ startup ของ shell ในโฟลเดอร์ว่าง (macOS และ Linux)** — alias และ function ที่มีเฉพาะในโปรเจกต์จะไม่โหลด รวมถึงตัวแปรใน Claude Desktop (ให้ตั้ง `env` ใน settings แทน)
- **OpenTelemetry `api_request`: หนึ่ง event ต่อการลองหนึ่งครั้ง** — `cost_usd` ไม่รวมการลองครั้งก่อนหน้าแล้ว ถ้าต้องการยอดรวมให้บวกทุก event · `request_status` บอกว่าคำตอบใดจบก่อนกำหนด
- **prompt suggestion น้อยลงระหว่างที่คุณไม่อยู่** — ใน session แบบ cloud, desktop app และ VS Code จะแสดงน้อยลงหลังจากมี 8 turn ติดกันที่เริ่มโดย background task

### 🆕 ใหม่ใน v2.1.352

- **managed setting `pluginRedirects`** — องค์กรย้ายผู้ใช้จาก plugin หนึ่งไปยังสำเนาที่ตรวจแล้วใน marketplace ที่องค์กรดูแลได้ โดยคงสถานะเปิดใช้งานและ option ที่ไม่ใช่ความลับไว้
- **Fast mode (`/fast`) บน Claude Models on Google Cloud (Anthropic managed)** — สำหรับ Opus 5.5 และ Fable ตัวใหม่สุด ยกเว้นใน Claude Desktop · ถ้าถูกปฏิเสธจะกลับไปความเร็วปกติ
- **`wheelScrollAccelerationEnabled` ปิดเป็นค่าเริ่มต้นใน Terminal.app, Ghostty และ Rex** — ตั้งเป็น `true` เพื่อเปิด scroll acceleration ใน fullscreen กลับมา
- **กฎ proxy ควร match prefix `/v1/messages`** — session Pro, Max และ Ultra ที่ตั้ง certificate หรือ TLS เองจะส่ง request ของ model บางส่วนไปที่ path ใต้ `/v1/messages/` แล้ว · ตั้งแต่ 5 มกราคม 2027 หรือหลังจากนั้น subscription แบบเสียเงินทั้งหมดที่อยู่หลัง proxy หรือ custom CA จะเป็นแบบนี้
- **Claude apps gateway ใช้ Opus และ Sonnet ใหม่สุดที่ gateway มี** — `/model` แสดงเวอร์ชัน Opus, Sonnet และ Haiku ที่ gateway มีให้ · ถ้าจะอยู่กับรุ่นเก่า ให้ตั้ง `ANTHROPIC_DEFAULT_OPUS_MODEL` หรือ `ANTHROPIC_DEFAULT_SONNET_MODEL`
- **แท็บ Claude ใน Claude Desktop บน third-party provider** — auto-compact ที่ window 500K บน Sonnet 5.5 และ Haiku 5.5 (เดิม 1M) · admin ตั้ง `autoCompactWindow` เพื่อเปลี่ยนได้
- **warning ตอนเริ่มเมื่อ `CLAUDE_CONFIG_DIR` ขึ้นต้นด้วย `~`** — มันไม่ถูก expand ทำให้แต่ละโปรเจกต์ได้โฟลเดอร์ config แยกของตัวเอง

### 🆕 ใหม่ใน v2.1.353

- **คำเตือนการปลดระวาง Claude Opus 4.1** — ปลดระวางบน Bedrock 8 มกราคม 2027 และปลดบน Vertex ไปแล้วเมื่อ 14 กันยายน 2026; ใช้ `/model` เพื่อเปลี่ยน
- **user settings ชนะสำหรับ 3 key** — `disableAllHooks`, `disableSkillShellExecution` และ `"skipWebFetchPreflight": false` ใน user settings ชนะ `.claude/settings.json` ของโปรเจกต์ แต่ไม่ชนะ `settings.local.json`
- **`x-api-key` เมื่อใช้ `ANTHROPIC_AUTH_TOKEN` กับ `ANTHROPIC_BASE_URL` แบบกำหนดเอง** — มีแค่ `ANTHROPIC_API_KEY`, `apiKeyHelper` หรือ custom header ที่ตั้งค่านี้; ตั้งอย่างใดอย่างหนึ่งถ้า proxy ตอบ 401
- **toggle ใหม่ใน `/config`** — "Reduce motion" (animation ส่วนใหญ่หยุดนิ่งเมื่อเปิด Reduce Motion ของ Mac) และ "Show previews in local notifications" (desktop notification ของบัญชี claude.ai ส่วนใหญ่แสดงชื่อ session และต้นคำตอบของ Claude)
- **การแสดงผล fullscreen (ไม่รวม third-party provider)** — thumbnail รูปใน transcript บน Ghostty และ kitty (ปิดด้วย `CLAUDE_CODE_IMAGE_THUMBNAILS=0`), dialog เช่น `/model` ทำให้ transcript มืดลง (`CLAUDE_CODE_DIM_BEHIND_DIALOGS=0`) และตัวอักษรที่มองไม่เห็นแสดงเป็นรหัส `U+` ซึ่งติดไปกับข้อความที่ copy ด้วย (`CLAUDE_CODE_SHOW_HIDDEN_CHARACTERS=0`)

### 🆕 ใหม่ใน v2.1.354

- **Claude Opus 5.6** (`claude-opus-5-6`) และ **Claude Sonnet 5.6** (`claude-sonnet-5-6`) — **default Opus และ Sonnet ตัวใหม่**บนแผนและ provider ส่วนใหญ่: context 1M, ราคา **$4/$20** และ **$2/$10 ต่อ Mtok** · effort เริ่มที่ medium
- **ค่าที่เคยเลือก 5.5 ย้ายไป 5.6** — Opus 5.5 และ Sonnet 5.5 ที่บันทึกไว้ในบัญชีจะย้ายไป 5.6 (บน Enterprise เมื่อ admin อนุญาต) ส่วน model ID ใน settings คงเดิม · จะกลับไปใช้ `/model claude-opus-5-5`
- **Enterprise** — Opus 5.6 และ Sonnet 5.6 ปิดไว้ก่อน admin เปิดได้ · เมื่อเปิดแล้ว `opus`, `sonnet` และค่า 5.5 ที่บันทึกไว้จะใช้ 5.6 แต่ default ยังเป็น Opus 5.5 ไปก่อน
- **default Opus ต้องมี data retention** — ยกเว้นองค์กรที่ได้รับการยืนยัน zero data retention กับโมเดลนั้น · ถ้าจะอยู่กับ Opus 5.5 ให้ตั้ง `ANTHROPIC_DEFAULT_OPUS_MODEL`
- **Fast mode** — Opus 5.6 รัน fast ได้บน Google Cloud's Agent Platform (Vertex) และ Claude Models on Google Cloud (Anthropic managed) · session ใหม่ใน terminal และ VS Code ที่เปิด fast mode จะคงอยู่บน Opus 5.5 ในที่ที่ Opus 5.6 รัน fast ไม่ได้ · `"fastMode": true` ใน `--settings` ตอนนี้รัน Opus 5.6 แบบ fast บน Agent Platform ในราคาสองเท่า (region `global`, `us` และ `eu`)
- **cloud provider** — Opus และ Sonnet ขยับเป็น 5.6 บน Agent Platform และ Bedrock region ส่วนใหญ่ (ถ้าไม่มี quota request จะ fail หรือค้าง: ตั้ง `ANTHROPIC_DEFAULT_OPUS_MODEL` และ `ANTHROPIC_DEFAULT_SONNET_MODEL`) · Microsoft Foundry ใช้ Sonnet 5.6 เป็น default · Bedrock ใน EU, ญี่ปุ่น และออสเตรเลียยังอยู่บน Opus/Sonnet รุ่นเก่าจนกว่าจะมี profile 5.6 (`ANTHROPIC_BEDROCK_REGION_PREFIX=global` ย้ายทุกโมเดลไป global profile) · 5.6 ยังไม่มีบน Mantle endpoint ของ Bedrock · Claude Platform on AWS, Claude Models on Google Cloud และ Bedrock Mantle จะสลับไป Opus/Sonnet รุ่นเก่าถ้าบัญชีไม่มีรุ่นใหม่
- **`sonnet` และ `opusplan` บน Bedrock และ Claude Platform on AWS** หมายถึง Sonnet 5.6 แล้ว (เดิม 4.5 / 4.6) ซึ่งทำให้ to-do list ปิดไป · ตั้ง `CLAUDE_CODE_ENABLE_TODO_TOOLS=1` เพื่อคงไว้
- **skill และ command ที่มี `model: opus`, `sonnet` หรือ `haiku`** บน Bedrock, Agent Platform และ Foundry จะใช้เวอร์ชันของตระกูลนั้นตาม session
- **Claude apps gateway คงอยู่บนโมเดล 5.5** — `auto_include_builtin_models` ไม่รวม Opus 5.6 และ Sonnet 5.6 ซึ่งจะถูกปฏิเสธจนกว่า admin จะใส่ไว้ใน `models`
- **`enforceAvailableModels`** คง default model ตัวก่อนไว้เมื่อ list อนุญาตตัวนั้นแต่ไม่อนุญาตตัวใหม่ แทนการหยิบรายการแรก
- **Breaking: `sonnet` กับ `CLAUDE_CODE_EXTRA_BODY`** — Sonnet 5.6 จะ error ถ้าตั้ง thinking เป็น `disabled` หรือ `between_tools` · ลบค่านั้นออก หรือ pin Sonnet 5.5 ซึ่งรับ `between_tools` ได้
- **`forceLoginOrgUUID` ร่วมกับ `forceRemoteSettingsRefresh`** — session บางตัวที่ login จากองค์กรอื่นจะเริ่มไม่ได้แล้ว · รัน `claude auth logout` แล้ว `claude auth login`

### การ Persist ของ `/config` และ `/model`

การแก้ผ่าน `/config` จะ persist ลง `~/.claude/settings.json` และเข้าลำดับ override project/local/policy. `/model` เปลี่ยนเฉพาะ session ปัจจุบัน (กด `d` เพื่อตั้ง default) และจำเป็น default ของ session ใหม่. slider `/effort` ใช้ป้าย **Faster / Smarter**.

---

---

## Navigation

- ⬅️ Previous: [[05-permissions]]
- ➡️ Next: [[07-claude-md]]
- 🏠 Index: [[README]]
- 🌐 Other language: [[../en/06-configuration]]
