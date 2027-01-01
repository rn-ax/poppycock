# is-latest-main

Says whether the commit being built is still the newest on the default branch, so that an older one is not deployed over it:

```yaml
deploy:
  needs: test
  if: github.ref == 'refs/heads/main'
  steps:
    - uses: actions/checkout@v7
    - id: latest
      uses: rn-ax/poppycock/.github/actions/is-latest-main@main
    - if: steps.latest.outputs.current == 'true'
      run: ./deploy
```
