# 08 Frame generation and pacing

## "It says 60 but feels like 30"

The pictures came in pairs, 8 ms and 25 ms apart. Counting pictures per second hides this. **Log how many refreshes each picture stayed on screen.** At 60 pictures on a 120 Hz panel, nearly all should stay two.

## What went wrong, in order

1. **Real and generated picture presented together.** The GPU finished both at once and the display showed them unevenly.
2. **Asking for a display time half a refresh early.** This phone showed a picture about 1.5 refreshes after the requested time, so it landed on an edge: a coin flip between two refreshes.
3. **Presenting from the UI thread.** It needed the graphics lock that the game's thread was holding and lost many frames. In heavy fights only about 30 pictures a second arrived.
4. **A hidden limit** of three unfinished pictures in DXVK.

## What to do instead

- Present from the thread that renders, or from one that never needs the game's graphics context.
- Wait until the GPU has finished, then choose the refresh. Do not guess the time beforehand.
- Hand over generated and real picture back to back, each with its own display time (`VK_GOOGLE_display_timing`).
- Request a display mode that is a whole multiple of the output rate, and learn how many refreshes ahead the phone needs.
- Use more swapchain images. Draw the picture already rotated for the panel.
- If there is no free image, drop the generated picture, never the real one.

In a simulation this kept 99 % of pictures at two refreshes. **The final Marvel version with all of it had not been played on the phone when this was written.** The same design works in Peanuts Native, where we took it from.

## Cost and advice

[ZeroFG](https://github.com/hy300leosquizz-ctrl/ZeroFG) (Apache-2.0) took about 6 ms a picture at 1080p and 3-4 ms at 720p on this GPU. In very fast camera turns it scored slightly worse than our simple generator.

**Real frames win.** In one level the Marvel game ran at 55-60 real fps without frame generation, and at 30 real fps with it, for similar power. Use it only where the game cannot get past 30-40.

For temporal upscaling, check the depth direction. The Marvel game stores near as larger; a standard FSR setup assumes otherwise and silently ignores its history.
