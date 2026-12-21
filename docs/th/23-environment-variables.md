---
title: "Environment Variables"
section: 23
lang: th
tags:
  - claude-code
  - environment-variables
  - reference
aliases:
  - "Environment Variables"
related:
  - "[[06-configuration]]"
  - "[[05-permissions]]"
---

# Environment Variables

### ประโยชน์และ Use Cases

> **ทำไมต้องรู้จัก Environment Variables?**
>
> Environment Variables ช่วยให้คุณ **ควบคุม Claude Code ผ่านตัวแปรสภาพแวดล้อม** — เหมาะกับการตั้งค่าใน CI/CD, Docker, หรือสภาพแวดล้อมที่แก้ไฟล์ Config ไม่สะดวก

**Use Cases:**

| ตัวแปร | Use Case | คำอธิบาย |
|--------|----------|----------|
| `ANTHROPIC_API_KEY` | ใช้ใน CI/CD | ตั้ง API Key ใน GitHub Secrets แล้ว Claude ใช้ได้เลยใน Actions |
| `CLAUDE_CODE_DISABLE_AUTO_MEMORY` | ใช้ใน Shared Environment | ปิด Memory เมื่อหลายคนใช้เครื่องเดียวกัน ป้องกันข้อมูลปน |
| `CLAUDE_CODE_SIMPLE` | ใช้ใน Script | เปิด Bare Mode อัตโนมัติ Output สะอาด ไม่มี UI |
| `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS` | ทดลอง Agent Teams | เปิดฟีเจอร์ทดลอง Agent Teams |
| `CLAUDE_CONFIG_DIR` | ใช้หลาย Config | ชี้ไปที่ Config Directory อื่น เหมาะกับการทดสอบ |

### ตัวแปรสภาพแวดล้อมสำคัญ

| ตัวแปร | อธิบาย |
|--------|--------|
| `ANTHROPIC_API_KEY` | API Key สำหรับยืนยันตัวตน |
| `CLAUDE_CONFIG_DIR` | Override ไดเรกทอรี Config |
| `CLAUDE_CODE_DEBUG_LOGS_DIR` | ไดเรกทอรีเก็บ Debug Log |
| `CLAUDE_CODE_SIMPLE` | เปิดโหมด Bare |
| `CLAUDE_CODE_DISABLE_AUTO_MEMORY` | ปิด Auto Memory |
| `CLAUDE_CODE_DISABLE_BACKGROUND_TASKS` | ปิด Background Tasks |
| `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS` | เปิด Agent Teams |
| `CLAUDE_CODE_USE_POWERSHELL_TOOL` | ใช้ PowerShell แทน Bash |
| `CLAUDE_SESSION_ID` | ระบุ Session ID |
| `CLAUDE_CODE_TASK_LIST_ID` | ตั้งชื่อ Task List |
| `CLAUDE_CODE_SAFE_MODE` | เปิดแบบปิด customization ทั้งหมด (= `--safe-mode`) |
| `CLAUDE_CODE_DISABLE_BUNDLED_SKILLS` | ซ่อน bundled skills/workflows/คำสั่ง built-in |
| `CLAUDE_CLIENT_PRESENCE_FILE` | ไฟล์ marker เพื่อปิด push มือถือตอนนั่งอยู่หน้าเครื่อง |
| `CLAUDE_CODE_ENABLE_AUTO_MODE` | เปิด Auto mode บน Bedrock/Vertex/Foundry — ไม่จำเป็นตั้งแต่ v2.1.207 (เปิดเป็นค่าเริ่มต้นแล้ว; ปิดด้วย setting `disableAutoMode`) |
| `CLAUDE_CODE_RETRY_WATCHDOG` | watchdog retry สำหรับ session ไม่มีคนเฝ้า — ยก default retry ของ error ชั่วคราวเป็น 300 และปลดเพดาน 15 ของ `CLAUDE_CODE_MAX_RETRIES` *(v2.1.199)*; เจอ error องค์กรชนเพดานใช้จ่ายหรือเครดิตหมดจะ fail ทันที ไม่รอ reset แบบไม่มีกำหนด *(v2.1.239)* |
| `CLAUDE_CODE_MCP_TOOL_IDLE_TIMEOUT` | ยกเลิก MCP tool call ที่ค้างไม่ตอบ |
| `CLAUDE_CODE_DISABLE_MOUSE_CLICKS` | ปิดการคลิก/ลาก/hover ของเมาส์ใน fullscreen (ยังเลื่อน scroll ได้) *(v2.1.195)* |
| `CLAUDE_CODE_DISABLE_BG_SHELL_PRESSURE_REAP` | ปิดการเก็บกวาด background shell ที่ idle อัตโนมัติเมื่อ memory ตึง *(v2.1.193)* |
| `OTEL_LOG_ASSISTANT_RESPONSES` | บันทึกข้อความคำตอบของโมเดลผ่าน OpenTelemetry (`=1` เปิด, `=0` ปิด; ถ้าไม่ตั้งจะตามค่า `OTEL_LOG_USER_PROMPTS`) *(v2.1.193)* |
| `CLAUDE_ENABLE_STREAM_WATCHDOG` | stream watchdog (เปิด default) — ยกเลิก+retry สตรีมที่เงียบเกิน 5 นาที; ตั้ง `0` เพื่อปิด *(v2.1.198)* |
| `CLAUDE_AX_SCREEN_READER` | โหมด screen reader — แสดงผลเป็น plain text (= `--ax-screen-reader` / setting `axScreenReader`) *(v2.1.208)* |
| `CLAUDE_CODE_PROCESS_WRAPPER` | wrapper สำหรับองค์กร — ทุก process ที่ Claude Code spawn ตัวเอง (agent view, background service) จะรันผ่าน executable ที่กำหนดไว้ *(v2.1.208)* |
| `CLAUDE_CODE_FORK_SUBAGENT` | ตั้ง `0` เพื่อปิด fork subagent (`subagent_type: "fork"`) ซึ่งเปิดเป็นค่าเริ่มต้นใน terminal, `claude -p`, Agent SDK, desktop app และ VS Code ตั้งแต่ v2.1.302 · `claude mcp serve` ไม่มีให้ใช้เลย ดู [[12-subagents]] *(v2.1.302)* |
| `CLAUDE_CODE_FORWARD_SUBAGENT_TEXT` | รวมข้อความและ thinking ของ subagent ลงใน output แบบ `stream-json` (= `--forward-subagent-text`) *(v2.1.211)* |
| `CLAUDE_CODE_MAX_WEB_SEARCHES_PER_SESSION` | จำกัดจำนวนครั้งของ WebSearch ต่อ session (default 200) กันลูปค้นหาไม่รู้จบ *(v2.1.212)* |
| `CLAUDE_CODE_MAX_SUBAGENTS_PER_SESSION` | เพดานจำนวน subagent ที่ spawn ได้ต่อ session; `/clear` รีเซ็ตโควตา — ค่า default 200 ถูกถอดออกใน v2.1.224 แล้ว session ที่รันยาวจึงไม่ปฏิเสธ agent ใหม่ (เพดานจำนวนที่รันพร้อมกันและความลึกยังมีผล) *(v2.1.212, เปลี่ยน v2.1.224)* |
| `CLAUDE_CODE_MCP_AUTO_BACKGROUND_MS` | ระยะเวลา (ms) ก่อนที่ MCP tool call ที่รันนานจะถูกย้ายไป background อัตโนมัติ (default 2 นาที); ใช้ปิดพฤติกรรมนี้ได้ด้วย *(v2.1.212)* |
| `CLAUDE_CODE_OTEL_CONTENT_MAX_LENGTH` | เพดานการตัดข้อความ (default 60 KB) ของ content attribute ใน OpenTelemetry *(v2.1.214)* |
| `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS` | เพดานจำนวน subagent ที่รันพร้อมกัน (default 64 หรือ 32 เมื่อมีหน่วยความจำไม่เกิน 4 GB · ก่อน v2.1.349 คือ 20) กันไม่ให้ข้อความเดียว fan out background agent แบบไม่จำกัด *(v2.1.217, เปลี่ยนใน v2.1.349)* |
| `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH` | เพดานความลึกของ subagent ที่ spawn ซ้อนกัน — default 3 ตั้งแต่ v2.1.219 (ช่วง v2.1.217–218 ปิดเป็นค่าเริ่มต้น); ตั้ง `1` เพื่อปิดการซ้อน *(v2.1.217, เปลี่ยน v2.1.219)* |
| `FORCE_HYPERLINK` | ลิงก์ PR badge ที่ footer เป็น hyperlink คลิกได้แม้ตรวจไม่พบว่า terminal รองรับ (เช่นผ่าน ssh/tmux); ตั้ง `0` เพื่อปิด *(v2.1.217)* · ค่า `false`, `no` และ `off` ตอนนี้ปิด hyperlink แทนที่จะเปิด *(v2.1.314)* |
| `CLAUDE_CODE_RESUME_INTERRUPTED_TURN` | การ auto-resume ของ turn ที่ถูกขัดจังหวะ; ตั้ง `0` เพื่อปิด — ค่าที่เป็น falsy มีผลจริงตั้งแต่ v2.1.221 *(v2.1.221)* |
| `CLAUDE_CODE_DISABLE_1M_CONTEXT` | กด context ของโมเดล Claude **ทุกตัว** ที่มี window 1M แบบ native ให้เหลือ 200K ด้วย auto-compaction (เดิมมีผลเฉพาะรายชื่อโมเดลที่ fix ไว้); ถ้า auto-compaction กดไม่อยู่ที่ 200K จะมีคำเตือนตอนเปิดโปรแกรม *(เปลี่ยน v2.1.223)* |
| `CLAUDE_CODE_DISABLE_UNKNOWN_MODEL_WINDOW_ENFORCEMENT` | ตั้ง `1` เพื่อให้ session ที่ใช้ model ID ที่ไม่รู้จักโตเกิน context window ที่ระบบเดาไว้ได้เหมือนเดิม — ตั้งแต่ v2.1.223 auto-compact จะคุมไม่ให้เกินเป็นค่าเริ่มต้น *(v2.1.223)* |
| `ANTHROPIC_BEDROCK_REGION_PREFIX` | บน Bedrock ใช้เลือก cross-region inference profile ที่ต้องการ แทนตัวที่ระบบอนุมานจาก `AWS_REGION` *(v2.1.224)* |
| `CLAUDE_CODE_WORKFLOW_PREFIX_STAGGER_MS` | ระยะหน่วงระหว่าง agent พี่น้องใน workflow ที่ใช้ prompt prefix เดียวกัน เพื่อให้ตัวหลังอ่าน prefix จาก cache; ตั้ง `0` เพื่อปิด *(v2.1.229)* |
| `CLAUDE_CODE_TOOL_MEMORY_LIMIT` | จำกัด memory ของคำสั่ง Bash tool ด้วย cgroup บน Linux (ต้องเปิดเอง) กัน build ที่หลุดควบคุมทำ session ค้าง *(v2.1.233)* |
| `CLAUDE_CODE_WEBFETCH_CACHE_TTL_MS` | TTL ของ URL cache ที่ WebFetch ใช้ในแต่ละ session (ค่าเริ่มต้นเท่าเดิม: 15 นาที) *(v2.1.233)* |
| `CLAUDE_CODE_ENABLE_TODO_TOOLS` | ตั้ง `1` เพื่อเอา todo/task tools (`TaskCreate`, `TaskGet`, `TaskUpdate`, `TaskList`, `TodoWrite`) กลับมา — เครื่องมือกลุ่มนี้ให้เฉพาะ Claude 3.x, Opus 4.0–4.7, Sonnet 4.0–4.6 และ Haiku 4.5 เท่านั้น โมเดลอื่นต้องตั้ง env var ตัวนี้เอง *(v2.1.233, เปลี่ยน v2.1.268)* |
| `CLAUDE_CODE_PROJECT_DIR_NAME` | ตั้งชื่อสั้น ๆ ให้ไดเรกทอรี transcript ของแต่ละโปรเจกต์ (ไม่บังคับ) — สำหรับ host ที่ให้แต่ละ session มี config directory ของตัวเอง *(v2.1.234)* |
| `CLAUDE_CODE_GOAL_CHECKIN_MINUTES` | งาน background ทำให้ `/goal` รอได้นานแค่ไหน (ค่าเริ่มต้น 30 นาที) ก่อนที่ Claude จะเข้าไปเช็กงานนั้น; ตั้ง `0` เพื่อปิด *(v2.1.234)* |
| `ANTHROPIC_DEFAULT_MODEL` | โมเดลที่ session ใหม่เริ่มต้นด้วย — ต่างจาก `ANTHROPIC_MODEL` ตรงที่การเลือกโมเดลด้วย `/model` ยังทับค่านี้ได้ และค่าที่เลือกอยู่ข้าม restart *(v2.1.236)* |
| `CLAUDE_CODE_RESTRICTED` | โหมด restricted (= `--restricted`) — ถอด tool ในตัวที่รันคำสั่งหรือโค้ดและ `WebFetch` ออก (เว้นแต่ระบุชื่อไว้ใน `--tools`), จำกัด file tools ให้อยู่ใน working directory, ปฏิเสธ `bypassPermissions` และไม่อ่านไฟล์ settings ระดับ user, project, local *(v2.1.248)* |
| `SELF_HOSTED_RUNNER_CLIENT_LABEL` | label ที่ `claude self-hosted-runner` ใช้ลงทะเบียน (= `--client-label`; ค่าเริ่มต้น: hostname ของเครื่อง) *(v2.1.248)* |
| `CLAUDE_CODE_SUBAGENT_MODEL` | โมเดล default ของ subagent — เป็นแค่ค่า default ไม่ใช่ตัว override: `model:` ใน definition ของ agent และโมเดลที่ระบุตอน spawn มีลำดับเหนือกว่า *(v2.1.251)* |
| `CLAUDE_CODE_SUBAGENT_MODEL_FORCE` | ตั้ง `1` เพื่อบังคับใช้ `CLAUDE_CODE_SUBAGENT_MODEL` (หรือโมเดลหลัก) กับ subagent ทุกตัว โดยไม่สน model override ตอน spawn และใน agent definition *(v2.1.257)* |
| `ANTHROPIC_CUSTOM_HEADERS` | header เพิ่มเติมของ API request — ถ้าตั้งจาก managed หรือ project settings จะต้องขออนุมัติก่อนเมื่อมันตั้ง header ด้าน credential, org/tenant, routing หรือ API behavior (เช่น `Authorization`, `Host`) *(v2.1.251)* |
| `CLAUDE_CODE_WEBFETCH_DEADLINE_MS` | เพดานเวลาของ WebFetch หนึ่งครั้ง (ค่าเริ่มต้น 300 วินาที) กัน server ที่ค้าง response ไว้โดยไม่จบทำให้ fetch ค้างตลอด; ตั้ง `0` เพื่อปิดเพดานนี้ *(v2.1.268)* |
| `OTEL_METRICS_INCLUDE_REPOSITORY` | ติด attribute `vcs.*` ของ repository ให้ metric และ event ของ OpenTelemetry; event ของ commit ได้ `vcs.ref.head.*` เพิ่มด้วยเมื่อเปิด `OTEL_LOG_TOOL_DETAILS` *(v2.1.269)* |
| `CLAUDE_CODE_GATEWAY_MODEL_DISCOVERY_TIMEOUT_MS` | ขยาย timeout ของการ discovery `/v1/models` บน LLM gateway (ค่าเริ่มต้น 3 วินาที) *(v2.1.269)* |
| `CLAUDE_CODE_WORKFLOW_MAX_CONCURRENT_AGENTS` | ดันเพดานจำนวน agent ที่รันพร้อมกันต่อหนึ่ง run ของ Workflow tool (1–256) สำหรับงาน fan-out ที่คอขวดอยู่ที่ inference ไม่ใช่ CPU ดู [[39-dynamic-workflows]] *(v2.1.269)* |
| `CLAUDE_CODE_BG_TASKS_REPORT_RUNNING` | ตั้ง `0` เพื่อกลับไปให้ session แบบ remote และ headless รายงาน "waiting for your input" ทั้งที่ background agent ยังทำงานอยู่ แบบเดิม ดู [[41-background-agents]] *(v2.1.269)* |
| `CLAUDE_CODE_RESUME_INTERRUPTED_TURN_MAX_AGE_MS` | อายุสูงสุดของ turn ที่ถูกขัดจังหวะซึ่ง `CLAUDE_CODE_RESUME_INTERRUPTED_TURN` จะยังยอมรันซ้ำ ค่าเริ่มต้น 6 ชั่วโมง *(v2.1.269)* |
| `CLAUDE_CODE_GATEWAY_HINT_HEADERS` | ตั้ง `1` เพื่อส่ง header ใบ้เส้นทางไปให้ LLM gateway ได้แก่ `x-claude-code-request-class`, `x-claude-code-agent-type`, `x-claude-code-prev-tool-durations`, `x-claude-code-compaction` และ `x-claude-code-context-compacted` · ตั้งแต่ v2.1.283 ส่ง `x-claude-code-prompt-id` ด้วย ให้ gateway จัดกลุ่ม request ที่มาจาก prompt เดียวกันของผู้ใช้ได้ *(v2.1.273, เปลี่ยน v2.1.283)* |
| `CLAUDE_CODE_AUTO_MODE_MODEL` | กำหนดโมเดลที่ classifier ของ auto mode ฝั่ง client ใช้ · ไม่เปลี่ยนโมเดลของ server-side auto mode ดู [[05-permissions]] *(v2.1.302)* |
| `CLAUDE_CODE_AUTO_COMPACT_WINDOW` | กำหนดหน้าต่าง auto-compact · รับ suffix `k` และ `M` ได้เหมือน `--autocompact` (เช่น `200k`) และเตือนเมื่อค่าเกินช่วงหรือถูกเมิน ดู [[14-context-management]] *(v2.1.304)* |
| `CLAUDE_CODE_AUTO_MODE_SERVER` | ตั้ง `0` เพื่อไม่ใช้ server-side classifier ของ auto mode บน Bedrock, Vertex, Foundry และ gateway แล้วกลับไปตัดสินด้วย classifier ในเครื่องแทน — ตั้งแต่ v2.1.278 แพลตฟอร์มกลุ่มนี้ (รวมผู้ใช้ Claude API และ Enterprise) ใช้ server-side classifier เป็นค่าเริ่มต้น ซึ่งไม่คิดเงินค่า overhead ของ classifier · ตั้งแต่ v2.1.281 ใช้กับการต่อ Anthropic API ตรงได้ด้วย: `0` = ไม่ใช้ (classifier ในเครื่องจะถูกนับเป็น usage), `1` = ใช้ · ตั้งแต่ v2.1.282 ถ้าปิด telemetry จะใช้ server-side classifier เป็นค่าเริ่มต้นบนการต่อแบบนี้ ดู [[05-permissions]] *(v2.1.273, เปลี่ยน v2.1.278, v2.1.281, v2.1.282)* |
| `CLAUDE_CODE_MCP_STARTUP_WAIT_MS` | จำกัดเวลาที่เทิร์นแรกของ session แบบ non-interactive จะรอ MCP server ที่ยังเชื่อมต่อไม่เสร็จ ตั้ง `0` = ไม่รอเลย ดู [[09-mcp-servers]] *(v2.1.274)* |
| `OTEL_LOG_MANAGED_SETTINGS` | ตั้ง `1` เพื่อใส่ค่าของ managed settings แบบ redact แล้วพร้อม digest ลงใน OpenTelemetry event `claude_code.managed_settings_resolved` *(v2.1.274)* |
| `CLAUDE_GATEWAY_PROXY_IS_EGRESS_BOUNDARY` | ตั้ง `1` บน Claude apps gateway ที่ออกเน็ตได้ทางเดียวคือผ่าน forward proxy — ทุก request ขาออกจะส่งชื่อ host ให้ proxy จัดการแทนการ resolve เองในเครื่อง *(v2.1.277)* |
| `CLAUDE_CODE_MAX_MCP_DESCRIPTION_LENGTH` | เปลี่ยนเพดาน 2,048 ตัวอักษรของ description ของ MCP tool และ instructions ของ server โดยมีผลกับทุก MCP server ใน session ดู [[09-mcp-servers]] *(v2.1.280)* |
| `CLAUDE_CODE_DISABLE_SUBSTITUTION_RM_PROMPT` | ตั้ง `1` เพื่อให้ `rm` แบบ recursive ที่เป้าหมายมีแค่ผลของ command substitution (เช่น `"$(pwd)"`) รันได้โดยไม่ต้องถาม ซึ่งปกติตอนนี้จะถามใน auto mode และ `--dangerously-skip-permissions` ดู [[05-permissions]] *(v2.1.281)* |
| `CLAUDE_CODE_DISABLE_DANGEROUS_RM_TIMEOUT` | ตั้ง `1` เพื่อปิด timeout 2 นาทีของ prompt `rm` อันตรายใน `--dangerously-skip-permissions` และ auto mode (ค่าเริ่มต้นคือหมดเวลาแล้วปฏิเสธคำสั่งพร้อมคำแนะนำให้เขียนใหม่) *(v2.1.281)* |
| `OTEL_LOG_TOOL_CONTENT` | ตั้ง `1` เพื่อใส่เนื้อหาของ tool ลงใน span event `tool.output` ของ OpenTelemetry · ตั้งแต่ v2.1.283 ครอบผลลัพธ์ของ MCP tool, WebFetch และ WebSearch ด้วย ดู [[09-mcp-servers]] *(เปลี่ยน v2.1.283)* |
| `OTEL_LOG_TOOL_NAMES` | ตั้งเพื่อ log ชื่อ MCP, skill และ plugin (ไม่รวม input ของ tool) ใน event tool, `skill_activated` และ `plugin_loaded` ของ OpenTelemetry ดู [[09-mcp-servers]] *(v2.1.352)* |
| `CLAUDE_CODE_IMAGE_THUMBNAILS` | ตั้งเป็น `0` เพื่อปิด thumbnail รูปใน transcript แบบ fullscreen (Ghostty และ kitty; ไม่รวม third-party provider) *(v2.1.353)* |
| `CLAUDE_CODE_DIM_BEHIND_DIALOGS` | ตั้งเป็น `0` เพื่อไม่ให้ dialog เช่น `/model` ทำ transcript มืดลงใน fullscreen (ไม่รวม third-party provider) *(v2.1.353)* |
| `CLAUDE_CODE_SHOW_HIDDEN_CHARACTERS` | ตั้งเป็น `0` เพื่อไม่ให้ตัวอักษรที่มองไม่เห็นแสดงเป็นรหัส `U+` ซึ่งติดไปกับข้อความที่ copy (ไม่รวม third-party provider) *(v2.1.353)* |
| `CLAUDE_CODE_HORIZONTAL_SCROLL` | ตั้งเป็น `0` เพื่อให้ตารางและ code block ที่กว้างตัดบรรทัดแทนการเลื่อนแนวนอนด้วยเมาส์ใน fullscreen (ไม่รวม third-party provider) *(v2.1.354)* |
| `CLAUDE_CODE_DISABLE_WEB_FETCH` | ตั้ง `1` เพื่อปิด tool WebFetch *(v2.1.285)* |
| `CLAUDE_CODE_NONSTREAMING_TIMEOUT_RETRIES` | จำกัดจำนวนครั้งที่ส่ง request แบบ non-streaming fallback ซ้ำเมื่อหมดเวลา *(v2.1.285)* |
| `CLAUDE_AX_PREPARK_MS` | screen reader mode เขียนบรรทัดใหม่หรือบรรทัดที่เปลี่ยนโดยไม่หยุดพักให้ cursor ไปรอที่ต้นบรรทัดก่อนแล้ว · ตั้ง `50` เพื่อให้กลับมาหยุดพักเหมือนเดิม *(v2.1.287)* |
| `CLAUDE_CODE_DISABLE_STRUCTURED_OUTPUTS` | ตั้ง `1` เพื่อปิด structured outputs — ใช้กับ Mantle หรือ gateway ที่ไม่รับ structured outputs ซึ่งทำให้ชื่อ session, memory recall และ prompt hook ล้ม *(v2.1.288)* |
| `CLAUDE_CODE_OVERLOADED_RETRY_BASE_DELAY_MS` | ตั้ง base delay ของ backoff ให้ยาวขึ้นตอน retry request ที่เจอ overloaded (529) *(v2.1.292)* |
| `MCP_PROTOCOL_NEGOTIATION` | ตั้ง `legacy` เพื่อไม่ให้ MCP server แบบ local (stdio) negotiate protocol version 2026-07-28 ซึ่งตอนนี้เป็นค่า default ทุกการติดตั้ง รวม Bedrock, Vertex และ Foundry *(v2.1.292)* และ opt out ให้ claude.ai connector บนการติดตั้งที่ไม่ได้ดึง flag ด้วย *(v2.1.295)* |
| `CLAUDE_CODE_RETRY_WATCHDOG_MAX_WAIT_MS` | จำกัดเวลาที่โหมด retry แบบไม่มีคนเฝ้า (`CLAUDE_CODE_RETRY_WATCHDOG`) จะรอผ่าน error 429 และ 529 *(v2.1.295)* |
| `CLAUDE_CODE_OVERLOADED_RETRY_MAX_DELAY_MS` | ตั้ง delay สูงสุดของ backoff ให้ยาวขึ้นตอน retry request ที่เจอ overloaded (529) *(v2.1.296)* ค่าสูงสุดเพิ่มจาก 64000 เป็น 300000 *(v2.1.323)* |
| `CLAUDE_CODE_WORKFLOW_SUBAGENT_MODEL` | ให้ทุก agent ใน workflow รันบนโมเดลเดียว ขณะที่ subagent อื่นยังใช้โมเดลของตัวเอง ดู [[39-dynamic-workflows]] *(v2.1.296)* |
| `CLAUDE_CODE_DISABLE_FILE_MENTIONS` | Claude ได้แค่ path ของไฟล์ที่ `@` mention ไว้เพื่อไปอ่านเองด้วย file tool แทนเนื้อหาไฟล์ *(v2.1.299)* |
| `CLAUDE_CODE_IDLE_COMPACT_MIN_TOKENS` | เปลี่ยนขั้นต่ำ 200K token ของ idle compaction (ปิดด้วย `"idleCompaction": false` ใน settings.json) ดู [[06-configuration]] *(v2.1.299)* |
| `CLAUDE_CODE_STRICT_INLINE_SHELL_RM_PROMPT` | ตั้ง `1` เพื่อให้ยังถามเรื่อง rm ที่สร้างตอนรันในสคริปต์ shell `-c` ที่ Claude Code อ่านไม่ได้ *(v2.1.299)* |
| `CLAUDE_CODE_ATTRIBUTION_HEADER` | ตั้ง `0` เพื่อเอา attribution block ออกใน session หลัง Claude apps gateway (สำหรับ Code tab ของ Claude Desktop ตั้งใน `env` ของ policy `code` ของ gateway) *(v2.1.299)* |
| `CLAUDE_CODE_GZIP_REQUEST_BODIES` | ตั้ง `0` เพื่อหยุดบีบอัด gzip ให้ request ขนาดใหญ่ไปยัง api.anthropic.com ซึ่งตอนนี้ทำแม้ปิด telemetry ดู [[06-configuration]] *(v2.1.300)* |
| `CLAUDE_CODE_DISABLE_ADVISOR_TOOL` | ตั้ง `1` เพื่อปิด advisor รวมถึง `/advisor` บน Claude Platform on AWS ดู [[03-slash-commands]] *(v2.1.300)* |
| `CLAUDE_CODE_RETRY_WATCHDOG_MAX_USAGE_LIMIT_WAIT_MS` | ให้โหมด retry แบบ unattended (`CLAUDE_CODE_RETRY_WATCHDOG`) จบ request ที่ชน usage limit ซึ่งจะ reset อีกนานเกินไป แทนที่จะนั่งรอ *(v2.1.301)* |
| `CLAUDE_CODE_RETRY_WATCHDOG_USAGE_LIMIT_RECHECK_MS` | ให้โหมด retry แบบ unattended (`CLAUDE_CODE_RETRY_WATCHDOG`) สังเกตเห็นเมื่อ usage limit ถูกปลดก่อนถึงเวลา reset *(v2.1.305)* |
| `CLAUDE_CODE_RETRY_WATCHDOG_MAX_SUBAGENT_MODEL_LIMIT_WAIT_MS` | ให้โหมด retry แบบ unattended (`CLAUDE_CODE_RETRY_WATCHDOG`) จบการรอของ subagent เมื่อชน usage limit บางประเภท แทนที่จะหลับรอจนกว่าจะ reset *(v2.1.336)* |
| `BASH_DEFAULT_BACKGROUND_TIMEOUT_MS` | ขยายเวลาจำกัด default ของ shell command ที่รันเบื้องหลังใน Agent SDK และ cloud session โดยไม่แตะ timeout ของคำสั่ง foreground *(v2.1.336)* |
| `CLAUDE_CODE_WEBFETCH_SILENCE_MS` | เวลาที่ WebFetch รอเมื่อเว็บไม่ส่งข้อมูลมาก่อนยอมแพ้ (default 30 วินาที; `0` = ปิด) *(v2.1.336)* |
| `CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR` | ตั้งเป็น `1` เพื่อไม่ให้ `claude -p` และ SDK run จบด้วย `is_error: true` และ exit 1 เมื่อ auto mode ตรวจ action ไม่ได้ *(v2.1.337)* |
| `CLAUDE_CODE_DISABLE_TERMINAL_TITLE` | หยุดไม่ให้ Claude Code ตั้งชื่อ terminal title · เมื่อตั้ง `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` ไว้ title แต่ละครั้งจะใช้ model request *(v2.1.337)* |
| `CLAUDE_CODE_DISABLE_ACCOUNT_DIALOG` | ตั้งเป็น `1` เพื่อปิด dialog "This session belongs to another account" · ทำให้ `claude -p` ทำ session ของบัญชีหรือ API key อื่นต่อได้ด้วย *(v2.1.339)* |
| `CLAUDE_CODE_GOOGLE_CREDENTIAL_HOSTS` | host ของ token service ของคุณเอง กรณี Vertex request ถูกปฏิเสธเมื่อ credential file อ้างถึง service นั้น *(v2.1.341)* |
| `OTEL_LOG_SYSTEM_PROMPTS` | ใส่ custom และ appended system prompt ลงใน OpenTelemetry trace span ของ terminal และ SDK session · ปิดอยู่ตาม default ดู [[06-configuration]] *(v2.1.346)* |
| `CLAUDE_CODE_ENABLE_FINE_GRAINED_TOOL_STREAMING` | ตั้ง `0` เพื่อไม่ให้แสดงการเขียนไฟล์ยาวแบบทยอยขณะเขียน บน Bedrock ใน AWS GovCloud (เมื่อ `ANTHROPIC_BEDROCK_BASE_URL` อ้างถึง host นั้น) *(v2.1.346)* |
| `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS` | ตั้ง `1` เพื่อตัด beta header ทั้งหมดออกจาก request ไป Bedrock, Google Cloud และ Claude apps gateway ถ้า proxy ปฏิเสธ header ที่เพิ่มในเวอร์ชันนี้ *(v2.1.347)* |
| `CLAUDE_STREAM_IDLE_TIMEOUT_MS` | เพิ่มค่าเพื่อรอ response แรกนานกว่า 5 นาที บน custom base URL, gateway, Bedrock, Vertex และ Foundry *(v2.1.347)* |
| `CLAUDE_CODE_RESTORE_CONFIG_FROM_BACKUP` | เมื่อตั้งค่านี้ `claude -p` จะกู้ `~/.claude.json` ที่เสียหายจาก backup ล่าสุดที่ยังใช้ได้ แทนที่จะจบการทำงาน *(v2.1.348)* |
| `OTEL_LOG_TOOL_DETAILS` | ตั้ง `0` เพื่อไม่ให้ชื่อ plugin ของ third-party และ skill ของมันอยู่ในข้อมูล cost, token และ API request ของ OpenTelemetry เมื่อคุณ sign in กับ Claude *(v2.1.348)* |
| `CLAUDE_CODE_WEB_SEARCH_MODEL` | model ที่ใช้ค้นเว็บและสรุปผลลัพธ์ *(v2.1.349)* |
| `CLAUDE_CODE_DISABLE_ULTRAREVIEW_TRUST_CHECK` | ตั้ง `1` เพื่อให้ `claude ultrareview` รันได้โดยไม่ต้องผ่าน workspace trust check (เหมือนใส่ `--trust-workspace`) ดู [[02-cli-commands]] *(v2.1.309)* |
| `CLAUDE_CODE_MODEL_CATALOG` | บน Bedrock, Mantle, Vertex และ Foundry ตัว Claude Code จะโหลด model settings จากไฟล์ที่ลงลายเซ็นบน downloads.claude.ai · ตั้ง `off` เพื่อปิด *(v2.1.311)* |
| `CLAUDE_CODE_SIMPLE_SYSTEM_PROMPT` | บน Bedrock, Vertex, Foundry และ Mantle ชื่อโมเดลที่ Claude Code ไม่รู้จัก (เช่นชื่อ custom deployment, inference profile ARN) จะใช้ system prompt แบบสั้น แม้ด้านหลังเป็น Sonnet หรือ Haiku · ตั้ง `0` เพื่อคง prompt เต็ม *(v2.1.312)* |
| `CLAUDE_CODE_DISABLE_REFUSAL_FALLBACK` | ตั้ง `1` เพื่อปิดการสลับโมเดลอัตโนมัติหลังข้อความถูก flag (ตอนนี้ครอบคลุมชื่อโมเดลที่ Claude Code ไม่รู้จัก เช่นชื่อ custom deployment ด้วย) *(v2.1.312)* |
| `CLAUDE_CODE_DISABLE_ULTRATHINK` | ปิดคีย์เวิร์ด `ultrathink` *(v2.1.316)* |
| `CLAUDE_CODE_SUBAGENT_EFFORT` | ระดับ effort ที่ subagent ใช้เมื่อไม่มีที่อื่นระบุไว้ แทนการรับค่าจาก session *(v2.1.316)* |
| `CLAUDE_CODE_DISABLE_LOOPED_CROSS_CERT_DROP` | เก็บ cross-certificate ของระบบที่รับรองกันเองเป็นวงไว้ สำหรับ server ที่ private CA ต้องใช้ *(v2.1.316)* |
| `CLAUDE_CODE_DISABLE_NESTED_SESSION_ID` | ตั้ง `1` บน self-hosted runner เพื่อให้ `claude -p` ที่รันภายใน session ใช้ ID และ transcript ของ session นั้นเหมือนเวอร์ชันก่อน ๆ *(v2.1.317)* |
| `CLAUDE_CODE_DISABLE_MCP_TASK_BACKGROUND` | ให้ Claude Code รอ MCP task อยู่ใน tool call แทนที่จะย้ายไป background ทันที ดู [[09-mcp-servers]] *(v2.1.319)* |
| `CLAUDE_CODE_DISABLE_MCP_TASKS` | ตั้ง `1` เพื่อปิด MCP task ใน terminal *(v2.1.319)* |
| `CLAUDE_CODE_DISABLE_FEATURE_FLAGS` | หยุดดึง feature flag โดยไม่ปิด telemetry · ทุก flag จะใช้ค่า default ที่ฝังมาในตัว *(v2.1.319)* |
| `CLAUDE_CODE_LOOP_KEEPALIVE` | ตั้ง `1` เพื่อคงพฤติกรรมเดิมของ `/loop` แบบ self-paced ที่ตั้ง wakeup สำรองไว้เมื่อ turn จบโดยไม่ได้นัดรอบถัดไป ดู [[03-slash-commands]] *(v2.1.319)* |
| `CLAUDE_CODE_PLUGIN_DIR_WATCH` | ตั้ง `0` เพื่อไม่ให้ session แบบ headless โหลด mod ใน `.claude/skills` ใหม่เมื่อไฟล์เปลี่ยน ดู [[11-skills]] *(v2.1.321)* |
| `CLAUDE_CODE_DISABLE_AGENT_PROGRESS_SUMMARIES` | ตั้ง `1` เพื่อปิด progress summary ของ subagent และ request ที่ใช้เขียน summary เหล่านั้น (มีมาตั้งแต่ 2.1.318) ดู [[12-subagents]] *(v2.1.323)* |
| `CLAUDE_CODE_RESUME_HINT_COMMAND` | ให้โปรแกรมที่เปิด Claude Code ตั้งไว้ เพื่อให้ hint ตอนออกบอกคำสั่ง resume ของโปรแกรมนั้นเอง *(v2.1.323)* |
| `CLAUDE_CODE_AUTOMOUNT_ROOTS` | บน Linux ใช้ระบุ root ของ autofs map ที่ลึกกว่าหนึ่งโฟลเดอร์ใต้ `/` · Claude Code ไม่ไล่หาไฟล์ใน `/home` ที่เป็น autofs เองอีกแล้ว *(v2.1.323)* |
| `OTEL_RESOURCE_INCLUDE_HOST` | ตั้ง `1` เพื่อใส่ `host.name` และ `host.id` ลงใน resource attribute ของ OpenTelemetry (ปิดเป็นค่าเริ่มต้น) ดู [[06-configuration]] *(v2.1.326)* |
| `CLAUDE_CODE_DISABLE_SHELL_HEAD_START` | ตั้ง `1` เพื่อไม่ให้ไฟล์ start-up ของ shell รันก่อนคำสั่ง Bash แรกของ session ได้รับอนุมัติ ดู [[06-configuration]] *(v2.1.327)* |
| `CLAUDE_CODE_DISABLE_DEFERRED_TOOL_RESUME` | ให้ host หยุด `claude -p --resume` และ `--continue` ไม่ให้รัน tool call ที่ hook เลื่อนไว้ ดู [[10-hooks]] *(v2.1.328)* |
| `CLAUDE_CODE_PRINT_BG_WAIT_CEILING_MS` | เพิ่มเวลารอ 10 นาทีที่ `claude -p` ซึ่งตั้ง `CLAUDE_CODE_FORK_SUBAGENT=0` ให้ background subagent และตัวที่มันรอ สำหรับ chain ที่ยาวกว่านั้น ดู [[12-subagents]] *(v2.1.328)* |
| `CLAUDE_CODE_FULL_SIGN_IN_LINK` | ตั้ง `1` เพื่อพิมพ์ลิงก์ sign-in แบบเต็ม เมื่อลิงก์แบบสั้นขึ้น error หรือมีสคริปต์อ่านค่าจากลิงก์ ดู [[02-cli-commands]] *(v2.1.330)* |
| `SELF_HOSTED_RUNNER_START_DIR` | ให้ Claude เริ่มทำงานในโฟลเดอร์ย่อยของ repository บน self-hosted runner โดย settings และ hooks ยังโหลดเหมือนไม่ได้ตั้ง (= `--start-dir`) ดู [[02-cli-commands]] *(v2.1.330)* |
| `CLAUDE_CODE_DISABLE_RESPONSE_COMPRESSION` | ขอ response ของโมเดลแบบไม่บีบอัด สำหรับใช้หลัง proxy ที่ตัด response แบบบีบอัดทิ้ง · ยังไม่แนะนำสำหรับ self-hosted runner หรือ Remote Control *(v2.1.331)* |
| `CLAUDE_GATEWAY_IDP_CONNECT_BY_HOSTNAME` | ตั้ง `1` บน Claude apps gateway ที่ใช้ `oidc.use_proxy: true` — request ตอน sign-in จะส่ง hostname ของ IdP แบบ `https` ให้ proxy แม้ตั้ง `NO_PROXY` ไว้ *(v2.1.331)* |
| `VERTEX_REGION_CLAUDE_5_5_SONNET` | region ที่ `sonnet` และ background request บน Google Cloud's Agent Platform อ่าน · ถ้าตั้งไว้แค่ตัวแปร `4_5` จะไปที่ `CLOUD_ML_REGION` หรือ `us-east5` ดู [[06-configuration]] *(v2.1.332)* |
| `VERTEX_REGION_CLAUDE_5_6_OPUS` / `VERTEX_REGION_CLAUDE_5_6_SONNET` | region ของ Opus 5.6 / Sonnet 5.6 บน Google Cloud's Agent Platform · ถ้าไม่ตั้ง โมเดล 5.6 จะใช้ region ที่ตั้งไว้สำหรับ 5.5 (และคงอยู่บน 5.5 ถ้า region นั้นไม่มี 5.6) *(v2.1.354)* |
| `CLAUDE_CODE_DISABLE_POWERSHELL_PARSER_OVERLAP` | ตั้ง `1` เพื่อหยุด PowerShell parser ที่ช้าก่อนที่ตัว retry จะเริ่ม ไม่ให้สองตัวรันพร้อมกัน *(v2.1.333)* |
| `CLAUDE_CODE_STOP_HOOK_BLOCK_CAP` | ปรับจำนวนครั้งติดกันที่ hook `asyncRewake` ซึ่ง exit ด้วย code 2 ซ้ำ ๆ จะปลุก Claude ได้ก่อนหยุดปลุก (default 8) ดู [[10-hooks]] *(v2.1.333)* |

> `env` ใน `.claude/settings.json` ระดับ project ตั้ง `CLAUDE_CONFIG_DIR`, `CLAUDE_CODE_TMPDIR` หรือ `TMPDIR`/`TMP`/`TEMP` ไม่ได้แล้ว — ให้ตั้งใน shell, user settings หรือ managed settings แทน *(v2.1.251)*

> env var ที่รับค่าตัวเลข (timeout, token budget, retry count) รองรับ scientific notation และตัวคั่นหลักด้วย เช่น `1e6` หรือ `64_000` *(v2.1.211)*

> log event ของ OpenTelemetry มี attribute `message.uuid`, `client_request_id` และ `tool_source` เพิ่มเข้ามา สำหรับ correlate ระดับ message และบอกที่มาของ tool call *(v2.1.214)*

> session แบบ Claude apps gateway ส่ง OpenTelemetry ตรงไปยัง collector ที่ managed settings ของ gateway ระบุไว้ใน `OTEL_EXPORTER_OTLP_ENDPOINT` แทนการส่งผ่าน relay ของ gateway — ถ้าไม่ได้ระบุ collector ไว้ก็ยังส่งผ่าน relay เหมือนเดิม *(v2.1.265)*

> `OTEL_LOG_TOOL_DETAILS=1` ใส่ชื่อจริงของ agent, skill, plugin และ MCP server ลงใน metric ด้าน cost และ token ด้วยแล้ว *(v2.1.273)*

> event `hook_execution_complete` ของ OpenTelemetry แนบขนาด output ของ hook และจำนวน output ที่ใหญ่เกินจนต้องเซฟลงไฟล์มาให้ด้วยแล้ว ดู [[10-hooks]] *(v2.1.280)*

> trace span `claude_code.llm_request` ของ OpenTelemetry มี attribute `effort` แล้ว ตรงกับ event `api_request` · และมี event ใหม่ `claude_code.managed_settings_resolved` ที่รายงานว่าใช้ managed-settings จากแหล่งใดและสถานะของ policy helper *(v2.1.274)*

> telemetry ที่ Claude Desktop และ Cowork ส่งผ่าน Claude apps gateway มี `enduser.sub` ซึ่งเป็น subject จาก IdP ติดไปด้วย *(v2.1.274)*

> event `api_request` ของ OpenTelemetry แยก cache write ตามอายุ cache ด้วย `cache_creation_5m_tokens` และ `cache_creation_1h_tokens` · trace span มี attribute ตาม GenAI semantic convention เช่น `gen_ai.provider.name`, `gen_ai.conversation.id`, `gen_ai.tool.name` และ `error.type` *(v2.1.300)*

> event `tool_decision` ของ OpenTelemetry มี `classifier_verdict` และ `permission_mode` แล้ว จึงแยกได้ว่าการตัดสินใจมาจาก classifier ของ auto mode หรือจาก permission rule · ถ้าตั้ง `OTEL_LOG_TOOL_DETAILS=1` จะมี `classifier_category` บอกชื่อ built-in rule ที่ classifier ใช้บล็อกด้วย ดู [[05-permissions]] *(v2.1.301)*

### ตั้งค่าใน settings.json

```json
{
  "env": {
    "NODE_ENV": "development",
    "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1"
  }
}
```

---

---

## Navigation

- ⬅️ Previous: [[22-directory-structure]]
- ➡️ Next: [[24-troubleshooting]]
- 🏠 Index: [[README]]
- 🌐 Other language: [[../en/23-environment-variables]]
