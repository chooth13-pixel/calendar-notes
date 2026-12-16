# How to work on several changes at once

Use these steps to work on more than one change across the repos without the runs getting in each other's way. Why runs and releases go one at a time is explained in [How the repos fit together: How a change reaches the live app](../explanation/architecture.md#how-a-change-reaches-the-live-app).

1. **Start one web run at a time.** A web run includes the `calendar-notes-gitops` run on its version. A second run started meanwhile fails at its start, together with the web run behind it; start it again once the first one ends.
2. **Keep the `calendar-notes-gitops` folder clean before a web run.** A web run refuses to start while that folder holds uncommitted work, so commit or put away config work there first.
3. **Bring the next branch up to date after each pass.** A run stops at its start when `main` has moved past its branch, because the two changes were never tested together. Update the branch from `main`, then start its run.
4. **Leave a repo's folder alone while its run goes.** The pipeline tests the files on disk, so don't switch branches or edit files in that folder until the run ends.
5. **Other repos can run alongside.** `calendar-notes-infra` and `calendar-notes-platform` have their own pipelines, so their runs don't wait for a web run. An infra apply is different: it can change the cluster the test stack runs in, so apply it only when no `calendar-notes-gitops` run is going.

How each repo starts its run is in its README, under "Starting on a test branch".
