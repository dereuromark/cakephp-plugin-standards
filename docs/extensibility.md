# Extensibility

How a plugin lets the host app swap or extend its behavior without forking.

## Interface + factory + config

When a plugin has a swappable piece — a captcha engine, a storage backend, a value
converter, a database type — define a small interface, ship one or more concrete
implementations, and let the app choose which via config, resolved through a factory.

Why: the app drops in its own implementation by pointing a config key at a class
instead of editing or subclassing the plugin. The interface is the contract; the
factory is the single resolution point.

The shape:

- `FooInterface` — the contract.
- `DefaultFoo implements FooInterface` — the shipped default (plus any alternatives).
- `FooFactory` — builds the configured implementation.
- `Plugin.foo` config — the chosen class name (or a ready instance).

## Default to the shipped implementation

The factory falls back to the plugin's own default when the app configures nothing, so
the plugin works out of the box.

Why: extensibility must not cost zero-config usability — most users never swap the
default, and they should not have to configure one.

## Keep the contract small

An interface exposes only what an implementer must provide; push shared behavior into
an abstract base class that implementers can extend.

Why: a narrow interface is easy to implement correctly, while a fat one discourages
alternatives and breaks every implementer whenever it changes.
