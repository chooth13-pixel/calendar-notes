# Event data

How an event is stored: its fields, and the rules that keep stored events readable when the schema changes.

> **This is the design as planned before the build.** For how the product works today, see [How the repos fit together](../../architecture.md) and each repo's README.

## At a glance

- An event has an id, a title, a date (a calendar day with no time zone), optional notes and color, a holiday mark, and created and last-changed times.
- Within a major version, schema changes only add optional fields, so a rollback stays safe; a breaking change raises the major and is one-way.

## Contents

- [Design](#design)
  - [Schema changes](#schema-changes)
  - [Trade-offs](#trade-offs)
- [Deferred](#deferred)

See also: [Design overview](../overview.md)

## Design

This is the shared event schema for the web app.

| Field        | Meaning                                                                      |
| ------------ | ---------------------------------------------------------------------------- |
| id           | A unique id, made by the browser when the event is created                   |
| title        | Required                                                                     |
| date         | A calendar day, such as 2026-11-03, with no time and no time zone            |
| notes        | Optional                                                                     |
| color        | Optional, for the event card                                                 |
| is holiday   | Required, yes or no. A new event is not a holiday unless it is marked as one |
| created      | When the event was created, set by the browser, in UTC                       |
| last changed | When the event was last changed, set by the browser, in UTC                  |

- Events last a single day, for now.
- An event's date never shifts. It stays the same calendar day when the browser's time zone changes or the clocks change.
- The events in a day are listed in the order they were created.
- A holiday is an event marked as one by hand. Events stored before the holiday field existed count as not holidays. This was the schema's first change, made in schema 0.3 (web 0.3.0), and it doesn't break older data.
- The schema is ready for syncing to a server later: ids and times are made in the browser, so events can be synced without being renumbered. See [Design overview: Future plan](../overview.md#future-plan).

### Schema changes

A compatible schema change is marked by a minor version. It is both backward compatible (a newer app reads older data) and forward compatible (an older app reads and edits newer data), so a rollback across one is safe. A breaking change is marked by a major version.

- **Versions:** the schema version is the web app's major.minor. Browser storage records only the major, so a minor change isn't recorded in storage. Export files record the schema version. See [Versioning](../workflows/02-versioning.md).
- **Backward:** every field a compatible change adds is optional, and the app treats it as missing wherever it uses it. Older events, and events saved by an older app after a rollback, then read correctly without being rewritten. A breaking change also upgrades the stored data on load (see [Web design](../phases/01-offline/06-web.md)).
- **Forward:** an older app can open newer data. It reads only the fields it knows, and keeps the fields it doesn't know when it saves an edit.
- **Only add, never redefine:** a new field is optional, and "missing" means what an older app already does (for example, no start time means an all-day event). A field never gets a new meaning or type.
- **Expand, then contract:** a rename or type change first adds the new field and keeps the old one in step (expand). A later release drops the old field (contract).
- **Risky for older apps:** a change that an older app could get wrong if it edited the data (for example, repeating events) is a breaking change, not a compatible one.
- **Not compatible:** changing what an existing field means, the contract step of a rename, a change that is risky for older apps, and a change in how storage is laid out. These are breaking changes, marked by a major version, and they are one-way: once one is promoted, no rollback goes back past it. See [Versioning: Rollback](../workflows/02-versioning.md#rollback).

### Trade-offs

| Trade-off                                                                                                                                                                                                                           | Costs                                                                                                                                                                                                                                                                                                                                  |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Holiday as a field on each event vs a separate holiday list:** One schema and one store, and a holiday is added, edited and exported like any other event.                                                                        | Holidays are entered one by one, by hand, with no ready-made list of public holidays.                                                                                                                                                                                                                                                  |
| **Compatible schema changes vs judging each rollback by hand:** A rollback across a schema change keeps the events readable and editable with no step by hand: an older app reads and edits newer data from the same major version. | Changes may only add, and every new field is optional, so each place that uses one has to handle it missing. A rename takes two releases, and a change that is risky for older apps becomes a one-way major release. An older app can only show the fields it knows, so after a rollback some details are hidden until a roll forward. |
| **Optional new fields vs required fields with defaults filled in on read:** No list of defaults to keep, and nothing between storage and the screens.                                                                               | Each screen that uses a newer field has to handle it missing. Switching later is a code change only, as reading never changes what is stored.                                                                                                                                                                                          |

## Deferred

None yet.
