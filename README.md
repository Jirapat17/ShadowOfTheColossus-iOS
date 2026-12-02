# Shadow of the Colossus — iOS Port

An experimental, native iOS porting research project based on the publicly available
[ShadowOfTheColossus-PC](https://github.com/AjncSystem/ShadowOfTheColossus-PC)
codebase.

**Target device:** iPad Air 7 (Apple silicon / ARM64)  
**Target platform:** iOS / iPadOS  
**Goal:** reuse compatible upstream code and add iOS-specific platform support.

## Project status

This repository is at the **source-audit and feasibility stage**. It does not yet
contain a working iOS port, a game loader, an ARM64 recompiler, or a functioning
renderer. No successful iOS build is claimed.

## Technical direction

- Preserve upstream code and provenance; do not copy or modify upstream files until
  their exact revision, license, dependencies, and compatibility are audited.
- Separate reusable runtime code from platform-specific code.
- Investigate an ARM64-compatible execution strategy for the x86-64 game code.
- Evaluate Vulkan compatibility through MoltenVK before committing to a native Metal
  renderer. MoltenVK is a Vulkan-to-Metal portability layer, not a guarantee that all
  required Vulkan features are supported.
- Replace desktop-only windowing, input, audio, filesystem, threading, and build
  assumptions with iOS-compatible implementations where necessary.
- Keep copyrighted game executables, firmware, keys, and game assets out of this
  repository. Users must supply game data they are legally entitled to use.

## Repository layout

```text
docs/                  Architecture, source audit, and porting plan
platform/ios/          iOS platform abstraction (future implementation)
runtime/cpu_aot/       ARM64 AOT research and test harness (future)
runtime/loader/        Loader integration (future)
gpu/moltenvk/          Vulkan/MoltenVK integration experiments (future)
ios/                   iOS app shell (future)
tests/                 Isolated CPU, GPU, and platform tests
cmake/                 iOS toolchain and build configuration
```

## Build status

There is currently no supported build command. An iOS build requires an Apple
toolchain (Xcode on macOS, locally or on a macOS CI runner). An iPad alone cannot run
Xcode.

## Legal and licensing

This project is not affiliated with or endorsed by Sony Interactive Entertainment
or the original game's developers. The upstream project and each bundled dependency
retain their own licenses. Before incorporating upstream code, verify the applicable
license and all third-party notices. If GPL-covered code is incorporated into a
distributed derivative, comply with the applicable GPL obligations.

Do not commit game files, console firmware, encryption keys, or other copyrighted
materials that you do not have permission to distribute.

## Current milestone

**M0 — Source audit:** identify reusable components, platform assumptions,
architecture constraints, third-party dependencies, and license obligations before
implementing the iOS backend.

See [docs/PORTING_PLAN.md](docs/PORTING_PLAN.md) and
[docs/SOURCE_AUDIT.md](docs/SOURCE_AUDIT.md).
