# my-claude-skills

A collection of custom Claude skills for general personal productivity and workflow automation.

## Structure

### `task-integration/`
Skills that create tasks/to-dos in external tools.

- **clickup-personal-list-task** — Creates a task in the user's ClickUp Personal List (My Tasks).
- **notion-task-creator** — Creates research tasks or to-do items in a Notion Task Board database.

### `skill-meta/`
Skills for auditing and improving other skills.

- **progressive-disclosure** — Audits and refactors skills to follow Progressive Disclosure standards (SKILL.md size limits, reference file structure).
- **skill-naming** — Audits skill names against Anthropic's naming conventions and suggests improvements.

### `productivity/`
General-purpose productivity and prompt-engineering skills.

- **project-instruction-writer** — Extracts project context from a conversation and generates a copy-paste-ready instruction block for Cowork project settings.
- **recursive-summarization** — Compresses an entire conversation into a structured summary ready to paste into a new chat.
- **prompt-structuring** — Transforms verbose or vague requests into a structured Role/Task/Output/Constraints prompt.

### `subtitle-translation/`
Skills for Chinese-to-Vietnamese subtitle translation and QA.

- **zh-vi-translate** — Translates SRT subtitle files from Chinese to Vietnamese with natural, context-appropriate forms of address.
- **srt-review-new** — Full review of translated SRT files: timestamp fixes, platform content-violation checks, laughter filtering for dubbing, profanity censoring, dubbing speed checks, and character name unification.

## Notes

- Each skill folder contains a `SKILL.md` (and a `references/` folder where applicable) that can be loaded directly into Claude/Cowork.
