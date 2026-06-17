# AGENTS.md

Guidance for AI agents and humans working in this repo. See [agents.md](https://agents.md) for the standard.

## What this repo is

`infraforge-agency/.github` is the public GitHub organization defaults repo. It holds community-health files, org profile content, and shared issue/PR templates that GitHub auto-applies to every public repo in the org that does not define its own.

It contains no application code, no build, and no tests.

## What it controls

- `profile/README.md` - the org profile page shown at github.com/infraforge-agency
- `README.md` - description of this repo itself
- `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `SECURITY.md` - org-wide community-health defaults
- `PULL_REQUEST_TEMPLATE.md` - default PR template
- `ISSUE_TEMPLATE/` - default issue forms (`bug_report.yml`, `feature_request.yml`) and the chooser `config.yml`

## How to work here

- There is nothing to build or run. Validate by checking the files render on GitHub after merge (profile page, new-issue chooser, new-PR template).
- `ISSUE_TEMPLATE/*.yml` use GitHub issue-form schema - keep them schema-valid (matching `type`/`id`/`attributes` keys) or the forms silently fail to load.
- Markdown only. Plain ASCII, no em-dashes, straight quotes.
- A file here is a fallback: it only applies to org repos that do not ship their own copy. Editing a file here changes the default for every such repo.

## What NOT to do

- Do not add application code, workflows, or dependencies. This is a defaults-only repo.
- Do not move or rename `profile/README.md`, `ISSUE_TEMPLATE/`, or the root community-health files - GitHub resolves them by exact path/name.
- Do not duplicate org-wide private ops standards here; those live in the separate `.github-private` repo.

## Cross-repo context

This repo is one sibling under the InfraForge workspace. The workspace meta-repo (`infraforge-workspace`, two levels up at the repo root's grandparent) owns cross-repo orchestration, handoff, and the active spec. Start there for anything spanning multiple repos.
