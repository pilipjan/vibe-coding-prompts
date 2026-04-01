# Using these prompts as “skills” (Claude / Cursor / Antigravity-style)

This repo stores reusable prompts in `prompts/**/*.prompt.yml`. You can use them as building blocks across tools.

## Cursor (recommended)

1. Keep this repo cloned somewhere on disk.
2. In any project where you want these prompts, copy or symlink the ones you use into that project (or just open this repo in Cursor when you want to run a prompt).
3. Cursor “Project Rules” live in `.cursor/rules/*.mdc` (this repo includes one in `.cursor/rules/` already).

## Claude Code

- Put repo-specific persistent instructions in `CLAUDE.md` (this repo includes one).
- Install “skills/plugins” in Claude Code using Claude’s plugin system or ClaudePluginHub.

## Antigravity Skills

- Antigravity Skills is a directory of security-reviewed skills across tools; use it to discover and then install the skills you want for your environment.

