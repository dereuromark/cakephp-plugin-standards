# Plugin class & bootstrap

How a plugin's entry-point class is named and how it wires itself into the host app.

## Plugin class naming

Name the entry-point class `{Name}Plugin` and extend `Cake\Core\BasePlugin` — for
example `QueuePlugin`, `TinyAuthPlugin`, `WorkflowPlugin`. It lives in `src/` under the
plugin's namespace root.

Why: a predictable `{Name}Plugin` is easy to find and to reference in
`Application::addPlugin()`; extending `BasePlugin` gives every plugin the same set of
lifecycle hooks.

## Declare which hooks the plugin uses

`BasePlugin` runs five hooks — bootstrap, console, routes, middleware, services.
Disable the ones a plugin does not use with the matching boolean property so the
framework skips them.

```php
class QueuePlugin extends BasePlugin
{
    protected bool $middlewareEnabled = false;
}
```

Why: turning off unused hooks documents the plugin's footprint at a glance and avoids
needless work on every request and boot. A CLI-only plugin disables
`$middlewareEnabled` (and often `$routesEnabled`); a plugin with no container bindings
sets `$servicesEnabled = false`.

## Routes

Register routes in `routes()`. Admin UIs mount under the `Admin` prefix (see
[Admin & authorization](admin-and-authz.md)).

```php
public function routes(RouteBuilder $routes): void
{
    $routes->prefix('Admin', function (RouteBuilder $routes): void {
        // plugin admin routes
    });

    parent::routes($routes);
}
```

## Bootstrap and services

Merge plugin default config in `bootstrap()` so the app only overrides what it needs
(see [Configuration](configuration.md)), and register container bindings in
`services()` when the plugin exposes injectable services.

Why: defaults applied in `bootstrap()` keep a plugin working with zero app config;
explicit `services()` bindings let the host app swap the plugin's dependencies.
