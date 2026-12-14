# How the repos fit together

Calendar Notes is a calendar web app that keeps its events in the browser and works offline. It is built across five repos: four code repos, each with one job, and this docs repo. This page shows how they fit together as built. Each repo's own setup and workings are in its README.

## The repos

| Repo                                                                                   | What it does                                                                                                                                                                                                             |
| -------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [`calendar-notes-web`](https://github.com/chooth13-pixel/calendar-notes-web)           | The app itself: a React app served by nginx, with events kept in browser storage. Its pipeline checks, tests and builds each new version as an image.                                                                    |
| [`calendar-notes-gitops`](https://github.com/chooth13-pixel/calendar-notes-gitops)     | How the app runs: the cluster's desired state, with the exact web version to run. Its pipeline tests each new version together with everything else in a throwaway test stack, and records what passed as a release set. |
| [`calendar-notes-infra`](https://github.com/chooth13-pixel/calendar-notes-infra)       | What the app runs on, as Terraform code: a local Kubernetes cluster (kind), the link to the local image registry, and the sync agent (Flux) that keeps the cluster in step with `calendar-notes-gitops`.                 |
| [`calendar-notes-platform`](https://github.com/chooth13-pixel/calendar-notes-platform) | Shared services in the cluster for everything, not for one app: the https proxy (Traefik) and the observability stack (metrics, logs, dashboards and an image scanner), installed by its own pipeline with Helmfile.     |
| `calendar-notes-docs`                                                                  | This repo: how the project fits together, what was learned, and how it was built with an AI coding assistant.                                                                                                            |

## How they depend on each other

The repos stack in layers, with the cluster at the bottom. Each arrow points at what a repo needs.

```mermaid
flowchart TD
    web["calendar-notes-web<br/>the app"]
    gitops["calendar-notes-gitops<br/>desired state and release sets"]
    platform["calendar-notes-platform<br/>proxy and observability"]
    infra["calendar-notes-infra<br/>cluster and sync agent"]

    web -- "hands each new version over for testing and delivery" --> gitops
    gitops -- "routes attach to the proxy's shared gateway" --> platform
    gitops -- "the app runs in its cluster" --> infra
    platform -- "installed into its cluster" --> infra
```

- `calendar-notes-infra` is the foundation: the cluster everything else runs in. Its sync agent is set to follow the signed `live` tag in `calendar-notes-gitops`, which is how a promoted release reaches the cluster.
- `calendar-notes-platform` installs the shared services into that cluster.
- `calendar-notes-gitops` runs the app in that cluster, behind the platform's proxy.
- `calendar-notes-web` hands each new version to `calendar-notes-gitops`, and its `main` moves forward only when that version also passes there.

## How a change reaches the live app

Every pipeline runs on the local machine, and every repo works the same way: a change starts its pipeline only when it reaches a test branch, and `main` moves forward only when that run passes.

```mermaid
flowchart TD
    commit["Commit on a test branch<br/>in calendar-notes-web"]
    webrun["Web pipeline<br/>quick checks, unit tests,<br/>build and scan images"]
    gitopsrun["gitops pipeline<br/>end-to-end tests<br/>in a throwaway test stack"]
    set["Release set<br/>versions that passed together"]
    promote["Promotion by hand<br/>signed live tag on GitHub"]
    live["Sync agent updates<br/>the live app"]

    commit --> webrun --> gitopsrun --> set --> promote --> live
```

1. **Web pipeline.** A change to the app runs quick checks, unit tests and security scans, then builds a versioned app image and a matching test image, and pushes both to the local image registry.
2. **Integration run.** The new version goes to `calendar-notes-gitops` as a test version. Its pipeline brings up a throwaway test stack, runs the app's end-to-end tests there, then wipes the stack. A pass records a release set: the versions that passed together.
3. **Promotion.** Promoting a release set is a deliberate step done by hand: it moves a signed `live` tag in `calendar-notes-gitops` on GitHub. This is the "approve to deploy" gate.
4. **Delivery.** The sync agent in the cluster accepts the tag only when it carries the trusted signature, then makes the live app match it. Nothing else changes the live app.
5. **Rollback.** Promoting the set that was live before brings back its version, through the same path.

The other repos take shorter paths:

- **Platform change:** a pipeline pass installs the shared services straight into the cluster. There are no versions or promotion.
- **Infra change:** a pipeline pass shows what Terraform would change, and the apply is then done by hand.

## Where things sit in the cluster

- **https:** both the live app and the test stack are served over https through the proxy from `calendar-notes-platform`, with a self-signed certificate that is trusted by hand.
- **Observability:** metrics, logs from every part, dashboards, and image scan findings for the running images, all from `calendar-notes-platform`.
- **Data:** the app has no server-side database. Events live in each browser's storage, with export and import to a file as the backup.
