# QuarantineAl/.github

Org-wide files for [QuarantineAl](https://github.com/QuarantineAl):

- `profile/` holds the org profile page people see on github.com/QuarantineAl.
- `CONTRIBUTING.md` is the default contributing guide for every repo that doesn't have its own.
- `.github/workflows/` holds the reusable workflows that app repos call to deploy onto the [platform](https://github.com/QuarantineAl/platform).

## Reusable workflows

Each of the three is a thin wrapper. It calls the workflow of the same name in [QuarantineAl/platform](https://github.com/QuarantineAl/platform/tree/main/.github/workflows), at the platform release the servers run, and passes every input through. App repos keep calling the files here, so they never need to change.

The platform's workflows run on the org's self-hosted runners. Each environment has its own pool: `[self-hosted, quarantine-dev]` and `[self-hosted, quarantine-prod]`. On the server they run the `quarantine` command of the release in `/opt/quarantine/core/current` (`quarantine app deploy`, `quarantine sandbox up` and `down`). That command reads the org's files in `/opt/quarantine/org`, so the app must already be in the catalog (`catalog.org.yaml` for the org's own apps). Never call them for untrusted or fork-PR code.

A deploy edits `/opt/quarantine/org/environments/<env>/manifest.yaml` only when the app is not yet listed there with `version: <env>`. If it does, the job prints a warning: commit that change to platform-quarantine through a pull request before the next platform deploy, which refuses to run with uncommitted changes there.

| Workflow | When to call it | What it does |
|---|---|---|
| [`deploy-app.yml`](.github/workflows/deploy-app.yml) | After a merge to a deploy branch | Builds the app's images, pushes them to GHCR tagged with the environment and the commit SHA, and brings the app up pinned to that SHA. Optionally rolls per-tenant instances (`upgrade_tenants`) and publishes a CalVer release on the calling repo (`create_release`). |
| [`pr-sandbox-up.yml`](.github/workflows/pr-sandbox-up.yml) | On PR opened, synchronize or reopened | Builds images tagged `pr-<n>` and the commit SHA, starts an isolated sandbox at `pr-<n>-<app>` from the SHA image, and comments its link on the PR. For OIDC apps it also starts that sandbox's oauth2-proxy and registers its redirect URI in Zitadel. |
| [`pr-sandbox-down.yml`](.github/workflows/pr-sandbox-down.yml) | On PR closed | Removes the sandbox and its volumes, then deregisters its redirect URI. |

The caller decides the environment. A typical setup sends PRs against `develop` to dev and PRs against `main` to prod:

```yaml
jobs:
  sandbox:
    uses: QuarantineAl/.github/.github/workflows/pr-sandbox-up.yml@main
    with:
      app: lazzaretto
      environment: ${{ github.event.pull_request.base.ref == 'develop' && 'dev' || 'prod' }}
      pr_number: ${{ github.event.pull_request.number }}
      ref: ${{ github.event.pull_request.head.sha }}
    secrets: inherit
```

By default `deploy-app.yml` and `pr-sandbox-up.yml` build two images, `backend` and `frontend` (the shape of lazzaretto and wishora). An app with another shape passes `images`, for example `'[{"name": ""}]'` for one image built from the repo root.

See platform's [`docs/runners-and-sandboxing.md`](https://github.com/QuarantineAl/platform/blob/main/docs/runners-and-sandboxing.md) for the full runner and sandbox model.

## Deploy gate

[`actions/deploy-gate`](.github/actions/deploy-gate/action.yml) is the first job of an app's deploy workflow. It finds the pull request the pushed commit was merged from and returns `ci-needed`. That is `false` only when the merged code is byte-for-byte the PR's head commit (same git tree) and a run of the app's CI on that commit passed with every job green. The deploy then goes straight to `deploy-app.yml` instead of running the same CI a second time. In every other case (the PR was behind the branch, CI was skipped with `[skip ci]`, the run was red or cancelled) CI runs as before.

With `require-merged-pr: "true"` it also refuses to deploy a commit pushed straight to the branch, which GitHub's free plan can't block on private repos. The usage is in the comment at the top of `action.yml`.

## Changing a workflow

Callers pin `@main`, so a merge here takes effect on every caller's next run. Test a change by pointing one caller at your branch (`@your-branch`) first.

What the workflows do lives in the platform, not here. To change it, change the platform and take its next release. Each `uses: QuarantineAl/platform/...@<commit> # v<version>` line pins the platform by commit, with the version in a comment. Both must match `core.commit` and `core.version` in QuarantineAl/platform-quarantine's `quarantine.yaml`. When the servers move to a new release, change the commit and the comment together in all three files.
