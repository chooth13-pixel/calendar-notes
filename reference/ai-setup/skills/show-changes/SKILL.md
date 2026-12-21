---
name: show-changes
description: Show the text changes made in the previous response, in the before/after layout. Use when the user asks to see what changed, for example "show changes", "show me the edits" or "what did you change".
---

# Show changes

> Copied on 2026-12-21 from the project's skills.

Show the changes made in the previous response, so the user can check them.

## Steps

1. **Collect the changes.** Take every file edit from the previous response, using the old and new text from those edits in this conversation. If a change was made through a shell command, or the old text isn't in the conversation, read the file, show the current lines, and say that the old lines aren't available.
2. **Show each change.** For each file, give its path, then each change in the layout from "Show changes" in `CLAUDE.md`. Show full lines and never shorten them with "...".
3. **New or deleted files.** For a new file, say that it's new and show its full content. For a deleted file, say that it was deleted.
4. **Nothing changed.** If the previous response made no file changes, say so.

## Rules

- Show only. Don't edit anything.
- Don't use git in this skill.
- Keep any notes short and in plain language, per the Tone rule in `CLAUDE.md`.
