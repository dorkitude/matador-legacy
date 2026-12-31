# 8. One Resource, Two Uses

- **Series:** *Game Mechanics That Make Games Fun* (8 of 20)
- **Author:** Gogna (`@gognaa`)
- **Source:** https://x.com/gognaa/status/2137959034422776174

## Abstract

> Make players spend the same resource on two things they badly need.

## Figure 8

![Figure 8: One Resource, Two Uses](raw/08-one-resource-two-uses.jpg)

**Caption:** *Figure 8. One tank feeds both survival and damage.*

**Diagram description:** A half-full red Energy tank under the heading "There is never enough for both", with arrows pointing left to "Heal (Stay alive)" and right to "Attack (End it sooner)".

## 1. How to build it

- **a) Merge two resources.** Healing and special attacks work well.
- **b) Keep it scarce.** They should rarely afford both.
- **c) Earn it by playing well.** Hitting enemies is better than waiting.

## Listing 8. Paste this into your AI

```text
Use one energy bar for both healing and special attacks. Hitting enemies refills it. Tune it so the player can usually afford only one of the two.
```

## 2. Seen in

*Hollow Knight*. Soul heals you or casts spells. You earn it by attacking.

## 3. Common mistake

Refilling it for free over time. Players will just hide and wait.
