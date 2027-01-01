# 11 Working with agents

Much of this was done by several AI agents in parallel, with a person who played, judged the picture and decided.

## What worked

- **One owner per area:** processor code, graphics layer, shaders, performance, review. Two agents never edit the same files.
- **One written brief** with measured facts, tools and rules. Correct it in place when a "fact" turns out wrong; ours had two.
- **Own copy of the source for each agent**, and one tree where everything is joined. Hand in a patch against that tree with a short report.
- **Every change has a switch**, so joining ten changes still allows testing one.
- **One phone, one lock.** A queue file decides who tests. Scripts refuse to run while the person plays, calls, or the phone is hot.
- **A reviewer told to refute**, not to confirm. Reviews found stale data, missing barriers and a repair that was switched off.

## What went wrong

- Agents reported gains from single runs. Ask for the numbers of both sides and the order of runs.
- An agent given a theory tends to return it confirmed. Give the symptom and the data instead.
- Tests pressed buttons while the person wanted to play. Ask first; use a hidden display.
- Long explanations of a cause that was never tested. Ask "what would disprove this?"

## What the person should supply

Say what you **see** ("the character is invisible, the rest is fine"), when it happened, and whether a power limit, frame generation or another app was on. That narrows the search more than any log.
