# 0006 https through a proxy in the cluster, with Gateway API

- Status: accepted
- Date: 2026-12-12

## Context and problem

Browsers allow some features, such as a service worker for opening the app offline, only over https. The tests should check the app the way real use gets it.

## Considered options

- https on both stacks, through one proxy in the cluster, routed with Gateway API
- https on the test stack only
- https in each web server
- Routing with Ingress instead of Gateway API

## Decision

Both the real stack and the test stack are served over https, through one proxy in the cluster (Traefik), routed with Gateway API. The test stack is served the same way as the real one, so the tests check what real use gets. Gateway API is Kubernetes' current routing standard.

## Consequences

- Good: one place holds the certificate and the https setup for every stack and any later service.
- Good: the web image stays the same for every address.
- Good: the shared gateway and each stack's route are kept apart, and the routes work with any proxy that supports Gateway API.
- Bad: the real app's address changed once, so its events were moved by export and import.
- Bad: one more shared part, so a broken platform run can take the app offline until it is fixed forward.
- Bad: Gateway API's definitions have to be installed and kept in step with the proxy's version.
- Bad: Gateway API has fewer examples than Ingress, which is frozen but still common.

More: [GitOps design](../design/phases/01-offline/03-gitops.md)
