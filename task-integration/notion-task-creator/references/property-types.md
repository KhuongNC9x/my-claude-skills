# Property Types Reference

## Text
```javascript
Name: "Task title"
```

## Select (Status, Priority)
Use exact option names from schema:
```javascript
Status: "To do"     // or "Doing", "Finished"
Priority: "High"    // or "Medium", "Low"
```

## Multi-Select (Tags)
Must be JSON string, not array:
```javascript
Tags: '["Claude", "Research", "API"]'   // ✅
Tags: ["Claude", "Research"]            // ❌ won't work
```

## Date — EXPANDED FORMAT REQUIRED
```javascript
// Date only
"date:Due:start": "2026-05-19",
"date:Due:is_datetime": 0

// Datetime with time
"date:Due:start": "2026-05-19T14:30:00",
"date:Due:is_datetime": 1

// Date range
"date:Due:start": "2026-05-19",
"date:Due:end": "2026-05-26",
"date:Due:is_datetime": 0
```
Never use: `Due: "2026-05-19"` ❌

## Relation
```javascript
"Parent item": '["https://notion.so/page-id"]'
```

## Date calculations
```javascript
const today = new Date();
// Next Monday
const nextMonday = new Date(today);
nextMonday.setDate(today.getDate() + (1 + 7 - today.getDay()) % 7);
const dateStr = nextMonday.toISOString().split('T')[0]; // "2026-05-12"
```

Common expressions: "next Monday/Friday" → calculate day, "in 2 weeks" → +14 days, "end of month" → last day of current month.
