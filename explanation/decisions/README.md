# Decision records

Each record here holds one big, hard-to-reverse decision: the problem it answers, the options weighed, what was chosen and what that costs. The records use the short form of [MADR](https://adr.github.io/madr/). The design pages state each decision and link to its record for the why.

## Records

- [0001 Browser storage, no server](0001-browser-storage.md)
- [0002 Events on calendar days, not moments in time](0002-calendar-days.md)
- [0003 Compatible event schema changes](0003-compatible-schema-changes.md)
- [0004 Cluster setup as Terraform code, in its own repo](0004-terraform-cluster-setup.md)
- [0005 Apps pinned by version and fingerprint](0005-version-and-fingerprint.md)
- [0006 https through a proxy in the cluster, with Gateway API](0006-https-through-a-proxy.md)
- [0007 Self-signed certificate trusted by hand](0007-self-signed-certificate.md)
- [0008 Test stack in the same cluster](0008-test-stack-same-cluster.md)
- [0009 Observability stack in the cluster, with its own repo and pipeline](0009-observability-stack.md)
- [0010 Pipelines on the local machine](0010-local-pipelines.md)
- [0011 Every change through a test branch](0011-test-branches.md)
- [0012 One integration run in the GitOps repo](0012-one-integration-run.md)
- [0013 Live state on GitHub behind a signed tag](0013-signed-tag-on-github.md)
- [0014 Manual promotion](0014-manual-promotion.md)
- [0015 Semver with automatic patch bumps](0015-semver-automatic-patch.md)
- [0016 One-way major releases](0016-one-way-major-releases.md)
- [0017 Scripts in Go, one at a time, with shared code in its own repo](0017-scripts-in-go.md)

## Adding a record

1. Copy the template below into a new file named `NNNN-short-title.md`, using the next free number.
2. Fill in each section, with status `accepted` and the date the decision was made.
3. Add the record to the list above and to the docs [README](../../README.md).
4. In the design page the decision belongs to, add the decision to its Major trade-offs list in one line, linking to the record. If it was a Minor trade-offs row, remove that row.

A record is never rewritten once accepted. When a decision changes, write a new record for the new decision, with a line under its status saying `Replaces: [NNNN](NNNN-short-title.md)`. Then set the old record's status to `superseded by [NNNN](NNNN-short-title.md)`, the only change an old record gets.

## Template

```markdown
# NNNN Short title

- Status: accepted
- Date: YYYY-MM-DD

## Context and problem

What problem the decision answers, and what constrains it.

## Considered options

- Option 1
- Option 2

## Decision

The option chosen, and why.

## Consequences

- Good: what becomes easier.
- Bad: what it costs.
```
