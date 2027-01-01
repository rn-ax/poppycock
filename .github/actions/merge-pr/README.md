# merge-pr

Merges the pull request of the branch a workflow is running on, once every status check is green.

Every condition for a merge is a status check. The checks of the newest commit all count, also those of other workflows and apps.

Every workflow that runs on a pull request ends with a job called `merge` that uses this action, so whichever finishes last merges:

```yaml
merge:
  needs: test
  if: github.ref != 'refs/heads/main'
  permissions: { contents: write, pull-requests: write, issues: write, actions: write, checks: read, statuses: read }
  steps:
    - uses: rn-ax/poppycock/.github/actions/merge-pr@main
```

The job has the same name everywhere, because the action leaves out checks with the name of its own job. Otherwise two of them would wait for each other.

A check from elsewhere that turns green after all workflows have finished starts no merge. Run the job again then.

In a stack, the bottom pull request is the one that merges, since it is the one based on the default branch.
