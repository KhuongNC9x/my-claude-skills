# Examples

## Example 1: Simple task list

**User**: "Create tasks for: 1) Review PR, 2) Update docs, 3) Fix bug #123"

```javascript
pages: [
  { properties: { Name: "Review PR", Status: "To do", Priority: "Medium", Tags: '["Work"]' } },
  { properties: { Name: "Update documentation", Status: "To do", Priority: "Medium", Tags: '["Work"]' } },
  { properties: { Name: "Fix bug #123", Status: "To do", Priority: "Medium", Tags: '["Work", "Issue"]' } }
]
```

---

## Example 2: Research tasks with due date

**User**: "Create research tasks for Slack MCP, Notion MCP, GitHub API. Due next Monday."

```javascript
pages: [
  {
    properties: {
      Name: "Research: Slack MCP Integration",
      Status: "To do", Priority: "Medium",
      Tags: '["Research", "MCP"]',
      "date:Due:start": "2026-05-19", "date:Due:is_datetime": 0
    },
    content: "## Objective\nExplore Slack MCP capabilities...\n\n## Key Areas\n- Available tools\n- Auth setup\n- Use cases",
    icon: "🔍"
  },
  // ... same pattern for Notion MCP, GitHub API
]
```

---

## Example 3: Vietnamese input → English task

**User**: `tạo task nhắc lúc 10:30 tối để thực hiện tư thế "Thải độc sớm" trước khi ngủ`

```javascript
{
  properties: {
    Name: 'Legs-up-the-wall pose ("Early Detox") before sleep',
    Status: "To do", Priority: "Medium",
    Tags: '["Health"]',
    "date:Due:start": "2026-05-14T22:30:00", "date:Due:is_datetime": 1
  },
  content: `> ⏰ **Reminder at 22:30** — 30 min before sleep (23:00).
> ⚠️ Open task → click Due → enable "Remind: At time of event".

## Steps
1. Lie on back, hips against wall, legs straight up (90°)
2. Hold 10 minutes, breathe steadily
3. Final bathroom trip → bed at 23:00

## Checklist
- [ ] 22:30 — Start pose
- [ ] 22:40 — Done, final bathroom trip
- [ ] 23:00 — Sleep`,
  icon: "🧘"
}
```

Confirm back to user **in their language** (Vietnamese): "Đã tạo task xong! Nhớ vào Notion bật reminder thủ công nhé."

---

## Example 4: Urgent bug

**User**: "Add urgent task: Fix production login bug ASAP"

```javascript
{
  properties: {
    Name: "Fix production login bug",
    Status: "To do", Priority: "High",   // "urgent" + "ASAP" → High
    Tags: '["Work", "Issue"]',
    "date:Due:start": "2026-05-14", "date:Due:is_datetime": 0  // today
  }
}
```
