# 0008 Test stack in the same cluster

- Status: accepted
- Date: 2026-11-18

## Context and problem

Each change is tested end to end before it can go live. What gets tested should be configured the same way as what gets deployed.

## Considered options

- A test stack in its own namespace, in the same local cluster
- A separate test cluster

## Decision

The test stack runs in its own namespace inside the same local cluster, built from the same description as the real stack. The one exception is the observability stack, which runs only in the real stack (see [0009](0009-observability-stack.md)).

## Consequences

- Good: what gets tested is configured the same way as what gets deployed.
- Good: only one cluster to run and keep.
- Bad: the tests depend on the cluster being up.

More: [GitOps design](../design/phases/01-offline/03-gitops.md)
