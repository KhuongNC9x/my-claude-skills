# Content Split Strategy

## Core principle

**SKILL.md = the map** → flow, short instructions, pointers only
**references/ = the details** → full code, rules, examples, patterns

Decision test: *"If the user only needs feature A, do they need to read this section?"* If no → move to references.

---

## What to move to references/

### 1. Long code blocks (> 20 lines)
```
SKILL.md: "Load references/timestamp-fix.md. Run in order: parse → detect → fix"
references/timestamp-fix.md: [full Python code with helper functions]
```

### 2. Rule sets / lookup tables
```
SKILL.md: "Load references/censor-rules.md. Apply 3 rule sets: profanity → violence → sexual"
references/censor-rules.md: [full regex patterns and replacement strings]
```

### 3. Full worked examples with code
```
SKILL.md: "See references/examples.md for worked examples"
references/examples.md: [4 complete examples with input/output]
```

### 4. Domain-specific variants
```
SKILL.md: "Load references/<platform>.md as appropriate"
references/aws.md / references/gcp.md / references/azure.md
```

---

## What to KEEP in SKILL.md

- Frontmatter (name, description) — required
- References pointer block — so Claude knows what's available
- Flow diagram or numbered steps — orientation map
- Short decision tables (< 10 rows)
- End checklist — so no steps are missed
- Quick reference snippets (< 15 lines)

---

## Naming references files

Name by **content**, not sequence:

| ✅ Good | ❌ Avoid |
|---|---|
| `censor-rules.md` | `rules.md` |
| `timestamp-fix.md` | `step2.md` |
| `laughter-patterns.md` | `ref1.md` |
| `property-types.md` | `details.md` |
| `examples.md` | `part3.md` |

---

## Writing pointers in SKILL.md

```markdown
> **References** (load as needed):
> - `references/timestamp-fix.md` — parse blocks, detect issues, auto-fix code
> - `references/character-unify.md` — character name unification (requires CN source file)
> - `references/laughter-patterns.md` — regex patterns + slot shrink logic
> - `references/censor-rules.md` — profanity/violence/sexual rules + platform risk table
```

The description after `—` must tell Claude **when to load** the file — don't just repeat the filename.

---

## When a references/ file is still too long

If a references file exceeds 300 lines after extraction:

**Option 1: Split into sub-files**
```
references/
  ├── censor-profanity.md    (profanity rules)
  ├── censor-violence.md     (violence rules)
  └── censor-sexual.md       (sexual content rules)
```

**Option 2: Add a TOC at the top**
```markdown
# Censor Rules

## Table of Contents
1. [Profanity Rules](#profanity) — 25 rules
2. [Violence Rules](#violence) — 18 rules
3. [Sexual Rules](#sexual) — 8 rules
4. [Platform Risk Table](#platform) — TikTok/YouTube/Facebook
```
TOC lets Claude read only the relevant section without scanning the whole file.

---

## Real example: srt-review-new

**Before:** 816 lines in a single SKILL.md

**After splitting:**
```
srt-review-new/
├── SKILL.md (144 lines)         ← flow + checklist
└── references/
    ├── timestamp-fix.md (141)   ← parse + detect + fix code
    ├── character-unify.md (90)  ← name unification logic
    ├── laughter-patterns.md (123) ← regex + slot shrink
    └── censor-rules.md (123)    ← rule sets + platform table
```
82% reduction in tokens loaded per skill trigger.
