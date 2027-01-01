# 09 Measuring and testing

## The best tool: replay one frame

Record one heavy frame and replay it on the phone without the game. The result takes seconds, repeats exactly, and lets you compare **picture and time** of two builds. A change is right when the picture stays the same, bit for bit or within the known noise.

- DXVK route: record the D3D11 calls of a fight, replay with different shader folders and options.
- Peanuts: `DM_NVN_CAPTURE=@<seconds>:1:<file>` and the `nxreplay` program.

## Compare fairly

- Order runs A B A B. Never compare yesterday's run with today's.
- Best of all, flip a live switch inside **one** run.
- One short round proves nothing: a "+13 %" of ours had to be taken back.
- Write down with each result: battery temperature, CPU and GPU clock limits, draw count, resolution, frame cap, driver name, other running apps.
- A cooler phone alone can look like a large improvement.

## Headless, then in the app

1. A small runner started from `adb shell` loads the engine without window or sound. Good for quick checks and scripted buttons.
2. The real app on a **hidden virtual display**, muted, steered by a control file. This finds app-only crashes and does not disturb the person using the phone.
3. The person plays. Only then is it done.

Hold a wake lock. With the screen off, tests crawl and look like a slow engine.

Guide long routes by picture: compare a small crop with reference images to recognise title, menu and loading screen, instead of pressing buttons at fixed times.

## Traps

- **Android's `diff` (toybox) returned success for binary files that differed.** Our "save unchanged" messages were wrong for days. Use checksums.
- Games autosave as they close, seconds after the process ends. Compare saves later, not at once.
- Two projects testing on one phone slow each other down. We blamed a new version for a slowdown that our own other tests had caused.
- The phone's shell does 32-bit arithmetic. Compute addresses on the computer.
- Hash the library you push. One test ran with the wrong engine because a finishing script overwrote it.
- A missing log line can mean "never happened" or "never logged". Check which.

## What to log all the time

Every few seconds: fps, GPU time (median and 90th percentile), recording time, draw count, clock limits, temperature, memory. Plus, once: driver name and version, active switches, frame cap, missing shaders. Most questions were answered from a player's log without touching the phone.
