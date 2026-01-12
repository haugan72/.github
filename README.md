# Organization Defaults (.github)

Central repository for GitHub-wide defaults and reusable workflows.

## What this repo does
- Issue/PR templates: Applied automatically to repositories in the `haugan72` account.
- Reusable workflows: Define CI building blocks that individual repos can call.

## Contents
- Issue templates: `.github/ISSUE_TEMPLATE/*`
- PR template: `.github/PULL_REQUEST_TEMPLATE.md`
- Reusable CI: `.github/workflows/reusable-node-ci.yml`

## Use the reusable CI in a project
Create `.github/workflows/ci.yml` in your project and reference the workflow:
```yaml
name: CI
on:
  push:
    branches: [ main ]
  pull_request:
jobs:
  call-reusable:
    uses: haugan72/.github/.github/workflows/reusable-node-ci.yml@main
    with:
      node-version: '20'
      install-command: 'npm ci'
      test-command: 'npm test --if-present'
```

## Notes
- Community health files (issue/PR templates) are automatically picked up by GitHub.
- Keep this repo focused on GitHub metadata and reusable workflows; application-specific files belong in their respective repos.
- Secrets should never be stored here; use GitHub Actions Secrets.
