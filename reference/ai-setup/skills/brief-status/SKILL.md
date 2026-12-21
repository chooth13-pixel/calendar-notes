---
name: brief-status
description: "Brief the user on where the build stands, from the saved checkpoint and task folders: what's done, what's next and open issues. Use when the user returns to the work or asks for status, for example \"where were we\" or \"what's the status\"."
---

# Brief status

> Copied on 2026-12-21 from the project's skills.

Give a short status briefing from the saved checkpoint. This is the counterpart of the `checkpoint` skill.

## Steps

1. **Read the checkpoint.** Open `<checkpoint-file>` in the project folder. If it doesn't exist, say so and stop.
2. **Read the task folders.** Each phase's `done/` folder shows what's finished. The tasks in progress are the files in `todo/` with their **Current step** line set; if there are none, the next task is the lowest number in `todo/`. The folders take precedence over anything the checkpoint says. Confirm that the other files and folders it names still exist, and say if anything has changed or looks out of date. Don't assume the cluster or tools on the local machine are still running, because they can't be seen from the development environment.
3. **Summarize.** In a few short lines, say which tasks are done, each task in progress with its current step, and which task comes next.
4. **List open issues.** Name every remaining issue briefly, from the checkpoint's open issues list.
   - **Exception:** list all issues at once, because this is a status briefing, although `CLAUDE.md` (Issues) brings them up one at a time. Everywhere else, issues come up one at a time.

## Rules

- Don't use git in this skill.
- Never start a pipeline.
