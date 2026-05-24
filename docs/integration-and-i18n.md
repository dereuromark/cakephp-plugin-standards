# Integration & i18n

How plugins cooperate with their siblings and how they handle translation.

## Optional sister-plugin hooks

Where two plugins compose naturally (captcha into comments/feedback, favorites into
comments, decimal into dto), wire the integration as an opt-in config flag and declare
the partner under composer `suggest` — never as a hard `require`.

Why: a plugin must stand alone. Opt-in integration gives users the combined feature
when they want it without forcing an unrelated dependency on everyone else.

Example: a `reactions => true` option on a comments behavior that attaches the
favorites behavior, with `dereuromark/cakephp-favorites` listed under `suggest`.

## Shared utilities live in one place

Put genuinely shared helpers in the common base plugins
([tools](https://github.com/dereuromark/cakephp-tools) /
[shim](https://github.com/dereuromark/cakephp-shim)) instead of copying them into
each plugin.

Why: duplicated utilities drift and rot independently. A single home means one fix
benefits every consumer and avoids subtly divergent copies.

## Translation domains

Wrap every user-facing string in the plugin's own domain with `__d('your_domain', …)`,
and ship the generated `.pot` template so translators have a starting point. Use one
domain per plugin and keep it consistent everywhere; in practice this is typically the
plugin's lowercase short name.

Why: a per-plugin domain keeps a plugin's strings from clashing with the app's or
another plugin's, and lets each plugin be translated independently.

Example:

```php
$this->Flash->success(__d('queue', 'The job has been added.'));
```

## Translation files and updates

Keep catalogs under `resources/locales/` and automate the `.pot` template with the
`pot-setup` / `pot-check` / `pot-update` composer scripts backed by
[cakephp-translate](https://github.com/dereuromark/cakephp-translate). Run `pot-check`
in CI so a missing or stale template fails the build.

Why: a generated, CI-checked template keeps translatable strings from drifting out of
the catalog, and gives translators an always-current source.

## Generating the POT file

Generate or refresh the plugin POT file with CakePHP's i18n extractor as part of the
same change that adds or updates translatable strings.

Example:

```bash
bin/cake i18n extract --plugin Queue --overwrite
```

Why: the extractor is the canonical source for the template file; updating it in the
same change keeps the shipped POT file aligned with the actual strings in the plugin.

## POT file location and naming

Store the generated template under `resources/locales/` and name it after the
translation domain.

Why: a predictable path lets contributors, CI checks and translation tooling find the
template without per-plugin special cases.

Example: the `Queue` plugin ships `resources/locales/queue.pot`; `TinyAuthBackend`
ships `resources/locales/tinyauth_backend.pot`.

## Composer scripts for POT maintenance

Translatable plugins expose composer scripts to refresh and verify the POT file, so
maintainers do not need to remember the raw command or rely on manual checks.

Why: the script name becomes the stable interface for contributors and CI, and a
check script prevents stale translation templates from slipping into releases.

Example:

```json
{
  "scripts": {
    "pot-update": "php vendor/dereuromark/cakephp-translate/scripts/pot-updater.php --update",
    "pot-check": "php vendor/dereuromark/cakephp-translate/scripts/pot-updater.php --fail-on-diff"
  }
}
```
