# poppycock

Shared config other `rn-ax` repos build on instead of repeating themselves.

## Settings app

`settings.yml` (repo root) is the shared base config for the [Settings app](https://github.com/repository-settings/app). Other repos start their own `.github/settings.yml` with `_extends: poppycock:settings.yml` to inherit common repository defaults, including `private: true`, so every repo is private unless its own file says `private: false`. `.github/settings.yml` here configures only the poppycock repo itself (it sets `private: false` because poppycock is public). The short form `_extends: poppycock` resolves to that file, so it is never used in other repos.

## EditorConfig

`.editorconfig` is a plain reference copy, not something other repos can remotely extend -- [EditorConfig](https://editorconfig.org/) has no include/inherit mechanism, so a new repo copies this file directly rather than pointing at it. Every `rn-ax` repo has one.

## Renovate preset

`default.json` is the shared [Renovate](https://docs.renovatebot.com/) config. Other repos point at it with:

```json
{
  "extends": ["github>rn-ax/poppycock"]
}
```

It groups GitHub Actions and `mise` tool-version updates into weekly PRs and keeps third-party action refs pinned to a commit SHA with a version comment (the `@<sha> # v4` convention used across this org).

## HA integration CI

`.github/workflows/ha-integration-ci.yml` is a reusable (`workflow_call`) workflow for Home Assistant custom-integration repos (`ha-inteno-router`, `ha-gym-tracker`, ...). It runs hassfest and HACS validation, then, on push to `main` once both pass, tells the user's Home Assistant to install that repo's latest commit through the websocket API of its built-in Marketplace, where the repo has to be added as a custom repository once. Callers use it with a thin `ci.yml`:

```yaml
name: CI

on: push

jobs:
  ci:
    permissions:
      contents: read
      pull-requests: write
    uses: rn-ax/poppycock/.github/workflows/ha-integration-ci.yml@main
    secrets: inherit
```

`secrets: inherit` passes through `HOME_ASSISTANT_URL` / `HOME_ASSISTANT_TOKEN` automatically -- these live as org-level secrets on `rn-ax` (scoped to the repos that need them via `--repos`), not duplicated per repo. The calling job's `permissions` block is required too -- GitHub intersects it with what the reusable workflow declares per-job, and without `pull-requests: write` here HACS's PR comment won't actually get posted. Pass `hacs_category: plugin` (or similar) as an `inputs:` override for a repo whose HACS category isn't `integration`.

## CalVer action

`.github/actions/calver/action.yml` is a composite action that computes the org's release version, `YYYY.MM.DD.<run number>`, from the current UTC date and the workflow run number. Callers use it as a step and read its `version` output:

```yaml
- id: version
  uses: rn-ax/poppycock/.github/actions/calver@main

- run: echo "building ${{ steps.version.outputs.version }}"
```

## Release action

`.github/actions/release` creates a GitHub release of the commit being built, with generated notes, and sends its body and address to a phone through [Pushover](https://pushover.net/), titled with the repo's name and the version, such as `my-app 1.2.3`. The calling job needs the `contents` write permission. The body is cut at Pushover's limit of 1024 characters. A notification that fails, or whose secrets are missing, leaves a warning on the run and the job continues.

```yaml
- uses: rn-ax/poppycock/.github/actions/release@main
  with:
    version: ${{ steps.version.outputs.version }}
    pushover-token: ${{ secrets.PUSHOVER_TOKEN }}
    pushover-user: ${{ secrets.PUSHOVER_USER }}
```

Pushover shows the application's name and icon on each notification, so each repo has a Pushover application of its own, whose token is its `PUSHOVER_TOKEN` secret.

## Delivery actions

`.github/actions/merge-pr` squash-merges the open pull request of the branch a workflow is running on, closes the issues the pull request names, and starts the workflow on the default branch. A merge made with `GITHUB_TOKEN` starts no workflows except `workflow_dispatch`, so the follow-up run is started explicitly. In a stack, the bottom pull request is the one that merges, since it is the one based on the default branch. The calling job needs `contents`, `pull-requests`, `issues` and `actions` write permissions, and `checks` and `statuses` read permissions.

Every condition for a merge is a status check. The last thing `merge-pr` does before merging is to look at all checks of the commit, also those of other workflows and apps, and it merges only when all are green. Otherwise it leaves the merge to whichever workflow finishes last, so every workflow that runs on a pull request ends with a job called `merge` that uses it. A check from elsewhere that turns green after all of them have finished starts no merge, and then the job is run again.

`.github/actions/preconditions` is such a check. It fails while a checkbox under the heading `Preconditions` in the pull request's description is not checked, which is where what has to be done before the merge is listed. Checking the last box starts its workflow again, which then merges:

```yaml
# .github/workflows/pull-request.yml
on:
  pull_request:
    types: [opened, edited, synchronize, reopened, ready_for_review]

jobs:
  preconditions:
    permissions: { pull-requests: read }
    steps:
      - uses: rn-ax/poppycock/.github/actions/preconditions@main

  merge:
    needs: preconditions
    permissions: { contents: write, pull-requests: write, issues: write, actions: write, checks: read, statuses: read }
    steps:
      - uses: rn-ax/poppycock/.github/actions/merge-pr@main
```

`.github/actions/is-latest-main` outputs `current`, whether the commit being built is still the head of the default branch. A deploy step runs only when it is, because runs on the default branch do not wait for each other and an older commit's run could otherwise deploy over a newer one.

```yaml
merge:
  needs: build
  if: github.ref != 'refs/heads/main'
  permissions: { contents: write, pull-requests: write, issues: write, actions: write, checks: read, statuses: read }
  steps:
    - uses: rn-ax/poppycock/.github/actions/merge-pr@main

deploy:
  needs: build
  if: github.ref == 'refs/heads/main'
  steps:
    - uses: actions/checkout@<sha> # <tag>
    - id: latest
      uses: rn-ax/poppycock/.github/actions/is-latest-main@main
    - if: steps.latest.outputs.current == 'true'
      run: ./deploy
```
