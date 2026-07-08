# Task Content Templates

All content must be written in **English** regardless of user's input language.

## Research Task
```markdown
## Objective
[What should be investigated or achieved]

## Resources
- **Link**: [url]
- **Type**: [MCP Server / Tool / Documentation]
- **Category**: [Classification]

## Key Areas to Investigate
- [Topic 1]
- [Topic 2]
- [Topic 3]

## Questions to Answer
- [Question 1]
- [Question 2]

## Status
⏳ Not Started
```

## Simple Todo
```markdown
## Description
[What needs to be done]

## Steps
1. [Step 1]
2. [Step 2]
3. [Step 3]

## Notes
[Additional context]
```

## Task with Reminder
```markdown
> ⏰ **Reminder at HH:MM** — [context note]
> ⚠️ Open task in Notion → click Due field → enable "Remind: At time of event" for push notification.

## Description
[Task details...]

## Checklist
- [ ] Step 1
- [ ] Step 2
```

## Inferring properties from context

| Signal in user message | Property |
|---|---|
| "urgent", "ASAP", "critical" | Priority: High |
| "important", "soon" | Priority: Medium |
| "someday", "when free" | Priority: Low |
| "next week", "by Monday" | Calculate actual date |
| Tool/project name mentioned | Add as Tag |
| Default | Status: "To do", Priority: "Medium" |
