# Shared GitHub defaults

This public repository contains generic community-health defaults for
repositories owned by `markkusuominen`.

GitHub uses these files only when a repository does not provide its own version.
A repository-specific file always takes precedence.

## Included defaults

- `SECURITY.md` — private vulnerability-reporting guidance
- `CONTRIBUTING.md` — baseline contribution expectations
- `.github/pull_request_template.md` — pull request checklist
- `.github/ISSUE_TEMPLATE/` — generic bug and feature templates

## Boundaries

These defaults do not expose or copy content from private repositories. This
repository must contain no project names, customer information, credentials,
internal URLs, environment details, or private operating instructions.

The defaults do not configure CI, Dependabot, branch protection, repository
permissions, secrets, deployments, or licenses. Those remain repository-specific.

See GitHub's documentation on
[default community health files](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file).
