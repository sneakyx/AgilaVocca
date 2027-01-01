# Changelog

All notable changes to AgilaVocca will be documented in this file.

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
