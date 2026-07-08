---
name: prompt-structuring
description: >
  Transforms any verbose or vague request into an optimized structured prompt using the
  Role/Task/Output/Constraints format. ALWAYS trigger this skill when the user's message
  starts with /distill — this is the primary slash command trigger and must never be missed.
  Also trigger when the user says "structure this prompt", "distill prompt", "optimize prompt",
  "make this prompt shorter", "write a prompt for...", or is preparing an instruction for a
  Cowork automation/workflow. Also trigger when the user describes a task and asks
  "how should Claude handle this?" — a clear signal they need a structured prompt.
---

# Prompt Structuring Skill

Turn any verbose or ambiguous request into an optimized structured prompt —
concise, clear, token-efficient, and reusable.

**Primary trigger:** `/distill [your raw request or task description]`

---

## Workflow

### Step 1 — Understand the raw request

Read or ask:
- What is the task to be done?
- What is the subject/context? (email, code, document, data…)
- What should the output look like?
- Are there any important constraints? (language, length, format, tone…)

If the request is already clear enough → skip asking, go straight to Step 2.

---

### Step 2 — Apply Role/Task/Output structure

Use the template below, keeping only fields that add value — drop any field that is unnecessary:

```
Role: [Required role/expertise — 3–6 words]
Context: [Brief context if needed — 1 sentence, omit if obvious]
Task: [Action verb + specific object]
Constraints: [Key constraints — short bullets, omit if none]
Output: [Desired format + length]
```

**Compression principles:**
- Use keywords instead of full sentences
- Use `+`, `/`, `→` instead of "and", "then", "in order to"
- Remove greetings, pleasantries, and self-evident explanations
- Merge related steps into one line using `→`

---

### Step 3 — Output

Return **2 parts**:

**1. Structured Prompt (ready to copy-paste):**
```
[Structured prompt here]
```

**2. Short notes (optional — only when something important is worth flagging):**
- Estimated token savings
- Reason for keeping/dropping certain fields
- Suggested variants if context changes

---

## Reference Examples

### Example 1 — Debug code

**Input (verbose):**
> "Hi Claude, today I want you to act as a senior data expert. Please look at this Python code for me, find any logic errors, explain why they're wrong, and fix it for me in the most optimal way possible..."

**Output (distilled):**
```
Role: Senior Data Engineer
Task: Debug logic + optimize Python code below
Output: Fixed code + explanation ≤3 lines
[code]
```
*Savings: ~45 tokens → ~18 tokens*

---

### Example 2 — Email triage

**Input:**
> "Read this email and tell me what the main content is, whether it needs an urgent reply, and if so how I should respond appropriately."

**Output (distilled):**
```
Role: Executive assistant
Task: Triage email below → classify(urgent/normal) + summarize(2 lines) + draft reply if needed
Tone: Professional
Output: Markdown — Priority | Summary | Draft (if needed)
[email]
```

---

### Example 3 — Write a report

**Input:**
> "Based on this month's sales data, write a summary report for leadership, highlighting the key wins, areas of concern, and recommended actions."

**Output (distilled):**
```
Role: Business analyst
Context: Monthly sales data (attached)
Task: Write executive summary → highlights + risks + recommended actions
Audience: C-level, non-technical
Output: Markdown, ≤300 words, 3 sections
```

---

## Notes for Cowork Automation

When an instruction is used inside an agentic loop (repeated multi-step execution):
- **Compress aggressively** — every token in the instruction is resent at *every step*
- Separate **static instruction** (Role, Output format) from **dynamic content** (input data)
- Use explicit placeholders: `[INPUT]`, `[FILE]`, `[DATA]` instead of embedding data in the instruction
- If loop >10 steps → consider adding a periodic summarization step every 5 steps to prevent quadratic token growth
