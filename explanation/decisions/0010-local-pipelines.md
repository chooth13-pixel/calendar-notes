# 0010 Pipelines on the local machine

- Status: accepted
- Date: 2026-11-15

## Context and problem

Each repo needs a pipeline that checks, builds and tests its changes. The app and its cluster already run on one local machine.

## Considered options

- Pipelines on the local machine
- A hosted pipeline service

## Decision

Each repo has its own pipeline, and all of them run on the local machine, because it is simple, with no hosted service to run them.

## Consequences

- Good: no hosted service to set up, pay for or give access to the cluster.
- Bad: the local machine is a single point of failure for the code and the pipelines as well as the app.
- Bad: the pipelines still need the internet for libraries, base images and the scanners' lists.

More: [CI/CD workflow](../design/workflows/01-ci-cd.md)
