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

## Generating the POT file

Generate or refresh the plugin POT file with CakePHP's i18n extractor as part of the
same change that adds or updates translatable strings.

Example:

```bash
bin/cake i18n extract --plugin Queue --overwrite
```

Why: the extractor is the canonical source for the template file; updating it in the
same change keeps the shipped POT file aligned with the actual strings in the plugin.
