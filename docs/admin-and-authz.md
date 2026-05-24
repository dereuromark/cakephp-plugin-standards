# Admin & authorization

How plugins ship admin backends and how those backends are protected.

## Admin prefix

Put admin-facing controllers under the `Admin` routing prefix
(`src/Controller/Admin/`), separate from the plugin's public controllers.

Why: the prefix keeps the privileged surface in one place, gives apps a single mount
point to route and protect, and clearly separates "user" actions from "operator"
actions.

Register the prefix in the plugin's `routes()` method, and keep admin views under
`templates/Admin/` with shared partials in `templates/element/`:

```php
public function routes(RouteBuilder $routes): void
{
    $routes->prefix('Admin', function (RouteBuilder $routes): void {
        // admin routes
    });

    parent::routes($routes);
}
```

## Deny-by-default authorization

Admin backends integrate with the app's authorization layer and fail closed. With
[TinyAuth](https://github.com/dereuromark/cakephp-tinyauth) (or any
authorization middleware running with authorization required), every admin action
must either be explicitly authorized or explicitly skipped — never silently
unprotected.

Why: when an app enables authorization middleware globally, a controller that neither
authorizes nor skips throws at runtime, so the backend cannot be used at all. Worse,
a backend that bypasses the check exposes operator tools to anyone. Fail closed:
no rule means no access.

Example: an admin controller resolves authorization for its actions; a role gate
compares against the app's actual identity shape (e.g. an enum-backed role), not a
hardcoded string, so the comparison genuinely matches.

## Admin navigation

Expose admin entry points through the app's standard admin navigation rather than
hardcoded links, and provide a configurable "back" URL so the plugin's admin pages
return the operator to the host app's dashboard.

Why: a consistent navigation hook makes plugin backends feel native to the host app
instead of dead-ending the user.
