<a id="lure"></a>

# Lure

<a id="lure-1"></a>

## What is the impact of using multiple Lure gags?

In Toontown Rewritten, using several Lure gags together makes the Lure more accurate and nothing else:

- The highest-level Lure gag sets the base accuracy for all of them. An organic gag counts with its extra 10, so an organic gag can be the one that sets it.
- Lure gags of the same targeting type earn a Lure Bonus of 20, 15, or 10. Two group Lures qualify, and so do two Dollar Bills. A group Lure and a Dollar Bill together don't. The bonus is smaller when the extra gags are of a lower level.
- Rounds don't stack. That mechanic was removed in v3.0.0, so the cogs stay lured for as long as the gag that lured them allows.

The rest of this answer describes Toontown Online.

When two or more Lure gags are picked, the result of the weakest is calculated first using the highest possible value for `trackExp` according to the details outlined in [its section](ch01-01-toon-attack-accuracy.md#toon-atk-acc-4). From here, there are two options for all subsequent Lure gags:

1. If the current Lure gag is single-cog and the previous hit or the current Lure gag is multi-cog, the previous Lure's result is applied to the current.

2. If the current Lure gag is single-cog, the previous was multi-cog *and* the previous missed, the current is calculated independently. In other words, this is this only case in which sequential Lure gags could have different results.

In either case, rounds are stacked based on the Lure's target. So, multiple single-cog Lures only stack rounds if they have the same target, while multiple multi-cog Lures always stack across all cogs. If a combination of single- and multi-cog Lures is used, rounds only stack on the target(s) which overlap.

If multiple toons with the same experience level in Lure (e.g., maxed) use the same Lure gag, there is no impact on accuracy.

See the [section on multiple gag usage](ch02-11-misc.md#misc-2) for more general information.

### Battle Simulations

- [$1 Bill & $10 Bill (same target)](http://pastebin.com/rzUCvWPs)
- [$1 Bill & Hypno Goggles (single target)](http://pastebin.com/yNUrv0h7)
- [$1 Bill & Presentation (single target)](http://pastebin.com/qGZdyJUB)
- [Small Magnet & $10 Bill (single target)](http://pastebin.com/wagzTZfp)
- [Small Magnet & Big Magnet (single target)](http://pastebin.com/Saw5PygN)
- [Small Magnet & Hypno Goggles (single target)](http://pastebin.com/D9f7HZrn)

<a id="lure-2"></a>

## Can lured Cogs wake up early?

Not in Toontown Rewritten. Since v3.3.0 (May 30, 2022), the Lured effect has no random chance to end early: a lured cog stays lured for the gag's full number of rounds unless something hits it. Toontown Rewritten's Lure gags show that number in battle. Presentation lures for 8 rounds and Lil Oldman for 5.

In Toontown Online they can. When a Lure gag is used, a variable named `wakeupChance` is set:

```python
wakeupChance = 100 - (atkAcc * 2)
```

Thus, if your `atkAcc` is below 50%, there is a chance a given Cog will wake up early. This is checked each round for each lured Cog:

```python
return self.__suitIsLured(suitId) and \
   self.currentlyLuredSuits[suitId][0] > 0 and \
   random.randint(0, 99) < \
   self.currentlyLuredSuits[suitId][2]
```

If the result of `random.randint(0, 99)` is less than `wakeupChance`, the Cog will unlure early.

It is important to note that the `atkAcc` used here does not include accuracy bonuses; it is instead the result of `atkAccResult` which is written to before accuracy bonuses are calculated:

```python
def __calcToonAtkHit(self, attackIndex, atkTargets):
	...
	atkAccResult = attackAcc
	if debug:
	    self.notify.debug("setting atkAccResult to %d" % atkAccResult)
	acc = attackAcc + self.__calcToonAccBonus(attackIndex)
	...
	return (not attack[TOON_ACCBONUS_COL], atkAccResult)
...
def __calcToonAtkHp(self, toonId):
	...
	atkHit, atkAcc = self.__calcToonAtkHit(toonId, targetList)
```
Because of this, `wakeupChance` cannot be offset with accuracy bonuses, and is only affected by `propAcc`, `trackExp`, and `tgtDef`.

With the above in mind, it can also be useful to think in terms of `wakeupChance`'s probabilistic complement: The probability that a given Lure will hold for a specific number of rounds. The following equation can be used to determine the probability that a single cog will stay lured for N rounds:

```
Given (Max rounds - N) >= 0,

P(N rounds) = [1 - (wakeupChance / 100)] ^ (N - 1)
```

Here are some example calculations:

```
Given: a Lureless toon using Lil' Oldman

Questions:

a. what is the probability that a level 12 cog will stay lured for 3 rounds?
b. what is the probability that 4 level 12 cogs will stay lured for 3 rounds?

Answer:

a.

1. atkAcc = 70 (propAcc) + 0 (trackExp) + (-55) (tgtDef) = 15
2. wakeupChance = 100 - (15 * 2) = 70
3. P(3 rounds) = [1 - (70 / 100)] ^ (3 - 1) = 0.09 (Check: 4 - 3 >= 0? Yep.)

b.

1. The probability that a single level 12 cog will stay lured for 3 rounds is 9.0%.
2. The probability that all 4 will stay lured for 3 rounds is (.09) ^ 4 = 0.00006561.
```

### Battle Simulations

- [Maxed Lure; Lil' Oldman; Level 12 cog](http://pastebin.com/pr9LVZZ8)
- [Lureless; Lil' Oldman; Level 12 cog](http://pastebin.com/q8Q51Fm3)
