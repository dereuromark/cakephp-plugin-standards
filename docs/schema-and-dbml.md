# Schema & DBML

Conventions for database tables, columns, keys, timestamps and migrations, plus the
DBML schema snapshot every database-backed plugin ships.

## Polymorphic columns

Name polymorphic reference columns `model` and `foreign_key` — not `_type`/`_id`
variants like `entity_type`/`entity_id` or `commentable_type`/`commentable_id`.

Why: a single naming pair lets behaviors, finders and `contain()`/`matching()`
calls work the same way across every plugin, and makes cross-plugin tooling (DBML,
fixtures, admin UIs) predictable.

Example:

```
comments_comments
  model       varchar(255)  // e.g. 'Articles'
  foreign_key varchar(36)   // the referenced record's primary key
```

## Foreign key signedness

Foreign-key column signedness follows the app's `Migrations.unsigned_primary_keys`
setting (which defaults to `false`). Do not hardcode `signed`/`unsigned` against the
grain of that setting.

Why: a foreign key must match the signedness of the primary key it references. When
plugins diverge from the app's PK convention, joins and constraints break on strict
databases.

## Primary key type

Default primary keys to `integer` and expose a single knob to widen them rather than
forcing one type. For polymorphic `foreign_key` columns, honor the `Polymorphic.type`
config (`integer` / `biginteger` / `uuid` / `binaryuuid`).

Why: apps differ — some use UUIDs, some big integers. One configurable type keeps a
plugin usable everywhere without a fork.

## DBML schema snapshot

Ship a hand-maintained DBML snapshot of the plugin's tables at
`resources/schema/schema.dbml`. Regenerate or update it whenever a migration changes
the schema.

Why: it gives a single, readable, diagrammable picture of the plugin's tables
(paste into <https://dbdiagram.io>) without reading every migration, and it doubles
as a reference for the [DBML converter](https://github.com/dereuromark/toolbox).

Example: see
[cakephp-workflow](https://github.com/dereuromark/cakephp-workflow/blob/master/resources/schema/schema.dbml).

## Table naming

Tables are plural `snake_case` and prefixed with the plugin's short name.

Why: the prefix prevents collisions with app tables and other plugins, and makes a
plugin's footprint obvious in a shared database.

Example: `queue_jobs`, `tags_tags`, `bouncer_records`, `workflow_transitions`.

## Timestamps

Use `created` and `modified` (CakePHP's convention), of type `datetime`, managed by
the framework. Do not use `created_at` / `updated_at`.

Why: CakePHP's `Timestamp` behavior and ORM expectations key off these names;
diverging means manual wiring in every consuming app.

## Migrations

- Extend `Migrations\BaseMigration`, not the legacy `AbstractMigration`.
- Keep the migration history small and understandable. Squash or consolidate
  unreleased migration churn before a stable release when it improves install
  clarity, but prefer separate migrations for separate released schema changes.
- Never functionally edit a migration that has already been released; add a new one
  instead. Cosmetic edits (comments, whitespace) are fine.
- Default new tables to `utf8mb4`.

Why: a single base class and a tidy migration history keep installs reproducible
without hiding the sequence of released schema changes; retroactively editing a
shipped migration causes schema divergence between old and fresh installs.
