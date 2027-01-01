# 06 Performance

## Find the limit first

A frame needs three things within 16.7 ms: GPU work, the thread that records commands, and the game's own threads. Log all three, plus clocks. Then:

- **GPU busy nearly all the time:** remove GPU work.
- **GPU idle part of each frame, game waiting for it:** frames do not overlap. Look at fences.
- **Neither busy:** clocks are low, or something sleeps and wakes too often.

## How a tile-based GPU charges you

- A render pass that begins with `LOAD` reads each target back into tile memory, and storing costs again. **Each needless pass split costs loads and stores of every target.**
- Barriers to "all commands" stop the next pass's vertex work from overlapping this pass's pixels.
- Alpha-test `discard` and shader memory writes disable early depth rejection.
- Uncompressed render targets multiply memory traffic.

But **fewer passes is not better in itself**. When we joined passes without limit, the frame got slower (22.8 to 26.9 ms). Measure each joining rule.

## Marvel: what each step brought

One recorded fight at 720p, GPU-limited, replayed on the phone:

| Step | ms a frame |
|---|---|
| Start | 29.6-33 |
| Raw buffers as storage buffers instead of texel buffers | 25.5-28.3 |
| Pixel shaders through glslang's SPIR-V, passes merged | 18.7 |
| Denormal flushing off, vertices welded | about 17 |
| Vertex shaders through SPIR-V | 14.9 |
| Simplified distant meshes | 13.8 |

Also worth it:

- Half-precision kept as full floats (22 to 60 fps at the title screen).
- Several forms of each shader, without alpha test or texture swizzle, chosen per draw.
- Swizzles in the image view instead of in shader code.
- Effects that only test depth read it in place instead of copying it.
- Render targets that alternate at one address are kept, not remade each frame.
- 960p plus our own temporal upscaler: better looking than a spatial filter with FXAA, at about the same estimated cost.

Resolution mattered less than expected: 720p to 1080p cost about 8 ms, while about 20 ms did not depend on resolution.

## Peanuts: what helped

| Change | Effect |
|---|---|
| Signal a fence in the **middle** of a command list when the GPU gets there (`DM_VK_FENCE_MID`) | Bayonetta 3 busy scenes 47.8 to 60.2 fps. The game had waited for whole frames |
| Report the game's own threads to Android's performance hints (`DM_VK_ADPF_GAME`) | Median 49 to 56 fps; scenes differed |
| Simplify shaders before the driver sees them (`DM_VK_CBUF_ADDR`, `DM_VK_FLATTEN`, `DM_VK_SPV_OPT`) | One skinned mesh shader: slow scene 37.9 to 25.2 ms |
| Storage usage only when really used (`DM_VK_ST_LAZY`) | Age of Calamity tile writes 155 to 60 MB a frame |
| Format lists only for images that need them (`DM_VK_VIEW_ADDR`) | TOTK tile writes 113 to 61 MB; time about equal |
| Do not split a pass that only samples unwritten depth (`DM_VK_PASS_DREAD`) | TOTK 26.4 to 30.7 fps in one run |
| Leave vertex work out of barriers; postpone inline uniform updates (`DM_VK_BAR_VTX`, `DM_VK_UB_LATE`) | TOTK 26.1 to 30.7 fps together, same run |
| Keep unchanged draw state; write descriptor sets on the replay thread (`DM_VK_DRAW_KEEP`, `DM_VK_ENC_SETS`) | With the changes above, replay threads 114 % to 52 % of a core |
| Copy shader-written buffer textures on the GPU (`DM_VK_TBUF_GPU_FILL`) | Texture preparation 7-9 to 2-3 ms |
| Short waits watch before they sleep (`DM_WAIT_SPIN`) | Large gain with drawing off (39.8 to 55.5 fps), none when GPU-limited |

Several of these come from a single run or from different scenes, and clocks move. Treat them as direction, not promise.

## What did not help

- **Sleeping inside the game's fence polling.** It saved processor time and dropped the game from 48 to 37 fps.
- Forcing performance mode. The GPU limit on this phone did not change.
- Batching compute dispatches, frame overlap at the end of a frame, and spinning render threads: no gain in real play.
- SPIR-V for every shader. Some got slower; keep a list of the ones measured to win.
- AMD's FSR 3.1 passes: about 19 ms on this GPU at its usual clock.

## 60 fps in games built for 30

- Some engines have their own 60 mode. Storm 2 and 3 come from a PC version and only start at 30 on Switch; switching it on kept game speed right in the fights we tested.
- Otherwise, the game's time step must follow real time. Check a round timer against a clock at both rates.
- **Check the frame cap before judging speed.** Two "no faster" reports were a cap or a power limit.

## Be honest about the limit

Tears of the Kingdom stayed at 25-30 fps in the open world. Lower resolution barely helped, because the core clock dropped with the load. Its own processor work alone reached only 40-49 fps with drawing switched off on a warm phone.
