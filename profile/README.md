<p align="center">
  <img src="./assets/banner.svg" alt="ReEmotion" width="1200">
</p>

**ReEmotion** is an independent ahead-of-time (AOT) recompiler designed to **natively run PlayStation 2 games**, with low-power **AArch64 devices** in mind.

Rather than relying on on-the-fly JIT compilation on constrained hardware, ReEmotion translates PS2 games and homebrew ahead of time using an offline LLVM compiler into native host executables — keeping execution lightweight with **no LLVM dependency** and **no PS2 BIOS dump required**.

### Highlights

- **Offline AOT Recompilation** — Lifts PS2 executables, overlays, and IOP modules into portable IR and compiles them to native `x86_64` / `aarch64` machine code ahead of time.
- **Lightweight Execution & Dynamic Code Capture** — Runs pre-compiled native code directly with no LLVM dependency, falling back to an interpreter for uncompiled or self-modifying code and recording it for subsequent AOT builds.
- **Built-in High-Level OS & Hardware Vulkan** — Boots games and homebrew directly without an original PS2 BIOS, backed by a hardware Vulkan graphics backend.
- **Open Source (MIT)** — Actively developed in the open.

### Repositories

- [**ReEmotion/ReEmotion**](https://github.com/ReEmotion/ReEmotion) — Offline AOT compiler, runner, Vulkan graphics backend, documentation, and test suite.

> **Status:** Under active development — already runs homebrew and reaches interactive menus, dialogue scenes, and video cutscenes in tested titles, though not yet ready for the full commercial PS2 library.
