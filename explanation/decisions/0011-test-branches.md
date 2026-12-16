# 0011 Every change through a test branch

- Status: accepted
- Date: 2026-12-03

## Context and problem

Main should never hold work that failed its run. In `calendar-notes-gitops`, what main deploys should always match the newest release set.

## Considered options

- Every change goes through a test branch, in every repo, and main moves only when its run passes
- Commits on main

## Decision

In all four code repos, a change reaches main only through a test branch whose pipeline run passes.

## Consequences

- Good: all four code repos take one path, and every change on main has passed.
- Good: in `calendar-notes-gitops`, each change is tested with the newest versions that passed.
- Good: web's main holds only versions that passed their end-to-end tests, though it can still hold one rejected after promotion.
- Bad: one step by hand to put finished work on a test branch, in every repo.
- Bad: when two test branches overlap, the second is brought up to date by hand and run again.
- Bad: the block on commits to main is local, so it can be skipped on purpose.

More: [CI/CD workflow](../design/workflows/01-ci-cd.md)
