# Calendar Notes

Calendar Notes is a date-only calendar web app: each event is a note on a day, with no times. It keeps its events in the browser and works offline. It is small on purpose: the point of the project is how it is built, tested and shipped, from four code repos through pipelines, a test stack and a GitOps sync agent, the way a production system would be.

Try the [demo on GitHub Pages](https://chooth13-pixel.github.io/calendar-notes-web/): the app with sample events, kept in your browser, with no cluster behind it.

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
- [`calendar-notes-db`](https://github.com/chooth13-pixel/calendar-notes-db): the database's schema, its migrations, and the image that applies them.
- [`calendar-notes-ci`](https://github.com/chooth13-pixel/calendar-notes-ci): the Go code the other repos share in their pipelines.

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

**App:** ![React](https://img.shields.io/badge/React-555?logo=react&logoColor=white) ![React Router](https://img.shields.io/badge/React_Router-555?logo=reactrouter&logoColor=white) ![TanStack Query](https://img.shields.io/badge/TanStack_Query-555?logo=reactquery&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-555?logo=tailwindcss&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-555?logo=typescript&logoColor=white) ![Vite](https://img.shields.io/badge/Vite-555?logo=vite&logoColor=white) ![Vitest](https://img.shields.io/badge/Vitest-555?logo=vitest&logoColor=white) ![Playwright](https://img.shields.io/badge/Playwright-555) ![nginx](https://img.shields.io/badge/nginx-555?logo=nginx&logoColor=white) ![ESLint](https://img.shields.io/badge/ESLint-555?logo=eslint&logoColor=white) ![Prettier](https://img.shields.io/badge/Prettier-555?logo=prettier&logoColor=white) ![TypeDoc](https://img.shields.io/badge/TypeDoc-555) ![Workbox](https://img.shields.io/badge/Workbox-555) ![axe](https://img.shields.io/badge/axe-555) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-555?logo=postgresql&logoColor=white) ![Drizzle](https://img.shields.io/badge/Drizzle-555?logo=drizzle&logoColor=white)

**Cluster:** ![Kubernetes](https://img.shields.io/badge/Kubernetes-555?logo=kubernetes&logoColor=white) ![kind](https://img.shields.io/badge/kind-555) ![Flux](https://img.shields.io/badge/Flux-555?logo=flux&logoColor=white) ![Terraform](https://img.shields.io/badge/Terraform-555?logo=terraform&logoColor=white) ![Helm](https://img.shields.io/badge/Helm-555?logo=helm&logoColor=white) ![Traefik](https://img.shields.io/badge/Traefik-555?logo=traefikproxy&logoColor=white) ![Helmfile](https://img.shields.io/badge/Helmfile-555) ![Kustomize](https://img.shields.io/badge/Kustomize-555) ![Gateway API](https://img.shields.io/badge/Gateway_API-555)

**Observability:** ![Prometheus](https://img.shields.io/badge/Prometheus-555?logo=prometheus&logoColor=white) ![Grafana](https://img.shields.io/badge/Grafana-555?logo=grafana&logoColor=white) ![Loki](https://img.shields.io/badge/Loki-555) ![Fluent Bit](https://img.shields.io/badge/Fluent_Bit-555?logo=fluentbit&logoColor=white) ![Trivy](https://img.shields.io/badge/Trivy-555?logo=trivy&logoColor=white)

**Tooling:** ![Docker](https://img.shields.io/badge/Docker-555?logo=docker&logoColor=white) ![Git](https://img.shields.io/badge/Git-555?logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-555?logo=github&logoColor=white) ![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-555?logo=githubpages&logoColor=white) ![Go](https://img.shields.io/badge/Go-555?logo=go&logoColor=white) ![git-cliff](https://img.shields.io/badge/git--cliff-555) ![terraform-docs](https://img.shields.io/badge/terraform--docs-555) ![yq](https://img.shields.io/badge/yq-555)

**Checks:** ![ShellCheck](https://img.shields.io/badge/ShellCheck-555) ![shfmt](https://img.shields.io/badge/shfmt-555) ![golangci-lint](https://img.shields.io/badge/golangci--lint-555) ![bats](https://img.shields.io/badge/bats-555) ![Gitleaks](https://img.shields.io/badge/Gitleaks-555) ![Lighthouse CI](https://img.shields.io/badge/Lighthouse_CI-555?logo=lighthouse&logoColor=white) ![k6](https://img.shields.io/badge/k6-555?logo=k6&logoColor=white) ![OpenVEX](https://img.shields.io/badge/OpenVEX-555)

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

## License

MIT, see [LICENSE](LICENSE).
