# Calendar Notes docs

The docs for Calendar Notes, a calendar web app that keeps its events in the browser and works offline. They are sorted by what a reader needs, following the [Diátaxis](https://diataxis.fr/) framework.

## How-to guides

Steps to reach one goal.

- [How to work on several changes at once](how-to/several-changes.md)

## Reference

Facts to look up.

- [Repo reference](reference/repos.md): what each repo does, who owns what, and what runs in the cluster.

## Explanation

The why behind how it is built.

- [How the repos fit together](explanation/architecture.md): how the repos depend on each other, and how a change reaches the live app.
- [Design overview](explanation/design/overview.md): the design for phase 1, as planned before the build.
  - [Desktop offline (phase 1)](explanation/design/phases/01-offline/01-offline.md)
  - [Setup](explanation/design/phases/01-offline/02-setup.md)
  - [GitOps design](explanation/design/phases/01-offline/03-gitops.md)
  - [Infra design](explanation/design/phases/01-offline/04-infra.md)
  - [Observability design](explanation/design/phases/01-offline/05-observability.md)
  - [Web design](explanation/design/phases/01-offline/06-web.md)
  - [Event data](explanation/design/schemas/event.md)
  - [CI/CD workflow](explanation/design/workflows/01-ci-cd.md)
  - [Versioning](explanation/design/workflows/02-versioning.md)
