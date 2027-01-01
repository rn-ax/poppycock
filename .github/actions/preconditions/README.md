# preconditions

A status check that is red while something has to be done before the pull request can merge. Those steps are checkboxes under the heading `Preconditions` in its description:

```markdown
## Preconditions
- [ ] Set `EXAMPLE_URL` in production. The application does not start without it.
```

Checking a box edits the description, which starts the workflow again. With [merge-pr](../merge-pr) after it, checking the last box merges the pull request if everything else is green:

```yaml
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
