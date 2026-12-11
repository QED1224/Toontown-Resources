<a id="fishing"></a>

# Fishing

<a id="fishing-1"></a>

## Is using a Twig Rod more beneficial to catch light-weight Ultra Rares than a Gold Rod?

In order for any fishing rod to obtain an ultra-rare fish, its [rarity value](ch01-05-fishing.md#fishitem) must be 10. Given how rarity is calculated, we can solve for the minimum `diceRoll` values necessary for both the Twig and Gold rods.

For the Twig rod, we have:

```
rarity = int(ceil(10 * (1 - pow(diceRoll, 1 / 4.3))))
```

We know that `ceil(X) = 10` for any X such that 9 < X <= 10, which implies that:

```
10 * (1 - diceRoll ^ (1 / 4.3)) > 9 =>

1 - diceRoll ^ (1 / 4.3) > 0.9 =>

(-1) * diceRoll ^ (1 / 4.3) > -0.1 =>

diceRoll ^ (1 / 4.3) < 0.1 =>

(diceRoll ^ (1 / 4.3)) ^ 4.3 < 0.1 ^ 4.3 =>

diceRoll < 0.00005 => P(rarity = 10 | Twig) = P(diceRoll < 0.00005)
```

Since Python’s [`random` function](https://docs.python.org/2/library/random.html) generates a random float uniformly in the semi-open range [0.0, 1.0), we can approximate the above with `diceRoll ~ U(0,1)`:

```
P(rarity = 10 | Twig) = (0.00005 - 0) / (1 - 0) = 0.00005
```

Using the same technique for the Gold rod, we find that:

```
P(rarity = 10 | Gold) = 0.000221
```

Therefore, we can conclude that a Gold rod is about 4.4 times as likely to get `rarity = 10` as a Twig rod (0.000221 / 0.00005). However, we also need to consider the probabilities associated with each pond. In particular, for any pond, we have:

```
P(ultra rare) = P(rarity = 10 | rod) * P(ultra rare | pond)
```

Looking back at our [`fishList`s](http://pastebin.com/as4BKA3E), we see that the highest possible value for `P(ultra rare | pond)` is 0.5. So, for a Twig rod to be more beneficial than Gold rod, we need:

```
0.00005 * 0.5 > 0.000221 * Y => Y < 0.113122
```

Since this is never true, the odds of catching an ultra-rare fish are not better with a Twig rod than a Gold rod at any pond.

These numbers are Toontown Online's. Toontown Rewritten has lowered fish rarity twice, which amounts to lowering the 4.3 in the equations above. That narrows the gap without closing it: for a base value of `b`, the Gold rod is `10 ^ (0.15 * b)` times as likely to roll `rarity = 10`, which is 4.4 at 4.3 and still about 3.3 at 3.5. Toontown Rewritten also moved several ultra-rare fish to new ponds in v3.7.0, so the pond-by-pond half of this answer would need its current fish lists to confirm.
