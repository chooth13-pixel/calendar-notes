# 0009 Observability stack in the cluster, with its own repo and pipeline

- Status: accepted
- Date: 2026-12-05

## Context and problem

Each part should have one known place to look when it misbehaves, including trends that a single status check can't show, such as a page getting slower. The stack that shows this changes on its own schedule, apart from the app.

## Considered options

- An observability stack vs status and logs only
- In the same cluster vs outside it
- In its own repo vs in the app's release sets
- Installed by its own pipeline vs synced by the sync agent

## Decision

An observability stack runs in the same cluster, in the real stack only. It lives in its own repo, `calendar-notes-platform`, and its own pipeline installs it when a run passes, with no promotion or tag, as it changes only about once or twice a month, mostly to renew the scan's allow list or raise a chart version.

## Consequences

- Good: numbers over time show trends that a single status check can't.
- Good: one place to run and one way to deliver.
- Good: app release sets name only the app, an observability change never looks like an app release, and a web rollback can't bring back an old observability stack.
- Good: a passed run installs a change at once.
- Bad: more parts run in the cluster, use the local machine's memory and need upkeep of their own.
- Bad: when the cluster is down, the observability stack is down too, so it can't show why.
- Bad: one more repo and pipeline to keep.
- Bad: the pipeline holds the cluster's admin login, and nothing checks a signed tag before a change runs.
- Bad: a change made by hand in the cluster isn't put back, and a rebuilt cluster needs a platform run to bring the stack back.
- Bad: the real stack's parts no longer all come through the sync agent.

More: [Observability design](../design/phases/01-offline/05-observability.md)
