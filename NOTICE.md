# NOTICE

`alpm_pkg` (`Blood-Libs/alpm-pkg`) is an independent, clean-room pure Blood
implementation of the Arch Linux ALPM package metadata specifications:
`alpm-package-version(7)` / `alpm-pkgver(7)` / `vercmp(8)` (`alpm_pkg_vercmp`),
`PKGINFO(5)` (v1 & v2), `BUILDINFO(5)` (v1 & v2), `SRCINFO(5)`,
`alpm-package-relation(7)`, `alpm-sonamev1(7)`, `alpm-sonamev2(7)`, and
`alpm-architecture(7)`.

## Upstream References Studied

1. **Arch Linux ALPM Rust Project (`gitlab.archlinux.org/archlinux/alpm/alpm`)**
   - **Repository:** <https://gitlab.archlinux.org/archlinux/alpm/alpm>
   - **Homepage:** <https://alpm.archlinux.page>
   - **Original Authors / Copyright:** Arne Beer (`contact@arne.beer`), David Runge
     (`dvzrv@archlinux.org`), Jagoda Ślązak (`j-g00da@archlinux.org`), Orhun
     Parmaksız (`orhun@archlinux.org`), and Arch Linux ALPM contributors
   - **Original License:** `Apache-2.0 OR MIT`
   - **Crates.io Tarballs & Exact VCS SHAs (`.cargo_vcs_info.json`):**
     - `alpm-types` `0.14.0` (40K downloads): `7342c1d0b60633d646a87bc1ce53f8c28ea65f9b` (`path_in_vcs: "alpm-types"`)
     - `alpm-types` `0.13.0`: `3be9201b4a202c867dc409d7d324cde45f3fad8e` (`path_in_vcs: "alpm-types"`)
     - `alpm-pkginfo` `0.7.0`: `ef4d41bff6a438d45d366097912f2658934a2edc` (`path_in_vcs: "alpm-pkginfo"`)
     - `alpm-srcinfo` `0.7.0`: `10357184d43a847f02c5b933f0fe205c09dadb60` (`path_in_vcs: "alpm-srcinfo"`)
     - `alpm-buildinfo` `0.6.0`: `bb0a3b37435cbc0192f2951989f6ebed950b76b6` (`path_in_vcs: "alpm-buildinfo"`)
     - `alpm-parsers` `0.4.3`: `f6b0d760bc91c0c282e089da230a678ea15910f7` (`path_in_vcs: "alpm-parsers"`)

2. **Pacman / `libalpm` (`alpm_pkg_vercmp` / `rpmvercmp`)**
   - **Repository:** <https://gitlab.archlinux.org/pacman/pacman>
   - **Reference Specification:** `lib/libalpm/version.c` (`alpm_pkg_vercmp` / modified `rpmvercmp`) and `vercmp(8)`
   - **Original Authors / Copyright:** Pacman Development Team (`pacman-dev@lists.archlinux.org`)
   - **Original License:** `GPL-2.0-or-later` (studied strictly as behavioral specification; no source code copied)

## Specifications Implemented

- **`alpm-package-version(7)` / `alpm-pkgver(7)` / `alpm-epoch(7)` / `alpm-pkgrel(7)`:**
  - `[epoch:]pkgver[-pkgrel]` strict validation, zero-allocation `AlpmVersionView`
    (48-byte `@derive(Copy)`), arbitrary-length numeric segment comparison ignoring
    leading zeros without overflow or heap allocation, pre-release alphabetic
    sub-segment ordering (`1.0a < 1.0b < 1.0beta < 1.0p < 1.0pre < 1.0rc < 1.0 < 1.0.a < 1.0.1`),
    delimiter-count precedence (`1..0 > 1.2`), trailing-delimiter handling, and
    `pkgrel` sub-release ordering (`1 < 1.0 < 1.1 < 1.2 < 1.10 < 2`).
- **`PKGINFO(5)` (v1 & v2) and `BUILDINFO(5)` (v1 & v2):**
  - Strict `key = value` parsing with `#` comments, single-occurrence scalar
    enforcement, repeatable dependency/relation/soname/license/group/backup/xdata
    fields, automatic v1/v2 schema detection (`xdata = pkgtype=...`), zero-allocation
    SIMD streaming scanner & bundle folder, and canonical writers.
- **`SRCINFO(5)`:**
  - `pkgbase` + 1..N `pkgname` sections, architecture-specific keys
    (`depends_x86_64`, `source_aarch64`, `sha256sums_x86_64_v3`, etc.), split-package
    inheritance with explicit override & empty-value clearing (`key =`), and
    canonical `makepkg`-compatible writer.
- **`alpm-package-relation(7)`, `alpm-sonamev1(7)`, `alpm-sonamev2(7)`, `alpm-architecture(7)`:**
  - Version requirements (`<`, `<=`, `=`, `>=`, `>`) with satisfaction & set
    intersection checks, optional dependency `:` disambiguation, ELF sonames v1/v2,
    and all Arch Linux system architectures plus `any`.

This repository contains no code copied verbatim from any upstream Rust or C project;
all Blood source files are original clean-room implementations written in Blood
`v0.0.26` and licensed under the Apache License, Version 2.0 (see `LICENSE`).
