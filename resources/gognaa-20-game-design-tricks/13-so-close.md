# 13. So Close

- **Series:** *Game Mechanics That Make Games Fun* (13 of 20)
- **Author:** Gogna (`@gognaa`)
- **Source:** https://x.com/gognaa/status/2137959034422776174

## Abstract

> Show players how near they were when they lost. “Almost” is why they press retry.

## Figure 13

![Figure 13: So Close](raw/13-so-close.jpg)

**Caption:** *Figure 13. A loss at 94% feels like a promise.*

**Diagram description:** A horizontal progress bar filled in red to 94% with a top marker "You died here", a 100% end marker "Boss defeated", and the quote "“I nearly had it. One more go.”" underneath.

## 1. How to build it

- **a) Track the progress.** Distance, boss health or time.
- **b) Show it when they lose.** One bar, one marker, no clutter.
- **c) Mark their best.** Give them a line to beat.

## Listing 13. Paste this into your AI

```text
On the lose screen, show one progress bar with where the player died, their best attempt and the goal. Put the retry button directly under it.
```

## 2. Seen in

*Cuphead*. When a boss beats you, you see how far you got.

## 3. Common mistake

Faking the near miss. Players notice, and they stop trusting you.
