# Infra design

The infrastructure the web app runs on, built as code in `calendar-notes-infra`.

> **This is the design as planned before the build.** For how the product works today, see [How the repos fit together](../../../architecture.md) and each repo's README.

## At a glance

- Terraform in `calendar-notes-infra` builds the kind cluster, links the local image registry, installs Flux and sets what it follows, and makes the pipelines' login to the test stack.
- Its pipeline shows the plan for each change; the apply is done by hand.
- Terraform's state, with the pipelines' key it holds, stays on the local machine.

## Contents

- [Design](#design)
  - [Trade-offs](#trade-offs)
- [Deferred](#deferred)

See also: [Design overview](../../overview.md)

## Design

- **Infrastructure as code:** the infrastructure is built with Terraform from `calendar-notes-infra`, not by hand. What it covers, and what stays with `calendar-notes-gitops`, is in [How the repos fit together: Who owns what](../../../architecture.md#who-owns-what). A rebuild or an address change is one reviewed apply. Terraform builds the infrastructure, and only the sync agent manages the app that runs on it. The observability stack is installed by `calendar-notes-platform`'s own pipeline (see [CI/CD workflow](../../workflows/01-ci-cd.md)).
- **Secrets:** phase 1 has one key, kept outside the repos: the pipelines' login to the test stack. Terraform creates it, so it also sits in Terraform's state, beside the cluster's admin login. The sync agent reads `calendar-notes-gitops` from GitHub as a public repo, with no key. The cluster also holds the public half of the release signing key, which is not a secret, and Terraform never holds its private half (see [CI/CD workflow](../../workflows/01-ci-cd.md)). The https certificate's private key is the one secret made by hand: it stays outside the repos and Terraform, and is stored in the cluster by hand (see [GitOps design](03-gitops.md)). There is no secrets management.

- **Terraform's state:** its record of what it built. It stays on the local machine, outside the repos, readable only by its owner, because it holds the pipelines' key and the admin login.
- **Applying it:** each change is checked by `calendar-notes-infra`'s own pipeline on a test branch, which shows what would change, and reaches main only when that run passes. The apply itself is done by hand, like promotion. See [CI/CD workflow](../../workflows/01-ci-cd.md).

### Trade-offs

| Trade-off                                                                                                                                                                           | Costs                                                                                                                                                                                                                    |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Terraform vs setup by hand:** The setup is written down as code, reviewed like any change, and a rebuild repeats it exactly.                                                      | Another tool and its providers to pin and keep up to date, a state file that holds secrets, and community-made providers for a local cluster, which are less polished than the cloud ones.                               |
| **Its own repo vs inside `calendar-notes-gitops`:** A clear line between the infrastructure and the desired state the sync agent follows.                                           | One more repo to keep, document and publish.                                                                                                                                                                             |
| **Terraform vs OpenTofu:** Terraform is by far the most common at work.                                                                                                             | Its license is source-available, not open source. OpenTofu, its open-source fork, uses the same language, so the skills carry over.                                                                                      |

## Deferred

None yet.
