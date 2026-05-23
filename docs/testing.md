# Testing

Test layout and the conventions that keep tests fast, isolated and locale-proof.

## Fixture factories over fixtures

Use [cakephp-fixture-factories](https://github.com/vierge-noire/cakephp-fixture-factories)
for test data rather than the legacy fixture files. Keep factories in `tests/Factory`.

Why: factories build only the data a test needs, support deep association chains, and
read far better than static fixture arrays. The v2 API is `Factory::new(…)` with
`->save()` / `->saveMany()`.

Example:

```php
ArticleFactory::new()->with('Comments[3]')->save();
```

## Integration vs unit tests

Use integration tests for controllers and unit tests for models, behaviors and
utilities. Mirror the source structure under `tests/`.

Why: controllers are best exercised through the full request stack; isolated units
are best tested directly. Mirroring `src/` makes the matching test easy to find.

## Controller test conventions

- One `get()` / `post()` call per controller test.
- Pass URLs as arrays, not strings.
- For flash assertions, call `enableRetainFlashMessages()`.
- Wrap expected flash/response text in `__()` so tests pass under any locale.

Why: a single request per test keeps failures unambiguous; array URLs survive routing
changes; `__()` keeps assertions green whether the suite runs in `en_US` or `de_DE`.

Example:

```php
$this->enableRetainFlashMessages();
$this->post(['controller' => 'Articles', 'action' => 'add'], $data);
$this->assertFlashMessage(__('The article has been saved.'));
```
