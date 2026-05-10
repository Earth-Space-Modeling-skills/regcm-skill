---
name: regcm
description: >
  Progressive-disclosure skill for RegCM, the ICTP Regional Climate
  Model. Hydrostatic and non-hydrostatic compressible regional model
  used worldwide for downscaling, regional climate change projections,
  CORDEX experiments, and air-quality applications. Covers the
  autotools build, the regcm.in namelist, the input data preprocessor,
  the User Guide / Reference Manual / Developer Guide that ship with
  the source, and the standard CORDEX workflow.
version: 0.1.0-scaffold
tags:
  - earth-science
  - regional-climate
  - downscaling
  - cordex
  - regcm
  - ictp
  - fortran
  - mpi
---

# RegCM (ICTP Regional Climate Model) Guide

> **RegCM** = ICTP Regional Climate Model.
> Maintainer: International Centre for Theoretical Physics (ICTP), Earth System Physics section
> Source: https://github.com/ICTP-ESP/RegCM
> Docs: shipped with source under `Doc/` (UserGuide, ReferenceManual, DeveloperGuide)
> Website: https://www.ictp.it
> Skill author: Koutian Wu (ktwu01@gmail.com)
> Skill version: 0.1.0-scaffold

**What RegCM does:** Regional climate model that can run hydrostatic or non-hydrostatic compressible dynamics on a Lambert / Mercator / Polar / Rotated Mercator projection. Drives ocean and lake models, includes coupled chemistry (RegCM-Chem), supports CORDEX downscaling protocols. Widely used in developing countries through ICTP training programs.

**Who this skill is for:** Researchers downscaling a global model to a regional domain, running CORDEX experiments, doing regional climate change projections, or building a new regional configuration.

---

## Quick Decision Tree

```
"What do I need?"
│
├─ 🆕 What is RegCM and how is it different from WRF?
│  └─ Read: reference/overview.md
│
├─ 🛠️ Build with autotools (./configure → make)
│  └─ Read: reference/build.md
│
├─ 🌐 Domain setup (projection, resolution, vertical levels)
│  └─ Read: reference/domain-setup.md
│
├─ 📥 Input preprocessor (terrain, sst, icbc)
│  └─ Read: reference/preprocessor.md
│
├─ 📝 The regcm.in namelist
│  └─ Read: reference/namelist-regcm-in.md
│
├─ 🌍 CORDEX downscaling workflow
│  └─ Read: reference/cordex.md
│
└─ 🐛 Common build/run failures
   └─ Read: reference/debugging.md
```

---

## Repo Layout (verified from clone)

```
RegCM/
├── bootstrap.sh        # Autotools bootstrap helper
├── configure.ac        # Autotools configure
├── Makefile.am         # Autotools makefile
├── acinclude.m4
├── bin/                # Helper scripts
├── Doc/                # User Guide, Reference Manual, Developer Guide
├── doc/                # Same content; check both
├── external/           # Bundled externals
├── INSTALL             # Build instructions
├── LICENSE             # GPL
├── CITATION.cff
└── (additional source dirs)
```

`Doc/` and `doc/` both contain documentation, `UserGuide`, `ReferenceManual`, `DeveloperGuide`, and `README.namelist`. The `README.namelist` file is the canonical reference for `regcm.in`.

---

## Critical Rules

1. **Autotools is the only build path.** `./bootstrap.sh && ./configure && make`. CMake is not used.
2. **`README.namelist` (under `Doc/`) is your primary reference for `regcm.in`.** Read it before writing your namelist.
3. **Preprocessor is a separate executable chain.** You generate `DOMAIN.nc`, `SST.nc`, `ICBC.nc` files with the preprocessor, then run `regcm` with a namelist that points at them.
4. **Domain projection is set at preprocessor time, not run time.** Change projection → re-preprocess.
5. **For CORDEX**, follow the CORDEX experiment design (specific SST source, ICBC source, output variable list). RegCM has been a primary CORDEX participating model.

---

## Reference Index

| File | Topic |
|---|---|
| reference/overview.md | RegCM scope, vs WRF |
| reference/build.md | Autotools build |
| reference/domain-setup.md | Projection, resolution, vertical |
| reference/preprocessor.md | terrain, sst, icbc tools |
| reference/namelist-regcm-in.md | regcm.in walkthrough |
| reference/cordex.md | CORDEX downscaling protocol |
| reference/debugging.md | Common errors |

## Status

Scaffold (v0.1.0-scaffold). Layout verified against the cloned tree. Operational depth being filled in.
