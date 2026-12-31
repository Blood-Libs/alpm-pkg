# Changelog

All notable changes to `alpm_pkg` (`Blood-Libs/alpm-pkg`) are documented here.

## [0.1.0] - 2026-12-31

### Added
- **Spans, Positions & Error Taxonomy (`error.blood`):** `@derive(Copy, Eq, Show)`
  `Span`, 1-based `Position`, lazy `position_at`, ASCII case-insensitive helpers,
  `VersionErrorKind`, `RelationErrorKind`, `SyntaxErrorKind`, and `AlpmError` with
  structured byte offsets and human-readable `.message()`.
- **Zero-Alloc ALPM Version & `vercmp` Engine (`version.blood`):** Compact 48-byte
  `@derive(Copy)` `AlpmVersionView` and 24-byte `PkgRelView`, strict parsers
  (`parse_version_view`, `parse_version_view_span`, `parse_full_version_view`,
  `parse_pkgrel_view_span`), official `alpm_pkg_vercmp` (`vercmp_pkgver_bytes`,
  `vercmp_views`, `vercmp_str`, `vercmp_i8`) plus strict total-order
  `cmp_version_views_strict`, zero-alloc arbitrary-length numeric segment comparison
  ignoring leading zeros (no `usize` overflow even on 40+ digit runs or 32-bit
  `wasm32`), zero-alloc `format_version_into`, and owned `AlpmVersion` — all
  view-based hot paths proven under `@budget(max_heap_allocs: 0)`.
- **Package Relations, Optional Dependencies, Sonames & Architectures (`relations.blood`):**
  Zero-alloc views and owned types for `Architecture` (`any` + 15 known Arch Linux
  CPU architectures + custom), `VersionOp` (`<`, `<=`, `=`, `>=`, `>`),
  `VersionRequirement` (`is_satisfied_by`, `is_intersection`), `PackageRelation`,
  `OptionalDependency` (with official `:` epoch-vs-description disambiguation),
  `SonameV1` (`Basic`, `Unversioned`, `Explicit`), `SonameV2` (`<prefix>:<soname>`),
  `RelationOrSoname`, `Packager` (`Name <email>`), `ExtraDataEntry`, `PackageType`,
  and validators for `Name`, `Url`, `RelativeFilePath`, `AbsolutePath`, `BuildDate`,
  `InstalledSize`, and 64-hex SHA-256 checksums.
- **Zero-Alloc SIMD Streaming Scanner & Bundle Folder (`stream.blood`):**
  `@derive(Copy)` `KvLineSpan` (48 bytes), `PkgInfoLineIter`, `PkgInfoSchema`,
  `PkgInfoSummary`, `scan_pkginfo_summary`, `fold_pkginfo_stream`, and
  `fold_pkginfo_bundle_counted` (for `"ALP1"` multi-package bundles) powered by SIMD
  `std.bytes.find_byte` and `std.bytes.is_valid_utf8`, all proven under
  `@budget(max_heap_allocs: 0)`.
- **Owned `.PKGINFO` v1/v2 & `.BUILDINFO` v1/v2 DOM + Writers (`pkginfo.blood`):**
  Strict schema parsers (`PkgInfo.parse_str`, `BuildInfo.parse_str`), `PackageDescription`
  whitespace normalization, `PkgInfo.fold_fnv1a` differential helper, and canonical
  `PkgInfoWriter` / `BuildInfoWriter` with exact idempotent round-trip.
- **`.SRCINFO` Streaming Scanner, Split-Package Resolver & Writer (`srcinfo.blood`):**
  Zero-alloc `SrcInfoLineIter` / `scan_srcinfo_summary` (`@budget(max_heap_allocs: 0)`),
  architecture-suffix key splitting (`depends_x86_64`, `source_aarch64`,
  `sha256sums_x86_64_v3`), owned `SrcInfo` DOM with `OverrideState` (`Inherit`,
  `Clear`, `Set`), `SrcInfo.resolve_package(name, arch)` inheritance merger, and
  canonical `SrcInfoWriter`.
- **Verification Suite:** 52 tests across `version_relations_tests.blood` and
  `pkginfo_srcinfo_tests.blood` covering all official `pacman`/`alpm-types` `vercmp`
  vectors, pre-release chains, epochs, `pkgrel` sub-releases, 40+ digit numbers,
  `.PKGINFO` v1/v2, `.BUILDINFO` v1/v2, `.SRCINFO` split packages & architecture
  overrides, writer round-trips, `@budget(max_heap_allocs: 0)` proofs, differential
  FNV-1a streaming-vs-owned parity, `std.Tape` total-order axioms & round-trip
  properties, and arbitrary-byte zero-trap fuzzing.
