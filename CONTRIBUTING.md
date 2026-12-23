# Contributing to FUTMinna Campus Transit OSS

Thank you for helping build an open-source shuttle tracking API and mobile client for campus. Please read our [Code of Conduct](CODE_OF_CONDUCT.md) before you start.

## Getting started

1. Check the open issues. If yours is not listed, open one using a template.
2. Comment on the issue so others know you are working on it.
3. Fork the repository and create a branch from `main`.

## Branch naming

Use `type/issue-number-short-description`, in lowercase with hyphens.

| Type | Use for | Example |
|---|---|---|
| `feat` | New features | `feat/12-live-shuttle-map` |
| `fix` | Bug fixes | `fix/27-wrong-arrival-time` |
| `docs` | Documentation | `docs/8-api-setup-guide` |
| `refactor` | Code changes with no new behaviour | `refactor/31-route-service` |
| `test` | Tests | `test/19-location-endpoint` |
| `chore` | Tooling and maintenance | `chore/4-update-dependencies` |

## Commit messages

We follow [Conventional Commits](https://www.conventionalcommits.org/):

```
type(scope): short description
```

- Types: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`
- Suggested scopes: `api`, `mobile`, `docs`, `ci`
- Write in the imperative: "add", not "added"
- Mark breaking changes with `!` after the type or scope

Examples:

```
feat(api): add shuttle location endpoint
fix(mobile): correct arrival time display
feat(api)!: rename route ID field
```

## Pull request criteria

A pull request can be merged when:

- It links to an issue (for example, `Closes #12`)
- It addresses one change only
- Its title follows Conventional Commits
- Its description explains what changed and why
- All automated checks pass
- New behaviour has tests
- Documentation is updated where needed
- Screenshots are included for mobile interface changes
- At least one maintainer has approved it
- It contains no passwords, API keys or personal location data