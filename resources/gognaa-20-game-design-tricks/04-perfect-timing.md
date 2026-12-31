# 4. Perfect Timing

- **Series:** *Game Mechanics That Make Games Fun* (4 of 20)
- **Author:** Gogna (`@gognaa`)
- **Source:** https://x.com/gognaa/status/2137959034422776174

## Abstract

> Give a much bigger reward for pressing at exactly the right moment.

## Figure 4

![Figure 4: Perfect Timing](raw/04-perfect-timing.jpg)

**Caption:** *Figure 4. The same button, worth three times more inside a small window.*

**Diagram description:** A horizontal timeline divided into five segments: Early (Nothing), Good (1× damage), a highlighted red Perfect window pointed to by a "Press" arrow (3× damage), Good (1× damage), and Late (Nothing).

## 1. How to build it

- **a) Make normal timing work.** Beginners still need a good result.
- **b) Add a small perfect window.** Try 80 to 120 ms, then playtest.
- **c) Celebrate it.** A flash, a sound and a clear bonus.

## Listing 4. Paste this into your AI

```text
Add a perfect window of 100 ms to the main action. Hitting it gives triple the effect, a flash and its own sound. Normal timing should still work.
```

## 2. Seen in

*Sekiro*. Deflect just as the blade lands and the enemy loses balance.

## 3. Common mistake

Hiding the cue. Players can’t time what they can’t see or hear.
