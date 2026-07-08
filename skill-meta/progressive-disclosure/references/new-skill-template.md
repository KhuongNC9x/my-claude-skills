# New Skill Template

## SKILL.md template

```markdown
---
name: <skill-name>
description: >
  One-paragraph description of what this skill does and when to trigger it.
  Be specific about trigger phrases — Claude uses this to decide when to load the skill.
  ALWAYS trigger when the user says: "<phrase1>", "<phrase2>", "<phrase3>".
---

# <Skill Title>

One-line summary of what this skill does.

> **References** (load as needed):        ← only include if references/ exist
> - `references/<file-a>.md` — when to load this
> - `references/<file-b>.md` — when to load this

---

## Overview / Flow

Short description or diagram of the overall process.

---

## Step 1: <First step>

1–3 lines. If this step has detailed code → "Load `references/<file>.md`."

---

## Step 2: <Second step>

1–3 lines. Short decision table if needed (< 10 rows).

---

## Step 3: <Third step>

...

---

## Checklist

- [ ] Step 1 done
- [ ] Step 2 done
- [ ] Output delivered
```

---

## references/ file template

```markdown
# <Topic Title>

## Section A

[content]

## Section B

[content]
```

Keep each file focused on one topic. If a file covers multiple unrelated topics, split it.

---

## Real examples to follow

### srt-review-new — skill with heavy code & rule sets
```
srt-review-new/
├── SKILL.md (144 lines)          ← flow + 7-step checklist
└── references/
    ├── timestamp-fix.md (141)    ← Python parse/detect/fix code
    ├── character-unify.md (90)   ← name unification logic
    ├── laughter-patterns.md (123) ← regex patterns + slot shrink
    └── censor-rules.md (123)     ← rule sets + platform risk table
```
**Why references/:** 4 independent feature areas, each with code > 20 lines.
Each references file is only loaded when that specific feature is used.

### notion-task-creator — skill with API workflow + examples
```
notion-task-creator/
├── SKILL.md (145 lines)               ← 5-step workflow + error table + quick ref
└── references/
    ├── property-types.md (53)         ← date/select/tags format details
    ├── content-templates.md (64)      ← task body templates + inference rules
    └── examples.md (84)               ← 4 full worked examples
```
**Why references/:** Examples and templates are only needed when writing task content,
not when just searching for the database or fetching schema.

---

## Packaging checklist

- [ ] `SKILL.md` < 200 lines (hard limit: 500)
- [ ] Each `references/*.md` < 300 lines
- [ ] All content in **English** (including references)
- [ ] Frontmatter has `name` and `description`
- [ ] Description includes specific trigger phrases
- [ ] References pointer block in SKILL.md (if references/ exist)
- [ ] Package as `.skill` ZIP and upload to Cowork UI
