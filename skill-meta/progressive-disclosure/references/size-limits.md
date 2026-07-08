# Size Limits & Rationale

## Official thresholds

| File | Suggested limit | Reason |
|---|---|---|
| `SKILL.md` | < 500 lines | Always loaded into context when skill triggers |
| Each `references/` file | < 300 lines | Only loaded on demand, but still needs to be concise |
| Script output | < 50 lines | Only output goes into context, not the code itself |

## Why SKILL.md must be short

SKILL.md is injected **in full** into context every time the skill triggers, even if the user only needs 1 of 7 features. A 800-line skill means:
- ~600 lines of irrelevant code/examples still consume tokens
- Slower responses
- Risk of truncation at the end of the context window

## Why references/ can be longer

references/ files are **only loaded when needed** — Claude reads the pointer in SKILL.md and decides whether to load that file. Example: if the user only needs timestamp fixes, Claude loads `timestamp-fix.md` only, not `censor-rules.md`.

## How to measure violations

```bash
# Measure all skill files
find /mnt/skills/user /mnt/skills/plugins -name "*.md" | while read f; do
  lines=$(wc -l < "$f")
  echo "$lines $f"
done | sort -rn

# Only show SKILL.md violations
find /mnt/skills -name "SKILL.md" | while read f; do
  lines=$(wc -l < "$f")
  if [ "$lines" -ge 500 ]; then
    echo "❌ SKILL.md $lines lines: $f"
  elif [ "$lines" -ge 350 ]; then
    echo "⚠️  SKILL.md $lines lines: $f"
  fi
done

# Only show references/ violations
find /mnt/skills -path "*/references/*.md" | while read f; do
  lines=$(wc -l < "$f")
  if [ "$lines" -ge 300 ]; then
    echo "❌ references $lines lines: $f"
  fi
done
```

## Priority levels

| Lines | Priority | Action |
|---|---|---|
| > 700 | 🔴 Critical | Refactor immediately |
| 500–700 | 🟠 High | Refactor soon |
| 350–499 | 🟡 Medium | Monitor, refactor when convenient |
| < 350 | 🟢 OK | No action needed |

## Read-only vs writable paths

| Path | Permission | Writable? |
|---|---|---|
| `/mnt/skills/user/` | Read-write (Cowork) | ✅ Within session |
| `/mnt/skills/plugins/` | Read-only | ❌ |
| `/mnt/skills/public/` | Read-only | ❌ |
| `/mnt/skills/examples/` | Read-only | ❌ |

Skills in `/mnt/skills/plugins/` are managed by Anthropic/publishers — cannot be edited directly.
