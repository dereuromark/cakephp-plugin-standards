# Configuration

How plugins expose, name and document runtime configuration.

## Document every config key in `app.example.php`

Every `Configure::read('PluginName.foo', …)` a plugin reads at runtime is documented
in the plugin's `config/app.example.php`, with its default value, type and a short
note (and an example where useful).

Why: the example file is the canonical reference for what is configurable. If an
option is not there, users cannot discover it. Add the entry in the same change that
introduces the key; remove it when the key is removed.

Example:

```php
return [
    'Queue' => [
        // Max number of seconds a worker runs before exiting. Default: 120.
        'workerMaxRuntime' => 120,
    ],
];
```

## Top-level key is the plugin short name

Namespace all config under a single top-level key equal to the plugin's short name
(`Queue`, `Tags`, `Bouncer`, `Workflow`).

Why: a predictable namespace avoids collisions, makes it obvious which plugin owns a
setting, and lets an app see a plugin's whole config surface at a glance.

Example: `Configure::read('Tags.taggedCounter')`, not `Configure::read('TagCounter')`.

## Key casing

Config keys use `camelCase`.

Why: consistency with CakePHP core config style and with the rest of the ecosystem,
so users do not have to remember per-plugin casing.

## Reading with defaults

Read config with an explicit default fallback rather than assuming the key exists,
and merge plugin defaults at bootstrap so apps only override what they need.

Why: a plugin must work out of the box with zero app configuration; explicit
defaults make the behavior obvious and crash-free.

Example:

```php
$runtime = (int)Configure::read('Queue.workerMaxRuntime', 120);
```

## Bootstrap side effects stay additive

If a plugin ships `config/bootstrap.php`, keep the side effects additive and narrowly
scoped: merge defaults with existing app config, register plugin-owned types or
loggers only when they are missing, and avoid overwriting host application settings.

Why: plugin bootstrap code runs inside the host app. It should make the plugin work
out of the box without silently changing unrelated application behavior.

Example:

```php
$config = Configure::read('Workflow', []);
Configure::write('Workflow', array_replace_recursive($defaults, $config));
```

## Document bootstrap and route loading explicitly

If a plugin needs `bootstrap` and/or `routes` enabled at `addPlugin()` time,
document that exact call in the installation docs, including whether the flags are
required, optional, or recommended.

Why: plugin loading is one of the easiest places for CakePHP setup to drift into
"almost working". An explicit install snippet removes guesswork for consumers.
