# 0002 Events on calendar days, not moments in time

- Status: accepted
- Date: 2026-11-07

## Context and problem

An event has to show on the right day. A moment in time, stored with a time zone, can be shown on the day before or after when the time zone changes.

## Considered options

- An event belongs to a calendar day, with no time zone
- An event is a moment in time

## Decision

An event belongs to a calendar day with no time zone, because it can then never slip to the day before or after.

## Consequences

- Good: an event always shows on the day it was entered for, wherever the browser is.
- Bad: an event can't have a start time.
- Bad: adding a start time later means a schema change.

More: [Web design](../design/phases/01-offline/06-web.md), [Event data](../design/schemas/event.md)
