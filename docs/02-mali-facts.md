# 02 Mali facts

Immortalis-G720 MC12, Arm driver **r44p1**, Vulkan 1.3.247. Check your own device with `adb shell cmd gpu vkjson`.

## What is missing, and what we used instead

| Missing | Replacement |
|---|---|
| BC texture formats | BC1/2/3/7 to ASTC 4x4, BC4 to R8, BC5 to RG8, BC6H to RGBA16F or packed float, converted at upload |
| `VK_EXT_map_memory_placed`, usable exported memory | An `AHardwareBuffer` BLOB imported into Vulkan, its file descriptor mapped at the game's address ([04](04-peanuts-on-mali.md)) |
| `robustness2`, null descriptors | `robustBufferAccess` + `robustImageAccess`, and dummy resources |
| Push descriptors | Descriptor sets kept per layout and written with update templates |
| Vertex input dynamic state | Vertex layout becomes part of the pipeline key |
| `vertexPipelineStoresAndAtomics` | Run such a vertex shader as a compute dispatch |
| Clip and cull distances | Rewrite the shader; Arm's compiler **crashed** on them |
| `shaderFloat64` | Rewrite without doubles |
| Dual-source blending, logic ops, multi-viewport, non-solid fill | Per-case fallbacks |

Present and useful: ASTC (LDR and HDR), geometry and tessellation shaders, buffer device address, dynamic rendering, 16-lane subgroups.

## Driver behaviour we hit

- **Reads past a buffer lose the device.** The console returns zeros. Turn robustness on.
- **Handles are reused and confused.** A new image that got a deleted one's handle address was sometimes treated as the old one. Giving each object a never-reused address, through `VkAllocationCallbacks`, cured it.
- **Shader maths is fused differently per shader.** A depth pre-pass and a colour pass then disagree by one bit and the picture gets holes. `NoContraction` on vertex arithmetic fixes it.
- **Storage usage disables framebuffer compression.** So does a format list with incompatible formats.
- **Huge compute shaders** took minutes and about 2 GB in the shader compiler until they were simplified beforehand.
- **Flushing denormals** was slower and gave a wrong, too dim picture in the Marvel game.

## Memory through AHardwareBuffer

- CPU-cached mappings need explicit cache maintenance (64 MiB took about 1.2 ms).
- Uncached mappings are coherent, but CPU reads were about 17 times slower, and atomic instructions on them raise `SIGBUS`.
- A buffer's handle can hold **several** file descriptors. Do not take the largest: for a one-page buffer the allocator's bookkeeping file is larger than the memory. Learn the right index once from a 1 MiB buffer.

## The phone around it

- An Android process had a 39-bit address space (512 GB). Large reservations plus the driver's 16 MB pieces can exhaust **addresses** while RAM is free.
- Linux allows about 65,530 memory mappings per process. The shader compiler alone made about 27,000.
- This phone's system killed an app above 6 GB of memory use (PSS).
- Heat rules lower clocks while `thermal status` still says 0. Read `scaling_max_freq` and the cooling devices.
- The GPU's top level and its shader cores have **separate clocks**. A "GPU active" counter can show a busy 1.1 GHz while the cores run at 0.5 GHz.
- Community drivers (PanVK) ran Smash too, but in the same opening scene Arm's driver needed 3.5 ms of GPU time and PanVK 5.0 ms.
