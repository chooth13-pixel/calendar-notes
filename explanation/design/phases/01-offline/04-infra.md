# Infra design

The infrastructure the web app runs on, built as code in `calendar-notes-infra`.

> **This is the design as planned before the build.** For how the product works today, see [How the repos fit together](../../../architecture.md) and each repo's README.

## At a glance

- Terraform in `calendar-notes-infra`:
  - builds the kind cluster
  - links the local image registry
  - installs Flux and sets what it follows
  - makes the pipelines' login to the test stack
- Its pipeline shows the plan for each change; the apply is done by hand.
- Terraform's state, with the pipelines' key it holds, stays on the local machine.

## Contents

- [Design](#design)
  - [Major trade-offs](#major-trade-offs)
- [Deferred](#deferred)

See also: [Design overview](../../overview.md)

## Design

- **Infrastructure as code:** the infrastructure is built with Terraform from `calendar-notes-infra`, not by hand. What it covers, and what stays with `calendar-notes-gitops`, is in [Repo reference: Who owns what](../../../../reference/repos.md#who-owns-what). A rebuild or an address change is one reviewed apply. Terraform builds the infrastructure, and only the sync agent manages the app that runs on it. The observability stack is installed by `calendar-notes-platform`'s own pipeline (see [CI/CD workflow](../../workflows/01-ci-cd.md)).
- **Secrets:** phase 1 has one key, kept outside the repos: the pipelines' login to the test stack. Terraform creates it, so it also sits in Terraform's state, beside the cluster's admin login. The sync agent reads `calendar-notes-gitops` from GitHub as a public repo, with no key. The cluster also holds the public half of the release signing key, which is not a secret, and Terraform never holds its private half (see [CI/CD workflow](../../workflows/01-ci-cd.md)). The https certificate's private key is the one secret made by hand: it stays outside the repos and Terraform, and is stored in the cluster by hand (see [GitOps design](03-gitops.md)). There is no secrets management.

- **Terraform's state:** its record of what it built. It stays on the local machine, outside the repos, readable only by its owner, because it holds the pipelines' key and the admin login.
- **Applying it:** each change is checked by `calendar-notes-infra`'s own pipeline on a test branch, which shows what would change, and reaches main only when that run passes. The apply itself is done by hand, like promotion. See [CI/CD workflow](../../workflows/01-ci-cd.md).

### Major trade-offs

Each links to its decision record, which gives the reasons and what it costs.

- **Terraform vs setup by hand:** Terraform. See [0004 Cluster setup as Terraform code](../../../decisions/0004-terraform-cluster-setup.md).
- **Its own repo vs inside `calendar-notes-gitops`:** Its own repo. See [0004 Cluster setup as Terraform code](../../../decisions/0004-terraform-cluster-setup.md).
- **Terraform vs OpenTofu:** Terraform. See [0004 Cluster setup as Terraform code](../../../decisions/0004-terraform-cluster-setup.md).

## Deferred

None yet.
