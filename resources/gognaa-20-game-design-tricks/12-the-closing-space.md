# 12. The Closing Space

- **Series:** *Game Mechanics That Make Games Fun* (12 of 20)
- **Author:** Gogna (`@gognaa`)
- **Source:** https://x.com/gognaa/status/2137959034422776174

## Abstract

> Shrink the safe area over time. Players are pushed together, and every match builds to a finish.

## Figure 12

![Figure 12: The Closing Space](raw/12-the-closing-space.jpg)

**Caption:** *Figure 12. The map does the work. Nobody can hide until the end.*

**Diagram description:** Three nested concentric circles containing player dots: outer ring ("Minute 1: explore"), middle ring ("Minute 5: bump into people"), and tight inner red ring ("Minute 10: no place to hide").

## 1. How to build it

- **a) Start wide.** Give players time to explore.
- **b) Shrink in steps.** Announce each one before it moves.
- **c) End in a tiny space.** The last minute should be chaos.

## Listing 12. Paste this into your AI

```text
Add a safe zone that shrinks in five steps. Show the next zone on the map 30 seconds early. Damage anyone outside, and increase it with each step.
```

## 2. Seen in

*Fortnite*. The storm turns a huge island into one small fight.

## 3. Common mistake

Closing so fast that players die to the zone and not to each other.
