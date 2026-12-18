# Changelog

## 1.0.6 - 2026-12-18

- Development and build dependencies moved to fixed releases: `cross-spawn` 7.1.2 (CVE-2026-137197, CVE-2026-137198), `glob` 14.0.9 (CVE-2026-137196), `minimatch` 11.0.18 (CVE-2026-140006, CVE-2026-140008).
- CI and release builds run on the Node.js 24.24.0 security release (Node.js 22 and 26 lanes moved to 22.24.0 and 26.15.1 where tested).
- `npm audit` of the development install reports 0 vulnerabilities (previously 7).

## 1.0.5 - 2026-11-04

- Correct the current package version and installation examples in the published README.
- Reject stale README version claims in the packed artifact before npm publication.

## 1.0.4 - 2026-11-04

- Update development dependency overrides for current security fixes.
- Use patched Node.js tooling and validate release metadata against the package manifest.

## [1.0.1] - 2026-09-28

- Organize package documentation, preserve API and migration examples, and add Stackline community links.
- Improve package discovery keywords with precise domain terms and `stackline`.
- Pin GitHub Actions release tooling and require an explicit missing-version response before publication.


## 1.0.0 - 2026-08-29

- Preserve the callable ES5 CommonJS, strict wrapper, public state, return
  identity, re-entry, throw, deep-entry, and ordinary decoration behavior of
  `once@1.4.0`.
- Restore the documented `once.proto()` export from the signed, unpublished
  upstream v1.4.1 tag.
- Prevent input decorations named `called`, `value`, or `onceError` from
  suppressing a first call or corrupting wrapper state.
- Preserve enumerable `__proto__` as own data rather than changing the
  wrapper's prototype.
- Internalize the bounded `wrappy@1.0.2` behavior and remove the runtime
  dependency.
- Add TypeScript 3.9/current declarations, ESM interop, browser, runtime,
  differential, packed alias-consumer, package-quality, audit, license, SBOM,
  and release-artifact gates.
