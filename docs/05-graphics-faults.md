# 05 Graphics faults

Look for the symptom, then test the cause. Switch names are from the Peanuts patch.

| Symptom | Game | Cause | Fix |
|---|---|---|---|
| Black screen from the start | Bayonetta 3 | GPU cannot see the game's memory | AHardwareBuffer alias, [04](04-peanuts-on-mali.md) |
| Black screen, menus and sound run | Smash | Every one-page buffer was mapped to the wrong file descriptor, so vertices read as zero | Learn the memory's index in the handle |
| Particles missing or wrong | Bayonetta 3 | 67 compute shaders not in the library | Scan files that contain only compute shaders |
| Character model invisible | Castlevania | Game version newer than the profile: 968 of 19,106 shaders left out | Add the shaders found in the dump to the profile's list |
| Ragged holes in the ground | Mario Odyssey | Depth pre-pass and colour pass rounded differently | `DM_VK_EXACT_POS` (`NoContraction`) |
| HUD panels missing for good | Mario Odyssey | Draws into a once-drawn texture skipped while pipelines compiled | `DM_VK_PSO_FRESH`, `DM_VK_PSO_CACHE_ASK`, `DM_VK_PREWARM_VIN` |
| Blue mist, no main light, in about half of the runs | Mario Odyssey | Driver took a new image for a deleted one with the same handle | `DM_VK_OBJ_VA` (6 of 6 runs clean, 3 of 6 wrong without) |
| Arenas black | Storm 3 | A second texture over the first mip levels of a GPU-filled one got an empty image | `DM_VK_TEX_FIRST_LEVELS` |
| Shader compiler crashes | Age of Calamity | Clip distances, which the driver lacks | Rewrite them; remember shaders that crashed the compiler |
| Characters torn into splinters | Xenoblade DE | Skinning runs in vertex shaders that **write memory**, which Mali lacks | `DM_VK_VS_CS`: run them as compute |
| Save pictures black | Xenoblade DE | The game's processor reads a picture the GPU drew | `DM_VK_PICTURE_WB`: copy it back once |
| Marks on walls and floors grainy | Marvel | Fine derivative instruction (`FSWZADD`) returned 0 | Implement it |
| Holograms too dim | Marvel | Denormal numbers flushed to zero | Do not flush on Arm; also faster |
| Skin blur never drawn | Marvel | Shader used doubles | Version without doubles |
| Cutscene split into four | Marvel | Wrong YUV plane layout assumed | Use the decoder's description |
| Quad drawn as a triangle | several | **Our own** shortcut kept stale vertex layout data | See below |
| Wrong pixels in a pass | several | **Our own** rule let a pass sample its own colour target | End that pass |

## How to find the cause

1. **Read the log for missing things first**: shaders not in the library, unknown formats, skipped draws.
2. **Is it every run?** A fault in half of the runs points to timing, reused handles or uninitialised data.
3. **Render the same frame elsewhere.** If a captured frame is right on a computer and wrong on the phone, suspect the driver or a missing feature.
4. **Look at content, not calls.** A log of textures that are bound but still empty, with the history of their memory, found the Storm 3 fault.
5. **Skip one shader, or one draw range, at a time** and see what disappears.
6. **Suspect your own speed work.** Two faults above were ours. A shortcut that skips work must state who reads what that work leaves behind.

## Wrong turns worth knowing

For Mario's blue mist we first blamed compile pauses and out-of-range vertices. Both were real problems and neither was the cause. Counting good and bad runs with a fix on and off settled it.
