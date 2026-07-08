---
name: notion-task-creator
description: Create research tasks or todo items in Notion Task Board databases. Use this skill whenever the user wants to create tasks, todos, research items, or action items in Notion - especially when they mention creating tasks from a list, converting ideas to tasks, or organizing work in Notion. **ALWAYS trigger this skill when the user types "/notion-task" at the beginning of their message.** Also trigger for phrases like "create Notion tasks for these" or "add these to my Notion task board" without specifically mentioning the skill.
---

# Notion Task Creator

Automates task creation in Notion Task Board: schema detection, property mapping, date formatting, batch creation.

> **References** (load khi cần):
> - `references/property-types.md` — property formats, date syntax, calculations
> - `references/content-templates.md` — task body templates + property inference rules
> - `references/examples.md` — full worked examples

---

## 🌐 Language Policy (CRITICAL)

**ALL content written into Notion MUST be in English**, regardless of user's input language. This includes: task Name, body content, checklists, notes. Keep code/SQL/URLs as-is.

Confirm back to the user in **their original language**.

| User input (Vietnamese) | Task Name (English) |
|---|---|
| "tạo task fix bug login khẩn cấp" | "Fix urgent login bug" |
| "nhắc tôi uống thuốc lúc 8h tối" | "Take medication at 8 PM" |
| "review báo cáo Q4 trước thứ 6" | "Review Q4 report before Friday" |

---

## Workflow

### Step 1: Locate Task Board database

```javascript
await Notion.notion_search({
  query: "Task Board",
  query_type: "internal",
  filters: {},
  page_size: 5
})
```

If multiple results → ask user to clarify.

### Step 2: Fetch database schema

**CRITICAL — always do this before creating tasks.**

```javascript
await Notion.notion_fetch({ id: "<database_id>" })
```

Returns: `data_source_id` (collection://...), property names/types, available status/priority/tag options.

### Step 3: Prepare task data

Load `references/property-types.md` for format details and `references/content-templates.md` for inferring priority/tags/dates from context.

Key rules:
- Tags → JSON string: `'["Tag1", "Tag2"]'`
- Dates → expanded format: `"date:Due:start"`, `"date:Due:is_datetime"`
- Default: Status `"To do"`, Priority `"Medium"`

### Step 4: Batch create

```javascript
await Notion.notion_create_pages({
  parent: {
    data_source_id: "<collection://...>",  // from Step 2, NOT database_id
    type: "data_source_id"
  },
  pages: [
    {
      properties: {
        Name: "Task title",
        Status: "To do",
        Priority: "Medium",
        Tags: '["Tag1"]',
        "date:Due:start": "2026-05-19",
        "date:Due:is_datetime": 0
      },
      content: "## Objective\n\n...",
      icon: "✅"
    }
    // ... more tasks
  ]
})
```

Batching: 1–20 tasks → single call. 20+ → batches of 20 with progress updates.

### Step 5: Confirm

Reply to user in their language with: tasks created count, links from API response, note about manual reminder setup if requested.

**Reminder limitation**: Cannot set via API — user must: open task → click due date → enable "Remind: At time of event".

---

## Error Handling

| Error | Cause | Fix |
|---|---|---|
| `validation_error` on properties | Wrong property name or value | Check exact names (case-sensitive), valid option values |
| `data_source_id` not found | Used `database_id` instead | Extract `collection://` URL from fetch result |
| Tags not showing | Passed as array not string | Use `'["Tag1"]'` not `["Tag1"]` |
| Date not setting | Used direct property name | Use `date:Due:start` + `date:Due:is_datetime` |

---

## Quick Reference

```javascript
// 1. Search
notion_search({ query: "Task Board", query_type: "internal" })

// 2. Fetch schema
notion_fetch({ id: "database_id" })

// 3. Create
notion_create_pages({
  parent: { data_source_id: "collection://...", type: "data_source_id" },
  pages: [{
    properties: {
      Name: "Task name",
      Status: "To do",
      Priority: "Medium",
      Tags: '["Tag1"]',
      "date:Due:start": "2026-05-19",
      "date:Due:is_datetime": 0
    },
    content: "## Objective\n...",
    icon: "✅"
  }]
})
```

**Checklist:**
- [ ] 🌐 Task Name + body in English
- [ ] Fetch schema first
- [ ] Use `data_source_id` (not `database_id`)
- [ ] Tags as JSON string
- [ ] Dates with expanded syntax
- [ ] Confirm back in user's language
