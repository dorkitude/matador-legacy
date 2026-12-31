# 7. Hard Counters

- **Series:** *Game Mechanics That Make Games Fun* (7 of 20)
- **Author:** Gogna (`@gognaa`)
- **Source:** https://x.com/gognaa/status/2137959034422776174

## Abstract

> Make every strong thing weak to something else, so players keep adapting.

## Figure 7

![Figure 7: Hard Counters](raw/07-hard-counters.jpg)

**Caption:** *Figure 7. No unit wins everywhere. That keeps all three useful.*

**Diagram description:** A rock-paper-scissors triangle of three nodes: Fast -> "gets close to" -> Ranged -> "outranges" -> Heavy -> "survives" -> Fast.

## 1. How to build it

- **a) Start with three types.** Each beats one and loses to one.
- **b) Make the counter obvious.** Shape and colour should say it instantly.
- **c) Mix them together.** One type alone is solved. Two is a puzzle.

## Listing 7. Paste this into your AI

```text
Create three enemy types that counter each other in a loop. Give each a clear shape. Then spawn mixed groups, so no single weapon solves every fight.
```

## 2. Seen in

*Pokémon*. Water beats Fire, Fire beats Grass, Grass beats Water.

## 3. Common mistake

Counters so strong that the fight is decided before it starts.
