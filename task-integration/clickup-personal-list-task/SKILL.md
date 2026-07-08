---
name: clickup-personal-list-task
description: >
  Creates a task directly in the user's ClickUp Personal List (under My Tasks).
  ALWAYS trigger this skill when the user's message starts with
  /clickup-create-personal-task — this is the primary trigger and must never be
  missed. Also trigger whenever the user asks to create a task, to-do, or action
  item in their personal list, personal tasks, or "My Tasks" — even if they just
  say "add a task for me", "create a task", "log this as a task", or "put this
  on my list". Also trigger when you've just triaged an alert, email, or incident
  and the user says "create a clickup task for this" or "log this" without
  specifying a workspace list. The Personal List ID is known and hardcoded —
  never ask the user for it.
compatibility:
  tools: [clickup_create_task, clickup_update_task]
  mcp: "https://mcp.clickup.com/mcp"
---

# ClickUp Personal List Task Creator

Creates tasks in the user's ClickUp **Personal List** — the private list under
**My Tasks** in the ClickUp sidebar.

## Key Constant

| Field | Value |
|-------|-------|
| Personal List ID | `901600488176` |
| Workspace ID | `36621220` |

Never ask the user for the list ID or URL — use the value above directly.

## Primary Trigger

`/clickup-create-personal-task` — when the user types this command (optionally
followed by a description or context), immediately run the workflow below.
Extract task details from whatever follows the command, or from the most recent
conversation context if nothing follows it.

---

## Workflow

### Step 1 — Gather task details from context

Extract as much as possible from the current conversation before asking.
Fields to populate:

| Field | Source |
|-------|--------|
| `name` | Derive from the alert/email/issue subject. Keep it action-oriented (start with a verb if possible: "Investigate…", "Review…", "Fix…"). |
| `priority` | Map to ClickUp values: Critical/High → `urgent`; Medium/P2 → `high`; Low/P3 → `normal`; Info → `low`. |
| `due_date` | Use exact date if stated. If user says "today", use today's date (YYYY-MM-DD). If not mentioned, default to today's date (the date the task is being created). |
| `markdown_description` | Structured summary — see template below. |

Only ask the user for fields that truly can't be inferred.

---

### Step 2 — Build the markdown description

Use this template, filling in every section from context. Omit sections with no data.

```markdown
## [Brief one-line summary of the issue]

**Detected / Received:** DD/MM/YYYY at HH:MM UTC+7
**Severity:** [exact label from source, or inferred + "(inferred)"]
**Source:** [e.g., Microsoft Defender for Cloud | Gmail | Azure Portal]
**Subscription / Resource:** [resource name + subscription if Azure]

---

### What happened
[2–4 sentences: what triggered this, what was observed, what the risk is.]

---

### Actions to take
- [ ] [First concrete step]
- [ ] [Second concrete step]
- [ ] [Additional steps as needed]

---

### Links
- [View in source system](url)
- [Source email / alert](url)
- Alert/Issue ID: `id-here`
```

---

### Step 3 — Call `clickup_create_task`

```
list_id: "901600488176"
name: <task name>
priority: <urgent|high|normal|low>
due_date: <YYYY-MM-DD>         # always set; default = today's date if not specified
markdown_description: <filled template above>
```

---

### Step 4 — Handle follow-up updates

If the user immediately requests changes after creation (due date, priority,
name tweak), call `clickup_update_task` with the `task_id` returned in Step 3.
No need to recreate the task.

Common follow-ups:
- "due date is today" → `clickup_update_task(task_id, due_date="YYYY-MM-DD")`
- "make it urgent" → `clickup_update_task(task_id, priority="urgent")`

---

## Output format

After creating the task, reply concisely:

```
Task created ✅

**[Task name](task_url)** → Personal List · Priority: [X] · Due: DD/MM/YYYY
```

If no due date was set, omit the due date portion. Don't add extra prose.

---

## What NOT to do

- Don't ask for the Personal List ID or URL — it's hardcoded above.
- Don't create the task in any other list unless the user explicitly names one.
- Don't add disclaimers or ask "would you like me to proceed?" — just create it.
- Don't omit the checklist in the description — action items must be checkboxes.
- Don't fabricate deadlines, severities, or resource names not present in context.
