# 10 Game notes

Offsets belong to one exact game build. Check the build ID first.

| Game | Version used | Notes |
|---|---|---|
| Marvel Ultimate Alliance 3 | 4.0.1 | Separate port. Built for 30 fps; runs near 60 |
| Bayonetta 3 | 1.1.0 | Waits mid-frame for visibility results: mid-list fences are essential. Dynamic resolution up to 1600x896 |
| Super Smash Bros. Ultimate | 13.0.2 | Profile names 13.0.5; 13.0.2 also worked. Uses one page per small buffer. About 35,000 shaders |
| Super Mario Odyssey | 1.4.1 | 1.0.0 does not start with the kit. Needs exact vertex maths and never-reused handles |
| Hades II | base | Light: 5-7 ms GPU |
| Castlevania: Belmont's Curse | 1.1.4 | Newer than the profile: include shaders found in the dump |
| One Piece Unlimited World Red | base | Built without a kit; about 60 fps |
| Naruto Storm 2, Storm 3 | base | Built without a kit. Own 60 mode. Storm 3's online battle menu crashes, not solved |
| Astral Chain | 1.0.1 | 47-60 fps in a level |
| Age of Calamity | 1.0.1 | Loader race repaired (`DM_KTGL_LOADQ`). Big battles are GPU-limited |
| Tears of the Kingdom | 1.4.3 | About 4,000 draws a frame. Frames never overlap: the main thread waits for the frame it just submitted |
| Xenoblade Chronicles DE | 1.1.2 | Skinning in vertex shaders that write memory |

## Bringing a Wii save to Xenoblade DE

It is possible, with care:

- The Wii save is big-endian. DE 1.1.2's is a little-endian memory image without a checksum.
- Use a save made by DE itself as the template, then fill in the mapped fields. Keep the template's value where DE has something new.
- Clear what a new-game template leaves behind: starting gear of characters who already joined, early tutorial locks, a flag that makes the loader copy the prologue's character over the real one.
- Flag numbers are shifted between the versions, by different amounts per group. Comparing equal numbers misleads.
- Verify in the game: party, levels, items, quests, map, then save and load again.
