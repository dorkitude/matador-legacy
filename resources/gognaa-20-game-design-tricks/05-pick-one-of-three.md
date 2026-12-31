# 5. Pick One of Three

- **Series:** *Game Mechanics That Make Games Fun* (5 of 20)
- **Author:** Gogna (`@gognaa`)
- **Source:** https://x.com/gognaa/status/2137959034422776174

## Abstract

> Offer three good upgrades and let players take one. Every run becomes their own.

## Figure 5

![Figure 5: Pick One of Three](raw/05-pick-one-of-three.jpg)

**Caption:** *Figure 5. Three upgrades, one choice, no going back.*

**Diagram description:** Three upgrade cards side by side—Faster (+20% speed), a red-highlighted Stronger (+1 damage), and Luckier (+1 coin per kill)—with a stick figure standing below the middle card and the note "Pick one. The others are gone."

## 1. How to build it

- **a) Offer three, keep one.** More than three slows the game down.
- **b) Make them change the play.** Prefer new behaviour over small number bumps.
- **c) Pause the action.** Give them a moment to think.

## Listing 5. Paste this into your AI

```text
After each level, pause and show three random upgrades. The player keeps one. Each should change how they play. Never show three of the same type.
```

## 2. Seen in

*Slay the Spire*. Most fights end with a choice of three cards.

## 3. Common mistake

One option that is always the best. Then it isn’t a choice.
