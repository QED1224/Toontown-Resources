<a id="toontasks-main"></a>

# Toontasks

<a id="taskprocess"></a>

## Toontask Item Recovery Process

Every Toontask that requires the player to recover an item, either from a Cog, or from Fishing, has an assigned difficulty level for recovering the item. The difficulty variables are written as `VeryEasy`, `Easy`, `Medium`, `Hard`, and `VeryHard`. A table below shows the associated probability with each variable.

|   Difficulty     | Percentage |
|:----------------:|:----------:|
| `VeryEasy`       | 100        |
| `Easy`           | 75         |
| `Medium`         | 50         |
| `Hard`           | 25         |
| `VeryHard`       | 20         |

For item recovery tasks associated with Cogs, a random number is generated such that 0.0 <= `test` < 1.0. If `test` * 100 is <= the recovery rate, the player will obtain the item. Otherwise, they will fail to recover the item. Each time the condition for the item recovery is fulfilled, another probability roll for the item is added.

For item recovery tasks associated with Fishing, see the process outlined in [Fishing](ch01-05-fishing.md#fishing-main) for more details.

Toontown Rewritten added a mechanic "to improve Toon luck" on these tasks in v3.5.1, without describing it, and rebuilt its Toontask system in v4.2.0. The process above is Toontown Online's.

A list of item recovery tasks and their associated percentages can be seen at [Appendix F](appendix-f-toontask-item-recovery-rates.md#appendix-f).
