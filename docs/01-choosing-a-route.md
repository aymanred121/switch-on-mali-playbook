# 01 Choosing a route

## The options

| Option | Good | Bad |
|---|---|---|
| Emulator | Works for many games at once | On our Mac the Marvel game was slow and looked poor; on Mali phones, drivers are the weak point |
| A Windows port under Wine/CrossOver | Quick if a Windows port exists | Desktop only |
| Static recompilation into an app | Full control of every layer, best for one game | Needs an existing recompilation or months of work |
| Native execution (Peanuts Native) | ARM64 code runs as it is; one engine, many games | Needs a per-game kit, or the kit guesser in our patch |

Switch games are already ARM64, so on a phone the processor side is not the hard part. **Graphics memory, shader translation and driver gaps are.**

## Marvel on a Mac, in short

1. `mua3-native` is a Windows port. It was compiled on macOS with `clang-cl` and `lld-link` and run in CrossOver.
2. It needs game update **4.0.1**; older updates are rejected. Check version and build ID first.
3. With CrossOver's **DXMT** backend it reached 60 fps but the picture was broken (black, flickering, garbled text). With **D3DMetal** the picture was right at 95-118 fps in the first level.

Lesson: if the picture is wrong, change the translation layer before you debug the game.

## Before you start

- **Your own dump** of the base game *and* the update the project names. Many faults we chased early were version mismatches.
- **Check the dump.** Compare content hashes with the file names, and look at the program NCA's header. An all-zero signature means someone repacked it, and repacked files can lack content. See Bayonetta 3 in [07](07-crashes-and-hangs.md).
- Android NDK, CMake, Ninja, a JDK the project supports, `adb`.
- Free disk space: tens of GB. Engine builds, shader packs and frame captures are large.
- A phone with cooling time. Heat changes results more than most code changes.
