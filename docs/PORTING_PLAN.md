# iOS Porting Plan

## Objective

Investigate whether the upstream Shadow of the Colossus PC port can be adapted to run natively on iPadOS, prioritizing reuse of compatible code while replacing desktop-only platform layers.

Target: iPad Air 7, Apple silicon (ARM64), iPadOS. Execution model: local/native execution; no cloud streaming.

This is a research and engineering plan, not a claim that the game currently runs on iOS.

## Non-goals

- Do not distribute the commercial game, game executable, firmware, encryption keys, or copyrighted game assets.
- Do not assume the PS4 executable can run directly on ARM64.
- Do not assume Vulkan calls or desktop libraries are automatically compatible with iOS.
- Do not begin large-scale upstream code changes before the source/dependency/license audit is complete.

## Architecture strategy

1. **Upstream provenance:** record the exact upstream repository URL, commit SHA, license, and imported files. Prefer a pinned upstream submodule or documented patch series over an untraceable copy.
2. **iOS app shell:** Swift/SwiftUI for app lifecycle, file selection, settings, and controller UI. Use a narrow C/Objective-C++ bridge to the native runtime.
3. **Platform abstraction:** provide iOS implementations for filesystem access, threads, synchronization, memory allocation, timing, audio, controller input, lifecycle, and memory-pressure handling.
4. **CPU execution:** audit x86-64 assumptions. Investigate static/AOT x86-64 to ARM64 translation, ABI, exceptions, syscalls, and relocations. Dynamic code generation is not assumed viable on iOS; verify Apple's code-signing and executable-memory constraints first.
5. **Graphics:** inventory exact Vulkan features/extensions and shaders. Prototype MoltenVK only if required features are supported. Otherwise estimate a native Metal backend.
6. **Audio/input:** map desktop audio and SDL/controller assumptions to AVAudioEngine and GameController after dependency review.

## Milestones and acceptance criteria

### M0 — Source and license audit (current)
- Pin upstream revision.
- Inventory source modules, build targets, platform APIs, dependencies, and licenses.
- Identify x86-64-only code and Vulkan feature requirements.
- Produce a reuse / adapt / replace matrix.

Exit: reviewed audit with concrete file paths and no unresolved license assumptions for proposed imported code.

### M1 — iOS toolchain and minimal native build
- Establish a macOS/Xcode build runner.
- Create a minimal ARM64 iOS C/C++ target and Swift app shell.
- Build a small static library and call it through a C-compatible interface.

Exit: signed simulator/device test build of the minimal app; no game runtime integration claimed.

### M2 — Platform and graphics feasibility
- Build a minimal Metal rendering test.
- Separately build a minimal MoltenVK test and exercise representative Vulkan features/shaders identified in M0.
- Test file access, threads, audio output, controller input, lifecycle, and memory pressure.

Exit: evidence-based choice between MoltenVK reuse and native Metal work.

### M3 — CPU translation proof of concept
- Select a legally usable AOT translation approach.
- Translate and execute a small, self-contained x86-64 test program on ARM64.
- Validate integer, floating-point, SIMD, calling-convention, relocation, and exception behavior.

Exit: repeatable correctness tests on an iOS-compatible ARM64 target. No claim of full PS4 executable compatibility.

### M4 — Runtime integration
- Port the minimum required platform interfaces.
- Integrate CPU translation, memory model, loader, and graphics backend incrementally.
- Add diagnostics and deterministic test cases.

Exit: runtime can load a permitted test executable and pass defined subsystem tests.

### M5 — Game boot and compatibility
- Test with game data the user is legally entitled to use.
- Diagnose boot failures by subsystem.
- Measure frame time, memory, thermal behavior, and battery use.

Exit: reproducible boot and gameplay tests on target iPad, with known limitations documented.

## Build environment

iOS builds require Xcode and Apple's SDKs on macOS, locally or on a macOS CI runner. The iPad can manage the repository and review results, but cannot run Xcode itself. CI configuration will be added after the minimal project and signing requirements are understood.

## Risk register

| Risk | Impact | Mitigation |
|---|---|---|
| x86-64 to ARM64 translation complexity | Critical | Prove a small AOT test before runtime work |
| iOS executable-memory/code-signing limits | Critical | Prefer offline AOT; verify policy and implementation |
| Vulkan feature mismatch in MoltenVK | High | Feature inventory and isolated GPU prototype |
| Desktop-only APIs and dependencies | High | Build an explicit platform abstraction |
| iOS memory/thermal constraints | High | Profile progressively on physical hardware |
| Upstream/dependency license incompatibility | High | Audit before importing or distributing code |
| Missing legally usable game data/test hardware | High | Keep early tests independent of proprietary assets |

## Working rules

- Every milestone must have a test and recorded result.
- Never report a build, boot, or performance result unless it was actually run.
- Keep upstream changes traceable and minimize divergence.
- Do not commit proprietary game data or credentials.
