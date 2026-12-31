# 2. Press Your Luck

- **Series:** *Game Mechanics That Make Games Fun* (2 of 20)
- **Author:** Gogna (`@gognaa`)
- **Source:** https://x.com/gognaa/status/2137959034422776174

## Abstract

> Let players keep what they have, or bet all of it on one more step.

## Figure 2

![Figure 2: Press Your Luck](raw/02-press-your-luck.jpg)

**Caption:** *Figure 2. The pot keeps growing, and so does the pain of losing it.*

**Diagram description:** An ascending bar chart showing escalating stakes (10, 20, 40, 80, and a highlighted red 160 bar) with a dashed red arrow falling off the 160 bar to zero labeled "Slip: lose it all" and the prompt "Bank now, or risk one more?" below.

## 1. How to build it

- **a) Grow the pot.** Each step should be worth more than the last.
- **b) Let them bank any time.** One button, always available.
- **c) Take everything on a slip.** The loss has to sting, or there is no bet.

## Listing 2. Paste this into your AI

```text
Add an unbanked score that grows faster with every success. Let the player bank it at any moment. If they get hit first, they lose all of it.
```

## 2. Seen in

*Tony Hawk’s Pro Skater*. Land the combo and it counts. Bail and it is gone.

## 3. Common mistake

Banking automatically. You just removed the decision.
