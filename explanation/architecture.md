# How the repos fit together

Calendar Notes is a date-only calendar web app: each event is a note on a day, with no times. It keeps its events in the browser and works offline. It is built across seven repos: six code repos, each with one job, and this docs repo. This page explains how they fit together as built. What each repo does and owns is listed in [Repo reference](../reference/repos.md), and each repo's own setup and workings are in its README.

## Contents
- [How they depend on each other](#how-they-depend-on-each-other)
- [How a change reaches the live app](#how-a-change-reaches-the-live-app)

## How they depend on each other

The repos stack in layers, with the cluster at the bottom. Each arrow points at what a repo needs.

```mermaid
flowchart TD
    web["calendar-notes-web<br/>the app"]
    gitops["calendar-notes-gitops<br/>desired state and release sets"]
    platform["calendar-notes-platform<br/>proxy and observability"]
    infra["calendar-notes-infra<br/>cluster and sync agent"]
    db["calendar-notes-db<br/>schema and migrations"]
    ci["calendar-notes-ci<br/>shared pipeline code"]

    web -- "hands each new version over for testing and delivery" --> gitops
    gitops -- "routes attach to the proxy's shared gateway" --> platform
    gitops -- "the app runs in its cluster" --> infra
    platform -- "installed into its cluster" --> infra
    db -- "its pipeline is built on" --> ci
```

- `calendar-notes-infra` is the foundation: the cluster everything else runs in. Its sync agent is set to follow the signed `live` tag in `calendar-notes-gitops`, which is how a promoted release reaches the cluster.
- `calendar-notes-platform` installs the shared services into that cluster.
- `calendar-notes-gitops` runs the app in that cluster, behind the platform's proxy.
- `calendar-notes-web` hands each new version to `calendar-notes-gitops`, and its `main` moves forward only when that version also passes there.
- `calendar-notes-db` owns the database schema and its migrations. It doesn't run in the cluster yet.
- `calendar-notes-ci` holds the Go code the pipelines share, which `calendar-notes-db` uses at a pinned version.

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
2. **Integration run.** The new version goes to `calendar-notes-gitops` as a test version. Its pipeline brings up a throwaway test stack, runs the app's end-to-end tests there, then checks the web app's load-time budget in a fresh stack, wiping each stack after use. A pass records a release set, the versions that passed together, and only then does web's `main` move forward. A failure:

   - keeps web's test branch
   - deletes gitops's
   - leaves both `main` branches where they were
   - frees the version number
3. **Promotion.** Promoting a release set is a deliberate step done by hand: it moves a signed `live` tag in `calendar-notes-gitops` on GitHub. This is the "approve to deploy" gate.
4. **Delivery.** The sync agent in the cluster accepts the tag only when it carries the trusted signature, then makes the live app match it. Nothing else changes the live app.
5. **Rollback.** Promoting the set that was live before brings back its version, through the same path.

The other repos take shorter paths:

- **Platform change:** a pipeline pass installs the shared services straight into the cluster. There are no versions or promotion.
- **Infra change:** a pipeline pass shows what Terraform would change, and the apply is then done by hand.
- **Db change:** a pipeline pass checks the migrations on a throwaway database, then pushes a versioned migrate image and tags the version.
- **Ci change:** a pipeline pass tags a new version, which is pushed by hand; the other repos move to it through their own test branches.

Writing code can go on in parallel: commits on `dev`, or on any branch other than a test branch, start nothing. Runs and releases go one at a time, because every web version ends in a `calendar-notes-gitops` run, and those use one test stack and run one at a time. The steps that follow from this are in [How to work on several changes at once](../how-to/several-changes.md).
