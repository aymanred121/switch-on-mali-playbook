# 07 Crashes and hangs

## Lost device or hang after 20-60 minutes

**Out of addresses, not memory.** The Marvel port reserved 272 GB of a 512 GB address space for the game. The Mali driver kept mapping 16 MB pieces until `mmap` failed with `ENOMEM`, and the device was lost. Keeping only the 19 GB really used fixed it.

Check `VmSize` in `/proc/<pid>/status` once a minute, and log every kernel call that returns "no memory".

Recovery matters too: retry failed driver calls briefly, leave out a pass that cannot be recorded, notice a lost device within milliseconds, and destroy the old device before creating a new one. AddressSanitizer on a computer, with simulated driver failures, found a double free in the command list after **any** device loss. It had caused random crashes seconds later.

## Crashes only in the real app

Three games passed every headless test and crashed in the app:

- A helper process started with `vfork` semantics changed signal handling in the parent. The app runtime's signal chain then lost the game's `SIGSEGV` handler, which the engine needs for page tracking. Use raw system calls for such a start.
- Java read the environment while native code changed it. Take a snapshot at startup.

## Endless loading screens

Work down this list:

1. **Is the game still drawing?** Then it waits for something. Dump each thread's state and stack.
2. **Is the file complete?** List files the game asked for and did not get.
3. **Is it our change?** Run the oldest engine you have on the same route.
4. **What exactly is waited for?** Find the condition in the game's code and read its state from memory.

### Age of Calamity: a race in the game

Its loader raises the queue's end before it stores the file number. A reader in that gap takes an old number, skips the real request, and nobody asks again. A second fault ignored a texture that failed to load. The repair watches the loader: a file wanted for a second while the loader is idle is requested again, at most three times.

We proved it by losing a request **on purpose**: frozen without the repair, loaded with it. That test also exposed a safety check, added after review, that had switched the whole repair off. Lucky runs would have hidden it.

### Bayonetta 3: a file that was never there

Chapter 1 waits for three cutscenes. One was missing from the game file, which turned out to be a repack: zero signature, default stamp of a repacking tool, archives unpacked. Two later story cutscenes were missing too. The right fix is a complete dump of your own copy.

Two traps on the way:

- The loading screen has a practice mode that also never ends. It looked like the cause for a while.
- The phone's copy matched the computer's copy exactly. That ruled out our tools, not the file itself.

## Stutter and sound

- Movie threads handed a lock over about 2,000 times a second, and each hand-over woke a sleeping thread. Letting a running thread keep its turn, and placing these threads on one middle core, removed gaps of 300-1,000 ms per 10 s.
- Upload bursts: convert textures on several threads and cache the result on disk.
