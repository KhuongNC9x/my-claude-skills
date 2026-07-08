---
name: skill-naming
description: >
  Audits skill names and suggests improvements following Anthropic's naming conventions.
  Trigger when the user says: "check skill names", "audit my skills", "are my skill names good",
  "skill naming convention", "rename skill", "is this a good skill name", "how should I name my skill",
  or when the user lists their skills and asks for feedback. Also trigger when a user is about to
  create a new skill and hasn't decided on a name yet.
  ALWAYS trigger when the user's message starts with /name-skill — this is the primary slash command
  and must never be missed.
---

# Skill Naming Auditor

Reviews skill names against Anthropic's observed conventions and suggests cleaner alternatives.

---

## Slash Command: `/name-skill`

**Primary trigger** — never miss this.

When the user types `/name-skill` (optionally followed by a description), enter naming mode:

- If they wrote `/name-skill` alone → ask 2 quick questions:
  1. What does the skill do? (one sentence)
  2. What phrases or file types trigger it?
- If they wrote `/name-skill [description]` → skip the questions, extract intent from the description directly.

Then:
1. Propose **2–3 name candidates** ranked by preference
2. Show each candidate's pattern (e.g. `[verb]-[noun]`) and why it fits
3. Flag any tradeoff (e.g. `subtitle-review` = more readable, `srt-review` = more precise)
4. Let the user pick or ask for more options

---

## Naming Rules (derived from Anthropic's public skills)

### Format
- **kebab-case only**: all lowercase, words joined with `-`
- **English only**: even if the skill content is in another language
- **1–3 words max**: longer names signal the skill is trying to do too much, or the name is describing context rather than function

### Good name anatomy

| Pattern | Example | Use when |
|---|---|---|
| `[tool/format]` | `pdf`, `docx`, `xlsx` | Skill wraps a specific file format or tool |
| `[verb]-[noun]` | `file-reading`, `skill-naming` | Skill performs an action on a target |
| `[source]-[target]` | `zh-vi-translate` | Skill converts between two things |
| `[domain]-[type]` | `normalization-patterns` | Skill covers a knowledge domain |
| `[service]-[scope]` | `clickup-personal` | Skill integrates with a service, scoped to context |

### Anti-patterns to flag

| Anti-pattern | Example | Problem | Fix |
|---|---|---|---|
| Version suffix | `srt-review-new`, `skill-v2` | Will become stale/confusing | Remove suffix; maintain one canonical name |
| `-creator` / `-maker` suffix | `notion-task-creator` | The "creator" part is implied by verbs | `notion-task` |
| Overly long name | `clickup-personal-list-task` | Describes internal implementation, not function | `clickup-personal` |
| Acronym without context | `srt-review` | Fine if domain is clear; flag if ambiguous | Keep if users know SRT; else `subtitle-review` |
| Mixed language | `zh-vi-dich` | Inconsistent, hard to scan | `zh-vi-translate` |
| Generic noun | `helper`, `tool`, `assistant` | Zero signal about what it does | Name the domain: `sql-helper` → `sql-debug` |

---

## Audit Procedure

When the user provides a list of skill names, evaluate each one:

### Step 1: Score each name

For each skill name, check:
- [ ] kebab-case? (no spaces, no underscores, no camelCase)
- [ ] English?
- [ ] 1–3 words?
- [ ] Describes function, not context or implementation?
- [ ] No version/iteration suffixes?
- [ ] No redundant suffixes (`-creator`, `-maker`, `-tool`, `-helper`)?
- [ ] No duplicates or near-duplicates in the list?

### Step 2: Output a review table

```
| Current name              | Status | Issue                        | Suggestion         |
|---------------------------|--------|------------------------------|--------------------|
| zh-vi-translate           | ✅     | —                            | Keep               |
| srt-review-new            | ⚠️     | Version suffix `-new`        | srt-review         |
| recursive-summarization   | ⚠️     | Too long (3 words, verbose)  | context-compress   |
| clickup-personal-list-task| ❌     | Too long, describes internals| clickup-personal   |
| notion-task-creator       | ⚠️     | Redundant `-creator` suffix  | notion-task        |
| normalization-patterns    | ✅     | —                            | Keep               |
| prompt-structuring        | ✅     | —                            | Keep               |
```

Status legend:
- ✅ Good — no changes needed
- ⚠️ Minor issue — works but could be cleaner
- ❌ Should rename — causes confusion or poor triggering

### Step 3: Explain the top issues

After the table, briefly explain the 1–3 most important issues found. Skip minor issues if the list is mostly clean.

### Step 4: Remind about Claude.ai limitation

Always end with this note if the user is on Claude.ai:

> **Note:** Claude.ai locks skill names after creation. To rename a skill, you must: create a new skill with the new name → copy Description + Instructions → delete the old skill.

---

## Naming a new skill (general, non-slash)

When the user is naming a skill they haven't created yet (without using `/name-skill`):

1. Ask what the skill **does** (one sentence)
2. Ask what **triggers** it (user phrase or file type)
3. Propose 2–3 name candidates ranked by preference
4. Explain the tradeoff if relevant (e.g. `subtitle-review` vs `srt-review`: more readable vs more precise)

---

## Examples

**Good names to use as reference:**
`pdf`, `docx`, `xlsx`, `pptx`, `file-reading`, `frontend-design`, `zh-vi-translate`, `srt-review`, `normalization-patterns`, `prompt-structuring`, `skill-naming`, `clickup-personal`, `notion-task`, `context-compress`

**Names to avoid:**
`mySkill`, `helper`, `new-skill`, `skill_v2`, `translate-chinese-to-vietnamese-subtitle`, `notion-task-creator-tool`
