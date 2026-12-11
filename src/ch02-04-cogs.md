<a id="cogs"></a>

# Cogs

<a id="cogs-1"></a>

## How does a cog decide to join a battle?

To determine if a cog will join a battle or not, the game uses an array called `JCHANCE`. `JCHANCE` contains an index of probabilities for a cog joining a battle. The values for `JCHANCE` are the same in every zone.

| Index # |  0 |  1 |  2  |  3  |  4  |  5  |
|:-------:|:--:|:--:|:---:|:---:|:---:|:---:|
|`JCHANCE`| 1  |  5 |  10 |  40 |  60 |  80 |

To determine the number used for `JCHANCE`, the following formula is used.

```
(# of Toons currently in battle - # of Cogs that have joined the battle) + 2
```

Where the result given from the above formula corresponds to the index within the array.

Once the game determines the `JCHANCE` probability, a random number is generated such that 0 <= X <= 99. If X is less than `JCHANCE`, the cog will join the battle. Otherwise, the cog will fly away. If the battle reaches a point where the index number is <= -1, no further cogs will join the battle.
