# Switch games on Arm Mali phones: a playbook for people and their agents

Notes from two weeks (December 2026) of getting Nintendo Switch games to run natively on an Android phone with an **Arm Mali** GPU, where most projects support only Qualcomm Adreno.

It covers how the games were made to run, how the graphics faults were found and fixed, and what made them faster. It also lists what did **not** help, because that cost as much time.

**Using an agent?** Point it at [`AGENTS.md`](AGENTS.md) and paste a prompt from [`prompts/`](prompts/README.md).

## Two routes

| Route | Base project | Used for |
|---|---|---|
| Static recompilation: the game's code becomes C++ and is built into an app for one game | [mua3-native](https://github.com/KaikoClanworth1/mua3-native) + [DXVK](https://github.com/doitsujin/dxvk) | Marvel Ultimate Alliance 3 |
| Native execution: the game's ARM64 code runs directly, its graphics calls are replayed on Vulkan | [Peanuts Native](https://github.com/igawa6/peanuts-native) | every other game |

## Results

Test phone: Dimensity 9300+, Immortalis-G720 MC12, Arm driver r44p1, Vulkan 1.3.247, Android 16, 12 GB RAM. All numbers come from this one phone and depend on scene and heat.

| Game | Before | After |
|---|---|---|
| Marvel Ultimate Alliance 3 | 9 fps in the first playable level | 57.5-58 fps at 960p + temporal upscaling to 1080p, about 7.2 W |
| Bayonetta 3 | black screen | about 60 fps in play at 1600x900 |
| Super Smash Bros. Ultimate | black screen | 60 fps median |
| Super Mario Odyssey | holes in the ground, missing HUD, blue mist | correct picture, 58 fps median |
| Hades II | did not build | 60 fps |
| Castlevania: Belmont's Curse | invisible characters | correct, about 59 fps |
| Naruto Storm 2 / 3 | no build kit, 30 fps, black arenas | 57-60 fps in tested fights |
| Astral Chain | crashed at start | 47-60 fps in a level |
| Hyrule Warriors: Age of Calamity | crash, endless loading | loads; about 48 fps in medium battles, 23-37 in the largest |
| Zelda: Tears of the Kingdom | crash | about 25-30 fps in the open world (not 60) |
| Xenoblade Chronicles: Definitive Edition | characters torn into splinters | correct, 30 fps |

## Contents

| File | What it answers |
|---|---|
| [01 Choosing a route](docs/01-choosing-a-route.md) | Emulator, recompilation or native execution? What do I need? |
| [02 Mali facts](docs/02-mali-facts.md) | What does Arm's driver lack, and what replaces it? |
| [03 The Marvel port](docs/03-mua3-port.md) | How a Windows recompilation port became an Android app |
| [04 Peanuts on Mali](docs/04-peanuts-on-mali.md) | How an Adreno-only engine was made to draw on Mali |
| [05 Graphics faults](docs/05-graphics-faults.md) | Symptom, cause, fix, for every fault we solved |
| [06 Performance](docs/06-performance.md) | What made it faster, in order, and what did not |
| [07 Crashes and hangs](docs/07-crashes-and-hangs.md) | Lost devices, out of addresses, endless loading screens |
| [08 Frame generation and pacing](docs/08-frame-generation.md) | Why "60 fps" can feel like 30 |
| [09 Measuring and testing](docs/09-measuring.md) | How to prove a change is right and faster |
| [10 Game notes](docs/10-game-notes.md) | Per-game findings |
| [11 Working with agents](docs/11-working-with-agents.md) | How several agents shared one phone |
| [Patches](patches/README.md) | The actual code changes, ready to apply |

## What is not here

No games, keys, firmware, saves, shader packs or recompiled game code. You need your own legally dumped copy of each game. The guides are licensed under [CC BY 4.0](LICENSE). See [LICENSING.md](LICENSING.md) for the patches and for why the Marvel port is described but not shipped.
