# 0005 Apps pinned by version and fingerprint

- Status: accepted
- Date: 2026-11-27

## Context and problem

The desired state names the app image to run. A version name can be moved to another build, and a node keeps running its saved copy of that name, so a name alone doesn't say which build runs.

## Considered options

- Version and fingerprint
- Version only

## Decision

The desired state pins each app image by its version and its fingerprint, because the fingerprint is what ties the desired state to one build.

## Consequences

- Good: what runs is always the build that was tested, even if a version name is moved.
- Bad: a long fingerprint sits in the desired state.
- Bad: the pipeline has to ask the image registry for the fingerprint on every new version.

More: [GitOps design](../design/phases/01-offline/03-gitops.md)
