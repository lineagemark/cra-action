# LineageMark CRA Scan Action

Official GitHub Action for [LineageMark](https://www.lineagemark.eu) — generate CycloneDX 1.6 SBOMs with Anchore Syft, scan dependencies with Google OSV-Scanner, and enforce EU Cyber Resilience Act (CRA) release gates without source code leaving your CI runner.

## Quick Start

Add `.github/workflows/cra-gate.yml` to your repository:

```yaml
name: EU CRA Compliance Gate

on:
  push:
    tags:
      - "v*"
  pull_request:

jobs:
  cra-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Run LineageMark CRA Scan
        uses: lineagemark/cra-action@v1
        with:
          api-url: https://api.lineagemark.eu
          api-key: ${{ secrets.LINEAGEMARK_API_KEY }}
          organization-id: ${{ vars.LINEAGEMARK_ORG_ID }}
          product-id: ${{ vars.LINEAGEMARK_PRODUCT_ID }}
          event-type: ${{ startsWith(github.ref, 'refs/tags/') && 'release' || 'pull_request' }}
          fail-on-gate: "true"
```

## Setup

1. Create an API key in your LineageMark portal under **API Keys** and add it as a GitHub repository secret (`LINEAGEMARK_API_KEY`).
2. Copy your **Organization ID** and **Product ID** from your product's **CI/CD Setup** modal and add them as GitHub repository variables (`LINEAGEMARK_ORG_ID`, `LINEAGEMARK_PRODUCT_ID`).

## Inputs

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `api-url` | Yes | — | Base URL of the LineageMark API (`https://api.lineagemark.eu`) |
| `api-key` | Yes | — | Organization CI/CD API key (`cra_live_...`) |
| `organization-id` | Yes | — | Organization UUID |
| `product-id` | Yes | — | Target Product UUID |
| `scan-target` | No | `.` | Directory or artifact to scan |
| `event-type` | No | `pull_request` | `pull_request` (ephemeral check) or `release` (10-year immutable S3 archive) |
| `syft-version` | No | `v1.57.2` | Pinned Anchore Syft release tag |
| `osv-scanner-version` | No | `v2.7.1` | Pinned Google OSV-Scanner release tag |
| `fail-on-gate` | No | `false` | Fail the CI job when `gateStatus` is `failed` (`true`/`false`) |

## How It Works

1. **SBOM Generation:** Runs Anchore Syft inside your GitHub runner to produce a CycloneDX 1.6 JSON manifest.
2. **Vulnerability Scan:** Runs Google OSV-Scanner against the generated SBOM and normalizes findings.
3. **Dev-Dependency Scope Tagging:** Inspects `package-lock.json`, `pnpm-lock.yaml`, and `composer.lock` to mark dev-only packages as `excluded` so test tooling does not block production releases.
4. **Release Gate:** Submits only the SBOM manifest and normalized findings to `POST /scans` and enforces the CRA compliance gate.

## Links

- **Platform:** [www.lineagemark.eu](https://www.lineagemark.eu)
- **Documentation:** [www.lineagemark.eu/docs](https://www.lineagemark.eu/docs)
- **Free CRA Diagnostic Tools:** [www.lineagemark.eu/tools](https://www.lineagemark.eu/tools)
- **Contact & Disclosures:** [www.lineagemark.eu/contact](https://www.lineagemark.eu/contact)
