# Lessons from phase 1: desktop offline

Phase 1 built Calendar Notes as a desktop web app that keeps its events in the browser, with its pipelines, cluster and observability stack all running on one machine. These are the lessons from that build that surprised us most. Each one says what we expected, what really happened and what we took from it.

## Contents

- [Testing](#testing)
- [Performance](#performance)
- [Security](#security)
- [Releases and GitOps](#releases-and-gitops)
- [Kubernetes and Helm](#kubernetes-and-helm)
- [Scripting](#scripting)

## Testing

### Walk each main task with the keyboard, not just the scans

**Expected:** an automatic accessibility scan would find what keeps people from using the app.

**Happened:** the scan found one contrast problem. The bigger gap, no way to add an event without a mouse, only showed up while writing a keyboard test.

**Learned:** walk each main task with the keyboard alone, as well as running the scans. Scans check what is on the page; they can't tell whether a task can be finished.

### Pipeline unit testing is not as sophisticated as code unit testing

**Expected:** the pipeline's shell scripts could be unit tested like the app's code, with ready-made ways to load a function, mock a tool and keep each test apart.

**Happened:** shell has none of that built in, and three gaps showed up. A script ran its steps as soon as it was loaded, so a test couldn't load its functions without starting a real run. The pipeline passed its own settings on to the tests, such as the paths of the real tools, so a test inside a real run could reach the real cluster. And a mock `kubectl` printed its list without the final newline, so the script's `while read` loop silently dropped the last item.

**Learned:** build by hand what code test tools give for free. Add a run guard, so `main` is called only when the file is run directly and tests can load the functions on their own. Put mock tools first on the test's own `PATH`, so only that test sees them, and clear every setting the caller could pass in. Make each mock end its output exactly the way the real tool does.

### Gherkin pays off only when non-developers read the tests

**Expected:** writing the end-to-end tests as Gherkin scenarios would make them easier to read.

**Happened:** Gherkin added a second layer to keep in step with the code, and only developers read the scenarios. The trial was dropped.

**Learned:** GIVEN/WHEN/THEN test names inside the spec give the same readable story in one file. Gherkin earns its keep when people who don't code read or write the scenarios.

## Performance

### Measure before you optimize

**Expected:** server-side rendering would be needed to speed up the first load.

**Happened:** a baseline showed the real cost was a missing compression setting in nginx. One line cut the first load from 345 KiB to 126 KiB and both load times by about a second. Server-side rendering would have added a server and still waited for the same script.

**Learned:** measure first. Text files such as scripts shrink to about a third when sent compressed, so compression is usually the first fix for a slow first load.

### Measure a budget where the file is really served

**Expected:** a size or load-time budget could be checked against a copy of the server's settings, or against numbers taken elsewhere.

**Happened:** a gzip level kept in two places drifted apart unnoticed. A load-time check on the test stack drew the page in 810 ms against 1.5 s measured in desktop Chrome, so even a "lowered" 1.0 s limit still passed.

**Learned:** measure the bytes the server actually sends, and set a budget's test example from the number measured where the check runs.

### Reading is cheap, replacing everything is not

**Expected:** reading every stored event on each view would be the slow part as data grew.

**Happened:** at 5,000 events, reading cost little. Replacing them all during an import took 919 ms, against 143 ms for a whole first load.

**Learned:** time writes separately from reads, and measure before changing the data layer.

## Security

### One `add_header` can silently drop all the others in nginx

**Expected:** security headers set for the whole server would apply to every response.

**Happened:** in nginx, a section with its own `add_header` drops every header set above it, so the security headers vanished from exactly the files that set cache headers.

**Learned:** `add_header_inherit merge` (nginx 1.29.3 and later) fixes it in one line, and a test that checks a cached file's headers proves it.

### A public tool image can be the weakest part of a pipeline

**Expected:** the public Lighthouse CI image would be a safe drop-in for the load-time check.

**Happened:** it brought 177 high findings from an old base and from tools the check never uses. A slim build of the same tool passed the scan.

**Learned:** when a public CI tool image is stale, build a lean one, and keep it apart from app versions.

### The same scanner can disagree with itself

**Expected:** Trivy Operator in the cluster would report the same findings as the `trivy` command in the pipeline, since both run the same Trivy version.

**Happened:** the cluster first reported 0 high findings for images where the pipeline found several, because its `filesystem` scan mode doesn't look inside compiled programs. After switching to `rootfs` mode, the findings matched, but the cluster still rated most of them UNKNOWN instead of HIGH. Running the same image through standalone Trivy and through the cluster's own Trivy server both gave HIGH, which pointed to the operator: it drops a rating when Trivy falls back to other vendors' ratings with no named source, a known open issue upstream.

**Learned:** check a scanner's mode before trusting a "0 high", and when two scans disagree, run the same image through each part on its own to find which one is wrong. Here, the scan mode was fixed, and the UNKNOWN ratings were accepted and written down until the operator is fixed.

### "Not affected" and "accepted risk" are different lists

**Expected:** every finding that couldn't be fixed yet would go on an allow list with a written reason and an end date, first for `npm audit`, then for the image scans, so the check stays on and each skip is deliberate.

**Happened:** once the cluster's own images were scanned, the image allow list reached 20 findings. Review showed two kinds mixed together: 17 were in code that never runs here, such as `git` shipped inside a scanner image only for repository scans, and 3 were real risks in code that does run. Their end dates would have stopped the pipeline every few weeks over findings that could never matter.

**Learned:** keep the two apart. Findings in code that never runs go in a VEX file (a standard format for stating that a product isn't affected, and why), with no end date, as the reason doesn't expire. Real accepted risks stay on the allow list with an end date, so they come back for review. A VEX statement must be removed when its reason stops being true, such as when a disabled plugin is turned on.

## Releases and GitOps

### Walk through every repo's run before a change that spans repos

**Expected:** a change to several repos that test each other could be committed one repo at a time.

**Happened:** while moving the test stack to https, the web run would have hit the GitOps repo's old port, and the GitOps run would have tested an image that couldn't trust the certificate.

**Learned:** before starting, walk through each commit's pipeline run against the other repos' current `main`. Here, preparing trust in the pipeline runner and mounting it into the test containers broke the loop without changing the test image.

### A port moving between repos needs the commits in order

**Expected:** giving the front door proxy the live app's node port would be a single change.

**Happened:** a node port belongs to one service at a time. The proxy's run could only pass after a promotion made the live web service reachable only inside the cluster.

**Learned:** before a change that moves a port between repos, list which commit frees it and which takes it, and run them in that order, counting a promotion as part of freeing it. Here, the GitOps commit made the web service cluster-only and was promoted, which freed the port, and only then did the platform commit's run give it to the proxy.

### A reused image version runs the old copy

**Expected:** rebuilding an image under the same version would roll out the new build.

**Happened:** Kubernetes saw a version it already had and used its cached copy instead of pulling the changed image.

**Learned:** never reuse a version, or pin each image by its fingerprint (digest), so a changed image always gets a new name.

## Kubernetes and Helm

### A chart can quietly ignore `replicas: 0`

**Expected:** setting every replica count to 0 would stop each part of the observability stack.

**Happened:** the Loki chart always runs one pod when its data is on a plain disk, whatever the setting says.

**Learned:** check each "off" setting with `helm template ... | grep` before a real sync, and count the pods after. A workaround node rule that no node matches stops a pod without removing anything, so it can't cost stored data.

### Never change a Helm-managed setting by hand

**Expected:** a quick `kubectl` fix, or moving charts from Flux to Helm 4, would leave Helm free to manage them as before.

**Happened:** Helm 4 applies changes server-side and stops on any field another tool owns with a different value. Even its automatic rollback failed, leaving a `failed` revision while the old pods kept running, and a dry run didn't catch it.

**Learned:** never change a setting Helm manages by hand. To recover, set the value back to what Helm applies, or run one `--force-conflicts` upgrade so the fields go back to Helm. Wiping the managed fields only moves the problem to the next change.

## Scripting

### git hooks inherit git's own settings

**Expected:** a git command run inside a hook would act on the repo it names.

**Happened:** a nested `git worktree add` failed with `index file open failed: Not a directory`. git passes its own `GIT_*` settings to hooks, such as `GIT_INDEX_FILE`, and the nested command used them.

**Learned:** clear the `GIT_*` variables at the start of each hook before running other git commands. `git help githooks` lists what git passes in.

### A terminal variable beats the repo's git config

**Expected:** a setting in the repo's git config would decide which tool the pipeline used.

**Happened:** a leftover `KUBECTL` variable in the terminal, pointing at a missing kubectl, won over the correct git config setting and failed the run.

**Learned:** when a script reads both, the environment wins, so check for leftover variables first. A failed run on your own test branch can be retried with `git commit --amend --no-edit`, with no file change.
