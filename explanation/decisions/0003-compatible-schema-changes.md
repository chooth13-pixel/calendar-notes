# 0003 Compatible event schema changes

- Status: accepted
- Date: 2026-12-04

## Context and problem

A rollback can put an older app on events saved by a newer one. The older app has to keep reading and editing them, with no step by hand.

## Considered options

- Compatible changes only, with every new field optional
- Judging each rollback by hand
- Required new fields, with defaults filled in when reading

## Decision

Within one major version, schema changes only add, and every new field is optional, so an older app reads and edits newer data from the same major version. A risky change becomes a one-way major release (see [0016](0016-one-way-major-releases.md)).

## Consequences

- Good: a rollback across a schema change keeps the events readable and editable, with no step by hand.
- Good: there is no list of defaults to keep, and nothing sits between storage and the screens.
- Good: switching to defaults filled in when reading stays a code change only, as reading never changes what is stored.
- Bad: each place that uses a newer field has to handle it missing.
- Bad: a rename takes two releases.
- Bad: an older app can only show the fields it knows, so after a rollback some details are hidden until a roll forward.

More: [Event data](../design/schemas/event.md)
