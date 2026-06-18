# ci

Continuous-integration and repository automation for the Online Boutique,
extracted from the original monorepo. Contains:

- `.github/` — GitHub Actions workflows, issue/PR templates, CODEOWNERS,
  Renovate config, release-cluster manifests, and CI terraform.
- `cloudbuild.yaml` — Google Cloud Build config.

Note: workflow/build paths reference service source and deployment files that now
live in separate repositories.
