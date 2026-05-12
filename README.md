# Tailsec Reusable GitHub Actions

This repository contains reusable workflows for the Tailsec security scanning suite.

## Usage

In your `.github/workflows/ci.yml`:

```yaml
jobs:
  test:
    uses: tailsec-com/.github/.github/workflows/reusable-ci.yml@main
    with:
      package_manager: npm
      node_version: "20"
```

In your `.github/workflows/security.yml`:

```yaml
jobs:
  scan:
    uses: tailsec-com/.github/.github/workflows/reusable-scan.yml@main
    with:
      scanner: k8s
      path: ./manifests
      fail_on_severity: critical
```