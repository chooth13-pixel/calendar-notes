# 0015 Semver with automatic patch bumps

- Status: accepted
- Date: 2026-11-16

## Context and problem

Every build needs a new version. The version should also show when the stored event schema changes, as that decides whether a rollback is safe.

## Considered options

- Semver, with the patch number raised automatically on each build
- Picking a version by hand on every build

## Decision

Versions follow semver. The pipeline raises the patch number on each build, and the minor or major number is raised by hand when the stored event schema changes.

## Consequences

- Good: versions still signal schema changes, without picking a number on every build.
- Bad: someone has to remember to raise the minor or major number by hand when the stored event schema changes.
- Bad: a wrong bump makes a rollback look safe when it isn't.

More: [Versioning](../design/workflows/02-versioning.md)
