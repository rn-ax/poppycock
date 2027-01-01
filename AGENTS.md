# poppycock

Shared config other `rn-ax` repos build on instead of repeating themselves.

Each part is documented where it lives: an action in the README beside it, and a workflow or a config file at its top. The root README stays a pointer to that.

## This repo is public

Nothing here should ever reveal a secret, a private hostname/IP, or anything identifying beyond the `rn-ax` org itself. Concretely, before committing or opening a PR:

- No API keys, tokens, or credentials of any kind — the `deploy` job in `ha-integration-ci.yml` reaches a real Home Assistant instance via secrets that stay in each *calling* repo (`HOME_ASSISTANT_URL`/`HOME_ASSISTANT_TOKEN`, passed through with `secrets: inherit`), never hardcoded or logged here.
- No real private-network hostnames or IPs (e.g. a `.lan` address, a home router's admin IP) in code, comments, or workflow logs.
- No personal GitHub handles where the org handle (`@rn-ax`) already satisfies whatever needs a `codeowners`-style field.
- Commit history counts too, not just current file content — something committed and later removed is still public once pushed. If anything sensitive ever lands here, it needs history rewritten (`git filter-repo` + force-push) and coordinating with whoever owns this repo, not just a follow-up commit that deletes it.

## Pinning GitHub Actions

How a workflow in any `rn-ax` repo refers to an action depends on who owns it:

- **Ours** (`rn-ax/*`): from `main`, as in `rn-ax/poppycock/.github/actions/merge-pr@main`, so a change applies everywhere at once.
- **GitHub's own** (`actions/*`): by major version, as in `actions/checkout@v7`.
- **Anyone else's**: by full commit SHA with a trailing `# <tag-or-branch>` comment, as in `jdx/mise-action@a5ec3d509d64a7ab52a24d42140b1d69468bb72d # v5.7.1`, since a tag or branch can be moved to code nobody here has seen.

Renovate's `helpers:pinGitHubActionDigests` preset (in `default.json`) keeps the third-party pins current, and `default.json` leaves the other two kinds alone. It only *updates* an existing pin — it doesn't retroactively pin a reference that's still on a mutable ref. When adding a third-party `uses:` line to a workflow, resolve and pin its SHA by hand at that point rather than leaving it unpinned for Renovate to "fix later": `gh api repos/<owner>/<repo>/commits/<tag-or-branch> --jq .sha`.

For an action with a real tagged release (most of them), the comment names that tag: `# v4`, `# 22.5.0` — whatever the tag is actually called, not a normalized `v`-prefixed guess. For a third-party action that's only ever used at a branch HEAD because it doesn't tag releases (e.g. `home-assistant/actions`, which HA's own docs say to use at `@master`), it still gets pinned to a SHA — the comment just names that branch instead of a tag: `# master`. Either way, the comment should let someone cross-reference it back to a real tag or branch on the upstream repo, not just be a version-shaped label.

## scripts/hacs_deploy.py vs. the inline copy in ha-integration-ci.yml

`ha-integration-ci.yml`'s `deploy` job embeds its own copy of this script's logic as an inline `shell: python3 {0}` block rather than checking out and running `scripts/hacs_deploy.py` directly. This isn't a style choice: that job runs in the *calling* repo's context (e.g. `ha-gym-tracker`), and poppycock is private, so a real `actions/checkout` of poppycock from a different repo's workflow run has no read access to it — the calling repo's own `GITHUB_TOKEN` doesn't span other repos in the org. Inlining sidesteps needing that checkout at all, since GitHub resolves a reusable workflow's own YAML content without requiring the job's token to read the repo it lives in.

`scripts/hacs_deploy.py` still exists as a real, lintable, locally-runnable file for development and manual testing (`mise.toml` pins the Python version for it) — it's just not what CI actually executes. Keep the two copies in sync by hand whenever either one changes.
