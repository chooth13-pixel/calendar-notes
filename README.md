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
- [Decision records](explanation/decisions/README.md): one record per big decision, with the options weighed and what it costs, and how to add a new one.
  - [0001 Browser storage, no server](explanation/decisions/0001-browser-storage.md)
  - [0002 Events on calendar days, not moments in time](explanation/decisions/0002-calendar-days.md)
  - [0003 Compatible event schema changes](explanation/decisions/0003-compatible-schema-changes.md)
  - [0004 Cluster setup as Terraform code, in its own repo](explanation/decisions/0004-terraform-cluster-setup.md)
  - [0005 Apps pinned by version and fingerprint](explanation/decisions/0005-version-and-fingerprint.md)
  - [0006 https through a proxy in the cluster, with Gateway API](explanation/decisions/0006-https-through-a-proxy.md)
  - [0007 Self-signed certificate trusted by hand](explanation/decisions/0007-self-signed-certificate.md)
  - [0008 Test stack in the same cluster](explanation/decisions/0008-test-stack-same-cluster.md)
  - [0009 Observability stack in the cluster, with its own repo and pipeline](explanation/decisions/0009-observability-stack.md)
  - [0010 Pipelines on the local machine](explanation/decisions/0010-local-pipelines.md)
  - [0011 Every change through a test branch](explanation/decisions/0011-test-branches.md)
  - [0012 One integration run in the GitOps repo](explanation/decisions/0012-one-integration-run.md)
  - [0013 Live state on GitHub behind a signed tag](explanation/decisions/0013-signed-tag-on-github.md)
  - [0014 Manual promotion](explanation/decisions/0014-manual-promotion.md)
  - [0015 Semver with automatic patch bumps](explanation/decisions/0015-semver-automatic-patch.md)
  - [0016 One-way major releases](explanation/decisions/0016-one-way-major-releases.md)
