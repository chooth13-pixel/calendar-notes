# Setup

What gets set up before any feature work. This is step 2 of phase 1's build order, right after the tools are installed. See [Desktop offline (phase 1): Build order](01-offline.md#build-order).

> **This is the design as planned before the build.** For how the product works today, see [How the repos fit together](../../../architecture.md) and each repo's README.

## At a glance

- The walking skeleton was built first, and every part of it grew into today's setup:
  - the cluster (now built with Terraform)
  - the pipelines
  - the test stack
  - the promotion path
- A first trivial change went all the way through to a promoted release and a rollback before any real feature was built.

## Contents

- [Design](#design)
  - [Setup phase](#setup-phase)
  - [Minor trade-offs](#minor-trade-offs)
- [Deferred](#deferred)

See also: [Design overview](../../overview.md)

## Design

### Setup phase

- **Approach:** a walking skeleton. A thin version of everything is built first, so the whole path works from day one. Then each part is filled in.
- **What the skeleton covers:**
  - The cluster, the local image registry and the sync agent, set up by hand (see [CI/CD workflow](../../workflows/01-ci-cd.md)). Terraform takes over the setup later; see [Infra design](04-infra.md).
  - The desired state in `calendar-notes-gitops`, and the throwaway test stack. See [GitOps design](03-gitops.md).
  - A placeholder web page.
  - The pipelines for `calendar-notes-web` and `calendar-notes-gitops`, and whatever runs them on the local machine.
  - One placeholder end-to-end test, so the test stage has something to run.
  - Script tests for the scripts in each repo. See [CI/CD workflow](../../workflows/01-ci-cd.md).
- **Done when:**
  - A trivial change runs through every stage of the pipelines (see [CI/CD workflow](../../workflows/01-ci-cd.md)) and becomes a release set.
  - That set is promoted by hand, and the sync agent applies it.
  - The health check passes.
  - A rollback works.
- **Why first:** every pipeline exists before any real code does. Later steps only fill in the skeleton.

### Minor trade-offs

| Trade-off                                                                                | Costs                                          |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------- |
| **Skeleton first vs building as it goes:** No pipeline or deploy surprise shows up late. | Setup takes longer before any feature appears. |

## Deferred

None yet.
