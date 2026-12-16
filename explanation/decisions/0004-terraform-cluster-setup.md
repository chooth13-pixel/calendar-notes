# 0004 Cluster setup as Terraform code, in its own repo

- Status: accepted
- Date: 2026-12-01

## Context and problem

The local cluster and its setup have to be rebuilt the same way each time, and each change to them should be reviewed like any other change.

## Considered options

- Terraform, in its own repo
- Terraform, inside `calendar-notes-gitops`
- OpenTofu, the open-source fork of Terraform
- Setup by hand

## Decision

The cluster and its setup are Terraform code in `calendar-notes-infra`. Its pipeline checks each change, and the change is then applied by hand. Terraform is chosen over OpenTofu because it is by far the most common at work.

## Consequences

- Good: the setup is written down as code, reviewed like any change, and a rebuild repeats it exactly.
- Good: there is a clear line between the infrastructure and the desired state the sync agent follows.
- Bad: another tool and its providers to pin and keep up to date.
- Bad: a state file that holds secrets.
- Bad: the providers for a local cluster are community-made, and less polished than the cloud ones.
- Bad: one more repo to keep, document and publish.
- Bad: Terraform's license is source-available, not open source. OpenTofu uses the same language, so the skills carry over.

More: [Infra design](../design/phases/01-offline/04-infra.md)
