# 3. The Combo Meter

- **Series:** *Game Mechanics That Make Games Fun* (3 of 20)
- **Author:** Gogna (`@gognaa`)
- **Source:** https://x.com/gognaa/status/2137959034422776174

## Abstract

> Reward players for not stopping. A timer runs down, and every hit fills it back up.

## Figure 3

![Figure 3: The Combo Meter](raw/03-the-combo-meter.jpg)

**Caption:** *Figure 3. The meter turns single hits into one long streak.*

**Diagram description:** A sawtooth line graph over Time showing spikes labeled ×1, ×2, ×3, and ×4 where each hit refills the decaying timer, followed by a decay all the way to zero labeled "No hit: the combo dies" (caption beneath axis: "Every hit refills the timer").

## 1. How to build it

- **a) Start a short timer.** Begin with 2 seconds and tune from there.
- **b) Refill it on every hit.** Raise the multiplier at the same time.
- **c) Make the streak loud.** Bigger numbers, brighter colours, higher notes.

## Listing 3. Paste this into your AI

```text
Add a combo meter. Each hit raises the multiplier and refills a 2 second timer. When it runs out, the combo ends. Raise the pitch of the hit sound with each step.
```

## 2. Seen in

*Devil May Cry*. Your style rank climbs with variety and falls when you get hit.

## 3. Common mistake

Letting one repeated move keep the combo alive forever.
