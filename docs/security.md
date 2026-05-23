# Security

Baseline security conventions for plugins. These are the defaults a plugin should
hold so that a consuming app is safe unless it deliberately opts out.

## Escape output by default

Treat all dynamic output as untrusted and escape it in templates. With helpers,
prefer `escapeTitle => false` over `escape => false` so attribute escaping stays on
while markup in the title is allowed. Never echo raw request data.

Why: unescaped output is the most common XSS vector. Escaping by default means a
template is safe unless someone consciously turns escaping off for a known-safe value.

## Never interpolate input into SQL

Build queries with the ORM, query expressions and bound parameters. Do not
concatenate or `sprintf` user input — or even "validated numeric" input — into raw
SQL strings.

Why: hand-built SQL is the classic injection path, and guards like `is_numeric()` let
surprising values through (`"1e3"`, hex, leading whitespace). Bound parameters remove
the question entirely.

Example:

```php
$query->where(function ($exp, $q) use ($lat, $lng) {
    return $exp->lt('distance', $q->func()->acos([/* bound params */]));
});
```

## Do not undermine CSRF protection

Render forms through `FormHelper` so CSRF tokens are included, and never globally
disable the host app's CSRF protection to make a plugin endpoint work. If a plugin
genuinely needs an unprotected endpoint (a webhook receiver), scope the exemption to
that single route.

Why: a plugin that switches CSRF off app-wide to fix its own endpoint exposes every
state-changing form in the consuming app.

## Fail closed on authorization

Sensitive and admin actions deny by default — no rule means no access. See
[Admin & authorization](admin-and-authz.md).

Why: an action that is reachable unless explicitly forbidden will eventually be
reachable by someone who should not reach it.

## Validate file uploads

Validate type and size, generate names with `random_int()` (not `rand()`/`mt_rand()`),
verify the real content matches the claimed type, and store via the storage adapter or
outside the web root — never trust a client-supplied filename or MIME type.

Why: unchecked uploads enable web-shell upload, path traversal and storage exhaustion.

## Never ship secrets

Do not commit credentials, API keys or tokens to the plugin. Read them from the app's
config/environment, and let `config/app.example.php` document which keys exist with
placeholder values — never real ones.

Why: a secret committed to a plugin is published to every install and to Packagist,
and stays compromised in git history even after later removal.

## Protect the public write actions a plugin exposes

When a plugin ships public, unauthenticated write actions (comments, feedback,
captcha, contact forms), build in throttling and a passive captcha/honeypot hook
rather than leaving the host app exposed.

Why: a plugin that opens a public write path with no built-in limit makes every
consuming app spammable; a request-body size cap is not a substitute for a
request-rate cap.
