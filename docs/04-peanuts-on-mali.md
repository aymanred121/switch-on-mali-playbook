# 04 Peanuts Native on Mali

Peanuts Native runs the game's own ARM64 code and replays its NVN command lists on Vulkan. It supported Adreno; on Arm's driver the screen stayed black. Changes are in [`patches/`](../patches/README.md).

## 1. Let the GPU see the game's memory

The engine needs GPU access to memory at the addresses the game chose. Arm's driver offers neither placed maps nor exportable memory. What worked:

1. Allocate an `AHardwareBuffer` of format BLOB (up to 256 MB each worked).
2. Import it into Vulkan with `VK_ANDROID_external_memory_android_hardware_buffer`.
3. Get its file descriptors through `AHardwareBuffer_sendHandleToUnixSocket`.
4. `mmap` the right descriptor with `MAP_FIXED | MAP_SHARED` at the game's address.

Pools the game declares CPU-cached get cached mappings, and the game's own flush and invalidate calls do the maintenance. Everything else is uncached. Write a small probe program first and test **one page**, one large buffer, and both directions.

## 2. Convert textures

Keep the logical format for the memory layout and convert only the staging data on its way into the image. Watch for all-zero blocks: a zero ASTC block is an error block, not black.

## 3. Make the driver safe

Turn on robust buffer and image access. Without it Bayonetta 3 lost the device after 2,986 frames; with it the next run drew 31,000.

## 4. Make shaders valid

- The shader library assumed 32 or 64 subgroup lanes; Mali has 16. Running those shaders as one-lane subgroups was correct for the patterns this game used. It is not correct in general.
- Scan **all** shader containers. Files with only compute shaders were skipped once, and 67 missing particle shaders looked like a driver fault.

## 5. Games without a kit

A kit describes a game: memory layout, modules, shader containers. `guess_kit.py` in the patch derives one from the game's own files in seconds, and the app builds from it. Three games nobody had a kit for started that way.

Not covered: 32-bit games, games that draw with OpenGL or Vulkan, unknown shader containers, games that need code patches.

## 6. Shaders made while playing

Building every shader in advance took up to ten minutes. With live shaders a helper process translates a shader the first time it is needed (median 10 ms, ready in 0.15-0.6 s) and keeps it. Builds dropped to 1-2 minutes. The price is brief missing objects the first time.

Start that helper with raw system calls. `posix_spawn` with `vfork` semantics disturbed the app's signal handling and killed the game later, without a crash report.
