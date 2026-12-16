# 0014 Manual promotion

- Status: accepted
- Date: 2026-11-21

## Context and problem

A release set that passes every run could go live on its own. The live app holds real events.

## Considered options

- Promotion by hand
- Automatic deploy when everything passes

## Decision

A release set goes live only when it is promoted by hand, so nothing reaches real events without that step. Automatic promotion is put off for later.

## Consequences

- Good: nothing reaches real events unless it is promoted by hand.
- Bad: one extra step for each promotion.

More: [CI/CD workflow](../design/workflows/01-ci-cd.md)
