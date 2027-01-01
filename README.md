# `alpm_pkg` — Pure Blood Zero-Alloc Arch Linux ALPM (`vercmp`, `.PKGINFO`, `.BUILDINFO`, `.SRCINFO`) Library

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/alpm-pkg/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/alpm-pkg/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-apache2.svg" alt="Apache-2.0"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/alpm-pkg@v0.1.0 --name alpm_pkg`
> **Docs & Benchmarks:** [blood-libs.github.io/alpm-pkg/](https://blood-libs.github.io/alpm-pkg/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Data, Formats & Docs

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.266 ms | 6.792 ms | **Blood 25.57× faster** |
| WASM32 `Oz` gz | 12.8 KiB | 247.7 KiB | -95% |
| Native ELF / RSS | 178.7 KiB / 1900 KiB | 1236.5 KiB / 3328 KiB | -86% ELF |
| LLVM Tests | 52/52 passed (1.03s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, sans-I/O, zero-allocation **Arch Linux ALPM** package metadata and
versioning library in pure **Blood `v0.0.26`**, covering **`vercmp`**
(`alpm_pkg_vercmp`), **`.PKGINFO` v1/v2**, **`.BUILDINFO` v1/v2**, **`.SRCINFO`**
(with split packages & architecture-specific overrides), **package relations**,
and **ELF sonames (v1/v2)** with semantic parity against the official Arch Linux
ALPM Rust crates ([`alpm-types` `0.14.0`/`0.13.0`, `alpm-pkginfo` `0.7.0`,
`alpm-srcinfo` `0.7.0`, `alpm-buildinfo` `0.6.0`](https://gitlab.archlinux.org/archlinux/alpm/alpm))
and `libalpm`/`pacman`.

## Capabilities & Scope

- **Zero-Allocation ALPM Version & `vercmp` Engine (`version.blood`):**
  - Compact 48-byte `@derive(Copy)` `AlpmVersionView` (`[epoch:]pkgver[-pkgrel]`)
    and 24-byte `PkgRelView` (`major[.minor]`), plus owned `AlpmVersion`.
  - Exact official `alpm_pkg_vercmp` (`vercmp_pkgver_bytes`, `vercmp_views`,
    `vercmp_str`, `vercmp_i8`) plus strict total-order `cmp_version_views_strict`:
    - Implicit `epoch = 0`, delimiter-count precedence (`1..0 > 1.2`), trailing
      delimiters (`1.0 < 1.0. < 1.0.0`, `1.0.. == 1.0.`, `1.0. > 1.0.alpha.0`),
      alphabetic pre-release sub-segments (`1.0a < 1.0b < 1.0beta < 1.0p < 1.0pre < 1.0rc < 1.0 < 1.0.a < 1.0.1`),
      and `pkgrel` sub-releases (`1 < 1.0 < 1.1 < 1.2 < 1.10 < 2`).
    - Arbitrary-length numeric comparison ignoring leading zeros with **0 heap
      allocations** and **no `usize` overflow** (unlike 32-bit `usize::from_str`
      in `wasm32`).
  - Zero-allocation `format_version_into` and `AlpmVersion.to_str` round-trip.
- **Zero-Allocation SIMD `.PKGINFO` & `.BUILDINFO` Streaming (`stream.blood`):**
  - `@derive(Copy)` `PkgInfoLineIter` and `KvLineSpan`, `scan_pkginfo_summary`,
    `fold_pkginfo_stream`, and `fold_pkginfo_bundle_counted` (for `"ALP1"`
    multi-package bundles) powered by SIMD `std.bytes.find_byte` and
    `std.bytes.is_valid_utf8`, all proven at `@budget(max_heap_allocs: 0)`.
- **Owned `.PKGINFO` v1/v2 & `.BUILDINFO` v1/v2 DOM + Writers (`pkginfo.blood`):**
  - Auto-detects `.PKGINFO` v1 vs v2 (`xdata = pkgtype=pkg|split|debug|src`),
    validates all required scalars (`pkgname`, `pkgbase`, `pkgver`, `pkgdesc`,
    `url`, `builddate`, `packager`, `size`, `arch`), rejects duplicate scalars
    and unknown keys, validates all repeatable fields (`depend`, `optdepend`,
    `makedepend`, `checkdepend`, `conflict`, `provides`, `replaces`, `backup`,
    `license`, `group`, `xdata`), and normalizes `pkgdesc` whitespace.
  - Full `.BUILDINFO` v1 & v2 parser (`format = 1|2`, 64-hex `pkgbuild_sha256sum`,
    absolute `builddir`/`startdir`, `buildtool`, `buildtoolver`, `buildenv`,
    `options`, `installed`) and canonical `PkgInfoWriter` / `BuildInfoWriter`.
- **`.SRCINFO` Streaming, Split Packages & Architecture Overrides (`srcinfo.blood`):**
  - Zero-allocation `SrcInfoLineIter` and `scan_srcinfo_summary`
    (`@budget(max_heap_allocs: 0)`).
  - Full `pkgbase` + 1..N `pkgname` DOM supporting architecture-specific keys
    (`depends_x86_64`, `source_aarch64`, `sha256sums_x86_64_v3`, etc.),
    split-package inheritance, explicit overrides, empty-value clears (`\tdepends =`),
    `SrcInfo.resolve_package(name, arch)`, and canonical `SrcInfoWriter`.
- **Package Relations, Optional Dependencies, Sonames & Architectures (`relations.blood`):**
  - Zero-alloc views and owned types for `PackageRelation`, `VersionRequirement`
    (`is_satisfied_by`, `is_intersection`), `OptionalDependency` (with official `:`
    epoch-vs-description disambiguation), `SonameV1` (`libfoo.so`, `libfoo.so=2-64`,
    `libfoo.so=libfoo.so-64`), `SonameV2` (`lib:libfoo.so.2`), `RelationOrSoname`,
    and `Architecture` (`any`, `x86_64`, `aarch64`, `x86_64_v3`, `riscv64`, etc.).

## Design Highlights

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, **0
  external dependencies** (`std` only) — compiles identically on native LLVM,
  BIR VM, and freestanding `wasm32-unknown-unknown` (`0` host imports).
- **Proven zero-allocation hot paths:** `parse_version_view`,
  `parse_full_version_view`, `vercmp_pkgver_bytes`, `vercmp_views`, `vercmp_str`,
  `format_version_into`, `parse_relation_view`, `PackageRelationView.satisfied_by`,
  `parse_optdepend_view_span`, `parse_relation_or_soname_view_span`,
  `PkgInfoLineIter`, `scan_pkginfo_summary`, `fold_pkginfo_stream`,
  `fold_pkginfo_bundle_counted`, and `scan_srcinfo_summary` all pass
  `@budget(max_heap_allocs: 0)` verification in the Blood BIR VM.
- **Property-tested & fuzz-hardened:** 52 tests covering official `pacman` /
  `alpm-types` `vercmp` chains, `.PKGINFO` v1/v2, `.BUILDINFO` v1/v2, `.SRCINFO`
  split packages & architecture overrides, canonical writer round-trips,
  differential FNV-1a streaming-vs-owned verification, `std.Tape` total-order
  axioms & round-trip properties, and arbitrary-byte zero-trap fuzzing.

## Installation

Add `alpm_pkg` to your `package.blood`:

```blood
Package {
    name: "my_arch_tool"
    src: "."
    deps: [
        Dep { name: "alpm_pkg", git: "https://github.com/Blood-Libs/alpm-pkg", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Zero-Allocation Official `vercmp` (`@budget(max_heap_allocs: 0)`)

```blood
assert alpm_pkg.vercmp_str("1.0a", "1.0b")? == .Less
assert alpm_pkg.vercmp_str("1.0beta", "1.0rc")? == .Less
assert alpm_pkg.vercmp_str("1.0rc", "1.0")? == .Less
assert alpm_pkg.vercmp_str("1.0", "1.0.a")? == .Less
assert alpm_pkg.vercmp_str("1.0-1.2", "1.0-1.10")? == .Less
assert alpm_pkg.vercmp_str("01.00-1", "1.0-1")? == .Equal
assert alpm_pkg.vercmp_str("1.0-1", "1:0.1-1")? == .Less

let v: alpm_pkg.AlpmVersionView = alpm_pkg.parse_full_version_view("1:2.4.0rc1-1.2")?
assert v.epoch() == .Some(1u64)
assert v.pkgrel_major_val == 1u64
assert v.pkgrel_minor_val == 2u64
```

### `.PKGINFO` v2 Parsing, Streaming & `.SRCINFO` Split Packages

```blood
let raw: str = """
# Generated by makepkg 7.0.0
pkgname = example-cli
pkgbase = example
xdata = pkgtype=split
pkgver = 1:2.4.0-1.2
pkgdesc = Fast Arch Linux metadata utility
url = https://example.org/packages/example-cli
builddate = 1735689600
packager = Arch Release Bot <builder@example.org>
size = 262144
arch = x86_64
license = Apache-2.0
depend = glibc>=2.39
depend = libssl.so=3-64
optdepend = jq: structured JSON inspection
"""

let pkg: alpm_pkg.PkgInfo = alpm_pkg.PkgInfo.parse_str(raw)?
assert pkg.is_v2()
assert pkg.pkg_type() == .Some(.Split)

// Zero-allocation streaming scan over raw bytes:
let summary: alpm_pkg.PkgInfoSummary = alpm_pkg.scan_pkginfo_summary(raw)?
assert summary.schema == .V2
assert summary.depend_count == 2u64
```

## Parity & Coverage vs Upstream ALPM Crates

| Capability | Official ALPM Crates (`alpm-types 0.14` / `alpm-pkginfo 0.7` / `alpm-srcinfo 0.7` / `alpm-buildinfo 0.6`) | `alpm_pkg` `v0.1.0` |
|---|---|---|
| `[epoch:]pkgver[-pkgrel]` parsing & validation | `winnow` parsers (`Version`, `FullVersion`, `PackageRelease`) | Strict zero-alloc `AlpmVersionView` (48B `@derive(Copy)`) + owned `AlpmVersion` |
| `alpm_pkg_vercmp` (`vercmp`) comparison | `VersionSegments` + `usize::from_str` (panics > `u32::MAX` on `wasm32`) | Zero-alloc arbitrary-length digit scan (0 overflow on 40+ digits & `wasm32`) |
| `PackageRelation`, `VersionRequirement` (`is_satisfied_by`, `is_intersection`) | Yes (`alpm-types`) | Yes (both zero-alloc view and owned) |
| `OptionalDependency` (`:` epoch vs description disambiguation) | Yes (`alpm-types`) | Yes (zero-alloc view and owned) |
| `SonameV1`, `SonameV2`, `RelationOrSoname`, `Architecture` | Yes (`alpm-types`) | Yes (zero-alloc views and owned) |
| `.PKGINFO` v1 & v2 parser + canonical writer | `alpm-pkginfo` (`serde` + `custom_ini`) | Zero-alloc SIMD streaming + owned `PkgInfo` + `PkgInfoWriter` |
| `.BUILDINFO` v1 & v2 parser + canonical writer | `alpm-buildinfo` (`serde` + `custom_ini`) | Owned `BuildInfo` (v1/v2) + `BuildInfoWriter` |
| `.SRCINFO` split packages + `_<arch>` overrides + inheritance | `alpm-srcinfo` (`SourceInfoV1`, `MergedPackage`) | Zero-alloc `scan_srcinfo_summary` + owned `SrcInfo` + `resolve_package` + `SrcInfoWriter` |
| Zero-alloc streaming (`@budget(max_heap_allocs: 0)`) | No (`BTreeMap` / `HashMap` / `String` / `Vec` per file) | Yes (all views, `vercmp`, `PkgInfoLineIter`, `scan_pkginfo_summary`, `fold_pkginfo_stream`, `fold_pkginfo_bundle_counted`, `scan_srcinfo_summary`) |

## Known Limitations

- `alpm_pkg` is intentionally **sans-I/O** (`caps: []`, `0 unsafe`): reading
  compressed `.pkg.tar.zst` archives, verifying OpenPGP signatures, and running
  `makepkg` / `PKGBUILD` shell scripts are left to the host application.
- `license` values are preserved verbatim without embedding the full SPDX
  license-list table (~600 identifiers) to keep binary and `wasm32` footprint
  minimal.
- `url` validation enforces RFC 3986 ASCII scheme + non-whitespace characters
  without performing IDNA Punycode normalization.
- `.MTREE` and sync repository database (`desc`/`files`) formats are outside
  `v0.1.0` scope.

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `alpm-pkginfo` 0.7.0 + `alpm-types` 0.13.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`1016522871050767866`), ABBA interleaving, and `5×` liveness gates. Full harness and all 270 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 262-alpm-pkg Benchmark Workload (Arch Linux `.PKGINFO` v1/v2 Parsing & `vercmp` Comparison)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.266 ms/call | 6.792 ms/call | **Blood 25.57× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1900 KiB | 3328 KiB | -43% |
| **Native ELF binary** (stripped release) | 178.7 KiB | 1236.5 KiB | -86% |
| **Release build time** (cold) | 2.6s | 21.5s | 8.3× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.372 ms/call | 14.017 ms/call | **Blood 37.69× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 46.7 KiB / **15.9 KiB** | 843.0 KiB / 291.8 KiB | -95% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 28.1 KiB / **12.8 KiB** | 595.1 KiB / 247.7 KiB | -95% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=52 executed=52 passed=52 failed=0 skipped=0 refused=0` (1.03s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 25.57× faster natively** (`0.266 ms` vs `6.792 ms`) and **Blood is 37.69× faster in WASM32** (-95% `Oz` gz), with `0 unsafe`, `caps: []`, -86% native ELF, and -43% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## Credits & License

Licensed under the **Apache License, Version 2.0** (see [`LICENSE`](LICENSE)).
See [`NOTICE.md`](NOTICE.md) for upstream attribution (Arch Linux ALPM Rust
crates and `libalpm`/`pacman`).
