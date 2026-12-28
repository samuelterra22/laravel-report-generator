# Contributing to laravel-report-generator

Bug reports, fixes, tests and documentation are welcome. This guide explains how to set up the project and what a pull request needs to be merged.

## Before you start

- **Found a bug?** Open an issue with the package version, your PHP and Laravel versions, and the smallest piece of code that reproduces it. The issue form asks for each of these.
- **Want a new feature?** Open an issue first and describe the use case. Agreeing on the scope before writing code saves you from a pull request that cannot be merged.
- **Small fixes** (a typo, a broken link, a missing test) can go straight to a pull request.

## Security

Please do not open a public issue for a security problem. Email samuelterra22@gmail.com instead, with a description and, if you can, a way to reproduce it.

## Setting up

You need PHP 8.2 or newer and Composer.

```bash
git clone https://github.com/samuelterra22/laravel-report-generator.git
cd laravel-report-generator
composer install
```

If you prefer not to install PHP locally, the repository has a Docker setup:

```bash
docker compose run --rm php composer install
docker compose run --rm php composer test
```

## Checks

Run these before opening a pull request:

```bash
composer test      # Pest
composer analyse   # PHPStan, level 5
composer format    # Laravel Pint
```

The CI runs the tests on PHP 8.2, 8.3 and 8.4, Laravel 10, 11 and 12, with both `prefer-lowest` and `prefer-stable` dependencies. A pull request is merged only when every job is green. The style job fixes formatting by itself, so you do not need to worry about spaces and commas.

## Pull requests

- Branch from `main` and keep each pull request about one change.
- Add or update a test for every change in behavior. Tests use `Http::fake()` or fakes of the same kind, so they never call a real API.
- Keep `declare(strict_types=1)` at the top of every file and the conventions in `tests/ArchTest.php`. If a rule gets in the way of a legitimate case, say so in the pull request instead of deleting the rule.
- Update the README when you change something a user of the package can see.
- Fill in the pull request template. It is short.

## Commits and releases

Versions are released automatically. After a merge to `main`, the release workflow reads the commit messages, picks the next version and publishes the tag, the GitHub release and the changelog. Packagist updates from the tag.

That only works with [Conventional Commits](https://www.conventionalcommits.org/):

- `fix: ...` for a bug fix (patch version);
- `feat: ...` for a new feature (minor version);
- `feat!: ...`, or a `BREAKING CHANGE:` footer, for a change that breaks the public API (major version);
- `docs:`, `test:`, `ci:`, `chore:` and `refactor:` for everything else.

Please use one of these prefixes in every commit. If your pull request has several commits, they can be squashed when it is merged.

## Questions

If something in this guide is unclear, or you are not sure whether an idea fits the package, open an issue and ask.
