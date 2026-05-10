# Contributing

Thanks for your interest in contributing to InfraForge repositories.

Most InfraForge repositories are client, internal, or agency-owned workspaces. Public contribution rules may vary per repository.

## General guidelines

- Keep changes focused and easy to review
- Avoid committing secrets or environment-specific values
- Include documentation when behavior changes
- Prefer clear, boring, production-safe solutions
- Validate infrastructure changes before opening a PR

## Pull requests

Before opening a pull request:

- Confirm the repository-specific README has been followed
- Run local validation where possible
- Include testing or verification notes
- Explain operational impact clearly

## Infrastructure changes

For Terraform, Kubernetes, CI/CD, or cloud changes, include:

- What changes
- Why it changes
- Expected impact
- Rollback path
- Validation steps

Production infrastructure is not a playground. Treat every change like future-you will be paged at 3 AM.
