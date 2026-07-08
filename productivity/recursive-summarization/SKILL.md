---
name: recursive-summarization
description: >
  Scans the entire current conversation and outputs a structured context summary
  ready to paste into a new chat — preserving all critical decisions, constraints,
  and next steps while stripping token waste.
  ALWAYS trigger this skill when the user's message starts with /recursive-summarization
  — this is the primary slash command trigger and must never be missed.
  Also trigger when the user says "summarize our conversation", "summarize this chat",
  "compress context", "reset context", "start a new chat", "carry over context",
  "what have we decided so far", or any phrase indicating they want to continue
  work in a fresh session. Even if phrased casually ("let's reset", "too long now"),
  treat it as a trigger.
---

# Recursive Summarization Skill

Scan the full conversation history and produce a **structured context block** —
compact, copy-paste ready, optimized to bootstrap a new chat with zero information loss.

**Primary trigger:** `/recursive-summarization`

---

## When to use this

- Conversation has reached 10–15+ exchanges
- Claude seems to be losing track of early context
- A task/topic is complete and a new one is starting
- You want a clean slate without losing progress

---

## Workflow

### Step 1 — Scan the full conversation

Read the entire conversation from the beginning. Extract:
- All **decisions made** (chốt rồi, không cần bàn lại)
- All **conclusions reached** (kết quả, phân tích, đánh giá)
- **Current project/task status** (đang ở đâu)
- **Pending items** (chưa xong, cần làm tiếp)
- **Key constraints** (ràng buộc, yêu cầu quan trọng không được quên)
- **Immediate next step** (bước tiếp theo cụ thể)

### Step 2 — Output the structured summary

Always use this exact template. Fill every field — write "None" if truly empty:

```
## Context Summary — [Topic/Project name, inferred from conversation]
> Generated: [current date] | Session length: [N exchanges]

**Status:** [1 sentence — where we are in the project/task right now]

**Decided:**
- [Decision 1]
- [Decision 2]
- ...

**Conclusions:**
- [Key finding or result 1]
- [Key finding or result 2]
- ...

**Pending:**
- [Unfinished item 1]
- [Unfinished item 2]
- ...

**Constraints:**
- [Important constraint or requirement 1]
- [Important constraint or requirement 2]
- ...

**Next:** [Specific next action — 1 sentence, actionable]
```

### Step 3 — Add usage instruction

After the summary block, always append this line:

---
*→ Paste this block at the start of a new chat to continue with full context.*

---

## Output rules

- Each bullet: **1 line max**, keyword-dense, no filler words
- Total summary: **≤ 20 lines** (excluding headers)
- Language: **match the language of the conversation** (Vietnamese conversation → Vietnamese summary)
- Omit any section where the answer is genuinely "None" — don't pad
- Never include raw conversation quotes — synthesize and compress only

---

## Example output

```
## Context Summary — Cowork Prompt Compression Skill
> Generated: May 17, 2026 | Session length: 14 exchanges

**Status:** Two skills created (prompt-structuring, recursive-summarization), both packaged as .skill files ready for Cowork install.

**Decided:**
- Slash command: /distill for prompt-structuring skill
- Slash command: /recursive-summarization for this skill
- All skill content in English
- Output format: Markdown

**Conclusions:**
- Prompt compression applies to Cowork (API/agentic loop), not Claude.ai UI
- Instruction Distillation saves ~60% tokens on repeated instructions
- Structured summaries (Status/Decided/Pending) outperform freeform 5-line summaries

**Pending:**
- Test both skills in live Cowork session
- Evaluate trigger accuracy after install

**Constraints:**
- Skills must follow /mnt/skills structure
- SKILL.md must stay under 500 lines

**Next:** Install both .skill files into Cowork and run a live test with /distill
```

---
*→ Paste this block at the start of a new chat to continue with full context.*
