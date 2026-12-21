---
name: checkpoint
description: Save where the build stands so work can resume later, including what's done, what's next and any open issues. Use when the user pauses work or asks for a checkpoint, for example "quick checkpoint" or "save where we are".
---

# Checkpoint

> Copied on 2026-12-21 from the project's skills.

Save the current state of the work to `<checkpoint-file>`, so a later session can pick it up.

## Steps

1. **Read the existing checkpoint.** Open `<checkpoint-file>` in the project folder. Update it rather than creating a second file. If it doesn't exist, create it.
2. **Update the task files first.** Record any confirmed test cases or test results in each task's file, and set the **Current step** line of each task in progress. Never move task files: closing a task belongs to the `next-task` skill.
3. **Update these checkpoint sections.** Keep each one short, and don't copy task details:
   - **Current step:** don't track it here: each task's step is the **Current step** line in its file (step 2). Don't list tasks: the `todo/` and `done/` task folders are the source of truth.
   - **Open issues:** problems found but not yet fixed, kept in one list in the order found, so they can be worked through one at a time. Add only issues that block the project: ones that would stop a task or make the build come out wrong. Leave out process, naming and tidiness issues. A new issue goes at the end of the list. Don't number the issues.
4. **Date it.** Use today's absolute date.
5. **Remove stale items.** Delete anything finished or no longer true.

## Report

Tell the user, in plain and short language, what was saved and what comes next.

## Rules

- Don't use git in this skill.
- Never start a pipeline.
- Don't save deferred questions here. They live in the Notes of the task they wait for.
- Save only what the repo doesn't already record. Low-level details belong in the repo's README or the task file's Notes section, split by audience (see Tasks and Public docs in `CLAUDE.md`).
