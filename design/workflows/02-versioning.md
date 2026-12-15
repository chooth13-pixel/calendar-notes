# Versioning

The version numbers the project uses, how each one moves, and what they mean for a rollback.

> **This is the design as planned before the build.** For how the product works today, see [How the repos fit together](../../architecture.md) and each repo's README.

## At a glance

- The web app uses semver: the patch goes up on every build, and the minor or major is raised by hand only for a schema change.
- A release set is named after its web version, with a "+config." count for app config changes.
- A new major is one-way: promotion then refuses older majors. The platform and infra have no versions.

## Contents

- [Design](#design)
  - [The numbers](#the-numbers)
  - [What raises which number](#what-raises-which-number)
  - [App versions](#app-versions)
  - [Release set versions](#release-set-versions)
  - [Repos without versions](#repos-without-versions)
  - [Schema version](#schema-version)
  - [Storage version](#storage-version)
  - [Rollback](#rollback)
  - [Example](#example)
  - [Trade-offs](#trade-offs)
- [Deferred](#deferred)

See also: [Design overview](../overview.md)

## Design

### The numbers

| Number              | Belongs to                                                            | Form                                                                                    | Moves when                                                                     |
| ------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| App version         | Each app image; today only the web app                                | Semver, such as 1.0.2                                                                   | The patch on every build; the minor or major by hand, only for a schema change |
| Release set version | A release set in `calendar-notes-gitops`, which records the app       | The web version, plus a "+config." count for app config changes, such as 1.0.3+config.2 | With every new web version; the count with each app config change              |
| Schema version      | The events the web app stores (see [Event data](../schemas/event.md)) | The web app's major.minor, such as 1.0                                                  | When the web app's minor or major moves                                        |
| Storage version     | The browser's stored data                                             | A whole number, such as 1                                                               | When the web app's major moves                                                 |

### What raises which number

```
  1 . 4 . 2 +config.1
  │   │   │  └── config count: app config change only
  │   │   └───── patch: any other web change, automatic
  │   └───────── minor: compatible schema change, by hand
  └───────────── major: breaking schema change, by hand,
                 one-way once promoted

  web version       1.4.2
  release set       1.4.2+config.1
  schema version    1.4
  storage version   1
```

| Change                                                                                 | What it raises                                                                         | Example          |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | ---------------- |
| A breaking schema change                                                               | The web major, by hand; one-way once promoted                                          | 1.4.2 to 2.0.0   |
| A compatible schema change, such as a new optional field                               | The web minor, by hand                                                                 | 1.0.36 to 1.1.0  |
| Any other web change: features, bug fixes, security fixes, dependency and test updates | The web patch, automatically on every build                                            | 1.0.35 to 1.0.36 |
| An app config change only                                                              | No new web version; the release set gets a "+config." count                            | 1.0.36+config.1  |
| A platform or infra change                                                             | Nothing; they have no versions (see [Repos without versions](#repos-without-versions)) | None             |

### App versions

- Every image uses semver: a version number with major, minor and patch parts. Each build raises the patch number automatically (see [CI/CD workflow](01-ci-cd.md)).
- The minor or major number is raised by hand, only when the stored event schema changes: the minor for a compatible change, the major for a breaking one. See [Event data: Schema changes](../schemas/event.md#schema-changes).
- A version that reached its app's main is never used again or overwritten, so a release set and a rollback always point at the exact image.
- A version whose run ended before its app's main moved, such as one whose `calendar-notes-gitops` run failed at any stage, is freed. Its tag is removed, and, if it was already handed off as a test version, so are its names in the local image registry. The next run then uses the same number. No release set ever names such a version.

### Release set versions

- A release set records only the app: the web version and the app's config. A change to the infrastructure, the platform, the pipeline or the rest of `calendar-notes-gitops` makes none (see [CI/CD workflow](01-ci-cd.md)).
- Its version is the web version it holds. An app config change with the same web version adds a "+config." count, such as 1.0.3+config.2. Semver treats that count as a build label, not part of the version, and it says why the set exists. Release sets are ordered by when they were recorded.
- `calendar-notes-gitops` has no version of its own.

### Repos without versions

- `calendar-notes-platform` and `calendar-notes-infra` have no version numbers, tags or releases. A change is final once its test branch run passes and main moves forward, and each passed run adds a changelog section named by its date and commit. Neither ever moves the release set version.
- The platform (the observability stack and the https proxy) is installed by its own pipeline when a change passes, so its main always matches what is installed (see [Observability design](../phases/01-offline/05-observability.md)).
- Infra changes nothing in the cluster when its run passes: main is applied by hand afterwards (see [Infra design](../phases/01-offline/04-infra.md)).

### Schema version

- The schema version is the web app's major.minor. A release without a schema change is a patch, so the schema version always equals the running app's major.minor.
- Export files record the full schema version.

### Storage version

- The browser's stored data has its own version number, which the browser keeps and enforces: an app that asks for a lower number than the stored one is refused.
- The storage version is the web app's major version. It starts at 1, as the browser has no version 0.
- A minor change isn't recorded in storage: it only adds optional fields, which older events simply lack (see [Event data: Schema changes](../schemas/event.md#schema-changes)). Only a major change moves the storage version, and its upgrade runs on load.

### Rollback

- A rollback promotes an earlier release set, which brings back its web version and app config (see [CI/CD workflow](01-ci-cd.md)). The platform, the infrastructure and the pipeline aren't part of a release set, so their faults are fixed forward.
- Going back to an earlier patch or minor version is safe: compatible changes keep older apps reading and editing newer data.
- A major version is one-way. Once a release set with a new web major is promoted, promotion refuses any set with an older web major. The browser refuses an older major too, as its storage version is lower. A fault in a major release is fixed forward.
- Once a release set with a new web major is promoted, every web image and test image from an older major is removed from the local image registry, as none of them can run again.

### Example

| Change                    | Release set    | Web   | Schema | Storage | Rollback            |
| ------------------------- | -------------- | ----- | ------ | ------- | ------------------- |
| First stored schema       | 1.0.0          | 1.0.0 | 1.0    | 1       |                     |
| A feature, no data change | 1.0.1          | 1.0.1 | 1.0    | 1       | Safe to 1.0.0       |
| An app config change      | 1.0.1+config.1 | 1.0.1 | 1.0    | 1       | Safe to 1.0.x       |
| A new optional field      | 1.1.0          | 1.1.0 | 1.1    | 1       | Safe to 1.0.x       |
| A breaking change         | 2.0.0          | 2.0.0 | 2.0    | 2       | Refused below 2.0.0 |

### Trade-offs

| Trade-off                                                                                                                                                                                                                     | Costs                                                                                                                                                                                                        |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Semver with automatic patch bumps:** Versions still signal schema changes, without picking a number on every build.                                                                                                         | Someone has to remember to raise the minor or major number by hand when the stored event schema changes, and a wrong bump makes a rollback look safe when it isn't.                                          |
| **Freeing a failed version vs keeping it used up:** The version numbers on main stay in an unbroken row, with no gaps from runs that never got there.                                                                         | One version number can name different builds over time, a failed one and then the one that passed. Before a version reaches main, its name alone doesn't prove which build ran; the pinned fingerprint does. |
| **Schema version from the app's version vs its own running number:** A stored or exported schema version names the release that brought it, with nothing extra to keep in step.                                               | The schema version moves only by the web app's version rule, so a minor bump for any other reason would move it too.                                                                                         |
| **Storage version as the major vs the full schema version:** An older app from the same major still opens newer data, and the browser itself enforces the line that rollbacks can't cross.                                    | Storage doesn't say which minor last touched it, so an older app relies on reading only the fields it knows.                                                                                                 |
| **Release set version equal to the web version vs a number of its own:** A release set's number names the web version it runs, so the line that rollbacks can't cross shows in it too.                                        | An app config change needs a "+config." count, which version tools don't order, so the newest set comes from when it was recorded. And once a second app arrives, one version can't name both.               |
| **One-way major releases vs rollback judged by hand:** A rollback can never land on an app that can't read the data, nobody has to judge it under pressure, and the registry stops keeping images that can no longer be used. | A fault in a major release, even one unrelated to the data, can only be fixed forward with a new release, and the removed images can't be brought back.                                                      |

## Deferred

1. **Release set version with several apps.** Phase 1 has one versioned app, so a release set's version is the web version. Revisit: when a second app joins a release set.
