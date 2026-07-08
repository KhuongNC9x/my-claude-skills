# Packaging & Deployment

## Persistence reality in Cowork

| Action | Persistent? |
|---|---|
| Write to `/mnt/skills/user/` in Cowork session | ❌ Lost when session ends |
| Paste new SKILL.md into Cowork UI editor | ✅ Permanent |
| Upload `.skill` file via Cowork UI | ✅ Permanent |

**Conclusion:** To permanently update a skill, use the Cowork UI — writing to the container alone is not enough.

---

## Deploy via Cowork UI (correct method)

### SKILL.md only (no references)
1. Go to Cowork → Skills → select skill
2. Click `</>` icon (source editor) in top-right corner
3. Select all → paste new SKILL.md content → Save

### With references/ files
Cowork UI currently **does not support uploading references files** directly.

Workarounds:
1. Paste new SKILL.md into UI (step above)
2. Re-deploy references files to container at the start of each Cowork session via this skill or manually

Alternatively: merge the most critical references back into SKILL.md if total stays < 500 lines.

---

## Package as .skill file (for backup / sharing)

```bash
# Package skill into .skill file (ZIP archive)
python -m scripts.package_skill /mnt/skills/user/<skill-name>/

# Or manually if scripts not available:
cd /mnt/skills/user/
zip -r /mnt/user-data/outputs/<skill-name>.skill <skill-name>/
```

A `.skill` file is a ZIP containing the full skill directory (SKILL.md + references/).

---

## Verify after deployment

```bash
# Check line counts
wc -l /mnt/skills/user/<skill-name>/SKILL.md
wc -l /mnt/skills/user/<skill-name>/references/*.md

# Check structure
find /mnt/skills/user/<skill-name>/ | sort
```

Expected output after a good refactor:
```
< 200 lines  SKILL.md
< 300 lines  each references file
```

---

## Deployment checklist

- [ ] SKILL.md < 500 lines (target < 200)
- [ ] Each references file < 300 lines
- [ ] References pointers in SKILL.md point to correct paths
- [ ] Copied to `/mnt/skills/user/` (current Cowork session)
- [ ] SKILL.md pasted into Cowork UI for persistence
- [ ] Test: trigger skill and verify it works correctly
