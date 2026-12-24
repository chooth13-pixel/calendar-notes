# 0017 Scripts in Go, one at a time, with shared code in its own repo

- Status: accepted
- Date: 2026-12-24

## Context and problem

The code repos' scripts started in bash. They have grown into programs: pipelines with their own helpers, YAML and JSON handling, and data logic such as the image scan review and its exceptions. Several scripts are copied between repos, such as the commit message check. Most of their lines still just call other tools, such as git, Docker, kubectl and Helm. Besides which language to use, the question is when the existing scripts move: all at once, or as each one is changed.

## Considered options

- Stay in bash
- All TypeScript
- Go, every script at once
- Go, one script at a time

## Decision

Go, one script at a time, because at this size Go reads more easily than bash, its tests can run a whole script without the real tools, and moving each script when it is first changed adds no rewrite work up front. Every new script is written in Go, the pipelines, git hooks, helpers and by-hand scripts included, in every repo. An existing bash script is rewritten in Go, with its tests, in the first task that changes it, however small the change. `calendar-notes-web`'s TypeScript scripts stay as they are.

How it is set up:
- Shared code: code the repos have in common lives once, in a new repo, `calendar-notes-ci`, which each code repo uses at a pinned version. Code moves into it when the first repo needs it in Go.
- Git hooks: each hook that runs a Go program runs it straight from its source, so a run always uses the branch's own code, with no separate build step to forget.
- Tests: each Go script calls other tools through one tool runner, and its tests swap in a fake runner that records each call and gives fixed answers. Bash scripts keep their bats tests until they move.
- Go version: each repo pins its exact Go version, so a machine needs only a recent Go, which fetches the pinned one.

## Consequences

- Good: the scripts read as programs, and their data logic is plain code instead of query strings.
- Good: no rewrite work before new work starts, since each script moves within a task that changes it anyway.
- Good: shared code has one copy once it moves, so a fix reaches every repo that uses it instead of being made in each.
- Bad: bash and Go sit side by side for a long time, so a repo can need both bash and Go checks and both kinds of script tests.
- Bad: a small fix to a bash script grows into a rewrite.
- Bad: Go takes more lines than bash for steps that mostly call other tools.
- Bad: one more repo to publish and keep, and each change to it needs a version update in every repo that uses it.
- Bad: each hook run starts with a short build, kept small by Go's build cache.

More: [CI/CD workflow](../design/workflows/01-ci-cd.md)
