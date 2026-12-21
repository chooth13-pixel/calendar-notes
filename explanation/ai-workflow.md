# How AI was used to build Calendar Notes

Calendar Notes was built with an AI coding assistant, Claude Code, doing much of the typing. This page explains how that worked: first the decisions, review and guardrails that stayed with me, then how the assistant was set up to fit them.

## Contents

- [What stayed with me](#what-stayed-with-me)
  - [Decisions](#decisions)
  - [Review catches](#review-catches)
  - [Guardrails](#guardrails)
- [How the assistant was set up](#how-the-assistant-was-set-up)
  - [A task flow with gates](#a-task-flow-with-gates)
  - [A rules file](#a-rules-file)
  - [Skills for repeated jobs](#skills-for-repeated-jobs)
  - [Cheaper models for bulky work](#cheaper-models-for-bulky-work)

## What stayed with me

The assistant proposed options and did the work; I chose between the options, reviewed the results and owned every commit.

### Decisions

The assistant laid out the options and their trade-offs, and often had a pick, but the choice was mine. Some that shaped the project:

- **Every change goes through a test branch.** Nothing reaches `main` without a passing pipeline run, and `main` waits for the end-to-end tests too. See [Every change through a test branch](decisions/0011-test-branches.md).
- **Measure before optimizing.** When the first load felt slow, the obvious answer was server-side rendering. I asked for a baseline first, and it showed one missing compression setting was the real cost. See [Lessons from phase 1](lessons/01-offline.md#measure-before-you-optimize).
- **A self-signed certificate trusted by hand.** A local signing tool would have been quicker, but its key could fake any website to my machine. A self-signed certificate's key can only fake the app's own names, a smaller risk if it ever leaks. See [Self-signed certificate trusted by hand](decisions/0007-self-signed-certificate.md).
- **Dropping Gherkin.** A trial of Gherkin scenarios for the end-to-end tests worked, but added a second layer to keep in step with the code, read only by developers. I dropped it for readable test names in the specs.
- **Promotion is a manual step, behind a signed tag.** A tested release goes live only when I promote it, and the cluster follows only a tag I have signed. See [Manual promotion](decisions/0014-manual-promotion.md) and [Live state on GitHub behind a signed tag](decisions/0013-signed-tag-on-github.md).

### Review catches

Reviewing the assistant's work, not just accepting it, caught things the tests could not:

- **A pipeline script that worked but was hard to read.** I had it tidied in a task of its own, before building more on it, rather than folding the clean-up into unrelated work.
- **A fix that was easy now and risky later.** One chart in the observability stack ignored the setting meant to turn it off. The assistant's first pick was to uninstall it while off. I asked which option was easiest to maintain, which moved the pick to one that removes nothing, so a later chart change can't cost the stored logs.
- **A help table in the wrong shape.** A "where to look" table in a README read first like a troubleshooting section, then like a table of contents. I had it turned into the README's contents list, near the top.

### Guardrails

These checks don't depend on trusting the assistant:

- **Tests and pipelines.** Every change runs these before `main` moves:

  - type checks
  - linting
  - unit tests
  - a secret scan
  - a security scan
  - an image scan
  - end-to-end tests in a throwaway test stack
- **My own code review.** After the assistant changes code or scripts, I run a code review on the uncommitted changes myself; once it completes, the assistant picks up its findings at once and fixes them. The assistant doesn't start this review of its own work.
- **I make the commits.** The assistant edits files and proposes each commit message; it never commits, pushes or touches `main`.
- **A rules file the assistant follows.** Described [below](#a-rules-file).

## How the assistant was set up

### A task flow with gates

Build work is split into small tasks, one file each, and each task is one commit per repo. Every task goes through the same steps, and the assistant records which step it is on:

1. **Describe** the task.
2. **Explore:** lay out the options and their trade-offs, and ask me which to use.
3. **Define test cases:** propose one-line test cases for me to confirm or add to.
4. **Explain:** say what the work will be before doing any of it, and wait for my go-ahead.
5. **Do** the work.
6. **Review and check:** for code or script changes, I run the code review, and the assistant picks up its findings and fixes them; then each test case is checked and recorded. The step passes only when the findings are fixed and all test cases pass.
7. **Next:** close the task and line up the next one.

Each step before Do is a gate where I can change course cheaply, before any work is built on a wrong choice. Writing the test cases before the work, not after, keeps "done" from meaning whatever the work happened to do.

### A rules file

A project rules file, loaded at the start of every session, tells the assistant how to work with me. Among its rules:

- Ask all open questions together, each with its options, the one that is common practice and its own pick.
- When it finds several issues, raise them one at a time and settle each before the next.
- Write plainly and briefly, and explain technical terms.
- Keep public docs free of personal or setup-specific details.
- Code comments explain why, not what.
- Never commit, and do git work only on the `dev` branch.
- Record a rule's exception in the task or skill it belongs to, not in the rule.

The rules grew from real corrections: when the assistant did something I didn't want, the fix often became a rule, so it didn't happen again.

The rules file is published as [`CLAUDE.md`](../reference/ai-setup/CLAUDE.md).

### Skills for repeated jobs

A skill is a saved set of steps for a job that comes up again and again, run by name. A few of them:

- **Checkpoint** saves where the build stands: what's done, what's next and the open issues. **Status briefing** reads it back at the start of the next session, so work resumes without re-explaining.
- **Next task** checks that a task's test cases all pass, closes it, and offers to start the next one.
- **Rename term** changes a word across the design docs, rewording each sentence so its meaning stays the same, instead of a blind find-and-replace.
- **Show changes** shows each edit as full before and after lines, so I can review wording changes exactly.
- **Sync rule** finds wording that went out of date in the rules and skills after a rule changed.

Each one replaced a job I had been describing to the assistant from scratch, with steps that come out the same every time.

The skills are published too: [checkpoint](../reference/ai-setup/skills/checkpoint/SKILL.md), [brief-status](../reference/ai-setup/skills/brief-status/SKILL.md), [next-task](../reference/ai-setup/skills/next-task/SKILL.md), [rename-term](../reference/ai-setup/skills/rename-term/SKILL.md), [show-changes](../reference/ai-setup/skills/show-changes/SKILL.md) and [sync-rule](../reference/ai-setup/skills/sync-rule/SKILL.md).

### Cheaper models for bulky work

Some work is large but needs no judgment: a find-and-replace across many files, a rename, or a reference check. The assistant hands that to a smaller, cheaper model with a complete written spec, then checks the result before reporting back. Work that needs judgment, such as reviewing against the rules, design decisions or anything that depends on the conversation so far, stays with the main assistant.

The two workers are published too: [haiku-worker](../reference/ai-setup/agents/haiku-worker.md) for mechanical work and [sonnet-worker](../reference/ai-setup/agents/sonnet-worker.md) for multi-file edits.
