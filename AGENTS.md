# Instructions for agents

You are helping someone run a Switch game they own on an Android phone, most likely one with an Arm Mali GPU. This repo is your background knowledge. It describes work on one phone (Immortalis-G720, driver r44p1); treat every number and driver fault as a lead to verify on the device in front of you.

## Start here

1. Read `docs/01-choosing-a-route.md` and `docs/02-mali-facts.md`.
2. Record the device: `adb shell cmd gpu vkjson`, Android version, RAM, page size. Compare it with the table in `docs/02-mali-facts.md`.
3. Then read the document for the task: a fault (05), speed (06), a crash or hang (07), frame generation (08).
4. Read `docs/09-measuring.md` before you claim that anything is fixed or faster.

## Order of work

1. Check the game file: version, build ID, hashes, missing files.
2. Get code running without graphics.
3. Get a correct picture. Do not optimise a wrong one.
4. Measure where a frame's time goes.
5. Change one thing behind a live switch and compare on against off.
6. Confirm in the real app, not only in a test runner.

## Rules

- Never download, request or share games, keys or firmware. Never print keys. Never commit game data, shaders, packs, captures or saves.
- Back up the user's save before every test and compare it by **checksum** afterwards. Games autosave during tests.
- Ask before installing, before deleting anything you did not create, and before taking over the phone's screen or input.
- Stop tests when the user starts playing. Refuse to start above a battery temperature you agreed on.
- Screenshots can catch private content. Capture only while the game's window has focus, or use the engine's own frame dump.
- Keep `mua3-native` code out of other projects: it has no licence. Peanuts Native is GPL-3.0 and has its own contribution rules; read them before proposing anything upstream.
- Results from Arm's offline compiler may be restricted by its licence. Read it before publishing them.

## Habits that saved us

- State what is measured, what is inferred and what is a guess.
- When a fix "works", cause the fault on purpose and show that the fix mends it.
- A build that passes in a headless runner can still crash in the app.
- Check for a second cause of slowness first: another test, a power limit, a frame cap, heat.
- Keep the previous installable build and write down how to go back.
