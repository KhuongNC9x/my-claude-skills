---
name: progressive-disclosure
description: >
  Audit and refactor skills to follow Progressive Disclosure standards: SKILL.md < 500 lines,
  references/ < 300 lines/file, extract code/examples/rules into separate reference files.
  ALWAYS trigger when the user says: "check skill size", "skill too long", "refactor skill",
  "audit skills", "split references", "skill violates limit", "progressive disclosure",
  or asks about skill file size limits. Also trigger when the user lists their skills
  and asks "which ones violate" or "which ones are too long".
  Also trigger when the user wants to CREATE a new skill — phrases like "create a skill",
  "make a skill", "tạo skill mới", "write a skill" — to ensure the new skill is structured
  correctly from the start with proper SKILL.md + references/ layout.
---

# Progressive Disclosure — Skill Auditor & Refactorer

Audit and refactor skills using the 3-level loading system to optimize context window usage.

> **References** (load as needed):
> - `references/size-limits.md` — size thresholds, rationale, how to measure
> - `references/split-strategy.md` — how to decide what stays in SKILL.md vs references/
> - `references/packaging.md` — how to package and deploy refactored skills
> - `references/new-skill-template.md` — SKILL.md template + folder structure for new skills

---

## 3-level loading system

```
Level 1: Metadata (name + description)   → Always in context (~100 words)
Level 2: SKILL.md body                   → Loaded when skill triggers (< 500 lines ideal)
Level 3: references/                     → Loaded on demand (< 300 lines/file)
```

**Why it matters:** SKILL.md is fully injected into context every time the skill triggers — even if the user only needs 1 of 7 features. Bloated SKILL.md wastes tokens on irrelevant code/examples. references/ files are only loaded when needed.

---

## Creating a new skill

Load `references/new-skill-template.md` for the full template.

**Folder structure (required):**
```
<skill-name>/
├── SKILL.md              ← required, < 200 lines target
└── references/           ← optional, only if content would bloat SKILL.md
    ├── <topic-a>.md      ← < 300 lines each
    └── <topic-b>.md
```

**Decision — does this skill need references/?**
- Skill has code blocks > 20 lines → ✅ references/
- Skill has rule sets / regex patterns → ✅ references/
- Skill has multiple worked examples → ✅ references/
- Skill is simple, < 150 lines total → ❌ SKILL.md only

**Build order:**
1. Write SKILL.md first (frontmatter + flow + checklist)
2. Identify sections that would bloat it → extract to references/
3. Add pointer block to SKILL.md
4. Verify line counts
5. Package as `.skill` (ZIP) and upload to Cowork UI

---

## Refactoring an existing skill

### Step 1: Audit all skills

```bash
find /mnt/skills/user /mnt/skills/plugins -name "*.md" | sort | while read f; do
  lines=$(wc -l < "$f")
  echo "$lines $f"
done
```

Classify results — load `references/size-limits.md` for thresholds:

| File type | Threshold | Violation |
|---|---|---|
| `SKILL.md` | < 500 lines | ≥ 500 |
| `references/*.md` | < 300 lines | ≥ 300 |

Report as a table: file path, line count, overage, priority.

**Priority:** Skills in `/mnt/skills/user/` (user-owned, writable) first; `/mnt/skills/plugins/` are usually read-only.

---

### Step 2: Analyze skill content

Read SKILL.md and classify each section:

| Content type | Keep in SKILL.md | Move to references/ |
|---|---|---|
| Flow overview, checklist | ✅ | |
| Short per-step instructions | ✅ | |
| Quick reference / summary tables | ✅ | |
| Detailed Python/JS code (> 20 lines) | | ✅ |
| Regex patterns / rule sets | | ✅ |
| Full worked examples with code | | ✅ |
| Large mapping/lookup tables | | ✅ |

Load `references/split-strategy.md` to decide how to split.

---

### Step 3: Create references files

For each section to extract:
1. Create `references/<descriptive-name>.md`
2. Keep each file < 300 lines — if still too long, split further
3. Add pointer block to SKILL.md:

```markdown
> **References** (load as needed):
> - `references/file-name.md` — short description of when to load this
```

Name files by content, not sequence:
- ✅ `censor-rules.md`, `timestamp-fix.md`, `examples.md`
- ❌ `ref1.md`, `part2.md`

---

### Step 4: Rewrite SKILL.md

Refactored SKILL.md should only contain:
- Frontmatter (name, description)
- References pointer block
- Flow overview (diagram or numbered steps)
- Short per-step instructions (1–3 lines each, pointer to references)
- Output table / checklist

Target: **< 200 lines** (comfortable headroom under the 500-line limit).

---

### Step 5: Deploy

```bash
# Copy to skills directory (Cowork mode)
cp SKILL.md /mnt/skills/user/<skill-name>/SKILL.md
mkdir -p /mnt/skills/user/<skill-name>/references/
cp references/*.md /mnt/skills/user/<skill-name>/references/
```

**Important:** `/mnt/skills/user/` is container filesystem — only persistent within the Cowork session. To make changes permanent, paste the new SKILL.md into the Cowork UI skill editor (`</>` button). references/ files currently have no UI upload path — must be redeployed each Cowork session.

Load `references/packaging.md` for `.skill` file packaging instructions.

---

## Checklist

- [ ] Audit all skills, list violations
- [ ] Prioritize user skills (`/mnt/skills/user/`) over plugins
- [ ] Classify content: what stays, what moves
- [ ] Create references files (< 300 lines each, descriptive names)
- [ ] Rewrite SKILL.md (target < 200 lines)
- [ ] Add references pointers to SKILL.md
- [ ] Verify line counts after refactor
- [ ] Deploy to `/mnt/skills/user/`
- [ ] Remind user to paste new SKILL.md into Cowork UI for persistence
