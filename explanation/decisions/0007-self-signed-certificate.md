# 0007 Self-signed certificate trusted by hand

- Status: accepted
- Date: 2026-12-12

## Context and problem

Both stacks are served over https (see [0006](0006-https-through-a-proxy.md)), on a local cluster with no public name. The browser has to trust the certificate.

## Considered options

- A self-signed certificate, trusted by hand
- A local authority with automatic certificates, such as mkcert with cert-manager

## Decision

A self-signed certificate, trusted by hand, because a leaked key can fake only the names in the certificate, never another site, and no certificate service runs in the cluster.

## Consequences

- Good: a leaked key can't be used against other sites.
- Good: one less service runs in the cluster.
- Bad: the certificate is made, trusted and stored by hand, at each renewal and after each cluster rebuild.
- Note: a local authority is the more common local practice.

More: [GitOps design](../design/phases/01-offline/03-gitops.md)
