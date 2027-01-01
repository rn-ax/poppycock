# release

Creates a GitHub release of the commit being built and announces it on a phone through [Pushover](https://pushover.net/):

```yaml
permissions: { contents: write }
steps:
  - uses: rn-ax/poppycock/.github/actions/release@main
    with:
      version: ${{ steps.version.outputs.version }}
      pushover-token: ${{ secrets.PUSHOVER_TOKEN }}
      pushover-user: ${{ secrets.PUSHOVER_USER }}
```

Each repo has a Pushover application of its own, because a notification shows the application's name and icon.

A notification that fails, or whose secrets are missing, leaves a warning on the run and the job continues.
