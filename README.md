# Calendar Notes

Calendar Notes is a date-only calendar web app: each event is a note on a day, with no times. It keeps its events in the browser and works offline. It is small on purpose: the point of the project is how it is built, tested and shipped, from four code repos through pipelines, a test stack and a GitOps sync agent, the way a production system would be.

## Highlights

- **Four repos, one job each:**
  - the app
  - the cluster's desired state
  - the cluster itself
  - the shared services in it
- **Every change through a test branch:** `main` moves forward only when its pipeline passes, and each app version is tested end to end in a throwaway test stack before it can go live.
- **Going live is a deliberate step:** promoting a release set moves a signed tag on GitHub, and the sync agent in the cluster accepts nothing without that signature.
- **The whole stack on one machine:** a Kubernetes cluster set up as Terraform code, https through a proxy, and metrics, logs, dashboards and image scans.
- **Built with an AI coding assistant:** planned, written and reviewed step by step with one.

## The repos

- [`calendar-notes-web`](https://github.com/chooth13-pixel/calendar-notes-web): the app itself, a React app served by nginx, with events kept in browser storage.
- [`calendar-notes-gitops`](https://github.com/chooth13-pixel/calendar-notes-gitops): how the app runs, with the exact version to run and the release sets that passed testing.
- [`calendar-notes-infra`](https://github.com/chooth13-pixel/calendar-notes-infra): what the app runs on, as Terraform code: a local Kubernetes cluster and the sync agent that keeps it in step with `calendar-notes-gitops`.
- [`calendar-notes-platform`](https://github.com/chooth13-pixel/calendar-notes-platform): shared services in the cluster, the https proxy and the observability stack.

## How a change ships

```mermaid
flowchart TD
    dev(["Code on dev"])
    test["Merged into a test branch"]
    webrun["Web pipeline<br/>checks, tests and image build"]
    gitopsrun["gitops run<br/>end-to-end tests in a throwaway test stack"]
    set["Release set<br/>main moves forward"]
    promote["Promotion by hand<br/>signed live tag on GitHub"]
    live(["Sync agent updates the live app"])

    dev --> test --> webrun --> gitopsrun --> set --> promote --> live
```

Each step, and what happens when one fails, is in [How the repos fit together](explanation/architecture.md#how-a-change-reaches-the-live-app).

## Built with

**App:** ![React](https://img.shields.io/badge/React-555?logo=react&logoColor=white) ![React Router](https://img.shields.io/badge/React_Router-555?logo=reactrouter&logoColor=white) ![TanStack Query](https://img.shields.io/badge/TanStack_Query-555?logo=reactquery&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-555?logo=tailwindcss&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-555?logo=typescript&logoColor=white) ![Vite](https://img.shields.io/badge/Vite-555?logo=vite&logoColor=white) ![Vitest](https://img.shields.io/badge/Vitest-555?logo=vitest&logoColor=white) ![Playwright](https://img.shields.io/badge/Playwright-555) ![nginx](https://img.shields.io/badge/nginx-555?logo=nginx&logoColor=white) ![ESLint](https://img.shields.io/badge/ESLint-555?logo=eslint&logoColor=white) ![Prettier](https://img.shields.io/badge/Prettier-555?logo=prettier&logoColor=white) ![TypeDoc](https://img.shields.io/badge/TypeDoc-555) ![Workbox](https://img.shields.io/badge/Workbox-555) ![axe](https://img.shields.io/badge/axe-555)

**Cluster:** ![Kubernetes](https://img.shields.io/badge/Kubernetes-555?logo=kubernetes&logoColor=white) ![kind](https://img.shields.io/badge/kind-555) ![Flux](https://img.shields.io/badge/Flux-555?logo=flux&logoColor=white) ![Terraform](https://img.shields.io/badge/Terraform-555?logo=terraform&logoColor=white) ![Helm](https://img.shields.io/badge/Helm-555?logo=helm&logoColor=white) ![Traefik](https://img.shields.io/badge/Traefik-555?logo=traefikproxy&logoColor=white) ![Helmfile](https://img.shields.io/badge/Helmfile-555) ![Kustomize](https://img.shields.io/badge/Kustomize-555) ![Gateway API](https://img.shields.io/badge/Gateway_API-555)

**Observability:** ![Prometheus](https://img.shields.io/badge/Prometheus-555?logo=prometheus&logoColor=white) ![Grafana](https://img.shields.io/badge/Grafana-555?logo=grafana&logoColor=white) ![Loki](https://img.shields.io/badge/Loki-555) ![Fluent Bit](https://img.shields.io/badge/Fluent_Bit-555?logo=fluentbit&logoColor=white) ![Trivy](https://img.shields.io/badge/Trivy-555?logo=trivy&logoColor=white)

**Tooling:** ![Docker](https://img.shields.io/badge/Docker-555?logo=docker&logoColor=white) ![Git](https://img.shields.io/badge/Git-555?logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-555?logo=github&logoColor=white) ![git-cliff](https://img.shields.io/badge/git--cliff-555) ![terraform-docs](https://img.shields.io/badge/terraform--docs-555) ![yq](https://img.shields.io/badge/yq-555)

**Checks:** ![ShellCheck](https://img.shields.io/badge/ShellCheck-555) ![shfmt](https://img.shields.io/badge/shfmt-555) ![bats](https://img.shields.io/badge/bats-555) ![Gitleaks](https://img.shields.io/badge/Gitleaks-555) ![Lighthouse CI](https://img.shields.io/badge/Lighthouse_CI-555?logo=lighthouse&logoColor=white) ![k6](https://img.shields.io/badge/k6-555?logo=k6&logoColor=white) ![OpenVEX](https://img.shields.io/badge/OpenVEX-555)

## Where to start

- [How the repos fit together](explanation/architecture.md): how the repos depend on each other, and how a change reaches the live app, as built.
- The repo READMEs, linked above: each repo's own setup and workings.
- [Design overview](explanation/design/overview.md): the design as planned before the build, kept as a record of the plan to compare with what was built.
- [Decision records](explanation/decisions/README.md): the big decisions, the options weighed and what each costs.

## Browse the docs

The docs are sorted by what a reader needs, following the [Diátaxis](https://diataxis.fr/) framework.

### How-to guides

Steps to reach one goal.

- [How to work on several changes at once](how-to/several-changes.md)

### Reference

Facts to look up.

- [Repo reference](reference/repos.md): what each repo does, who owns what, and what runs in the cluster.
- [AI setup](reference/ai-setup/): the rules file, skills and workers the AI assistant used to build the project.

### Explanation

The why behind how it is built.

- [How the repos fit together](explanation/architecture.md): how the repos depend on each other, and how a change reaches the live app.
- [Lessons from phase 1](explanation/lessons/01-offline.md): what surprised us while building phase 1, and what we learned.
- [How AI was used](explanation/ai-workflow.md): the decisions, review and guardrails that stayed human, and how the AI assistant was set up around them.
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

## License

MIT, see [LICENSE](LICENSE).
