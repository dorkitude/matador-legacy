# 9. Telegraphed Danger

- **Series:** *Game Mechanics That Make Games Fun* (9 of 20)
- **Author:** Gogna (`@gognaa`)
- **Source:** https://x.com/gognaa/status/2137959034422776174

## Abstract

> Warn players before every attack. When they get hit, they blame themselves and try again.

## Figure 9

![Figure 9: Telegraphed Danger](raw/09-telegraphed-danger.jpg)

**Caption:** *Figure 9. Wind up, strike, recover. Each part tells the player what to do.*

**Diagram description:** Three sequential frames of an enemy stick figure swinging a weapon: "Wind up" (0.6 s, weapon raised with red "!"), a red-highlighted "Strike" (0.1 s, weapon thrust forward with slash arc), and "Recover" (0.8 s, weapon lowered).

## 1. How to build it

- **a) Wind up.** Show a clear pose for about half a second.
- **b) Strike fast.** The attack itself can be quick.
- **c) Leave an opening.** The recovery is the player’s turn.

## Listing 9. Paste this into your AI

```text
Give every enemy attack three parts: a wind-up of about 0.6 s with its own pose and sound, a fast strike, then a recovery where the enemy is open to attack.
```

## 2. Seen in

*Punch-Out!!*. Every opponent gives away the punch before throwing it.

## 3. Common mistake

Using the same wind-up for two different attacks too early.
