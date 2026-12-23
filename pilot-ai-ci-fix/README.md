# CI fix for SoufianeAmm/pilot-ai PR #29 (Backend + Docker checks failing)

This branch contains the fix commit that makes PR #29 compile again.
It fixes two things:

1. `TaskQueries.java` / `TaskQueriesService.java` - the notifications PR dropped the AI analyst
   query surface (`findOverdue`, `findBlocked`, `milestoneStatus`, `workload`, the 4 records and
   `MAX_ROWS`) that `ProjectAnalystTools` (merged on main via PR #28) still references. That broke
   the compile, which is why BOTH the Backend and the Docker CI jobs fail.
2. `NotificationsIT.java` - 12 compile errors (port injection, HttpResponse handling, UUID param).

Unit tests: 121/121 green with this patch applied.

---

## How to apply (recommended: git am)

On your machine:

```bash
# 1. get the repo (skip if you already have it) and switch to the PR branch
git clone https://github.com/SoufianeAmm/pilot-ai.git
cd pilot-ai
git checkout feat/notifications
git pull origin feat/notifications

# 2. download the patch file from this branch
#    (github.com/ADAM-AMAZIANE/TP4-react, branch pilot-ai-ci-fix, folder pilot-ai-ci-fix)
#    open the .patch file -> click "Raw" -> save it as ci-fix.patch next to your clone

# 3. apply it (keeps the commit message and author)
git am ci-fix.patch

# 4. push -> CI on PR #29 re-runs automatically
git push origin feat/notifications
```

If `git am` complains (e.g. line endings), use the fallback:

```bash
git apply --3way ci-fix.patch
git add -A
git commit -m "fix(ci): restore AI analyst queries in TaskQueries and compile-fix NotificationsIT"
git push origin feat/notifications
```

## Alternative: manual copy

The three fixed files are also stored here at their exact repo paths. If you prefer, open each
one, click Raw, select all, and paste over the matching file in your local clone:

- `backend/src/main/java/com/flowpilot/tasks/TaskQueries.java`
- `backend/src/main/java/com/flowpilot/tasks/internal/application/TaskQueriesService.java`
- `backend/src/test/java/com/flowpilot/notifications/NotificationsIT.java`

Then commit and push to `feat/notifications`.

## After pushing

- The Backend and Docker checks on PR #29 will re-run and should go green.
- The integration tests (`NotificationsIT`) run against a real Postgres in CI (Testcontainers) -
  they could not be executed in this sandbox (no Docker), but the code was cross-checked against
  the existing IT conventions and compiles.
- To let this assistant push directly next time, install the GitHub App on the
  `SoufianeAmm/pilot-ai` repository (GitHub Settings -> Applications).
