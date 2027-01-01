# Prompts

Copy one, replace the parts in `<angle brackets>`, and give your agent this repo.

## Check my phone

> Read `AGENTS.md` and `docs/02-mali-facts.md` in `<playbook>`. Read my phone's Vulkan features over adb (read only). Tell me which missing features from the table apply to it, which replacements I need, and which route in `docs/01-choosing-a-route.md` fits `<game>`. Change nothing.

## Make Peanuts Native draw on my Mali phone

> Read `AGENTS.md`, `docs/04-peanuts-on-mali.md` and `patches/README.md`. Apply the Peanuts patch to the named base commit in `<workdir>`, build a separate test app with its own package name, and run the engine's readiness check. Ask me before you install anything. I have my own dump of `<game>`, version `<version>`. First check that it is complete.

## Fix a graphics fault

> In `<game>`, I see: `<what you see, where, every time or sometimes>`. Read `docs/05-graphics-faults.md` and the newest log. List possible causes with the evidence for and against each. Then test the likeliest one with a switch. Do not call it fixed until you have shown runs with the fix on and off.

## Make a game faster

> `<game>` runs at `<fps>` in `<scene>`. Read `docs/06-performance.md` and `docs/09-measuring.md`. First check the frame cap, power limit, temperature and clocks. Then tell me whether the GPU, the recording thread or the game's threads limit the frame. Capture one heavy frame, and change one thing at a time behind a switch. Report both sides of each comparison.

## Endless loading or a crash

> `<game>` `<hangs or crashes>` at `<place>`, about `<time>`. Read `docs/07-crashes-and-hangs.md`. Follow its list in order: is it still drawing, is my game file complete, does an older engine do the same, what is it waiting for? Back up my save first and compare it by checksum afterwards.

## Port another recompiled Windows game to Android

> Read `docs/03-mua3-port.md`. The project is `<repository>`. Check its licence first and tell me what I may do with the result. Then plan the same order: processor code with comparison tests, a run without graphics, native DXVK with its own test program, then the app. Stop after the plan.
