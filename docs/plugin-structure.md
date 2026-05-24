# Plugin structure

The canonical directory layout. Following it means a contributor who knows one plugin
can navigate any of them.

## Source (`src/`)

- `Model/Table/` and `Model/Entity/` — split, one class each; never a flat `Model/`.
- `Controller/` for public controllers, `Controller/Admin/` for admin backends.
- `Model/Behavior/`, `Controller/Component/`, `View/Helper/`, `Command/` — the usual
  CakePHP homes.
- `Service/` for business logic that does not belong on a table or controller.
- `Database/Type/` for custom database types.
- `{Name}Plugin.php` — the entry point (see
  [Plugin class & bootstrap](plugin-class-and-bootstrap.md)).

Why: the standard CakePHP layout is what Bake, IdeHelper and contributors expect;
diverging forces everyone to re-learn each plugin.

## Templates (`templates/`)

- `templates/Admin/` for admin-backend views.
- `templates/element/` for shared partials.
- `templates/bake/` when the plugin ships Bake templates.

## Config (`config/`)

- `routes.php` only if routing is not handled in the Plugin class.
- `app.example.php` documenting every config key (see
  [Configuration](configuration.md)).
- `Migrations/` for schema (see [Schema & DBML](schema-and-dbml.md)).

## Translations (`resources/locales/`)

Ship translation templates and catalogs under `resources/locales/` (see
[Integration & i18n](integration-and-i18n.md)).

## Tests (`tests/`)

See [Testing](testing.md) for the test layout — `tests/Factory/`, `tests/schema.php`,
`tests/test_files/` and the test app.
