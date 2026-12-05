# Security policy

## Reporting a vulnerability

Email **support@meshtool.ai** with the subject line `SECURITY`. Please do not open a public issue for a vulnerability.

Include what you found, the version of `@meshtool/sdk`, and steps to reproduce. We will acknowledge within 3 business days and keep you updated until it is fixed.

## Supported versions

Only the latest published version of `@meshtool/sdk` receives security fixes.

## How releases are built

Releases are published from this repository by a GitHub Actions workflow using npm trusted publishing (OIDC) with provenance. No long-lived npm token exists.
