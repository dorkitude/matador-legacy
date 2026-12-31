# 20. Systems That Collide

- **Series:** *Game Mechanics That Make Games Fun* (20 of 20)
- **Author:** Gogna (`@gognaa`)
- **Source:** https://x.com/gognaa/status/2137959034422776174

## Abstract

> Make simple rules that affect each other. Players will invent things you never planned.

## Figure 20

![Figure 20: Systems That Collide](raw/20-systems-that-collide.jpg)

**Caption:** *Figure 20. Four simple parts, and a dozen things that can happen.*

**Diagram description:** A four-node interaction loop connecting Fire (red), Grass, You, and Wind: Fire -> "burns" -> Grass -> "hides" -> You -> "you glide on" -> Wind -> "spreads" -> Fire.

## 1. How to build it

- **a) Write rules, not scripts.** “Fire burns grass”, everywhere, always.
- **b) Connect every new thing.** Each should touch at least two others.
- **c) Leave the exploits in.** If it’s fun and fair, it’s a feature.

## Listing 20. Paste this into your AI

```text
Define global rules between elements: fire burns grass, wind spreads fire, water puts it out. Apply them to every object, the player and enemies too.
```

## 2. Seen in

*Breath of the Wild*. Burn the grass, and the rising air lifts your glider.

## 3. Common mistake

Blocking every clever solution so only yours works.
