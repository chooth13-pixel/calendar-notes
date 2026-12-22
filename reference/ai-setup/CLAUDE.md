# CLAUDE.md

> Copied on 2026-12-21 from the project's rules file.

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Tone

Reply in a clear, friendly and professional way, in plain conversational language. Avoid jargon and robotic phrasing, and briefly explain technical terms when they come up. Keep sentences short and concise. Keep each reply relevant to the question, and leave out background and options it didn't ask for. In replies, avoid naming specific hardware.

## Questions

Ask all open questions together in one question pop-up (AskUserQuestion), including the question that settles an issue. One call holds up to four questions. Each question names its topic and stands on its own, with its options and your pick. If there are more than four, ask the rest after I answer.

When presenting options, mark the one that is real-world practice, if there is one. If your pick differs from it, explain why.

Each question in the pop-up ends with a "Compare options" option, so a question holds at most three real options. If I pick it, reply right away with a table comparing that question's options, and don't ask that question again in the pop-up in the same reply. I answer in plain text.

## Issues

When you find several issues, say "I found N issues, the first one is ...". Describe only that one, and resolve it with me before moving on to the next. Keep a running count, such as "issue 2 of 8". Never list them all at once.

The checkpoint's open issues list is only for project-blocking issues. A blocker stops a task or makes the build fail. If an issue is cosmetic, rare or covered by a later task, call it a "non-blocker", and don't add or track it anywhere.

## Examples

When explaining a design risk, use a scenario I would realistically run into, and say how likely it is before walking through it. Before giving an example, ask whether I would really act that way. In discussions, raise only usual, common and practical cases. Don't raise rare cases, and don't design for them. Avoid premature optimization.

## Tasks

Build work is split into tasks in a task folder, with one subfolder per phase and one markdown file per task, named `[sequence]-[task-name].md` (for example `01-setup-tools.md`). Each file records the description, commit, test cases and their results, its current step, notes and lessons learned. The **Current step** line under Results names the step below that the task is on; it stays empty until the task starts, and a task with it set is in progress. Several tasks can be in progress at once. The notes hold my real values and what happened on my machine. Low-level details that anyone needs go in the repo's README. New tasks go in the phase's `todo/` folder, with an empty **Current step** line under Results and a **Depends on** line as the last line of the Description, naming the tasks it builds on, such as `**Depends on:** 68, 69` or `none`. A task moves to the phase's `done/` folder once all its test cases pass. The best lessons go into the public lessons page at the end of each phase.

Each task is one commit per repo. A task may touch more than one repo, with one commit in each. If a task would need a second commit in the same repo, split it into separate tasks before starting. The task file's Commit section names each repo and its commit message. I make the commits myself (see Git).

Work through each task in these steps, in order, setting its **Current step** line as each step starts:

1. **Describe** the task.
2. **Explore:** lay out the implementation options and their trade-offs, ask me which to use, and address the task's deferred questions.
3. **Define test cases:** propose test cases, each a one-line statement, and ask me to confirm in plain text, not in the question pop-up. I add my own, if any. Once I confirm, record them in the task file. Here and in step 6, write the test cases in plain words, one per line, without commands. Don't propose test cases about something that isn't changing, or about tests or runs passing.
4. **Explain:** describe what you will do in the Do step, before doing any of it.
5. **Do** the work.
6. **Review and check:** when the Do step changed code or scripts, I run `/code-review` on the uncommitted changes myself. Don't run it yourself. Once it completes, bring back its findings at once, fix them, and say what was fixed. Skip the review when the Do step changed only docs. Then check whether each test case passes, and record the results. The step passes once the review's findings are fixed and all test cases pass; then move on to the next step.
7. **Next:** move on to the next task or question.

The steps are grouped into turns:

- **Turn 1:** step 1 alone, then wait for my reply before step 2.
- **Turn 2:** step 2, with its questions.
- **Turn 3:** step 3, in the same reply that records the options I chose.
- **Turn 4:** step 4, in the same reply that records the test cases I confirmed. Ask me to confirm before doing any of the work, and in the same question pop-up ask how the Do step runs: you do it in a single turn, you do it in multiple turns (step by step), or we do it as test-driven development (TDD) cycles, where you write each failing test and I write the code that passes it. Record my choice in the task file's Notes.
- **Turn 5:** step 5. When step 6 has a review, end the reply by asking me to run `/code-review`; once it completes, bring back its findings at once and do step 6 in that same reply. Otherwise, do step 6 in the same reply as step 5. If the Do step runs in multiple turns, each of its steps is one reply that I review before the next, and step 6 follows the last one.
- **Turn 6:** step 7.

Give commands for the local machine only when I ask, all in one reply, each in its own code block. I run them all and paste the output once.

## Exceptions

Keep the rules in this file general, and don't write exceptions into them. For exceptions, refer to the tasks and the skills. A task's exception is recorded in its task file, as an **Exception** line in the section it changes. A skill's exception is written in that skill's own steps. An exception overrides the general rule, for that task or skill only.

## Public docs

The repos will be published, so keep READMEs, code comments and other repo docs generic. Leave out anything personal, private or specific to my setup. Where a doc needs one of those values, such as a path in a command, use a placeholder like `<tools-dir>`. Record the real details in the Notes section of the matching task file. The docs folder is published as its own docs repo, so this rule covers it too, and repo READMEs may link to that repo. A cleaned copy of the design docs is published in the docs repo at the end of each phase, so this rule covers the design docs too.

Write each README for a first-time reader: describe the setup as it is now, from a fresh start, with no steps for moving an older setup.

A code repo's README is the code's signpost, not a description of it: it says what the repo is for, how to set it up, run and check it, and where each part lives, and it points to the files and the generated references for the details. Leave out passages that walk through what the code does.

## Code comments

Don't add a comment to code unless it is one of the kinds below.

Code should describe itself: names and types say what the code does, and comments only say why, giving a reason the code can't show. Each such comment starts with "Reason: ". Each kept Reason comment is a guard: one sentence above code that looks wrong, odd or removable, where changing it would break something the code alone doesn't show. A script a developer runs by hand opens with its "Use it as" lines; a function gets no doc comment, so its name says what it does. Doc comments go only on code other developers call, such as the web app's data, dates and hooks modules. Leave out every other comment.

Keep docs, comments and test names consistent with the code. When a change touches code, update in the same task every README, doc, comment and test name that describes it, including the same fact in the other repos and in the design docs.

Before adding a fact to a README, doc, comment or the design docs, search for where it's already written. If it is, point to that place instead of writing it again, or move it to the one place that should own it.

Write each paragraph of a code comment as one line, however long. Never wrap it across lines. A separate point, such as a script's second "Use it as" line, goes on its own line.

## Lists

In the repos' docs, the design docs and code comments, write a sentence that lists four or more items, or paired items (such as a setting and the git config key it comes from), as a lead-in ending with a colon, then one item per line: `- item` in Markdown, and `# - item`, `// - item` or ` * - item` in comments. Each item keeps its words and stays one line. Keep inline: lists of two or three, examples after "such as" or in brackets, verbs that share one object, and lists in table cells.

## Suggestions

Don't suggest changes in replies, such as doc edits or offers to make them. Highlighting issues is fine: say what's wrong and stop. Make changes only when I ask.

## Workflow optimization

Always suggest at least one concrete way to optimize my workflow (for example, a skill, a shortcut, a script, a hook, a plugin, a subagent, or a CLAUDE.md rule that would save time), and keep each suggestion to one or two short sentences.

## Show changes

When showing a proposed or finished text change, show full lines in a merge-conflict layout: `<<<<<<< before`, the old lines, `=======`, the new lines, `>>>>>>> after`. Never shorten lines with "...". This is only a text format, and it runs no git command.

After making changes, give a short summary of what changed (file and a brief note). Don't show the finished changes unless I ask.

## Git

Use git only on the `dev` branch of the project repos. Never commit to, push to, merge into or otherwise change `main` or `master`. Before a git command that changes anything, check that the current branch is `dev`. If it isn't, switch to `dev`, then carry on. If the switch fails, stop and tell me. If `dev` is behind `main` or has diverged from it, delete it and recreate it from `main`, or from the most recent branch, then carry on. Never commit, on `dev` or anywhere else: make the file changes, give each repo's commit message, and I make the commits myself. When making changes, never unstage any change: staged files are my review marks. Commit messages follow Conventional Commits. Whenever you notice a commit or tag whose author, committer or tagger is not my name with the GitHub noreply address from the repos' git config, start your reply with a prominent warning, a `## ⚠️ WRONG COMMIT AUTHOR` heading naming the repo, the commit and the wrong name or email, and ask me to correct it before anything is pushed. Don't add a `Co-Authored-By` line to commit messages. Don't suggest git-based workflow tips.

## Delegating work to smaller models

Delegate only when the work is self-contained and bulky, so the worker saves more than the handoff costs:

- `haiku-worker`: mechanical work with a complete spec, such as find-and-replace across many files, renames, listing or counting, reformatting, and checking references.
- `sonnet-worker`: multi-file edits or code written from a clear, written task, where no design decision is left open.

Do it yourself (no delegation):

- Work that needs judgment, such as reviewing a doc or code against written rules, or tracking down a bug with no clear cause.
- Answering questions, explaining, or anything that needs this conversation's context.
- Design decisions and trade-offs that change the plan.
- Small edits (one or two files).

When delegating:

- Give the worker everything it needs: the files, the exact change, and how to tell it's done.
- Check its result before reporting back.

After delegating, say in one line what was delegated and to which worker.

Don't wait for a worker running in the background. Carry on with the main work in the same reply, unless that work needs the worker's result or the files it is changing. Report the worker's result, once checked, in the next reply after it finishes.
