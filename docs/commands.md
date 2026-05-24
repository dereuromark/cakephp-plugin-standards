# Commands / CLI

Conventions for the console commands a plugin ships.

## Naming

Name commands descriptively and reach them through the plugin namespace
(`bin/cake plugin_name action`). Group related actions under a clear verb.

Why: a namespaced, descriptive name avoids collisions with the app's and other
plugins' commands and makes `bin/cake` self-documenting.

Example: `bin/cake queue run`, `bin/cake data sync countries`.

## Console I/O

Write through the `ConsoleIo` abstraction (`$io->out()`, `$io->err()`,
`$io->verbose()`, `$io->quiet()`) rather than `echo`/`print`. Send errors to stderr.

Why: the abstraction respects `--verbose`/`--quiet`, is testable with
`ConsoleIntegrationTestTrait`, and keeps machine-readable output on stdout separate
from diagnostics on stderr.

## Exit codes

Return `CommandInterface::CODE_SUCCESS` or `CODE_ERROR` explicitly; do not let a
command fall through with an implicit success on failure.

Why: scripts and CI branch on the exit code. A command that always "succeeds" cannot
be automated safely.

## Options and arguments

Define every option and argument in `buildOptionParser()` with help text. Mutating
commands offer a `--dry-run` that reports what would change without changing it.

Why: a self-describing parser gives users `--help` for free; `--dry-run` lets them
preview destructive operations before committing.

Example:

```php
$parser->addOption('dry-run', [
    'boolean' => true,
    'help' => 'Report changes without writing them.',
]);
```

## Idempotency

A mutating command should be safe to run twice. Detect already-applied state and skip
it rather than duplicating or erroring.

Why: cron and deploy pipelines re-run commands; an idempotent command makes retries
and partial-failure recovery harmless.

## Setup commands for maintainers

If a plugin needs a repeatable maintainer task beyond normal runtime use (asset
rebuilds, code generation, POT refreshes), expose it as a named command or composer
script and document when it must be run.

Why: maintainer workflows rot quickly when they live only in a README paragraph or a
comment in a build file. A named entry point keeps those tasks discoverable and
automatable.
