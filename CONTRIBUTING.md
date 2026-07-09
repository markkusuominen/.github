# Contributing

Thank you for contributing.

## Start with repository-specific guidance

Before making changes, read the target repository's README, `AGENTS.md`, and any
repository-specific contribution or development documentation. Those instructions
override this default guidance.

## Before opening a pull request

- Keep the change focused and avoid unrelated cleanup.
- Explain the problem, the chosen solution, and any important tradeoffs.
- Add or update tests when behavior changes.
- Run the repository's relevant validation commands.
- Update user-facing or operator documentation when needed.
- Review the final diff for generated files and accidental local changes.

## Safety and privacy

Never commit credentials, tokens, private keys, environment files, personal
data, customer data, internal-only URLs, local machine paths, or production
exports. Report security issues privately according to `SECURITY.md`.

Do not trigger production deployments, destructive migrations, external
messages, or other irreversible actions unless the repository's documented
workflow explicitly calls for them and the required approval has been given.

## Pull requests

Use a clear title and complete the pull request template. Keep commits and the
final description understandable to someone who did not participate in the
implementation.
