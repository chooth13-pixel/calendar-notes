# Desktop offline (phase 1)

Phase 1 builds Calendar Notes as a desktop web app that keeps its events in the browser and works offline.

> **This is the design as planned before the build.** For how the product works today, see [How the repos fit together](../../../architecture.md) and each repo's README.

## At a glance

- Phase 1 is built: a day view as the main page, plus week and month views, with adding, editing, moving and deleting events, holidays, and export and import.
- Events live in persistent browser storage, and the app opens offline after the first visit.
- The app runs in a local kind cluster, behind Traefik over https, with Flux applying each promoted release.
- Four code repos each have their own pipeline, and a docs repo holds these docs.

## Contents

- [Design](#design)
  - [Decisions](#decisions)
  - [Repos](#repos)
  - [Runtime](#runtime)
  - [Testing strategy](#testing-strategy)
  - [Build order](#build-order)
- [Deferred](#deferred)

See also: [Design overview](../../overview.md)

## Design

### Decisions

#### General

- **Users:** there is a single user, so there are no logins.
- **Platform:** a web app, for desktop only.

#### Web design

See [Web design](06-web.md)

- **Offline first:** the app works with no network once it has loaded.
- **Storage:** events are kept in persistent browser storage. Exporting to a file, and importing it back, is the backup.
- **No server-side API or database** in this phase.
- **First version:** the day view is the main page, with adding, editing, moving to another date and deleting events, plus week and month views.
- **Week and day style:** day columns with event cards, and no hour-by-hour grid. The week view shows 7 columns, the day view 1.
- **Front end:** React, Vite and TypeScript, with date-fns for date calculations.
- **Dates:** an event belongs to a calendar day with no time zone, so it never shifts to another day. See also [Event data](../../schemas/event.md).

#### GitOps design

See [GitOps design](03-gitops.md)

- **Running it:** a local Kubernetes cluster, with the app delivered the GitOps way from `calendar-notes-gitops`.
- **https:** both the real stack and the test stack are served over https, through a proxy in the cluster, with a self-signed certificate trusted by hand.

#### Infra design

See [Infra design](04-infra.md)

- **Cluster setup:** the cluster and its setup are Terraform code in `calendar-notes-infra`. Its pipeline checks each change, and the change is then applied by hand.

#### Observability design

See [Observability design](05-observability.md)

- **Observability:** each part has one known place to look. An observability stack in the cluster shows numbers over time, keeps every part's output in a log store (with the web server's requests as structured events), and shows an image scanner's findings for the running images. Traces are left for later.

#### CI/CD workflow

See [CI/CD workflow](../../workflows/01-ci-cd.md)

- **CI/CD:** each repo has its own pipeline, and all of them run on the local machine. A pipeline runs in full only when a change reaches a test branch, in every repo, and main moves forward only when that run passes. Other branches start no run. `calendar-notes-gitops`'s pipeline scans the third-party images and tests every pinned app with its own test image. Versions that pass together become a release set, which is promoted by hand.
- **Testing:** Vitest for the front end and Playwright for end-to-end tests (see [Web design: Testing](06-web.md#testing)), and Bats for the scripts in every repo.

#### Versioning

See [Versioning](../../workflows/02-versioning.md)

- **Versions:** semver for every image and for `calendar-notes-gitops`, with the patch number raised automatically for each new version. A version that reached main is never used again; one whose run failed before that is freed for the next run.
- **Schema changes:** changes to how events are stored work both backward and forward, so a rollback across one is safe. Only a breaking change, marked by a new major version, is one-way: from then on, promotion refuses release sets from older majors and removes their images. See also [Event data](../../schemas/event.md).

### Repos

Phase 1 has four code repos and a docs repo, `calendar-notes-docs`, which holds only docs. What each repo does is listed in [How the repos fit together: The repos](../../../architecture.md#the-repos).

**Dependencies.** How the repos depend on each other, layered by what runs on what, is shown in [How the repos fit together: How they depend on each other](../../../architecture.md#how-they-depend-on-each-other).

**Who owns what.** Which repo owns each part of the infrastructure and what runs on it, and how each part changes, is in [How the repos fit together: Who owns what](../../../architecture.md#who-owns-what).

### Runtime

```
browser ──https──► proxy ──► web (served from the cluster, https://localhost:8080)
                               └─ events live in browser storage
```

The browser loads the web app from the cluster, over https through the proxy. After that, events are read and written in browser storage. More on how it runs is in [GitOps design](03-gitops.md).

### Testing strategy

See [Web design: Testing](06-web.md#testing).

### Build order

Phase 1 is built in these steps:

1. **Tools:** install the tools, create the first two repos and get Docker running.
2. **Setup phase (walking skeleton):** a thin version of the whole path, built first. See [Setup](02-setup.md).
3. **Observability:** add the observability stack, with its image scanner and log store, to the real stack, and add the third-party image scan to `calendar-notes-gitops`'s pipeline. Switch the web server to structured events. The web features are then built with the numbers and events in view. See [Observability design](05-observability.md).
4. **Infrastructure as code:** move the cluster setup into Terraform in `calendar-notes-infra`, with its own pipeline, and rebuild the cluster from it once to prove it works. See [Infra design](04-infra.md).
5. **Web:** build the data layer on browser storage first. Then build the day view, the week view with its toolbar, the event form and the month view, in that order, with unit tests alongside. Then send the web app through the pipelines and promote it (see [CI/CD workflow](../../workflows/01-ci-cd.md)). Finally, serve both stacks over https through the proxy, moving the real app's events across by export and import (see [GitOps design](03-gitops.md)).
6. **Final check:** restart the browser and confirm the events survive. Check the month, week and day views at desktop size.

## Deferred

None yet.
