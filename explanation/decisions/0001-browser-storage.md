# 0001 Browser storage, no server

- Status: accepted
- Date: 2026-11-07

## Context and problem

Phase 1 is a calendar for a single user on a desktop, and it has to work with no network once it has loaded. The events have to be kept somewhere between visits.

## Considered options

- Persistent browser storage, with export and import as the backup
- A server with its own API and database

## Decision

Events are kept in persistent browser storage, with no server-side API or database in this phase, because it is simple and fast, and it works with no network.

## Consequences

- Good: the app works offline, with nothing to run or keep up on a server.
- Good: reading and saving events is fast, as nothing goes over the network.
- Bad: events live in one browser only, so exporting to a file is the backup.
- Bad: export is manual, so someone has to remember to do it.

More: [Web design](../design/phases/01-offline/06-web.md)
