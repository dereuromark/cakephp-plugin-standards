# Versioning & releases

How plugins version, deprecate and ship releases so consumers can upgrade
predictably.

## Semantic versioning

Follow [SemVer](https://semver.org): patch for fixes, minor for backward-compatible
additions, major for breaking changes. Breaking changes never land outside a major.

Why: apps pin version ranges (`^3.0`); SemVer is the contract that lets them take
updates without reading every diff.

## Branch naming

`main` is the development branch for the current major (`master` is acceptable in
repos that have not been renamed yet). Maintained release lines live on `N.x`
branches. Create a dedicated next-major branch only when upcoming breaking work
needs to live separately before release; name it after the target line (`6.x`) or
follow the repo's established `*.next` convention, but use one scheme consistently
within that repo.

Why: a predictable branch scheme tells contributors and CI which line a change targets,
and lets fixes be backported cleanly.

## Composer branch alias

Alias the development branch to its version in `composer.json` so dependents can track
it:

```json
{
  "extra": {
    "branch-alias": {
      "dev-main": "3.x-dev"
    }
  }
}
```

Why: without the alias, `dev-main` (or `dev-master` in older repos) does not satisfy
a `^3.0` constraint, so testing against the upcoming release is awkward.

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
