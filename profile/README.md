# Kiuwan DevOps SDK

This GitHub organization brings together reusable integration layers, CI/CD
assets, and reference projects that help teams adopt Kiuwan across developer
workflows and delivery pipelines.

## What you will find here

- GitHub Actions and reusable workflows for Kiuwan-based analysis flows
- Azure DevOps templates and helper scripts for YAML pipelines
- Jenkins shared-library assets and supporting runtime components
- Opinionated wrappers around the Kiuwan CLI and Kiuwan platform APIs
- Configuration-as-Code patterns, examples, and test projects
- Developer-facing experiments for local workflows, IDE integration, and
  assisted remediation

## How to think about these repositories

The repositories in this organization focus on orchestration, integration,
developer experience, and reference implementation patterns.

They are not the analysis engine itself. Actual analysis execution and licensed
platform capabilities remain in the Kiuwan CLI and Kiuwan platform services.

## Featured repositories

| Repository | Purpose |
| --- | --- |
| [`sdk-devsecops-kiuwan`](https://github.com/Kiuwan-DevOps-SDK/sdk-devsecops-kiuwan) | Opinionated Python wrapper for running Kiuwan flows in CI. |
| [`sdk-devsecops-kiuwan-gh-action`](https://github.com/Kiuwan-DevOps-SDK/sdk-devsecops-kiuwan-gh-action) | GitHub Actions integration layer and reusable workflows. |
| [`sdk-devsecops-kiuwan-ado`](https://github.com/Kiuwan-DevOps-SDK/sdk-devsecops-kiuwan-ado) | Azure DevOps templates and scripts for Kiuwan adoption. |
| [`sdk-devsecops-kiuwan-config`](https://github.com/Kiuwan-DevOps-SDK/sdk-devsecops-kiuwan-config) | Configuration-as-Code structure shared across CI platforms. |
| [`jenkins-kdso-shared-library`](https://github.com/Kiuwan-DevOps-SDK/jenkins-kdso-shared-library) | Jenkins shared library for Kiuwan pipeline flows. |
| [`sdk-devsecops-kiuwan-baseimage`](https://github.com/Kiuwan-DevOps-SDK/sdk-devsecops-kiuwan-baseimage) | Base runtime image and related CI packaging assets. |
| [`test-vulnerable-app`](https://github.com/Kiuwan-DevOps-SDK/test-vulnerable-app) | Controlled vulnerable sample project for demos and validation. |

## Typical adoption paths

- **GitHub**: consume the reusable workflows or actions, keep secrets in your
  own repository or organization, and connect them to your Kiuwan tenant.
- **Azure DevOps**: consume shared templates from GitHub and bind them to your
  own variable groups, service connections, and pipeline permissions.
- **Jenkins**: consume the shared library and supporting runtime assets from
  your Jenkins environment.

## Working model

- Start with the repository that matches your CI platform.
- Keep tenant-specific credentials, secrets, and environment settings in your
  own delivery environment.
- Prefer tagged versions or releases when consuming shared integrations.
- Use the configuration repository pattern when you want policy and defaults to
  evolve separately from pipeline code.

## Access and contribution

The repositories in this organization are intended to make Kiuwan adoption more
practical, composable, and easier to operationalize.

If you want to contribute, start with the repository closest to your platform
or integration scenario and follow that repository's contribution and release
guidance.
