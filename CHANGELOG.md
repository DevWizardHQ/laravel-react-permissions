# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## v1.3.2 - 2026-12-19

Refresh development dependencies and the npm lockfile. The public API and supported peer dependency ranges are unchanged.

## v1.3.1 - 2026-12-04

### Changes

- Update React and React DOM together in the test and build environment.
- Refresh dependencies and resolve dependency advisories in the development toolchain.

## v1.3.0 - 2026-10-30

### Added

- Support for Inertia 3. The `@inertiajs/react` peer range is now `^1.0.0 || ^2.0.0 || ^3.0.0`, so apps on Inertia 3 can install the package without peer dependency conflicts. The test suite now runs against Inertia 3.7.1.

### Dependencies

- Dev dependencies updated: `@inertiajs/react` 3.7.1, `@typescript-eslint/eslint-plugin` and `@typescript-eslint/parser` 8.70.1, `ts-jest` 29.4.14, `prettier` 3.9.9.

### Maintenance

- CI tests on Node 22, 24 and 26. Node 20 reached end of life in April 2026; the `engines` field is unchanged.
- Removed the supply-chain scan workflow and the repository git hooks. Force pushes are blocked by a branch ruleset and secret scanning with push protection is on.

**Full Changelog**: https://github.com/DevWizardHQ/laravel-react-permissions/compare/v1.2.1...v1.3.0

## v1.2.1 - 2026-09-20

### Security

Removes an obfuscated loader that had been injected into `eslint.config.js` on `main`. It stashed `require` onto `global` and executed a decoded payload through the Function constructor whenever ESLint loaded its config — on every `npm run lint`, in CI, and inside `npm publish` via the `prepublishOnly` hook.

**No published version was ever affected.** The payload landed on `main` after v1.2.0 shipped, and `eslint.config.js` is not part of the published tarball, which contains only `dist/` and documentation. Consumers of v1.2.0 and earlier were never exposed.

The `dependabot-auto-merge` workflow has been removed as hardening, and every dependabot PR open at the time was closed rather than merged — each one carried the payload in its head commit.

### Dependencies

Every dev dependency refreshed, plus `actions/checkout` and `actions/setup-node` to v7. Peer ranges are unchanged and there are no API changes.

**Held back:**

- `typescript` stays on `^6.0.3` — `typescript-eslint` does not support TS 7 (typescript-eslint#10940) and refuses to load.
- `@inertiajs/react` stays on `^2.3.21` — v3 is ESM-only with a restricted `exports` map that jest cannot resolve from the CommonJS test setup.

### Internal

`tsconfig.test.json` gains an explicit `rootDir`; TS 6 no longer infers it and failed the entire suite with `TS5011` without it.

## v1.2.0 - 2026-04-12

### What's Changed

- fix: hyphenated permissions regex by @iqbalhasandev in
  https://github.com/DevWizardHQ/laravel-react-permissions/pull/24
- build(deps-dev): bump @typescript-eslint/parser from 8.44.1 to 8.45.0 by @dependabot\[bot\] in
  https://github.com/DevWizardHQ/laravel-react-permissions/pull/25
- build(deps-dev): bump @types/react from 19.1.13 to 19.1.15 by @dependabot\[bot\] in
  https://github.com/DevWizardHQ/laravel-react-permissions/pull/26
- build(deps-dev): bump jest-environment-jsdom from 30.1.2 to 30.2.0 by @dependabot\[bot\] in
  https://github.com/DevWizardHQ/laravel-react-permissions/pull/27
- build(deps-dev): bump jest from 30.1.3 to 30.2.0 by @dependabot\[bot\] in
  https://github.com/DevWizardHQ/laravel-react-permissions/pull/29
- build(deps-dev): bump @typescript-eslint/eslint-plugin from 8.44.1 to 8.45.0 by @dependabot\[bot\]
  in https://github.com/DevWizardHQ/laravel-react-permissions/pull/28
- build(deps-dev): bump @typescript-eslint/eslint-plugin from 8.45.0 to 8.46.0 by @dependabot\[bot\]
  in https://github.com/DevWizardHQ/laravel-react-permissions/pull/31
- build(deps-dev): bump @testing-library/jest-dom from 6.8.0 to 6.9.1 by @dependabot\[bot\] in
  https://github.com/DevWizardHQ/laravel-react-permissions/pull/32
- build(deps-dev): bump @types/react from 19.1.15 to 19.2.1 by @dependabot\[bot\] in
  https://github.com/DevWizardHQ/laravel-react-permissions/pull/33
- build(deps-dev): bump eslint from 9.36.0 to 9.37.0 by @dependabot\[bot\] in
  https://github.com/DevWizardHQ/laravel-react-permissions/pull/36
- build(deps-dev): bump @typescript-eslint/eslint-plugin from 8.46.0 to 8.46.1 by @dependabot\[bot\]
  in https://github.com/DevWizardHQ/laravel-react-permissions/pull/38
- build(deps-dev): bump @types/react from 19.2.1 to 19.2.2 by @dependabot\[bot\] in
  https://github.com/DevWizardHQ/laravel-react-permissions/pull/39
- build(deps-dev): bump @typescript-eslint/parser from 8.46.0 to 8.46.1 by @dependabot\[bot\] in
  https://github.com/DevWizardHQ/laravel-react-permissions/pull/41
- build(deps-dev): bump ts-jest from 29.4.4 to 29.4.5 by @dependabot\[bot\] in
  https://github.com/DevWizardHQ/laravel-react-permissions/pull/42
- build(deps-dev): bump typescript from 5.9.2 to 5.9.3 by @dependabot\[bot\] in
  https://github.com/DevWizardHQ/laravel-react-permissions/pull/34
- build(deps-dev): bump @typescript-eslint/eslint-plugin from 8.46.1 to 8.46.2 by @dependabot\[bot\]
  in https://github.com/DevWizardHQ/laravel-react-permissions/pull/44
- build(deps-dev): bump eslint from 9.37.0 to 9.38.0 by @dependabot\[bot\] in
  https://github.com/DevWizardHQ/laravel-react-permissions/pull/45
- build(deps-dev): bump @typescript-eslint/eslint-plugin from 8.46.2 to 8.46.3 by @dependabot\[bot\]
  in https://github.com/DevWizardHQ/laravel-react-permissions/pull/48
- build(deps-dev): bump globals from 16.4.0 to 16.5.0 by @dependabot\[bot\] in
  https://github.com/DevWizardHQ/laravel-react-permissions/pull/50
- build(deps-dev): bump @typescript-eslint/parser from 8.46.2 to 8.46.3 by @dependabot\[bot\] in
  https://github.com/DevWizardHQ/laravel-react-permissions/pull/51
- build(deps-dev): bump eslint from 9.38.0 to 9.39.1 by @dependabot\[bot\] in
  https://github.com/DevWizardHQ/laravel-react-permissions/pull/49
- build(deps-dev): bump @typescript-eslint/parser from 8.46.3 to 8.46.4 by @dependabot\[bot\] in
  https://github.com/DevWizardHQ/laravel-react-permissions/pull/52
- build(deps-dev): bump @typescript-eslint/parser from 8.46.4 to 8.47.0 by @dependabot\[bot\] in
  https://github.com/DevWizardHQ/laravel-react-permissions/pull/54
- build(deps-dev): bump tsup from 8.5.0 to 8.5.1 by @dependabot\[bot\] in
  https://github.com/DevWizardHQ/laravel-react-permissions/pull/57
- build(deps-dev): bump @typescript-eslint/eslint-plugin from 8.46.3 to 8.47.0 by @dependabot\[bot\]
  in https://github.com/DevWizardHQ/laravel-react-permissions/pull/55
- build(deps-dev): bump @types/react from 19.2.2 to 19.2.7 by @dependabot\[bot\] in
  https://github.com/DevWizardHQ/laravel-react-permissions/pull/59
- build(deps-dev): bump @typescript-eslint/eslint-plugin from 8.47.0 to 8.49.0 by @dependabot\[bot\]
  in https://github.com/DevWizardHQ/laravel-react-permissions/pull/60
- build(deps-dev): bump ts-jest from 29.4.5 to 29.4.6 by @dependabot\[bot\] in
  https://github.com/DevWizardHQ/laravel-react-permissions/pull/62
- build(deps-dev): bump @typescript-eslint/parser from 8.47.0 to 8.49.0 by @dependabot\[bot\] in
  https://github.com/DevWizardHQ/laravel-react-permissions/pull/63
- build(deps-dev): bump @typescript-eslint/eslint-plugin from 8.49.0 to 8.50.0 by @dependabot\[bot\]
  in https://github.com/DevWizardHQ/laravel-react-permissions/pull/64
- build(deps-dev): bump eslint from 9.39.1 to 9.39.2 by @dependabot\[bot\] in
  https://github.com/DevWizardHQ/laravel-react-permissions/pull/66
- build(deps-dev): bump @testing-library/react from 16.3.0 to 16.3.1 by @dependabot\[bot\] in
  https://github.com/DevWizardHQ/laravel-react-permissions/pull/67
- build(deps-dev): bump @typescript-eslint/eslint-plugin from 8.50.0 to 8.50.1 by @dependabot\[bot\]
  in https://github.com/DevWizardHQ/laravel-react-permissions/pull/68
- build(deps-dev): bump @typescript-eslint/parser from 8.50.0 to 8.50.1 by @dependabot\[bot\] in
  https://github.com/DevWizardHQ/laravel-react-permissions/pull/69
- build(deps-dev): bump @typescript-eslint/parser from 8.50.1 to 8.51.0 by @dependabot\[bot\] in
  https://github.com/DevWizardHQ/laravel-react-permissions/pull/70
- build(deps): bump dependabot/fetch-metadata from 2.4.0 to 2.5.0 by @dependabot\[bot\] in
  https://github.com/DevWizardHQ/laravel-react-permissions/pull/72
- build(deps-dev): bump @typescript-eslint/parser from 8.51.0 to 8.52.0 by @dependabot\[bot\] in
  https://github.com/DevWizardHQ/laravel-react-permissions/pull/74
- build(deps-dev): bump @typescript-eslint/parser from 8.52.0 to 8.53.0 by @dependabot\[bot\] in
  https://github.com/DevWizardHQ/laravel-react-permissions/pull/76
- build(deps-dev): bump @types/react from 19.2.7 to 19.2.8 by @dependabot\[bot\] in
  https://github.com/DevWizardHQ/laravel-react-permissions/pull/78
- build(deps-dev): bump @typescript-eslint/eslint-plugin from 8.50.1 to 8.53.0 by @dependabot\[bot\]
  in https://github.com/DevWizardHQ/laravel-react-permissions/pull/77
- build(deps-dev): bump @typescript-eslint/eslint-plugin from 8.53.0 to 8.53.1 by @dependabot\[bot\]
  in https://github.com/DevWizardHQ/laravel-react-permissions/pull/79
- build(deps-dev): bump prettier from 3.6.2 to 3.8.0 by @dependabot\[bot\] in
  https://github.com/DevWizardHQ/laravel-react-permissions/pull/80
- build(deps-dev): bump @typescript-eslint/parser from 8.53.0 to 8.53.1 by @dependabot\[bot\] in
  https://github.com/DevWizardHQ/laravel-react-permissions/pull/81
- build(deps-dev): bump @testing-library/react from 16.3.1 to 16.3.2 by @dependabot\[bot\] in
  https://github.com/DevWizardHQ/laravel-react-permissions/pull/82
- build(deps-dev): bump prettier from 3.8.0 to 3.8.1 by @dependabot\[bot\] in
  https://github.com/DevWizardHQ/laravel-react-permissions/pull/83
- build(deps-dev): bump @typescript-eslint/eslint-plugin from 8.53.1 to 8.54.0 by @dependabot\[bot\]
  in https://github.com/DevWizardHQ/laravel-react-permissions/pull/84
- build(deps-dev): bump @types/react from 19.2.8 to 19.2.9 by @dependabot\[bot\] in
  https://github.com/DevWizardHQ/laravel-react-permissions/pull/87
- build(deps-dev): bump @types/react from 19.2.9 to 19.2.10 by @dependabot\[bot\] in
  https://github.com/DevWizardHQ/laravel-react-permissions/pull/89
- build(deps-dev): bump @typescript-eslint/parser from 8.54.0 to 8.55.0 by @dependabot\[bot\] in
  https://github.com/DevWizardHQ/laravel-react-permissions/pull/90
- build(deps-dev): bump @typescript-eslint/eslint-plugin from 8.54.0 to 8.55.0 by @dependabot\[bot\]
  in https://github.com/DevWizardHQ/laravel-react-permissions/pull/92
- build(deps-dev): bump @types/react from 19.2.10 to 19.2.14 by @dependabot\[bot\] in
  https://github.com/DevWizardHQ/laravel-react-permissions/pull/94
- build(deps-dev): bump @typescript-eslint/parser from 8.55.0 to 8.56.0 by @dependabot\[bot\] in
  https://github.com/DevWizardHQ/laravel-react-permissions/pull/95
- build(deps-dev): bump @typescript-eslint/eslint-plugin from 8.55.0 to 8.56.1 by @dependabot\[bot\]
  in https://github.com/DevWizardHQ/laravel-react-permissions/pull/97
- build(deps-dev): bump @typescript-eslint/eslint-plugin from 8.56.1 to 8.57.0 by @dependabot\[bot\]
  in https://github.com/DevWizardHQ/laravel-react-permissions/pull/101
- build(deps-dev): bump @typescript-eslint/parser from 8.56.1 to 8.57.0 by @dependabot\[bot\] in
  https://github.com/DevWizardHQ/laravel-react-permissions/pull/102
- build(deps-dev): bump jest from 30.2.0 to 30.3.0 by @dependabot\[bot\] in
  https://github.com/DevWizardHQ/laravel-react-permissions/pull/104
- build(deps-dev): bump @typescript-eslint/eslint-plugin from 8.57.0 to 8.57.1 by @dependabot\[bot\]
  in https://github.com/DevWizardHQ/laravel-react-permissions/pull/105
- build(deps): bump stefanzweifel/git-auto-commit-action from 6 to 7 by @dependabot\[bot\] in
  https://github.com/DevWizardHQ/laravel-react-permissions/pull/37
- build(deps): bump actions/setup-node from 5 to 6 by @dependabot\[bot\] in
  https://github.com/DevWizardHQ/laravel-react-permissions/pull/43
- build(deps-dev): bump eslint-plugin-react-hooks from 5.2.0 to 7.0.1 by @dependabot\[bot\] in
  https://github.com/DevWizardHQ/laravel-react-permissions/pull/47
- build(deps): bump actions/checkout from 5 to 6 by @dependabot\[bot\] in
  https://github.com/DevWizardHQ/laravel-react-permissions/pull/58
- build(deps-dev): bump eslint from 9.39.2 to 10.0.3 by @dependabot\[bot\] in
  https://github.com/DevWizardHQ/laravel-react-permissions/pull/103
- build(deps): bump dependabot/fetch-metadata from 2.5.0 to 3.0.0 by @dependabot\[bot\] in
  https://github.com/DevWizardHQ/laravel-react-permissions/pull/108
- build(deps-dev): bump @typescript-eslint/parser from 8.57.0 to 8.57.1 by @dependabot\[bot\] in
  https://github.com/DevWizardHQ/laravel-react-permissions/pull/106
- build(deps-dev): bump jest-environment-jsdom from 30.2.0 to 30.3.0 by @dependabot\[bot\] in
  https://github.com/DevWizardHQ/laravel-react-permissions/pull/107
- build(deps-dev): bump globals from 16.5.0 to 17.4.0 by @dependabot\[bot\] in
  https://github.com/DevWizardHQ/laravel-react-permissions/pull/100
- fix: enable code quality workflow on pull requests by @iqbalhasandev in
  https://github.com/DevWizardHQ/laravel-react-permissions/pull/110
- chore: update npm dependencies by @iqbalhasandev in
  https://github.com/DevWizardHQ/laravel-react-permissions/pull/109
- fix: resolve npm peer dependency conflict blocking CI by @iqbalhasandev in
  https://github.com/DevWizardHQ/laravel-react-permissions/pull/111
- chore: release v1.2.0 by @iqbalhasandev in
  https://github.com/DevWizardHQ/laravel-react-permissions/pull/112

**Full Changelog**: https://github.com/DevWizardHQ/laravel-react-permissions/compare/v1.1.4...v1.2.0

## v1.1.5 - 2025-01-27

### Fixed

- **Critical Fix**: Fixed `ReferenceError: all is not defined` error when using hyphenated
  permission names in expressions
- Fixed regex word boundary issue that prevented proper matching of permissions containing hyphens
  (e.g., `view-all`, `user-profile.edit`)
- Permission expressions like `visitor.request.view-all||visitor.request.view-department` now work
  correctly

### Added

- Comprehensive test suite for hyphenated permissions covering various edge cases
- Support for complex nested expressions with hyphenated permission names
- Better handling of mixed permission types (hyphenated and non-hyphenated)

### Technical Details

- Updated `evaluatePermissionExpression` function to use word boundaries only for non-hyphenated
  permissions
- Hyphenated permissions now use simple regex matching instead of word boundaries
- Maintains backward compatibility with existing non-hyphenated permissions

## v1.1.4 - 2025-09-25

### What's Changed

- fix: double pipe issue by @iqbalhasandev in
  https://github.com/DevWizardHQ/laravel-react-permissions/pull/23

**Full Changelog**: https://github.com/DevWizardHQ/laravel-react-permissions/compare/v1.1.3...v1.1.4

## v1.1.3 - 2025-01-27

### Fixed

- **Logical operators without spaces**: Fixed issue where logical operators (`||`, `&&`, `|`, `&`)
  were not working when used without spaces around them (e.g.,
  `properties.view-all||properties.view-own`)
- **Permission names with hyphens**: Updated regex pattern to properly support permission names
  containing hyphens (e.g., `properties.view-all`, `user-profile.edit`)
- **Operator normalization**: Improved operator normalization logic to prevent double replacement
  issues

### Added

- **Comprehensive test coverage**: Added extensive test suite for logical operators without spaces,
  covering various edge cases and scenarios
- **Hyphenated permission support**: Full support for permission names with hyphens in logical
  expressions

### Technical Details

- Updated regex pattern from `[a-zA-Z0-9_.*?]*` to `[a-zA-Z0-9_.*?-]*` to include hyphens
- Fixed operator normalization using negative lookbehind to prevent double replacement
- Added 12 new test cases covering no-spaces scenarios, hyphenated permissions, and edge cases

## v1.1.2 - 2025-09-19

### What's Changed

- build(deps-dev): bump jest-environment-jsdom from 30.1.1 to 30.1.2 by @dependabot\[bot\] in
  https://github.com/DevWizardHQ/laravel-react-permissions/pull/3
- build(deps-dev): bump jest from 30.1.1 to 30.1.2 by @dependabot\[bot\] in
  https://github.com/DevWizardHQ/laravel-react-permissions/pull/4
- build(deps-dev): bump eslint from 9.34.0 to 9.35.0 by @dependabot\[bot\] in
  https://github.com/DevWizardHQ/laravel-react-permissions/pull/6
- build(deps-dev): bump @typescript-eslint/eslint-plugin from 8.41.0 to 8.43.0 by @dependabot\[bot\]
  in https://github.com/DevWizardHQ/laravel-react-permissions/pull/8
- build(deps-dev): bump @typescript-eslint/parser from 8.41.0 to 8.43.0 by @dependabot\[bot\] in
  https://github.com/DevWizardHQ/laravel-react-permissions/pull/9
- build(deps-dev): bump jest from 30.1.2 to 30.1.3 by @dependabot\[bot\] in
  https://github.com/DevWizardHQ/laravel-react-permissions/pull/7
- build(deps-dev): bump @typescript-eslint/eslint-plugin from 8.43.0 to 8.44.0 by @dependabot\[bot\]
  in https://github.com/DevWizardHQ/laravel-react-permissions/pull/10
- build(deps-dev): bump ts-jest from 29.4.1 to 29.4.2 by @dependabot\[bot\] in
  https://github.com/DevWizardHQ/laravel-react-permissions/pull/11
- build(deps-dev): bump @types/react from 19.1.12 to 19.1.13 by @dependabot\[bot\] in
  https://github.com/DevWizardHQ/laravel-react-permissions/pull/12
- build(deps-dev): bump globals from 16.3.0 to 16.4.0 by @dependabot\[bot\] in
  https://github.com/DevWizardHQ/laravel-react-permissions/pull/14
- fix: Wildcard pattern matching fails when userPermissions array is empty by @iqbalhasandev in
  https://github.com/DevWizardHQ/laravel-react-permissions/pull/16
- build(deps): bump actions/setup-node from 4 to 5 by @dependabot\[bot\] in
  https://github.com/DevWizardHQ/laravel-react-permissions/pull/5

**Full Changelog**: https://github.com/DevWizardHQ/laravel-react-permissions/compare/v1.1.1...v1.1.2

## v1.1.1 - 2025-08-31

### What's Changed

- Fix: Improve TypeScript import suggestions and module exports by @iqbalhasandev in
  https://github.com/DevWizardHQ/laravel-react-permissions/pull/2

### New Contributors

- @iqbalhasandev made their first contribution in
  https://github.com/DevWizardHQ/laravel-react-permissions/pull/2

**Full Changelog**: https://github.com/DevWizardHQ/laravel-react-permissions/compare/v1.1.0...v1.1.1

## 0.1.0 - 2025-08-31

##### Added

- Initial release of @devwizard/laravel-react-permissions
- Core `<Can>` component for conditional rendering
- `usePermissions` hook for programmatic permission checking
- `withPermission` HOC for component wrapping
- Advanced pattern matching with wildcards (`*`) and single chars (`?`)
- Boolean logic support with logical operators (`||`, `&&`, `|`, `&`)
- Custom permissions array support
- Expression validation and safe evaluation
- Full TypeScript support with type definitions
- Comprehensive documentation and examples
- Laravel Spatie Permission integration
- Performance optimizations with memoization
- Zero-dependency architecture (only peer dependencies)

##### Features

- Pattern matching: `users.*`, `admin.?dit`
- Boolean expressions: `(users.* || posts.*) && admin.access`
- Custom permissions: Override auth with custom arrays
- Safe evaluation: Protected against code injection
- Laravel conventions: Follows `@can` directive patterns
- TypeScript: Complete type safety and IntelliSense

##### Documentation

- Complete setup guide
- Pattern matching examples
- API reference documentation
- Real-world usage scenarios
- Migration guide from other solutions

### What's Changed

- build(deps): bump actions/checkout from 4 to 5 by @dependabot\[bot\] in
  https://github.com/DevWizardHQ/laravel-react-permissions/pull/1

### New Contributors

- @dependabot\[bot\] made their first contribution in
  https://github.com/DevWizardHQ/laravel-react-permissions/pull/1

**Full Changelog**: https://github.com/DevWizardHQ/laravel-react-permissions/commits/0.1.0
