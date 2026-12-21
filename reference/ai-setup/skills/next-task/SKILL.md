---
name: next-task
description: Mark a build task finished, moving its file from todo/ to done/ and pointing the checkpoint at the next task, then ask whether to start that task. If no task is in progress, close nothing and start the next task. Use when a task's test cases all pass and the user says it's done, or when the user wants to move on, for example "task 05 done", "mark this complete" or "next task".
---

# Next task

> Copied on 2026-12-21 from the project's skills.

Close out one task and line up the next one. This is the "Next" step of the task flow in `CLAUDE.md`.

## Steps

1. **Find the task.** Use the number or name the user gave. If none is given, use the task in progress whose **Checked** line is filled in. If several are, ask which one, with the question pop-up. If tasks are in progress but none has **Checked** filled in, name them with their current steps and stop. If none is in progress, see below. If the task isn't in `todo/`, say so and stop.
   - **No task in progress:** if the user gave no task, and no file in `todo/` has its **Current step** line set, nothing has been started. Close nothing, and change no file except that task's **Current step** line: set the lowest-numbered task's line to "describe" and start it at turn 1 of the task flow instead (see Tasks in `CLAUDE.md`), then stop.
2. **Check that it's really done.** The file's **Checked** line must be filled in, and every item under Test cases must be marked as passing. If anything is missing, name what's missing and stop. Don't fill in results the user hasn't confirmed.
3. **Move the file.** Set its **Current step** line to "done", then move it from `todo/` to `done/`, keeping its name.
4. **Update the checkpoint.** In `<checkpoint-file>`:
   - Remove any open issue this task settled.
   - Update the date.
5. **Report.** In one or two lines, say what was closed and which task comes next. If the next task's notes hold a deferred question, say it will be asked at that task's "explore" step.
6. **Ask to start.** Ask, with the question pop-up, whether to start the next task now. If yes, set its **Current step** line to "describe" and start it at turn 1 of the task flow. If no, stop. Skip this step if there is no next task.

## Rules

- Don't use git in this skill.
- Never start a pipeline.
- Ask questions following Questions in `CLAUDE.md`. The only question is whether to start the next task. Deferred questions wait for the task's "explore" step.
- If the phase's `todo/` folder is now empty, say that the phase's tasks are all done. The next task is then the lowest-numbered task in the next phase's `todo/` folder. Phases run in the order of their folder names, with a lettered phase after its number and before the next number (`phase-1`, `phase-1a`, `phase-2`); if there is none, name no next task.
