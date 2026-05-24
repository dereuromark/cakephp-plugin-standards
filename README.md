# CakePHP Plugin Standards

Plugin standard recommendations across the ecosystem, for better interoperability
and usability.

These are the conventions the [dereuromark](https://github.com/dereuromark) CakePHP
plugins aim to share so that, once you know one plugin, the next one feels the same:
the same column naming, the same config surface, the same CI, the same docs shape.
They are **recommendations**, written as plain-language guidance with a short
rationale and example for each rule — not a strict spec.

## Guidelines

- **[Schema & DBML](docs/schema-and-dbml.md)** — table, column, key, timestamp and
  migration conventions, plus the per-plugin DBML schema snapshot.
- **[Configuration](docs/configuration.md)** — how runtime config keys are named,
  namespaced and documented.
- **[Code conventions](docs/code-conventions.md)** — PHP/CakePHP baselines, typing,
  enums, event and queue-task naming, behavior and helper API shapes.
- **[CI & tooling](docs/ci-and-tooling.md)** — a shared GitHub Actions workflow,
  CodeSniffer/PHPStan setup, composer scripts and repo-hygiene files.
- **[Documentation](docs/documentation.md)** — README shape, badges, the docs site,
  community files and the version-compatibility matrix.
- **[Testing](docs/testing.md)** — fixture factories, test layout and controller-test
  conventions.
- **[Admin & authorization](docs/admin-and-authz.md)** — `Admin` prefixed backends and
  deny-by-default authorization via TinyAuth.
- **[Integration & i18n](docs/integration-and-i18n.md)** — optional sister-plugin
  hooks, shared-utility placement and translation domains.
- **[Security](docs/security.md)** — escaping, bound SQL, CSRF, deny-by-default
  authorization, upload validation, secrets and rate limiting.
- **[Versioning & releases](docs/versioning-and-releases.md)** — SemVer, branch
  naming, deprecation flow and release notes.
- **[Commands / CLI](docs/commands.md)** — naming, console I/O, exit codes, options
  and idempotency.
- **[Plugin class & bootstrap](docs/plugin-class-and-bootstrap.md)** — the
  `{Name}Plugin` entry point, lifecycle-hook flags, routes/services/bootstrap.
- **[Plugin structure](docs/plugin-structure.md)** — the canonical `src/`, `templates/`,
  `config/`, `resources/` and `tests/` layout.
- **[Extensibility](docs/extensibility.md)** — interface + factory + config-key swap
  for pluggable engines, stores and converters.

For plugins refer to [FriendsOfCake/awesome-cakephp](https://github.com/FriendsOfCake/awesome-cakephp/blob/master/CONTRIBUTING.md#tips-for-creating-cakephp-plugins).

## How adoption is tracked

Adoption is tracked per plugin with GitHub tracking issues on each repository, not
inside this repo. A guideline here describes the target state; the issue on the
plugin records where that plugin stands and what is left to do.

## Contributing

These guidelines evolve with the ecosystem. Open an issue or PR here to propose a
change, add a missing convention, or challenge one that no longer pulls its weight.
A rule should earn its place: if it does not make plugins more consistent or easier
to use, it does not belong.
