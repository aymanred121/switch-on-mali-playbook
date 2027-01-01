# 03 The Marvel Ultimate Alliance 3 port

How the Windows recompilation port became an Android app. Code is not included, see [LICENSING](../LICENSING.md).

## Shape

```
game code (ARM64) -> recompiled C++ -> ARM64 library
game graphics (NVN) -> the port's Direct3D 11 renderer -> native DXVK -> Vulkan -> Mali
game shaders (Maxwell) -> HLSL -> prepared on a computer -> DXBC or SPIR-V pack
Windows calls -> small compatibility layer on POSIX
window, input, sound -> SDL 3 ; movies -> Android MediaCodec
```

The main decision was to **keep the port's 14,000 lines of D3D11 renderer** and put DXVK, built natively for Android, under it. Rewriting it for Vulkan would have cost weeks and added new faults.

## Steps

1. **Compile the recompiled code for ARM64.** Replace x86 parts: floating-point control, 128-bit compare-and-swap, exclusive loads and stores. Compare each operation with a reference before trusting it (75.8 million comparisons, no mismatch).
2. **Write a thin Windows layer** for memory, threads, events, timers, files, sockets and crash reports. The game's source then stays almost unchanged.
3. **Build the same core for macOS.** Testing on the computer took seconds instead of an install.
4. **Run without a picture first.** A console program that loads the game, presses buttons and prints a summary proved the code before any graphics existed: 60 fps and about 1.2 GB on the phone.
5. **Build DXVK for arm64 Android** and run its own test program on the phone before the game uses it.
6. **Package the app**, then reach logos, menu, cutscene, level, in that order.

## What blocked each stage

| Stage | Problem | Fix |
|---|---|---|
| Cutscenes | Picture split into four | The decoder's "flexible" YUV format is not always NV12. Read the real plane layout |
| Sound | Silent or gappy | Small buffer hint, two device buffers kept ready |
| Level load | Out-of-memory crash with RAM free | The shader compiler made about 27,000 mappings. Fewer compiler threads, and its medium blocks redirected to one reserved region |
| Level load | Freeze of minutes | Giant compute shaders. Compile them with a strong optimiser on a computer first: 0.5-2.5 s each on the phone afterwards |
| Level load | Killed by the system | Over 6 GB. ASTC textures and prepared shaders brought it to 4-5 GB |
| First level | 9 fps | One lighting shader took about 30 of 39 ms. See below |
| Play | Long pauses | Pipelines compile in the background, draws without one are skipped for a moment, compiled pipelines and converted textures are cached on disk |

## The shader that decided everything

The translator emulated half-precision exactly: pack to 16 bits, unpack, after every operation. Keeping those values as 32-bit floats took the title screen from 22 to 60 fps. The exact mode with merely cheaper code gained nothing.

Lesson: one shader can be the whole problem. Skip suspected shaders by hash and watch the frame time before you rewrite anything.

## Later additions

- Widescreen: change the projection in the game's own camera function, draw the HUD narrower, and let the frame fill the panel. It costs no extra pixels.
- A phone page in the game's own graphics menu, and a 30 fps low power mode.
- Mods that patch code: recompile the patched functions into a small library and load it from the app's private code cache. Android does not run code from shared storage.
- Pause in the background. SDL delivers those events only to an event **watcher**, so the game kept using 6-7 W unseen.
- Wait for the swap chain to be released in `surfaceDestroyed`. Otherwise Android frees buffers the GPU still draws into, and the device is lost.
