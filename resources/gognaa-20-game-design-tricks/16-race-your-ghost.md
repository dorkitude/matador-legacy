# 16. Race Your Ghost

- **Series:** *Game Mechanics That Make Games Fun* (16 of 20)
- **Author:** Gogna (`@gognaa`)
- **Source:** https://x.com/gognaa/status/2137959034422776174

## Abstract

> Let players compete with their own best run. The opponent is always exactly good enough.

## Figure 16

![Figure 16: Race Your Ghost](raw/16-race-your-ghost.jpg)

**Caption:** *Figure 16. You are racing somebody who plays just like you.*

**Diagram description:** A curved track showing a translucent grey stick figure labeled "Your best run" slightly behind a solid red stick figure labeled "You, now", with the caption "0.4 seconds ahead of yourself" beneath.

## 1. How to build it

- **a) Record the best run.** Save position and rotation over time.
- **b) Play it back see-through.** It must never block or distract.
- **c) Show the gap live.** “0.4 s ahead” is all they need.

## Listing 16. Paste this into your AI

```text
Record the player’s best run as position and rotation 20 times per second. Replay it as a see-through ghost with no collision. Show the time gap live.
```

## 2. Seen in

*Trackmania*. You restart again and again to beat a ghost by a hair.

## 3. Common mistake

Only offering the world record. Most players will never get near it.
