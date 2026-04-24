# Contributing

Thanks for contributing. Please read this before opening a PR.

## Branches

- `main` (or `master`) — protected. Direct pushes blocked; changes land via PR.
- Feature branches: `feature/<short-description>`
- Fix branches: `fix/<short-description>`
- Hotfix branches: `hotfix/<short-description>`

## PR Checklist

- [ ] Code compiles / typechecks
- [ ] Lint passes locally (`pnpm lint` / `ruff check` / etc.)
- [ ] Tests added or updated
- [ ] `main` CI is green on your branch (or skip with a note)
- [ ] No secrets in code, config, or commit history
- [ ] CHANGELOG.md updated if applicable
- [ ] Screenshots for UI changes
- [ ] Reviewer assigned from CODEOWNERS

## Commit Messages

Use conventional commits when possible:

- `feat: add X`
- `fix: correct Y`
- `chore: bump Z`
- `docs: update README`
- `refactor: reorganize module Q`
- `test: add coverage for P`
- `security: patch CVE-XXXX-YYYY`

Keep the subject line ≤72 chars. Body wraps at 100.

## Code Review

At least one review from a CODEOWNER is required. CI must be green.
Admins can bypass in emergencies — but must document the reason in the PR.

## Releases

Tagged releases follow semver: `vMAJOR.MINOR.PATCH`. Breaking changes bump MAJOR.
Release notes go in `CHANGELOG.md` and a GitHub Release.

## Reporting Bugs

- Non-security bugs: open a GitHub Issue with the bug template
- Security vulnerabilities: see [SECURITY.md](./SECURITY.md)

## License

By contributing you agree your work will be licensed under the same terms
as the repository.
