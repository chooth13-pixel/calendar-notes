# Design overview

Calendar Notes is a calendar web app for keeping events on days. These docs hold its design for phase 1, the desktop offline app, as it was decided before the build started. What was actually built is described in [How the repos fit together](../architecture.md).

In phase 1 the app runs entirely in the browser. Events are kept in browser storage, so there is no server-side API or database. The app is delivered to a local Kubernetes cluster the GitOps way: a repo describes what should run, and a helper inside the cluster keeps the cluster matching it.

This page lists the design docs, explains the terms they share, and ends with the plan for later phases.

> **This is the design as planned before the build.** For how the product works today, see [How the repos fit together](../architecture.md) and each repo's README.

## At a glance

- Calendar Notes is a desktop calendar web app. Events live in the browser's storage, and after the first visit the app opens and works with no network.
- It runs in a local Kubernetes cluster (kind), served over https through Traefik, and is delivered by Flux from a signed `live` tag in `calendar-notes-gitops`.
- Every change goes through its repo's pipeline on a test branch, and a release reaches the live app only when it is promoted by hand.
- The five repos, what each one does and who owns what are in [How the repos fit together](../architecture.md).

## Contents

- [Design docs](#design-docs)
- [Glossary](#glossary)
- [Future plan](#future-plan)

## Design docs

**Phase 1: Desktop offline**

- [Desktop offline (phase 1)](phases/01-offline/01-offline.md): what phase 1 builds, with its main decisions, the repos, how it runs, how it is tested and the order it is built in.
- [Setup](phases/01-offline/02-setup.md): the walking skeleton, a thin version of the whole path built before any real feature.
- [GitOps design](phases/01-offline/03-gitops.md): how the web app runs in the cluster, as described by `calendar-notes-gitops`, and how it is served over https through the shared proxy.
- [Infra design](phases/01-offline/04-infra.md): the infrastructure the web app runs on, built as code in `calendar-notes-infra`.
- [Observability design](phases/01-offline/05-observability.md): how to see what the running system is doing, through the observability stack installed by `calendar-notes-platform`.
- [Web design](phases/01-offline/06-web.md): the React front end.

**Workflows**

- [CI/CD workflow](workflows/01-ci-cd.md): how day-to-day work goes, and how each change is checked, built and delivered.
- [Versioning](workflows/02-versioning.md): the version numbers, how each one moves, and what they mean for a rollback.

**Schema**

- [Event data](schemas/event.md): how an event is stored.

Each doc ends with a Deferred list: questions left open on purpose, each with the point at which it should be looked at again.

## Glossary

| Term                           | Meaning                                                                                                                                                                                                                                                                                         |
| ------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Browser storage                | The place in the browser where the web app keeps all events. See [Web design](phases/01-offline/06-web.md).                                                                                                                                                                                     |
| Build                          | Packing the web app's code into a versioned image and saving it in the local image registry. It does not mean writing code. See [CI/CD workflow](workflows/01-ci-cd.md).                                                                                                                        |
| CI/CD                          | CI is checking and building a change. CD is delivering it to the cluster, the GitOps way. See [CI/CD workflow](workflows/01-ci-cd.md).                                                                                                                                                          |
| Cluster                        | The local Kubernetes cluster on the local machine, where the real stack runs. See [Infra design](phases/01-offline/04-infra.md).                                                                                                                                                                |
| Desired state                  | The description of what should run in the cluster, and at which versions. It lives in `calendar-notes-gitops`.                                                                                                                                                                                  |
| End-to-end test                | A test that drives the web app in a real browser, against a throwaway copy of the app. It runs only in the pipelines. See [Web design: Testing](phases/01-offline/06-web.md#testing).                                                                                                           |
| Export/import                  | Saving all events to a file, and loading them back. See [Web design](phases/01-offline/06-web.md).                                                                                                                                                                                              |
| GitOps                         | A way of delivering where the cluster copies the desired state. Only the sync agent changes the app in the real stack; nothing outside the cluster does.                                                                                                                                        |
| Health check                   | A quick check after each sync that the web app is up. See [CI/CD workflow](workflows/01-ci-cd.md).                                                                                                                                                                                              |
| Image                          | A packed, versioned copy of the web app, ready to run in the cluster.                                                                                                                                                                                                                           |
| Infrastructure as code         | Building the infrastructure, such as the cluster and the sync agent, from code that is reviewed and then applied, instead of by hand. Here it is Terraform, in `calendar-notes-infra`. See [Infra design](phases/01-offline/04-infra.md).                                                       |
| Integration run                | A run in `calendar-notes-gitops` that brings up the test stack and runs the test suites against it. See [CI/CD workflow](workflows/01-ci-cd.md).                                                                                                                                                |
| Local image registry           | The place on the local machine where built images are kept. The cluster pulls its images from it.                                                                                                                                                                                               |
| Mock                           | A stand-in for a real tool, such as Docker or the cluster. It records each call and gives fixed answers, so a script can be tested without the real tool. See [CI/CD workflow](workflows/01-ci-cd.md).                                                                                          |
| Observability stack            | The tools in the cluster that show how things behave over time: a metrics collector for numbers, a log store for what every part writes, an image scanner for known security problems in the running images, and dashboards. See [Observability design](phases/01-offline/05-observability.md). |
| Persistent storage             | Browser storage that the browser promises not to clear to free space. The app asks for it on first use. See [Web design](phases/01-offline/06-web.md).                                                                                                                                          |
| Phase                          | One of the four parts of development. Phase 1 is the desktop offline app; the others are in [Future plan](#future-plan).                                                                                                                                                                        |
| Pipeline                       | The ordered checks a repo runs for a change, fastest first. Any failure stops the run, apart from the final image-cleanup step.                                                                                                                                                                 |
| Promotion                      | The manual step that makes a whole release set the new desired state. It is the "approve to deploy" gate.                                                                                                                                                                                       |
| Proxy                          | Traefik, the shared entry point in the cluster. It serves both stacks over https and hands each request to its stack's web app. It is installed by `calendar-notes-platform`. See [GitOps design](phases/01-offline/03-gitops.md).                                                              |
| Rejected                       | A web version found at fault after a rollback. It is marked by hand and stays on record, and no release set that holds it is promoted, or chosen for a rollback, again. See [CI/CD workflow](workflows/01-ci-cd.md).                                                                            |
| Release set                    | A record of which web version and app config passed their tests together, named after the web version. A set that holds a rejected web version is refused. The platform has releases of its own. See [CI/CD workflow](workflows/01-ci-cd.md).                                            |
| Rollback                       | Promoting an earlier release set again, which the sync agent then applies. See [CI/CD workflow](workflows/01-ci-cd.md).                                                                                                                                                                         |
| Schema                         | How an event is stored: its fields. Schema changes work both backward and forward, so a rollback across one is safe. See [Event data](schemas/event.md) and [Event data: Schema changes](schemas/event.md#schema-changes).                                                                      |
| Script test                    | A test of a script in any repo, such as a pipeline or the promotion step, run with mocks in place of the real tools. It runs only in the pipelines. See [CI/CD workflow](workflows/01-ci-cd.md).                                                                                                |
| Seed data                      | A small, known set of sample events loaded into browser storage during development. `calendar-notes-web` owns it.                                                                                                                                                                               |
| Semver                         | A version number with three parts: major, minor and patch. The patch part goes up automatically; minor and major are raised by hand. See [Versioning](workflows/02-versioning.md).                                                                                                              |
| Setup phase (walking skeleton) | A thin version of everything, built first, so the whole path works before any real feature. See [Setup](phases/01-offline/02-setup.md).                                                                                                                                                         |
| Stage                          | One ordered step of a pipeline, such as quick checks, unit tests or build. See [CI/CD workflow](workflows/01-ci-cd.md).                                                                                                                                                                         |
| Structured event               | One record per request, with named fields instead of free text, kept in the log store. See [Observability design](phases/01-offline/05-observability.md).                                                                                                                                       |
| Sync agent                     | The helper in the cluster that keeps it matching the desired state.                                                                                                                                                                                                                             |
| Test branch                    | A branch that starts its repo's pipeline. In every repo, a change reaches main only through a test branch whose run passed. In `calendar-notes-gitops`, a test branch holds a test version, a config change or a pipeline change. See [CI/CD workflow](workflows/01-ci-cd.md).                  |
| Test image                     | An app's end-to-end tests packed as an image, at the same version as the app image. The integration run in `calendar-notes-gitops` starts it against the test stack. See [CI/CD workflow](workflows/01-ci-cd.md).                                                                               |
| Test stack                     | A throwaway copy of the web app, in its own namespace in the cluster, used for tests and wiped after each run. See [GitOps design](phases/01-offline/03-gitops.md).                                                                                                                             |
| Test version                   | A new version offered to `calendar-notes-gitops` automatically once its build passes, on a test branch of its own. It stays apart from the promoted desired state, and becomes a release set if its end-to-end tests pass. See [CI/CD workflow](workflows/01-ci-cd.md).                         |

## Future plan

Each later phase builds on the one before it, and starts only once that phase is done.

- **Phase 2: Backend.** An API and a database behind the web app, so events can be shared across browsers and devices. Events made in the browser sync to the server. Release sets then record the database, API and web versions that passed together, and traces follow each request across them.
- **Phase 3: Going online.** The app moves from the local cluster to an online one, so it can be reached safely from anywhere. This brings:

  - sign-in
  - real secrets management
  - alerts when the health check fails
  - scheduled pipeline runs and scans
- **Phase 4: Mobile.** Phone support for the web app: month and day views sized for a phone, and an app that can be installed and opened with no network.
