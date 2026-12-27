# Repo reference

Calendar Notes is built across seven repos: six code repos, each with one job, and this docs repo. This page lists what each repo does, who owns each part, and what runs in the cluster. Why they are split this way is in [How the repos fit together](../explanation/architecture.md), and each repo's own setup and workings are in its README.

## Contents
- [The repos](#the-repos)
- [Who owns what](#who-owns-what)
- [Where things sit in the cluster](#where-things-sit-in-the-cluster)

## The repos

| Repo                                                                                   | What it does                                                                                                                                                                                                             |
| -------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [`calendar-notes-web`](https://github.com/chooth13-pixel/calendar-notes-web)           | The app itself: a React app served by nginx, with events kept in browser storage. Its pipeline checks, tests and builds each new version as an image.                                                                    |
| [`calendar-notes-gitops`](https://github.com/chooth13-pixel/calendar-notes-gitops)     | How the app runs: the cluster's desired state, with the exact web version to run. Its pipeline tests each new version together with everything else in a throwaway test stack, and records what passed as a release set. |
| [`calendar-notes-infra`](https://github.com/chooth13-pixel/calendar-notes-infra)       | What the app runs on, as Terraform code: a local Kubernetes cluster (kind), the link to the local image registry, and the sync agent (Flux) that keeps the cluster in step with `calendar-notes-gitops`.                 |
| [`calendar-notes-platform`](https://github.com/chooth13-pixel/calendar-notes-platform) | Shared services in the cluster for everything, not for one app: the https proxy (Traefik) and the observability stack (metrics, logs, dashboards and an image scanner), installed by its own pipeline with Helmfile.     |
| [`calendar-notes-db`](https://github.com/chooth13-pixel/calendar-notes-db)             | The database schema: its tables in Drizzle, the migrations that change them, and the migrate image that applies them. Its pipeline checks the migrations on a throwaway PostgreSQL database.                             |
| [`calendar-notes-ci`](https://github.com/chooth13-pixel/calendar-notes-ci)             | The Go code the other repos share in their pipelines: running tools, the shared checks and the release steps. The other repos use it at a pinned version.                                                                |
| `calendar-notes`                                                                       | This repo: how the project fits together, what was learned, and how it was built with an AI coding assistant.                                                                                                            |

## Who owns what

These repos own the infrastructure and what runs on it:

- `calendar-notes-infra` builds and connects the infrastructure
- `calendar-notes-gitops` says which app runs on it, and the sync agent applies that app
- `calendar-notes-platform` says which shared services run, and its own pipeline installs them

The design behind it is in [Infra design](../explanation/design/phases/01-offline/04-infra.md) and [GitOps design](../explanation/design/phases/01-offline/03-gitops.md).

| Area                                                       | Owner                                                                       | How it changes                                                                                                   |
| ---------------------------------------------------------- | --------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| The cluster and its three addresses                        | `calendar-notes-infra`                                                      | A reviewed plan, then an apply by hand                                                                           |
| The local image registry's link to the cluster             | `calendar-notes-infra`                                                      | A reviewed plan, then an apply by hand                                                                           |
| The local image registry and its images                    | Set up by hand, outside Terraform, so its images survive a rebuild          | By hand                                                                                                          |
| The sync agent, and what it follows                        | `calendar-notes-infra`                                                      | A reviewed plan, then an apply by hand                                                                           |
| The sync agent's trusted signing key                       | `calendar-notes-infra`, which holds only its public half                    | A reviewed plan, then an apply by hand                                                                           |
| The pipelines' login to the test stack, and its key        | `calendar-notes-infra`                                                      | A reviewed plan, then an apply by hand                                                                           |
| The real stack's web app                                   | `calendar-notes-gitops`                                                     | A test run, a release set and a promotion, then the sync agent applies it                                        |
| The real stack's observability stack                       | `calendar-notes-platform`                                                   | Its own pipeline run, which installs it when its checks pass                                                     |
| The https proxy and its shared gateway                     | `calendar-notes-platform`                                                   | Its own pipeline run, which installs it when its checks pass                                                     |
| The https certificate and its key                          | Made by hand, outside the repos                                             | By hand, at each renewal and after each cluster rebuild                                                          |
| The test stack                                             | `calendar-notes-gitops`                                                     | Created and wiped by its pipeline, using the pipelines' login                                                    |
| Pinned app versions, release sets and promotion            | `calendar-notes-gitops`                                                     | Its pipeline and its promotion step (see [CI/CD workflow](../explanation/design/workflows/01-ci-cd.md))         |
| Signing the promotion                                      | The release signing key, kept outside the repos                             | Used by the promotion step                                                                                       |

Where they meet: `calendar-notes-infra` points the sync agent at `calendar-notes-gitops`, which decides what the sync agent finds there. `calendar-notes-infra` also makes the key that `calendar-notes-gitops`'s pipeline uses to reach the test stack.

## Where things sit in the cluster

- **https:** both the live app and the test stack are served over https through the proxy from `calendar-notes-platform`, with a self-signed certificate that is trusted by hand.
- **Observability:** all from `calendar-notes-platform`:
  - metrics
  - logs from every part
  - dashboards
  - image scan findings for the running images
- **Data:** the app has no server-side database. Events live in each browser's storage, with export and import to a file as the backup.
