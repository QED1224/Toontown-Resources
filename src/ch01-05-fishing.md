<a id="fishing-main"></a>

# Fishing

## `itemType`

`itemType` is the primary factor in determining the result of a successful cast. To begin, the game will first check to see if the player has any active fishing quests. If the player does, the game will use the following process.

1: A random number is generated such that 0.0 <= `test` < 1.0 * 100.

2: Obtain the item recovery rate for the current quest, `chance`.

(See [Toontask Item Recovery Process](ch01-06-toontasks.md#taskprocess) and [Appendix F](appendix-f-toontask-item-recovery-rates.md#appendix-f) for more information.)

If `test` is less than or equal to `chance` , the player will obtain the item. If the player does *not* have any active fishing quests, or `test` is greater than `chance`, the game will instead use the following process to determine the `itemType` the player will get.

1: A random number is generated such that 0.0 <= `rand` < 1.0 * 100.

2: `rand` is compared to a `cutoff` range shown by the following table.

```python
ProbabilityDict = {93: FishItem,
 94: JellybeanItem,
 100: BootItem}
```

Given the above table, the probabilities for each possible `itemType` are `FishItem` (94%), `JellybeanItem` (1%), and `BootItem` (5%).

## `FishItem`

Every fish has three components: genus, species and weight. Genus and species are randomly selected from a list, `fishList`, which is formed as follows.

- `rarity`:

```python
rarity = int(ceil(10 * (1 - pow(diceRoll, RodRarityFactor))))
if rarity <= 0:
    rarity = 1
```
Where `diceRoll` is a pseudorandom real number such that 0.0 <= `diceRoll` < 1.0 and `RodRarityFactor` is given by the following table.

The 4.3 in the table is `GlobalRarityDialBase`. It is Toontown Online's value. Toontown Rewritten lowered it on February 1, 2015, to somewhere between 3.5 and 3.8 by this guide's estimate at the time, and lowered fish rarity again in v3.7.0 without saying by how much. A lower value makes rare fish more common.

|   Rod    | `RodRarityFactor` |
|:--------:|:-----------------:|
| Twig     | 1 / 4.3           |
| Bamboo   | 1 / (4.3 * 0.975) |
| Hardwood | 1 / (4.3 * 0.95)  |
| Steel    | 1 / (4.3 * 0.90)  |
| Gold     | 1 / (4.3 * 0.85)  |

- `fishList`:

After the calculation of `rarity`, the possible fish are narrowed by pond location and rod used. Then, the possible fish are further subdivided into multiple `fishList`s, each associated with a particular `rarity` value. All possible combinations can be [seen here](http://pastebin.com/as4BKA3E).

That list is Toontown Online's. In v3.7.0, Toontown Rewritten moved several rare fish to different ponds and changed some of their rarities.

After selecting a genus and species, the fish's weight is calculated according to the following process:

```python
minWeight = max(minFishWeight, minRodWeight)
maxWeight = min(maxFishWeight, maxRodWeight)
randNumA = random.random() # A real number between 0.0 and 1.0
randNumB = random.random() # A real number between 0.0 and 1.0
randNum = (randNumA + randNumB) / 2.0
randWeight = minWeight + (maxWeight - minWeight) * randNum
randWeight = int(round(randWeight * 16))
```

Once the fish's weight is determined, its overall Jellybean value is calculated with the following function:

```python
rarity = getRarity(genus, species)
rarityValue = pow(RARITY_VALUE_SCALE * rarity, 1.5)
weightValue = pow(WEIGHT_VALUE_SCALE * weight, 1.1)
value = OVERALL_VALUE_SCALE * (rarityValue + weightValue)
finalValue = int(ceil(value))
```

Where `RARITY_VALUE_SCALE` = 0.2, `WEIGHT_VALUE_SCALE` = 0.05 / 16.0, and `OVERALL_VALUE_SCALE` = 15.

If no `fishList` is associated with the calculated `rarity` value, a Balloon Fish weighing 0lbs will be caught. Toontown Rewritten removed this case in v3.7.0: the catch rerolls to the next rarity down instead.

Toontown Rewritten also rebalanced fish values in v3.7.0 to pay more for heavier and rarer fish, so the scale constants above are Toontown Online's.

## `JellybeanItem`

In this case, Jellybeans are awarded according to the following table.

|   Rod    | Jellybeans |
|:--------:|:----------:|
| Twig     | 10         |
| Bamboo   | 20         |
| Hardwood | 30         |
| Steel    | 75         |
| Gold     | 150        |

## `BootItem`

In this case, a boot will be caught.
