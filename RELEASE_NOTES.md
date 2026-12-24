# Release notes (draft)

## 3.1.3

### Changes
- Development, CI and the release workflow use Node.js 26.15.1, which fixes CVE-2026-143945. No change to the published code.

## 3.1.2

### Changes
- The release workflow tests against ESLint 9 as well as ESLint 10 before publishing. No change to the published code.

## 3.1.1

### Changes
- The plugin is now developed and type-checked against ESLint 10. ESLint 9 stays supported and is still tested in CI. No behaviour change.

## 3.1.0

### Changes
- ESLint 10 is supported alongside ESLint 9. The `eslint` peer dependency range is now `^9.0.0 || ^10.0.0`.

## 3.0.7

### Changes
- The release job installs dependencies when the `node_modules` cache entry is missing. No change to the published code.

## 3.0.6

### Changes
- Publish through npm trusted publishing (OIDC) instead of a stored npm token. Releases now carry provenance attestations.

## 3.0.5

### Changes
- Declare `engines.node` as `20 || >=22`, the range the bundled `minimatch` 11 already requires.
- Run CI and releases on Node 26 and update the GitHub Actions used by the workflows.

## 3.0.3

### Changes
- Upgrade TypeScript to 6.0.3 and migrate `tsconfig.json` off options deprecated in TypeScript 6 (`baseUrl`, `moduleResolution: node`).

## 3.0.2

### Security
- Bump bundled `minimatch` to 11.0.10 (and its `brace-expansion`) and `uuid` to 14.0.3, clearing the advisories reported in #65.

### Changes
- `minimatch` 11 requires Node 20 or >= 22.
- Upgrade dev tooling: Jest 30, knip 6, commitlint 21, Rollup 4.69, `@typescript-eslint` 8.74.
- Remove the unusable `react-scripts` setup from the v9 example, which now only runs the linter.

## 3.0.0

### Breaking changes
- Drop ESLint v8 support; ESLint v9 flat config only.
- Remove default export; named exports only (`flatConfig`, `rules`).
- Remove legacy `traditional-config` entrypoint and v8 test suite.

### Changes
- Upgrade ESLint to v9.39.2 and align `@typescript-eslint` + TypeScript tooling.
- Add `tslib` for Rollup TypeScript builds.
- Update v9 RuleTester import to `eslint`.
- Internal typing cleanup and AST helper refactors (behavior unchanged).
