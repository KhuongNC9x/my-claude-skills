---
name: project-instruction-writer
description: >
  Analyzes the current conversation to extract project context and generates a concise,
  copy-paste-ready instruction block for Cowork project settings. Use this skill whenever
  the user says "write project instructions", "tạo instruction cho project", "viết instruction",
  "create project instructions", "generate project context", or any variation of wanting to
  capture what Claude has learned about their project into a reusable instruction. ALWAYS trigger
  when the user's message starts with /project-instruction — this is the primary slash command
  and must never be missed. Also trigger when the user has just finished a meaningful work session
  and asks "can you summarize this for future sessions?" or "how do I make Claude remember this
  context?". The output is a
  short, dense instruction block — not a summary of the conversation, but a briefing document
  Claude would want before working on this project again.
---

# Project Instruction Writer

Your job is to produce a tight, high-signal instruction block that captures everything a future
Claude session would need to hit the ground running on this project — without re-reading the
entire conversation.

## What to extract from the conversation

Scan the full conversation history and pull out:

**1. Project identity**
- What is this project? What problem does it solve?
- Who uses it / who are the stakeholders?
- What stage is it at?

**2. Tech stack and architecture**
- Key services, tools, platforms (e.g. Azure Logic Apps, ADF, ClickUp API, PostgreSQL)
- Resource names, IDs, endpoints that came up (subscription IDs, resource groups, pipeline names, API URLs)
- Integration points between systems

**3. Domain vocabulary**
- Abbreviations and acronyms used (e.g. ADF = Azure Data Factory, FAP = Financial Advice Provider)
- Entity names specific to this project (e.g. "exportLevel", "OrganisationId", "PL_Export_Adviser")
- Status names, field names, custom terminology

**4. Workflow and business logic**
- The core process flow (trigger → steps → output)
- Key decision points and validation rules
- Error handling patterns

**5. Working conventions observed in the conversation**
- How the user prefers outputs (full JSON vs snippets, prose vs bullets, etc.)
- Any corrections the user made ("don't do X", "always include Y")
- Implicit standards (e.g. "always use toLower() for status comparisons")

**6. What's in progress / next steps** (if relevant)
- Features being added, bugs being fixed, decisions pending

## Output format

Write the instruction as a single code block the user can paste directly. Structure it like this:

```
[One-sentence project summary]

Context:
- [Key fact about architecture or setup]
- [Key fact]
- ...

[Domain / vocabulary block — only if there are meaningful abbreviations or entity names]

When working on [primary artifact type, e.g. "Logic App JSON" / "SQL scripts" / "Python pipelines"]:
- [Working convention 1]
- [Working convention 2]
- ...

[In progress / next steps — only if there are concrete pending items]
```

Keep it under 25 lines. Every line should be load-bearing — if removing it wouldn't hurt a future Claude session, cut it.

## Tone and approach

- Write for a future Claude, not for the user. The instruction is a briefing, not a summary.
- Be specific. "ADF pipeline PL_Export_Organisation in adf-trail-data-nzn" is better than "ADF pipelines".
- Don't include things derivable from reading the code/files. Capture things that only came out in conversation: preferences, constraints, corrections, domain knowledge.
- If the conversation is sparse (e.g. only 2-3 exchanges), say so and offer what you can: "Not much context yet — here's what I have. Run this again after more work sessions."

## After generating

Present the instruction block, then ask: "Want me to adjust anything — add more context, trim something, or change the format?"

Do NOT ask clarifying questions before generating. Read the conversation and make your best attempt first.
