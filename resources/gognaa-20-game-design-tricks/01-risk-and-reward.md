# 1. Risk and Reward

- **Series:** *Game Mechanics That Make Games Fun* (1 of 20)
- **Author:** Gogna (`@gognaa`)
- **Source:** https://x.com/gognaa/status/2137959034422776174

## Abstract

> Make the dangerous choice pay more than the safe one. Players scare themselves, and they enjoy it.

## Figure 1

![Figure 1: Risk and Reward](raw/01-risk-and-reward.jpg)

**Caption:** *Figure 1. Two ways to the same goal. Nobody is forced to be brave.*

**Diagram description:** A stick figure on the left faces a Goal flag on the right with two paths: an upper dashed arc labeled "Safe: slow, 1 coin" holding 1 coin, and a lower red arrow labeled "Risky: fast, 3 coins" passing three sets of spikes with 3 coins placed beside them.

## 1. How to build it

- **a) Give a safe option.** Anyone should be able to finish the slow way.
- **b) Put the prize next to the danger.** The reward and the risk belong in the same place.
- **c) Show both before the choice.** A risk only counts if the player saw it coming.

## Listing 1. Paste this into your AI

```text
Add a risky route beside every safe one. It should be faster and hold about three times the reward. Make the danger visible before the player commits.
```

## 2. Seen in

*Burnout*. Driving into oncoming traffic fills your boost.

## 3. Common mistake

Paying so much for the risk that the safe route is never worth taking.
