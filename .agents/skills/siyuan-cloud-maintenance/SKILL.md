---
name: siyuan-cloud-maintenance
description: Diagnose and minimally repair, verify, version, package, commit, and push runtime fixes for the siyuan-cloud-mt SiYuan plugin without creating or updating pull requests. Use for provider failures such as 123Pan HTTP 403 or 50002, PDF/EPUB preview or download failures, suspected post-sync regressions, cloud API compatibility changes, and requests to publish a strictly scoped tested fix only to the user's fork.
---

# SiYuan Cloud Maintenance

Repair plugin defects from evidence, preserve compatibility, and stop the publishing workflow after pushing a branch to the user's fork.

## Enforce the publishing boundary

- Never create, update, mark ready, comment on, close, approve, or merge a pull request as part of this skill.
- Before editing, identify the current branch and query whether it is the head of an open PR. Do not push new commits to a branch that would alter an existing PR.
- When the current branch backs a PR, start a separate `agent/<description>` branch from the intended base after confirming the worktree is clean. Preserve uncommitted user changes and ask before moving them between branches.
- Push only to the user's fork remote, normally `origin`. Do not push to `upstream`.
- If the user later explicitly requests a PR, end this workflow and use the dedicated GitHub publishing workflow separately.

## Establish repository state

1. Work from the repository root and read any applicable `AGENTS.md` files.
2. Run `git status -sb`, `git remote -v`, and `git branch --show-current`.
3. Confirm `origin` is the user's fork and treat `upstream` as read-only.
4. Fetch with pruning. Compare the selected base with both `origin/main` and `upstream/main` before changing history.
5. Synchronize only with fast-forward operations when the worktree is clean. Never reset, discard, or overwrite unrelated changes.
6. Check `gh auth status` before any GitHub read or push workflow.

## Diagnose before modifying

1. Record expected behavior, observed behavior, affected file types, HTTP status, provider error code, and the smallest reliable reproduction.
2. Separate the visible failure from its root cause:
   - Compare ordinary download, preview, share, and range-request paths.
   - Trace `/d`, `/p`, and `/sd` requests through the kernel route and provider driver.
   - Follow redirects to the final CDN response instead of stopping at the first successful API response.
3. Treat a recent SiYuan sync as a correlation until configuration evidence proves causation:
   - Compare relevant plugin configuration before and after sync when snapshots exist.
   - Check whether sync merely reloaded the plugin, expired a cached signed URL, or caused a fresh provider request.
   - Do not edit workspace or provider configuration during diagnosis.
4. Inspect logs, browser network requests, and provider responses. Redact passwords, access tokens, cookies, authorization headers, and signed query values from output and fixtures.
5. When provider behavior may have changed, verify the current official client or documentation using primary sources.

## Bound changes to the proven problem

1. Do not modify code until evidence identifies the root cause and affected execution path.
2. Before editing, state the allowed change set: each intended file, the behavior it controls, and why changing it is necessary.
3. Limit implementation to the smallest complete set of directly related artifacts:
   - the production code that causes the failure;
   - the nearest regression test that proves the failure and intended behavior;
   - version manifests and generated package only when the user explicitly requests a distinguishable build.
4. Do not perform opportunistic refactors, renames, formatting passes, dependency upgrades, documentation rewrites, release-note edits, or cleanup unrelated to the proven failure.
5. Do not fix unrelated defects discovered during investigation. Report them separately and leave them unchanged unless the user explicitly expands the scope.
6. When an unrelated test or lint failure appears, establish whether the scoped change caused it. Do not edit unrelated files merely to make the full suite green.
7. Preserve all pre-existing user changes. If they overlap the required fix, adapt the patch or stop and ask rather than reverting them.
8. If the smallest correct fix requires a broader public API or architectural change, explain the additional scope and obtain user direction before proceeding.
9. Before committing, inspect `git diff --name-only`, `git diff --stat`, and the complete diff. Justify every changed file against the allowed change set and exclude anything else from staging.

## Check 123Pan download failures

For HTTP 403, code `1010`, or `download err: 50002`:

1. Use the same authenticated account and the same remote file for every comparison.
2. Compare the legacy `/b/api/file/download_info` response with the current `/b/api/v2/file/download_info` response.
3. For v2 responses, inspect `data.dispatchList` and `data.downloadPath`. Match the official web client's URL construction rather than inventing a CDN route.
4. Request the final URL with a byte range and verify both status and content signature:
   - PDF: HTTP 206 or valid 200 with `%PDF` content.
   - EPUB: HTTP 206 or valid 200 with ZIP `PK` content.
5. Confirm whether the old endpoint generates a candidate that the final CDN rejects. Do not attribute that failure to traffic limits when the same file remains downloadable through another valid path.
6. Trace the implementation in `src/kernel/internal/driver/123/driver.js` and the route coverage in `scripts/kernel-route-smoke.mjs`.

## Implement the root fix

1. Add or update a regression test that fails against the old behavior.
2. Make the smallest complete driver or route change and keep it inside the declared change set.
3. Prefer the provider's current API path and response contract.
4. Retain the existing legacy endpoint and alternate host as a compatibility fallback when safe.
5. Validate constructed URLs and allow only HTTP or HTTPS protocols.
6. Recognize known provider failure payloads explicitly; do not swallow errors or add blind retries.
7. Keep credentials and real signed download URLs out of source, tests, commits, and PR-independent branch history.
8. Preserve unrelated mounts, preview modules, public routes, and upload behavior.

## Version and verify

Only bump the version when the user requests it or the package must be distinguishable for installation testing.

1. Keep `plugin.json` and `package.json` versions identical. This project does not store its package version in `pnpm-lock.yaml`.
2. Do not add a release-note section unless the user requests a release rather than a test build.
3. Run checks in this order:

   ```powershell
   npm run test:kernel
   npm run test:preview-modules
   npm run build
   git diff --check
   ```

4. Verify the generated `package.zip` directly:
   - Read its `plugin.json` and confirm the requested version.
   - Inspect its `kernel.js` for the repaired route or endpoint markers.
   - Record the SHA256 hash.
5. Treat repository-wide lint output as a useful signal, but distinguish pre-existing style incompatibilities from errors introduced by the changed lines. Never weaken lint rules to make the repair pass.

## Commit and push without a PR

1. Confirm the worktree contains only intended files and stage them by explicit path.
2. Enforce this repository-local identity before committing:

   ```powershell
   git config --local user.name liuyufeng
   git config --local user.email 821271467@qq.com
   ```

3. Verify the staged diff and run `git diff --cached --check`.
4. Commit with a terse description of the full change.
5. Push the dedicated branch with tracking:

   ```powershell
   git push -u origin <branch>
   ```

6. Use `--force-with-lease` only when the user explicitly authorizes rewriting an already-pushed commit.
7. After pushing, verify that local HEAD equals the remote branch and query GitHub to confirm no PR was created or modified.

## Report the result

Include:

- the diagnosed root cause and why the suspected sync or configuration change was or was not causal;
- the files and behavior changed;
- test, build, package-version, and package-hash results;
- branch, commit, and fork remote pushed;
- an explicit statement that no PR was created or updated.
