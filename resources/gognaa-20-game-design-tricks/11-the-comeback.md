# 11. The Comeback

- **Series:** *Game Mechanics That Make Games Fun* (11 of 20)
- **Author:** Gogna (`@gognaa`)
- **Source:** https://x.com/gognaa/status/2137959034422776174

## Abstract

> Help whoever is losing, so everyone believes they can still win.

## Figure 11

![Figure 11: The Comeback](raw/11-the-comeback.jpg)

**Caption:** *Figure 11. The further behind you are, the better your luck gets.*

**Diagram description:** Four racers lined up on a track from left to right—red Last (Rocket), 3rd (Boost), 2nd (Shield), and 1st (Banana)—with a dashed red arc leaping forward from Last labeled "Further behind, better item".

## 1. How to build it

- **a) Measure the gap.** Use distance, score or lives.
- **b) Hand out a chance, not a win.** The player still has to use it well.
- **c) Fade it as they catch up.** No help once the race is close.

## Listing 11. Paste this into your AI

```text
Give better items to players who are further behind, based on distance to the leader. Reduce the help as they catch up. Never let it guarantee a win.
```

## 2. Seen in

*Mario Kart*. Last place gets the best items. First place gets a banana.

## 3. Common mistake

Slowing the leader for no visible reason. It feels like cheating.
