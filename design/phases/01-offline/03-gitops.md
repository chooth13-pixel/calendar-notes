# GitOps design

How the web app runs in the cluster, as described by `calendar-notes-gitops`, and how it is served over https.

> **This is the design as planned before the build.** For how the product works today, see [How the repos fit together](../../../architecture.md) and each repo's README.

## At a glance

- Flux in the cluster applies the web version that `calendar-notes-gitops` pins, by version and image fingerprint, from the signed `live` tag.
- The real app is at `https://localhost:8080` and the test stack at `https://localhost:8081`, both through Traefik with Gateway API and a self-signed certificate trusted by hand.
- Tests run only in the throwaway test stack, never against the real app.

## Contents

- [Design](#design)
  - [Trade-offs](#trade-offs)
- [Deferred](#deferred)

See also: [Design overview](../../overview.md)

## Design

- **Running it:** a local Kubernetes cluster, with the app delivered the GitOps way (see [CI/CD workflow](../../workflows/01-ci-cd.md)). The infrastructure it runs on is built by `calendar-notes-infra` (see [Infra design](04-infra.md)). Which repo owns what is in [How the repos fit together: Who owns what](../../../architecture.md#who-owns-what).
- **What runs:** the cluster runs the web app. Beside it, `calendar-notes-platform`'s own pipeline installs the observability stack (see [Observability design](05-observability.md)) and the https proxy (see "Proxy" below).
- **Pinned versions:** the desired state pins the web version. That means it names one exact version, together with its image's fingerprint in the image registry. The cluster then runs exactly the build that passed the pipeline, even if a version name were ever reused, and the version stays readable. `calendar-notes-gitops`'s pipeline refuses a web version pinned without its fingerprint.
- **Runtime:** see [Desktop offline (phase 1): Runtime](01-offline.md#runtime).
- **Stable address:** `calendar-notes-gitops` keeps the app's web address the same across restarts, redeploys, promotions and rollbacks. Browser data is tied to the address, so a new address would hide the saved events.
- **Separate addresses:** the real app, the test stack and the dev server each have their own address. Their browser storage never mixes, and test data never touches real events.
- **Test stack:** a throwaway web app in its own namespace in the same cluster, used for the end-to-end tests. The test browser starts with empty storage. The web app is wiped after each run, while the namespace stays. The test stack has no observability stack; see [Observability design](05-observability.md).
- **Test stack rules:** only the pipelines create the test stack and run tests in it. They use their own login, which can reach only the test stack (see [Infra design](04-infra.md)). Tests never run against the real stack.
- **Access:** the app is reachable only from the local machine. There are no logins.
- **Served over https:** both stacks are served over https: the real app at `https://localhost:8080`, and the test stack at `https://localhost:8081` and at its own address for the pipelines' test browser. Every address is then a secure page, so browser features that need one work the same in tests as in real use.
- **Proxy:** Traefik sits in front of the web services and handles https for them. `calendar-notes-platform`'s pipeline installs it with one shared gateway, written with Gateway API, and `calendar-notes-gitops` gives each stack its own route to that gateway. The proxy runs apart from the observability stack, so turning that stack off leaves the app reachable.
- **Certificate:** one self-signed certificate covers the local machine's address and the pipelines' test address. It is trusted by hand on the local machine and in the test browser. It is stored in the cluster as a secret made by hand, and made again after a cluster rebuild. It is renewed by hand: make a new one, trust it again and replace the secret. Its private key never goes into a repo (see [Infra design](04-infra.md)).
- **Moving to https:** the move changes the real app's address from `http://localhost:8080` to `https://localhost:8080`. Browser data is tied to the full address, so the move hides the events saved under the old one. They are exported before the move and imported after it.

### Trade-offs

| Trade-off                                                                                                                                                                                                                                                                                                                                                   | Costs                                                                                                                                                   |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Version and fingerprint vs version only:** A version name can be moved to another build, and a node keeps running its saved copy of that name, so the fingerprint is what ties the desired state to one build.                                                                                                                                            | A long fingerprint in the desired state, written by the web pipeline, which has to ask the image registry for it on every new version.                  |
| **https on both stacks vs the test stack only:** The test stack is served the same way as the real one, so the tests check what real use gets.                                                                                                                                                                                                              | The real app's address changes once, so its events are moved by export and import.                                                                      |
| **A proxy in the cluster vs https in each web server:** One place holds the certificate and the https setup for every stack and any later service, and the web image stays the same for every address.                                                                                                                                                      | One more shared part, so a broken platform run can take the app offline until it is fixed forward.                                                      |
| **Gateway API vs Ingress:** Gateway API is Kubernetes' current routing standard. It keeps the shared gateway and each stack's route apart, and the routes work with any proxy that supports it.                                                                                                                                                             | Its definitions have to be installed and kept in step with Traefik's version, and it has fewer examples than Ingress, which is frozen but still common. |
| **Self-signed certificate trusted by hand vs a local authority with automatic certificates:** A leaked key can fake only the names in the certificate, never another site, and no certificate service runs in the cluster. A local authority, such as mkcert with cert-manager, is the more common local practice.                                          | Making, trusting and storing the certificate by hand, at each renewal and after each cluster rebuild.                                                   |
| **Test stack in the same cluster:** It runs in its own namespace inside the same local cluster, built from the same description as the real stack, so what gets tested is configured the same way as what gets deployed. The one exception is the observability stack, which runs only in the real stack (see [Observability design](05-observability.md)). | The tests depend on the cluster being up.                                                                                                               |

## Deferred

None yet.
