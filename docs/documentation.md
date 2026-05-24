# Documentation

How a plugin presents itself: README, badges, docs site, community files and the
version-compatibility matrix.

## README shape

Follow a shared README structure so readers always find things in the same place:

1. Title + one-line description
2. Badge row
3. Requirements (PHP / CakePHP versions)
4. Installation (`composer require …`)
5. Usage / quick start
6. Link to full documentation
7. License

Why: a predictable shape lets a user evaluate any plugin in seconds and find install
or usage details without hunting.

## Badges

Use the same badge set, in the same order: CI status, code coverage, Packagist
downloads, latest stable version, license, and minimum PHP version.

Why: consistent badges give an at-a-glance health signal and make the ecosystem feel
like one family of packages.

## Docs site

Plugins with more than a short README host their docs as a
[VitePress](https://vitepress.dev) site under `docs/`, with a wired-up sidebar — an
orphan Markdown file the user cannot navigate to barely counts as documentation. Where
it adds value, link a live demo in the
[sandbox](https://github.com/dereuromark/cakephp-sandbox).

Why: a searchable, navigable docs site scales past what a README can carry, and a
running demo answers "what does this actually do" faster than prose.

The site lives under `docs/` with its own `package.json` (the `docs:dev` / `docs:build`
scripts) and is published to GitHub Pages by a `deploy-docs` workflow that triggers on
changes under `docs/**`.

Why: auto-deploy keeps the published docs in lockstep with the repo, so they never lag
the code.

## Community files

Ship `LICENSE` (MIT), `SECURITY.md` and `CONTRIBUTING.md` in every repo. Place the
GitHub-discovered community files either at the repo root or under `.github/`, and
use one placement consistently across the ecosystem. The preferred placement is
`.github/CONTRIBUTING.md` and `.github/SECURITY.md` so the repo root stays focused on
code and user-facing docs.

Why: these set expectations for licensing, vulnerability reporting and contribution
flow, and GitHub surfaces them in its standard places.

## Version-compatibility matrix

Publish a table mapping each maintained branch to its plugin version, the required
CakePHP core version and the minimum PHP version. Generate it from composer/Packagist
metadata rather than hand-maintaining it, and publish it where users look for it (the
README or the repo wiki).

Why: "which version do I need for CakePHP 5?" is the most common pre-install question;
a generated table answers it and never drifts from the actual constraints.

Example layout:

| Plugin | Branch | CakePHP core | PHP min |
|--------|--------|--------------|---------|
| 2.x    | 2.x    | 4.0+         | 7.4     |
| 3.x    | main/master | 5.2+   | 8.1     |
