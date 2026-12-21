# Observability design

How to see what the running system is doing.

> **This is the design as planned before the build.** For how the product works today, see [How the repos fit together](../../../architecture.md) and each repo's README.

## At a glance

- `calendar-notes-platform` installs the observability stack with Helmfile:

  - Prometheus for metrics
  - Loki with Fluent Bit for logs
  - Trivy Operator for image scanning
  - Grafana for the dashboards, reachable only from the local machine
- The web server writes each request as a structured event, which the dashboards can search by field.
- The dashboards are checked by hand; nothing sends alerts.

## Contents

- [Design](#design)
  - [Major trade-offs](#major-trade-offs)
  - [Minor trade-offs](#minor-trade-offs)
- [Deferred](#deferred)

See also: [Design overview](../../overview.md)

## Design

- **Goal:** when something goes wrong, each part has one known place to look.
- **Where to look:**

| Part                   | What shows its state                                                                                                                                                                                                |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Pipelines              | Each run's result and output, in the tool that runs the pipelines. See [CI/CD workflow](../../workflows/01-ci-cd.md).                                                                                               |
| Sync agent             | The cluster's status for the web app, which shows whether it matches the desired state and whether the health check passed (see [CI/CD workflow](../../workflows/01-ci-cd.md)). Its own output is in the log store. |
| Observability stack    | The result of its pipeline's last install, and the state of its own parts in the cluster.                                                                                                                           |
| Web server             | Its request events in the log store, and its numbers, both on the dashboards.                                                                                                                                       |
| Web app in the browser | The browser's own developer tools. Nothing is sent out of the browser.                                                                                                                                              |
| Running images         | The image scanner's findings for each image, in the observability stack. The details of each finding are in the scanner's own reports in the cluster.                                                               |

- **Observability stack:** these run in the cluster, beside the web app:
  - a metrics collector
  - a log store
  - an image scanner
  - dashboards

  The collector gathers numbers over time, the log store keeps what every part in the cluster writes, and the dashboards show both.
- **What it measures:**
  - the web server: requests, errors and response time
  - the sync agent: sync results and how long they take
  - the cluster's basic health: memory use and restarts
  - known security problems in the running images
- **Structured events:** the web server records each request as one structured event, with named fields such as its time, path, status and how long it took, instead of a line of free text. It writes each event to its own output, so the log store collects it like any other container's output, and a log reader beside the web server counts the events into its numbers. When the event format changes, the log reader first accepts both the old and the new format, then the web server switches, and the old format is dropped afterwards. That way every release set works, whichever web version it holds. On the dashboards, events can be searched and grouped by any field, so a number that looks wrong can be traced back to the requests behind it.
- **Log store:** it keeps the output of every container in the cluster:
  - the web server's request events
  - the observability stack
  - the sync agent
  - the cluster's own parts

  Each entry is tagged with where it came from, and keeps the format its program wrote it in. Old entries are removed after a set time, and the store has a size cap, so its disk never fills up. Like the numbers, the entries are lost when the cluster is rebuilt. The pipelines' output is not sent there: it stays with each run (see "Pipelines" above).
- **Image scanner:** it keeps checking every image running in the cluster, the sync agent's included, for known security problems, and reports its findings for each image as numbers to the collector. It catches problems found after an image passed the pipeline scan, and records the minor findings that the pipeline scans leave out (see [CI/CD workflow](../../workflows/01-ci-cd.md)). Its findings stop nothing: they are read on the dashboards by hand.
- **What it can't see:** the web app runs in the browser and works with no network, so the observability stack sees the page being served, not what happens after it loads.
- **Delivery:** the observability stack lives in its own repo, `calendar-notes-platform`, apart from the app. Its own pipeline checks each change and, when the checks pass, installs it in the real stack itself, with the cluster's admin login. Only then does its main move forward. There is no promotion, no live tag and no platform version: main always matches what is installed. The sync agent doesn't apply it. It is never part of an app release set, and a fault in it is fixed forward. A new or rebuilt cluster gets it back only from a platform run. See [CI/CD workflow](../../workflows/01-ci-cd.md).
- **Its own status:** the observability stack is installed apart from the web app, by its own pipeline, so a broken observability stack never makes the web app look failed.
- **When it fails:** a part that fails to install is put back as it was, and the run fails, so main stays where it was. If the observability stack fails after a passed install while the web app's health check passes, the app stays as it is, and the observability stack is fixed forward with a new platform change.
- **Real stack only:** the test stack has no observability stack, so it stays small and fast.
- **Access:** the dashboards have their own address, reachable only from the local machine. The views open with no login, as a viewer who can't change anything; searching the logs and changing settings need an admin sign-in. This follows the access rule in [GitOps design](03-gitops.md).
- **Reading it:** the dashboards are checked by hand. Nothing is sent when a number goes wrong.

### Major trade-offs

Each links to its decision record, which gives the reasons and what it costs.

- **An observability stack vs status and logs only:** An observability stack. See [0009 Observability stack in the cluster](../../../decisions/0009-observability-stack.md).
- **In the same cluster vs outside it:** In the same cluster. See [0009 Observability stack in the cluster](../../../decisions/0009-observability-stack.md).
- **Its own repo vs in the app's release sets:** Its own repo. See [0009 Observability stack in the cluster](../../../decisions/0009-observability-stack.md).
- **Installed by its own pipeline vs synced by the sync agent:** Its own pipeline. See [0009 Observability stack in the cluster](../../../decisions/0009-observability-stack.md).

### Minor trade-offs

| Trade-off                                                                                                                                                                                                                                                   | Costs                                                                                                                                                                                                                                                                                               |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Real stack only vs in the test stack too:** Pipeline runs stay fast and light.                                                                                                                                                                            | The observability stack's config reaches the real stack untested, so a mistake shows up as a broken dashboard after its install. The web app and its events are not affected.                                                                                                                       |
| **Its own status vs one status shared with the web app:** A broken dashboard can't make a healthy web app look failed, or force a rollback of a good web change.                                                                                            | Two places to check by hand, the cluster's status and the platform's last run, and a broken observability stack stays broken until its fix has passed a platform run.                                                                                                                               |
| **Scanning running images in the cluster as well as in the pipeline:** A problem found after an image was promoted, in an image that didn't change, shows up without waiting for the next pipeline run or for scheduled scans.                              | One more always-on part uses the local machine's memory and needs upkeep, findings show in two places, and a finding here stops nothing, because the image is already running.                                                                                                                      |
| **A log store vs numbers only:** The requests behind a number can be found and read, and every part's output survives that part restarting, so a crash can be looked into afterwards.                                                                       | One more always-on part uses the local machine's memory and needs upkeep, and the dashboards' log viewer brings its own known security findings into the pipeline's scan.                                                                                                                           |
| **Every container vs the web server only:** One place to look for any part that misbehaves, including the observability stack and the sync agent.                                                                                                           | Much more data, so more of the log store's disk and memory, and the log store can't show why it failed itself.                                                                                                                                                                                      |
| **Structured events vs free-text lines:** Each field has a name, so the log reader reads it directly, and the store can search by any field.                                                                                                                | The web server's event format and the log reader have to agree on the field names, across two repos. The two changes can't land in one commit, so a format change takes an extra step: the log reader accepts both formats until the web server has switched, and a later change drops the old one. |
| **Short-lived numbers and events:** They live in the cluster and are not backed up.                                                                                                                                                                         | Rebuilding the cluster loses the history.                                                                                                                                                                                                                                                           |

## Deferred

- **Alerts.** An alert sent automatically when something goes wrong. Until then, the dashboards are checked by hand (see "Reading it" above). Revisit: see [Design overview: Future plan](../../overview.md#future-plan).
- **Traces.** Following one request across services, with each service reporting its part of the request's path, shown on the dashboards beside the numbers and events. In phase 1 a request touches only the web server, so the numbers and events already show what a trace would. The dashboards' trace viewer stays switched off until then. Its known security findings are recorded as not affected while it's unused, and are checked again when it's switched on. Revisit: when a request crosses more than one service (see [Design overview: Future plan](../../overview.md#future-plan)).
