# Changelog

All notable changes to AgilaVocca will be documented in this file.

## [0.4.5] - 2027-01-02

### Security

- Updated 52 Composer packages in `composer.lock` to fix security advisories reported by `composer audit` (#39):
  - egulias/email-validator 4.0.2 -> 4.0.7 (SMTP command injection, GHSA advisories)
  - guzzlehttp/guzzle 7.8.1 -> 7.19.2, guzzlehttp/psr7 2.6.2 -> 2.13.9 (multiple high/medium)
  - league/commonmark 2.4.2 -> 2.13.3, league/flysystem 3.27.0 -> 3.36.0 (multiple high)
  - symfony/* (http-foundation, http-kernel, mime, mailer, process, routing, error-handler, console, var-dumper) 6.4.x -> 6.4.5x
  - twig/twig 3.9.3 -> 3.32.1, vlucas/phpdotenv 5.6.0 -> 5.8.1, nette/utils 4.0.4 -> 4.1.7
  - dev tooling: phpunit 10.5.19 -> 10.5.67, laravel/pint 1.15.1 -> 1.33.0, psy/psysh 0.12.3 -> 0.12.24
- `composer audit`: 170 advisories -> 45. The remaining 45 advisories affect 4 packages
  (laravel/framework, nesbot/carbon, laravel/telescope, laravel/serializable-closure) whose fixes
  require Laravel 11+ / Carbon 3.x and will be resolved with the stack upgrade, see #40.
- `composer.json` untouched (constraints unchanged, lockfile-only update).

### Changed

- No runtime code changes; verified with a green test suite (30 tests, 81 assertions)
  against MariaDB 12.3 with the schema from `database/schema/mysql-schema.sql`.

## [0.4.4] - 2027-01-01

### Security

- Updated npm dev/build toolchain dependencies in `package-lock.json` to fix critical advisories reported by `npm audit` (#41):
  - cross-spawn 7.0.x -> 7.1.2 (critical, GHSA-3xgq-pqjh-8xfh, RegExp backtracking)
  - form-data 4.0.x -> 4.0.7 (critical, GHSA-hmw2-7cc7-3qxx, CRLF injection)
  - further semver-compatible updates (postcss, nanoid, source-map-js and others)
- `npm audit`: 20 vulnerabilities -> 4 (dev toolchain only; the remaining
  vite/esbuild dev-server and glob/minimatch findings require a vite major
  upgrade and will be resolved with the Laravel 13/PHP 8.3+ stack upgrade, see #40).

### Changed

- No runtime code changes: `package.json` untouched and `dependencies` empty; verified with a green `npm run build` (valid `public/build/manifest.json`) and a green test suite (30 tests, 81 assertions).

## [0.4.3]

- Previous release (see git history for details).
