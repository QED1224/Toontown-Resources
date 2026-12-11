<a id="misc"></a>

# Misc

<a id="misc-1"></a>

## Do some Shopkeepers sell more accurate gags?

No, there's no evidence that Shopkeepers had any impact on gag accuracy.

<a id="misc-2"></a>

## When multiple gags of the same track were used on the same cog, how is accuracy calculated?

The first aspect that must be understood is how toon attacks were ordered, in which there are three steps:

1. The position of each toon in battle, from right to left, represents the initial attack order.
2. Order by track: Toon-up, Trap, Lure, Sound, Throw, Squirt and then Drop.
3. Order by gag level (lowest to highest) within each track.

From here, for all calculation purposes, attacks are considered in pairs (the previous attack and the current attack) within each track.

Now, we need to cover four more sub-cases:

1. Toon-up gags are always evaluated independently.
2. Lure gags are only evaluated independently when using a combination of multi- and single-cog Lures, and a multi-cog Lure is the lowest level ([see the multi-Lure section for details](ch02-03-lure.md#lure-1)). In all other cases, the result of the lowest Lure gag is applied to all subsequent Lures.
3. Sound gags always inherit the result of the lowest Sound gag used.
4. For all other tracks, if the previous gag in the particular track has the same target as the current, the current inherits the result of the previous.

<a id="misc-3"></a>

## Is it possible for two gags of the same track, aiming for the same cog, to have different hit/miss results?

Not in Toontown Rewritten. Since v2.2.0 (July 20, 2018), "Gags of the same type against the same Cog will now either all miss or all hit in that round."

In Toontown Online, yes. Due to how toon attacks are ordered (see previous question), it is possible for "mismatches" to occur. Essentially, this is caused by the fact that attacks are only considered in pairs. For example, consider the following scenario with three Trapless toons who have maxed gags (1 - 3) and two level 12 cogs (A and B):

```
 B A
3 2 1
```

- Toon 1 uses a Safe on Cog A
- Toon 2 uses a Safe on Cog B
- Toon 3 uses a Safe on Cog A

Here, the attack order is 1, 2, 3 which means:

1. Toon 1's Safe is evaluated.
2. Toon 2's Safe is evaluated, but isn't assigned the result of 1 because it had a different target.
3. Toon 3's Safe is evaluated, but isn't assigned the result of 2 because it had a different target.

So, in this situation, it is possible for only one Safe to hit Cog A.

At first glance this may appear to be rather undesirable, however it's important to fully understand the impact of independent calculations. There are two key areas to consider: expected damage and battle duration.

Let's first look at the expected damage on cog A *without an attack mismatch*.

```
 B A
3 2 1

- Toon 1 uses Safe on cog A
- Toon 2 uses Safe on cog A
- Toon 3 uses Safe on cog B

atkAcc = 50 + 60 + (-55) + 0 = 55

P(Toon 1 and Toon 2 hit) = atkAcc / 100 = 0.55
P(only Toon 1 hit or only Toon 2 hit) = 0 (shared calculation)
P(Toon 1 and Toon 2 miss) = 1 - P(Toon 1 and Toon 2 hit) = 0.45
P(at least Toon 1 or Toon 2 hit) = P(Toon 1 and Toon 2 hit) = 0.55
```

In this case, there is a 55% chance (both Safes hit) that damage was done to cog A and a 45% chance (both Safes miss) that no damage is done

Now, let's look at the expected damage on cog A *with an attack mismatch*.

```
 B A
3 2 1

- Toon 1 uses Safe on cog A
- Toon 2 uses Safe on cog B
- Toon 3 uses Safe on cog A

atkAcc = 50 + 60 + (-55) + 0 = 55

P(Toon 1 and Toon 3 hit) = (atkAcc / 100) ^ 2 = 0.3025
P(only Toon 1 hit or only Toon 3 hit) = (0.45 * 0.55) * 2 = 0.495
P(Toon 1 and Toon 3 miss) = (1 - atkAcc / 100) ^ 2 = 0.2025
P(at least Toon 1 or Toon 3 hit) = 0.3025 + 0.495 = 0.7975
```

You'll note that the odds that two Safes hit cog A fell by 24.75 percentage points (0.3025 vs. 0.55) compared to without an attack mismatch. However, this decrease didn't lower the expected number of Safes that hit, which is 1.1 either way (2 * 0.55 vs. 2 * 0.3025 + 0.495): the hits were simply more evenly distributed. This is evident in the probability that at least one Safe hit, which is 79.75% vs. 55% *in favor of attack mismatches*.

The one thing a mismatch does cost is [`hpBonus`](ch01-02-toon-attack-damage.md), which is only paid when both Safes hit. Counting it, two Safes at 60 damage each are worth an expected 79.2 damage without a mismatch (0.55 * 144) and 73.26 with one (0.3025 * 144 + 0.495 * 60), or about 7.5% less. The Safe simulation linked below agrees: a level 12 Big Wig lasted an average of 3.88 rounds with mismatches and 3.64 without. To further clarify the difference, let's take a closer look at the possible outcomes.
```
HH = Both hit
HM = First hit, second miss
MH = First miss, second hit
MM = Both miss
```
As you can see, there are three outcomes which resulted in damage to a cog: HH, HM and MH. However, without attack mismatches, accuracy inheritance eliminated both HM and MH. This loss of opportunity could only be offset by a large increase in the probability of HH. For instance, in the above example there's a difference of 24.75 percentage points, which is just enough to make up for the loss in base damage (see [Level 12 Big Wig; Safe + Safe](http://pastebin.com/bzugMzEs)). Thus, the key factor is the fact that as the probability of HH increased, the difference between the probability of HH with and without attack mismatches decreased. Take, for example, maxed Storm Cloud:

```
 B A
3 2 1

atkAcc = 95 + 60 + (-55) + 0 = 100 (capped to 95).

a) No mismatches

- Toon 1 uses Storm Cloud on cog A
- Toon 2 uses Storm Cloud on cog A
- Toon 3 uses Storm Cloud on cog B

P(Toon 1 and Toon 2 hit) = atkAcc / 100 = 0.95
P(only Toon 1 hit or only Toon 2 hit) = 0 (shared calculation)
P(Toon 1 and Toon 2 miss) = 1 - P(Toon 1 and Toon 2 hit) = 0.05
P(at least Toon 1 or Toon 2 hit) = P(Toon 1 and Toon 2 hit) = 0.95

b) Mismatches

- Toon 1 uses Storm Cloud on cog A
- Toon 2 uses Storm Cloud on cog B
- Toon 3 uses Storm Cloud on cog A

P(Toon 1 and Toon 3 hit) = (atkAcc / 100) ^ 2 = 0.9025
P(only Toon 1 hit or only Toon 3 hit) = (0.05 * 0.95) * 2 = 0.095
P(Toon 1 and Toon 3 miss) = (1 - atkAcc / 100) ^ 2 = 0.0025
P(at least Toon 1 or Toon 3 hit) = 0.9025 + 0.095 = 0.9975
```

As shown above, in this case there is only a difference of 4.75 percentage points in the probability of HH. You might be tempted to point out that we also only saw an increase of 4.75 percentage points in P(at least Toon 1 or Toon 2 hit), which is true, but there's another factor: one hit was significantly better than no hits. Think about it in terms of the number of possible ways to defeat a cog:

```
Cog HP = 200

a) No mismatches

1. HH + 32 = (80 + 80) + 32 = 192 (P = 0.95)
2. 192 + (HH + 32) = 384 (P = 0.9025).

b) Mismatches

1. HH + 32 = (80 + 80) + 32 = 192 (P = 0.9025).
2. 192 + (HH + 32) = 384 (P = 0.8145)

OR

1. HH + 32 = (80 + 80) + 32 = 192 (P = 0.9025).
2. 192 + HM = 192 + 80 = 272 (P = 0.042869).

OR

1. HH + 32 = 192 (P = 0.9025).
2. 192 + MH = 192 + 80 = 272 (P = 0.042869).

OR

1. MH = 80 (P = 0.0475).
2. 80 + (HH + 32) = 272 (P = 0.042869).

OR

1. HM = 80 (P = 0.0475).
2. 80 + (HH + 32) = 272 (P = 0.042869).
```
As you can see, attack mismatches give us 5 ways to win versus only 1 without them. With the above in mind, we can conclude that attack mismatches should be preferred in any of the following scenarios.

- If either gag is capable of defeating the given cog in one round.
- Assuming maxed gags, when any combination of Throw and Squirt is used.

### Battle Simulations

- [Level 12 Big Wig; Whole Cream Pie + Birthday Cake](http://pastebin.com/gLBF00qr)
- [Level 12 Big Wig; Safe + Safe](http://pastebin.com/bzugMzEs)
- [Level 12 Big Wig; Storm Cloud + Storm Cloud](http://pastebin.com/9H3u0B4H)
- [Level 5 Bottom Feeder; Safe + Safe](http://pastebin.com/DM3tf9eg)

<a id="misc-4"></a>

## Do Fires count as a stun?

Not in Toontown Rewritten, where rewards such as Pink Slips stopped stunning in v4.0.0.

In Toontown Online, Fires count as a stun, so long as the gag(s) used afterwards were multi-target gags. Fires do not count as a stun for single target gags.

### Battle Simulations

- [1 Fire & Hypno Goggles](http://pastebin.com/yqU1WxdX)
