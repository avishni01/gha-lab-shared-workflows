# GHA Lab Shared Workflows

This folder represents a future shared workflow repository.

## Contents

- `.github/workflows/reusable-python-ci.yml`
- `.github/workflows/reusable-docker-build.yml`
- `actions/print-build-info/action.yml`

## Consumer Example

After splitting this folder into a repository, consumers can call a reusable workflow like this:

```yaml
jobs:
  python-ci:
    uses: OWNER/gha-lab-shared-workflows/.github/workflows/reusable-python-ci.yml@main
    with:
      python-version: "3.12"
      test-command: pytest
```

Composite action usage:

```yaml
steps:
  - uses: actions/checkout@v4
  - uses: OWNER/gha-lab-shared-workflows/actions/print-build-info@main
```

Do not print secrets in shared workflows. Shared automation should be reusable, predictable, and boring in the best way.

