<a id="ceo"></a>

# C.E.O.

<a id="ceo-1"></a>

## How does the C.E.O. choose which attack to use?

In Toontown Online, every 5 seconds, the C.E.O. has a 20% chance to use its Fore! attack and an 80% chance to use a directed attack.

Toontown Rewritten changed this on May 16, 2017. The C.E.O. now builds a randomly ordered list of attacks and works through it before building another. How he picks a toon didn't change.

<a id="ceo-2"></a>

## How does the C.E.O. choose which toon(s) to attack?

Every time a toon records a hit on the C.E.O., its ID and associated damage are added to `threatDict`, a Python dictionary which tracks the amount damage done by each toon. A golf ball hit is worth 0.1 and a Seltzer Bottle hit is worth the damage indicated in-game. In Toontown Rewritten, a Seltzer Bottle deals 6, 12, or 24 damage depending on its charge, and the C.E.O. has 2,000 health.

Each time a directed attack is chosen, assuming there are unflattened toons, the C.E.O. has a 10% chance to attack a toon at random. Otherwise, 90% of the time, the toon who inflicted the most damage is chosen. In the case of a tie, a toon is selected at random from a list of toons who dealt the same amount of damage.

Once a toon is picked, an attack is chosen based on the state of the toon:

- If the toon was roaming, the directed golf attack was used.
- If the toon was on a table, there was a 25% chance that Throw Gears was used and a 75% chance that the C.E.O. rolled over the occupied table.

After the attack is completed, the toon's damage total in `threatDict` is reduced by 25%.

<a id="ceo-3"></a>

## How does the C.E.O. decide to continue moving or not?

If the C.E.O. is moving towards a toon on a table, and that particular toon hopped off the table, a random number is generated such that 0.0 <= X < 1.0. If X is less than 0.5, the C.E.O. will stop moving towards that table, and choose to do another attack. Otherwise, the C.E.O. will run over the table and stop on top of it.

<a id="ceo-4"></a>

## How long can it take a Cog to consume an oil can?

The tables in this answer are Toontown Online's. Since v4.4.0, Toontown Rewritten uses the same eating and hunger times at every difficulty, and hasn't published them. Its banquet round lasts 270 seconds plus 15 for each difficulty tier above the first, and its banquet cogs take damage from oil cans and return to full health if they get angry.

To determine how long it will take for a Cog to fully consume an oil can in the banquet round, a base number called `eatingDuration` is first established based on the difficulty setting of the C.E.O. battle. The values for `eatingDuration` are as follows.

|   Difficulty     | `eatingDuration` |
|:----------------:|:----------------:|
| 1 Fire           | 25               |
| 2 Fires          | 26               |
| 3 Fires          | 27               |
| 4 Fires          | 28               |
| 5 Fires          | 29               |

For each Cog in the banquet, a random integer is generated such that -5 <= X <= 5. This number is then added to the `eatingDuration` for that Cog. The final result is how long it will take for a Cog to fully consume an oil can, in seconds.

After a Cog has fully consumed an oil can, the amount of time before the Cog will become angry is determined by a base variable, `hungryDuration`. `hungryDuration` is determined based on the difficulty setting of the C.E.O. battle. The chart below contains all the base values for `hungryDuration`.

|   Difficulty     | `hungryDuration` |
|:----------------:|:----------------:|
| 1 Fire           | 30               |
| 2 Fires          | 28               |
| 3 Fires          | 26               |
| 4 Fires          | 24               |
| 5 Fires          | 22               |

For each Cog in the banquet, a random integer is generated such that -5 <= X <= 5. This number is then added to the `hungryDuration` for that Cog. The final result is how long it will take for a Cog to become angry after consuming an oil can, in seconds.
