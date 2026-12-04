# Workflows

This repository is used to share GitHub Actions reusable workflows across the organization.

## Calling conventions

Pass each secret a workflow declares, by name. Never use `secrets: inherit`: it hands
every secret of the repository and the organization to the called workflow, which only
needs a few of them.

```yaml
jobs:
  release:
    uses: scality/workflows/.github/workflows/release.yaml@v2
    with:
      version-type: GA
      version-scope: patch
      actions-app-id: ${{ vars.ACTIONS_APP_ID }}
    secrets:
      ACTIONS_APP_PRIVATE_KEY: ${{ secrets.ACTIONS_APP_PRIVATE_KEY }}
```

The `secrets:` block of each workflow lists the secrets it declares. A new required
secret is a breaking change: it comes with a new major version.
