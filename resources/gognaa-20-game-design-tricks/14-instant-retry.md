# 14. Instant Retry

- **Series:** *Game Mechanics That Make Games Fun* (14 of 20)
- **Author:** Gogna (`@gognaa`)
- **Source:** https://x.com/gognaa/status/2137959034422776174

## Abstract

> Put players back in the game in under a second. Hard games stay fun when failing is quick.

## Figure 14

![Figure 14: Instant Retry](raw/14-instant-retry.jpg)

**Caption:** *Figure 14. The shorter the loop, the more often they go around it.*

**Diagram description:** A tight two-node loop between "Play" and a red-tinted "Fail" circle: top arrow "Learn something" (Play -> Fail), bottom red arrow "Back in under 1 second" (Fail -> Play), and "No menus" in the center.

## 1. How to build it

- **a) Cut every screen.** No menu, no loading, no confirm.
- **b) Restart close by.** Don’t make them replay the easy part.
- **c) Reset everything cleanly.** Same level, same start, every time.

## Listing 14. Paste this into your AI

```text
When the player dies, restart the attempt in under one second with a single button. Don’t reload the scene. Reset positions and state in memory.
```

## 2. Seen in

*Super Meat Boy*. You are running again before you can get annoyed.

## 3. Common mistake

A slow death animation that nobody can skip.
