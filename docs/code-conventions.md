# Code conventions

PHP and CakePHP baselines, typing, and the shapes of common APIs (events, queue
tasks, behaviors, helpers).

## Version baselines

Track a shared PHP and CakePHP floor across plugins, and the same set of maintenance
branches.
Use one of two valid branch schemes, but keep it consistent within a repo:

- `main` or `master` targets the current major, with `N.x` branches for maintained
  release lines.
- `x.y` branches track active release lines directly, as used by CakePHP core
  plugins.

Create a dedicated next-major branch only when upcoming breaking work needs to live
separately before release.

In other words: Try to stay as open as possible, while also secure.
Those versions give enough room for everyone to upgrade in reasonable time.

Why: a shared floor lets plugins depend on each other without version-constraint
conflicts, and lets contributors move between repos without surprises.

## Strict types and full type hints

Start every PHP file with `declare(strict_types=1);`, and give every method full
parameter and return types.

Why: strict types catch coercion bugs at the boundary; complete signatures are what
PHPStan and IDEs rely on, and they document intent better than a docblock.

## Prefer `Closure` over `callable`

Type callbacks as `Closure` rather than the looser `callable` in new code.

Why: `Closure` is a real type PHPStan can analyze and IDEs can introspect; `callable`
hides the signature and accepts surprising values (strings, arrays).

## Backed enums for status/type columns

Model fixed sets of values (status, type, kind) as PHP backed enums rather than bare
strings or class constants.

Why: an enum gives the value a type, a single source of truth, and exhaustiveness
checks — far safer than scattering string literals across the codebase.

## No underscore prefix in new code

Do not prefix protected/private properties,
methods or constants with `_`. Visibility modifiers already convey scope. Match the
surrounding style when editing existing legacy code.

Why: the `_` prefix is a pre-namespace, pre-visibility-modifier habit; dropping it
modernizes the code and matches CakePHP core's own direction.

Example: `protected array $config;` and `protected function buildQuery()`, not
`$_config` / `_buildQuery()`.

## Event naming

Name dispatched events `Plugin.action` (PascalCase plugin, the verb describing what
happened).

Why: a consistent prefix makes events discoverable and prevents collisions across
plugins listening on the same app.

Example: `Bouncer.proposalCreated`, `Workflow.transitioned`.

## Queue task naming

When a plugin offers async work via [cakephp-queue](https://github.com/dereuromark/cakephp-queue),
name the task `Plugin.TaskName`.

Why: queue tasks live in a shared namespace across the app; the plugin prefix keeps
them unambiguous.

Example: `FileStorage.ImageVariant`, `AuditStash.Persist`.

## Behavior option names

Reuse the established option names across behaviors: `field`, `scope`,
`implementedFinders`, `implementedMethods`.

Why: a user who configures one behavior should be able to guess the next one's
options. Inventing synonyms (`column`, `filter`) raises the learning cost.
