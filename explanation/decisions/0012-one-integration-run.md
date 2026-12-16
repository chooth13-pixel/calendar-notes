# 0012 One integration run in the GitOps repo

- Status: accepted
- Date: 2026-12-10

## Context and problem

An app version is known to work only once it runs end to end with everything else that is pinned. The suite that proves it should run once per change, and the app's main should not hold a version that hasn't proven it.

## Considered options

- One integration run in `calendar-notes-gitops`, and the app's main held back unless that run passes
- One integration run per repo
- The app's main held back only when its end-to-end tests fail

## Decision

The integration run lives only in `calendar-notes-gitops`, and an app's main moves only when that run passes, so the app's main means "passed end to end", as with required checks in common practice.

## Consequences

- Good: every change takes one path, and the same suite never runs twice.
- Good: the app's main has no untested version waiting on it.
- Bad: a passing `calendar-notes-web` pipeline only proves the version built.
- Bad: a cause outside the app, such as a stopped cluster or a new finding in a third-party image, holds up the app's work.
- Bad: once that cause is fixed, the app's run is started again by hand and rebuilds the version.

More: [CI/CD workflow](../design/workflows/01-ci-cd.md)
