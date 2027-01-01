# calver

Gives the version of a release, `YYYY.MM.DD.<run number>`:

```yaml
- id: version
  uses: rn-ax/poppycock/.github/actions/calver@main

- run: echo "building ${{ steps.version.outputs.version }}"
```
