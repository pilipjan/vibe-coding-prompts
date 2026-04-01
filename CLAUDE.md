# Project Instructions (Claude Code / Agents)

This repository is a **prompt library**. Prompts live in `prompts/` as GitHub Models-compatible YAML files: `*.prompt.yml`.

## When asked to add a new prompt

- Create a new file under the right category folder in `prompts/`.
- Keep YAML valid and readable.
- Use `{{variables}}` placeholders in the user message content.
- Include: `name`, `description`, `model`, `modelParameters`, `messages` (system + user), and at least 1 `testData` example.

## Editing existing prompts

- Prefer small, incremental changes.
- Avoid renaming files unless requested.
- Keep outputs **structured** (headings, numbered lists, checklists) and **actionable**.

