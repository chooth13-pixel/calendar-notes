# 0016 One-way major releases

- Status: accepted
- Date: 2026-12-05

## Context and problem

A major release can change the stored events in a way an older app can't read. A rollback across it would land on an app that can't read the data.

## Considered options

- One-way major releases: no rollback below the newest live major version
- Rollback across a major release, judged by hand

## Decision

A major release is one-way. Once a new major version is live, release sets from older major versions are refused, and their images are removed from the registry.

## Consequences

- Good: a rollback can never land on an app that can't read the data.
- Good: nobody has to judge a rollback under pressure.
- Good: the registry stops keeping images that can no longer be used.
- Bad: a fault in a major release, even one unrelated to the data, can only be fixed forward with a new release.
- Bad: the removed images can't be brought back.

More: [Versioning](../design/workflows/02-versioning.md)
