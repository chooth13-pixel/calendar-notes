# 0013 Live state on GitHub behind a signed tag

- Status: accepted
- Date: 2026-11-30

## Context and problem

The sync agent follows a promoted desired state. What git records as promoted should never drift from what runs, and only the release signing key should be able to promote.

## Considered options

- The promoted desired state on GitHub, behind a signed tag
- A package in the local image registry

## Decision

The sync agent follows a signed tag, `live`, on GitHub. What git records and what the sync agent follows are the same tag, and following a git repo is the more common practice. The pipelines already need the internet to make a release set, so only promotion and sync gain a new dependency.

## Consequences

- Good: the record can't drift from what runs.
- Good: only the release signing key can promote.
- Bad: promoting and syncing need GitHub and the internet.
- Bad: losing or replacing the signing key stops promotion until the cluster's trusted key is updated.
- Bad: only the tag is checked, because commits aren't signed.

More: [CI/CD workflow](../design/workflows/01-ci-cd.md)
