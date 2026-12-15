# How the repos fit together

Calendar Notes is a calendar web app that keeps its events in the browser and works offline. It is built across five repos: four code repos, each with one job, and this docs repo. This page shows how they fit together as built. Each repo's own setup and workings are in its README.

## Contents
- [The repos](#the-repos)
- [How they depend on each other](#how-they-depend-on-each-other)
- [Who owns what](#who-owns-what)
- [How a change reaches the live app](#how-a-change-reaches-the-live-app)
- [Working on several changes at once](#working-on-several-changes-at-once)
- [Where things sit in the cluster](#where-things-sit-in-the-cluster)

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

## Who owns what

`calendar-notes-infra` builds and connects the infrastructure. `calendar-notes-gitops` says which app runs on it, and the sync agent applies that app. `calendar-notes-platform` says which shared services run, and its own pipeline installs them. The design behind it is in [Infra design](design/phases/01-offline/04-infra.md) and [GitOps design](design/phases/01-offline/03-gitops.md).

| Area                                                       | Owner                                                                       | How it changes                                                                           |
| ---------------------------------------------------------- | --------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| The cluster and its three addresses                        | `calendar-notes-infra`                                                      | A reviewed plan, then an apply by hand                                                   |
| The local image registry's link to the cluster             | `calendar-notes-infra`                                                      | A reviewed plan, then an apply by hand                                                   |
| The local image registry and its images                    | Set up by hand, outside Terraform, so its images survive a rebuild          | By hand                                                                                  |
| The sync agent, and what it follows                        | `calendar-notes-infra`                                                      | A reviewed plan, then an apply by hand                                                   |
| The sync agent's read-only key and its trusted signing key | `calendar-notes-infra`, which holds only the public half of the signing key | A reviewed plan, then an apply by hand                                                   |
| The pipelines' login to the test stack, and its key        | `calendar-notes-infra`                                                      | A reviewed plan, then an apply by hand                                                   |
| The real stack's web app                                   | `calendar-notes-gitops`                                                     | A test run, a release set and a promotion, then the sync agent applies it                |
| The real stack's observability stack                       | `calendar-notes-platform`                                                   | Its own pipeline run, which installs it when its checks pass                             |
| The https proxy and its shared gateway                     | `calendar-notes-platform`                                                   | Its own pipeline run, which installs it when its checks pass                             |
| The https certificate and its key                          | Made by hand, outside the repos                                             | By hand, at each renewal and after each cluster rebuild                                  |
| The test stack                                             | `calendar-notes-gitops`                                                     | Created and wiped by its pipeline, using the pipelines' login                            |
| Pinned app versions, release sets and promotion            | `calendar-notes-gitops`                                                     | Its pipeline and its promotion step (see [CI/CD workflow](design/workflows/01-ci-cd.md)) |
| Signing the promotion                                      | The release signing key, kept outside the repos                             | Used by the promotion step                                                               |

Where they meet: `calendar-notes-infra` points the sync agent at `calendar-notes-gitops`, which decides what the sync agent finds there. `calendar-notes-infra` also makes the key that `calendar-notes-gitops`'s pipeline uses to reach the test stack.

## How a change reaches the live app

Every pipeline runs on the local machine, and every repo works the same way: a change starts its pipeline only when it reaches a test branch, and `main` moves forward only when that run passes.

```mermaid
flowchart TD
    commit(["Commit on a test branch<br/>in calendar-notes-web"])
    webrun["Web pipeline<br/>checks, tests, build and scan"]
    gitopsrun["gitops pipeline<br/>end-to-end tests and load-time budget<br/>in a throwaway test stack"]
    set["Release set<br/>web's main moves forward"]
    failed(["Failed<br/>main stays put, version freed"])
    promote["Promotion by hand<br/>signed live tag on GitHub"]
    live["Sync agent updates<br/>the live app"]

    commit --> webrun -- "hands over the version" --> gitopsrun -- "passed" --> set --> promote --> live
    webrun & gitopsrun -- "fails" --> failed
```

Each pipeline's stages are shown in detail in its README: [`calendar-notes-web`: Pipeline](https://github.com/chooth13-pixel/calendar-notes-web#pipeline) and [`calendar-notes-gitops`: Pipeline](https://github.com/chooth13-pixel/calendar-notes-gitops#pipeline).

1. **Web pipeline.** A change to the app runs quick checks, unit tests and security scans, then builds a versioned app image and a matching test image, and pushes both to the local image registry.
2. **Integration run.** The new version goes to `calendar-notes-gitops` as a test version. Its pipeline brings up a throwaway test stack, runs the app's end-to-end tests there, then checks the web app's load-time budget in a fresh stack, wiping each stack after use. A pass records a release set, the versions that passed together, and only then does web's `main` move forward. A failure keeps both test branches, leaves both `main` branches where they were, and frees the version number.
3. **Promotion.** Promoting a release set is a deliberate step done by hand: it moves a signed `live` tag in `calendar-notes-gitops` on GitHub. This is the "approve to deploy" gate.
4. **Delivery.** The sync agent in the cluster accepts the tag only when it carries the trusted signature, then makes the live app match it. Nothing else changes the live app.
5. **Rollback.** Promoting the set that was live before brings back its version, through the same path.

The other repos take shorter paths:

- **Platform change:** a pipeline pass installs the shared services straight into the cluster. There are no versions or promotion.
- **Infra change:** a pipeline pass shows what Terraform would change, and the apply is then done by hand.

## Working on several changes at once

Writing code can go on in parallel: commits on `dev`, or on any branch other than a test branch, start nothing. Runs and releases go one at a time, because every web version ends in a `calendar-notes-gitops` run, and those use one test stack and run one at a time.

1. **Start one web run at a time.** A web run includes the `calendar-notes-gitops` run on its version. A second run started meanwhile fails at its start, together with the web run behind it; start it again once the first one ends.
2. **Keep the `calendar-notes-gitops` folder clean before a web run.** A web run refuses to start while that folder holds uncommitted work, so commit or put away config work there first.
3. **Bring the next branch up to date after each pass.** A run stops at its start when `main` has moved past its branch, because the two changes were never tested together. Update the branch from `main`, then start its run.
4. **Leave a repo's folder alone while its run goes.** The pipeline tests the files on disk, so don't switch branches or edit files in that folder until the run ends.
5. **Other repos can run alongside.** `calendar-notes-infra` and `calendar-notes-platform` have their own pipelines, so their runs don't wait for a web run. An infra apply is different: it can change the cluster the test stack runs in, so apply it only when no `calendar-notes-gitops` run is going.

How each repo starts its run is in its README, under "Starting on a test branch".

## Where things sit in the cluster

- **https:** both the live app and the test stack are served over https through the proxy from `calendar-notes-platform`, with a self-signed certificate that is trusted by hand.
- **Observability:** metrics, logs from every part, dashboards, and image scan findings for the running images, all from `calendar-notes-platform`.
- **Data:** the app has no server-side database. Events live in each browser's storage, with export and import to a file as the backup.
