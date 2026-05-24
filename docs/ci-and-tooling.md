# CI & tooling

A shared continuous-integration and static-analysis setup so every plugin is checked
the same way.

## Shared CI workflow

Plugins run the same GitHub Actions pipeline: a test matrix across supported PHP
versions, CakePHP versions and databases (MySQL, Postgres, SQLite), plus separate
jobs for CodeSniffer and PHPStan. Prefer a single reusable workflow that each plugin
calls over copy-pasting the YAML into every repo.

Why: one pipeline definition means a CI improvement (a new PHP version, a faster
cache) lands everywhere at once instead of drifting repo by repo.

## Coding standard

Use the shared CodeSniffer ruleset and the same `phpcs.xml` across plugins. Code style
is auto-fixable with `phpcbf` / the `cs-fix` script.

Why: a single ruleset removes style debates and keeps diffs free of unrelated
formatting churn when moving code between plugins.

## Static analysis

Run PHPStan at a high, shared level (the ecosystem targets level 8 with strict rules).
The PHPStan baseline is managed by maintainers — do not regenerate or expand it as
part of an unrelated change.

Why: a consistent level sets the same quality bar everywhere; a stable baseline keeps
"known debt" visible instead of silently growing.

## Composer scripts

Expose the same script names in every `composer.json`:

```json
{
  "scripts": {
    "test": "phpunit",
    "cs-check": "phpcs",
    "cs-fix": "phpcbf",
    "stan": "phpstan analyse",
    "stan-setup": "..."
  }
}
```

Why: contributors and CI invoke the same commands regardless of which plugin they are
in; `stan-setup` lets PHPStan be installed on demand without bloating dev deps.

When a plugin has extra generated artifacts to maintain (for example POT files or
compiled frontend assets), expose additional scripts for updating and checking those
artifacts rather than hiding the workflow in ad-hoc shell commands.

Why: generated files are easiest to keep correct when the update/check interface is
part of the repo contract and can be called from CI.

Example: `pot-update`, `pot-check`, `assets`.

## Test against the dependency floor

Verify the plugin works at the *minimum* declared dependency versions, not just the
latest. Add a `lowest`/`lowest-setup` script pair (using
[dereuromark/composer-prefer-lowest](https://github.com/dereuromark/composer-prefer-lowest))
and run it as its own CI job:

```json
{
  "scripts": {
    "lowest": "validate-prefer-lowest",
    "lowest-setup": "composer update --prefer-lowest --prefer-stable --prefer-dist --no-interaction && cp composer.json composer.backup && composer require --dev dereuromark/composer-prefer-lowest && mv composer.backup composer.json"
  }
}
```

Why: a `^5.1` constraint promises the plugin runs on 5.1, but only a prefer-lowest run
proves it — otherwise you silently rely on something added in a later release.

Run the suite across the supported databases (SQLite, MySQL, Postgres) in the matrix
and upload coverage from one leg.

Why: ORM and SQL behavior differs per driver, so a green SQLite-only run hides
Postgres- and MySQL-specific breakage.

## Generated artifacts

If a plugin ships generated artifacts that consumers need at runtime (compiled CSS,
bundled JS, generated translation templates), commit those artifacts to the repo and
document the maintainer command that regenerates them.

Why: plugin consumers should not need Node, build tooling or extraction tools just to
install a package. Committing the generated output keeps installation lightweight
while still giving maintainers a reproducible rebuild path.

## Repo hygiene files

Ship the standard set in every repo:

- `.editorconfig` — shared whitespace/charset rules.
- `.gitattributes` — `export-ignore` for tests, docs and CI files so the published
  package stays small.
- `.gitignore` — vendor, build artifacts, local config.
- A dependency-update config (Dependabot or Renovate).

Why: these keep checkouts, packages and dependency updates consistent and low-noise
across the ecosystem.
