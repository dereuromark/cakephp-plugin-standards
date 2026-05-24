# Versioning & releases

How plugins version, deprecate and ship releases so consumers can upgrade
predictably.

## Semantic versioning

Follow [SemVer](https://semver.org): patch for fixes, minor for backward-compatible
additions, major for breaking changes. Breaking changes never land outside a major.

Why: apps pin version ranges (`^3.0`); SemVer is the contract that lets them take
updates without reading every diff.

## Branch naming

Use one of two valid branch schemes, but keep it consistent within a repo:

- `main` or `master` is the development branch for the current major, with `N.x`
  branches for maintained release lines.
- `x.y` branches track active release lines directly, as used by CakePHP core
  plugins.

Create a dedicated next-major branch only when upcoming breaking work needs to live
separately before release; name it after the target line (`6.x`) or follow the
repo's established `*.next` convention, but use one scheme consistently within that
repo.

Why: a predictable branch scheme tells contributors and CI which line a change targets,
and lets fixes be backported cleanly.

## Composer branch alias

If the repo uses `main` / `master`, alias the development branch to its version in
`composer.json` so dependents can track it as a comparable dev line:

```json
{
  "extra": {
    "branch-alias": {
      "dev-main": "5.x-dev"
    }
  }
}
```

If the repo uses an `x.y` branch scheme, that branch already resolves to
`5.x-dev`-style versions and usually does not need an explicit alias.

Why: without the alias, `dev-main` / `dev-master` does not satisfy a normal semver
constraint, so testing against the upcoming release is awkward. Numeric `x.y` /
`N.x` branches already map cleanly to their `x.y-dev` / `N.x-dev` development
version and only need an alias if you want a more specific comparable dev line.

## Deprecations

Mark a deprecated API in the docblock and emit a runtime warning with CakePHP's
`deprecationWarning()`. Keep the old API working for at least one full major before
removing it, and state the replacement in the message.

Why: a warning plus a grace period lets consumers migrate on their own schedule
instead of breaking on upgrade.

Example:

```php
deprecationWarning('5.1.0', 'Foo::bar() is deprecated, use Foo::baz() instead.');
```

## Milestones

Track issues and PRs under a milestone matching the target version.

Why: the milestone is the release's scope at a glance and the source for its notes.

## Release notes

Write notes grouped as **Fixes** then **Improvements**. Skip internal, CI, test-only
and docs-only changes. End with a full changelog compare link.

Why: release notes are for consumers deciding whether to upgrade — they want behavior
changes, not housekeeping.
