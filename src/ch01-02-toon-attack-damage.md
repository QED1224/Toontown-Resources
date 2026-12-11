<a id="toon-atk-dmg"></a>

# Toon Attack Damage

## Gag Damage

Gag damage is based on the amount of experience earned in a particular track. The following three steps outline the process that is used to convert from experience earned to damage.

- `expVal`:

```python
expVal = min(exp, maxE)
```
`exp` and `maxE` represents the amount of experience earned and the maximum amount of experience possible for the gag being used, respectively.

- `expPerHp`:

```python
expPerHp = float(maxE - minE + 1) / float(maxD - minD + 1)
```
`minE` is the minimum amount of experience necessary to gain access to the gag being used. `minD` and `maxD` are the minimum and maximum amount of damage for the gag being used, respectively.

- Finally, `damage`:

```python
damage = floor((expVal - minE) / expPerHp) + minD
```

Toontown Rewritten has changed the damage range of a few gags: Trapdoor is 75–85, Railroad is 200, and Safe is 60–70, where it used to be a flat 60. On the Toon-up side, Pixie Dust heals 50–60 and Juggling Cubes 75–105.

An organic gag gets a bonus on top of `damage`. In Toontown Rewritten the bonus is 20% for Toon-up, 15% for Squirt and Drop, and 10% for Trap, Sound, and Throw, rounded up.

## `hpBonus`

`hpBonus` is applied in any case where multiple gags of the same track are used in the same round, on the same target. It is calculated as follows.

```python
hpBonus = ceil(totalDmgs * 0.20)
```
([See definition of `ceil` here](https://docs.python.org/2/library/math.html#math.ceil))

Where `totalDmgs` represents the total amount of damage done by the particular track, on the particular target.

`hpBonus` does not apply to Lure or Trap gags.

In Toontown Online, a level 7 gag used alongside a lower gag of the same track on one cog spread `hpBonus` to every cog the level 7 gag hit. In Toontown Rewritten, only the cogs hit by both gags get it.

## `kbBonus`

`kbBonus` applies whenever a lured target is attacked with Throw or Squirt. Toontown Rewritten fixed the bug described in this section on February 1, 2015, so there the bonus goes to the cog that was hit.

In Toontown Online, `kbBonus` should have applied in any case in which a lured target was attacked with Throw or Squirt. It was calculated as follows.

```python
kbBonus = totalDmgs * 0.50
```
Where `totalDmgs` represented the total amount of damage done on the particular lured target.

However `kbBonus` was affected by a long-standing bug which was caused by the fact that `kbBonus` was assigned based on cog position instead of cog ID. This meant that `kbBonus` was dependent on consistent ordering. For example, consider the following situation:

```
D C B A

   1
```

Here, we have four *lured* cogs (D, C, B, and A) against 1 toon. This cog ordering was represented by a list named `activeSuits` (that is, `[A, B, C, D]`). There were, however, other representations including `suits`, `joiningSuits` and `pendingSuits` -- none of which were guaranteed to be ordered in the same way.

Now, consider that Toon 1 uses a Birthday Cake on cog C (index 2).

```
:BattleCalculatorAI(debug): activeSuits = [A, B, C, D]
:BattleCalculatorAI(debug): suits = [A, D, B, C]
```

In the above, `activeSuits` is ordered as expected and would result in cog C getting the bonus. However, the game actually used the ordering of `suits`!

```
:BattleCalculatorAI(debug): track = 4
:BattleCalculatorAI(debug): tgtPos = suits.index(C) = 3
:BattleCalculatorAI(debug): kbBonuses[tgtPos][track] = [0, 100.0]
:BattleCalculatorAI(debug): Applying kbBonus (100.0 * 0.5 dmg) to activeSuit at tgtPos 3
:BattleCalculatorAI(debug): activeSuit C takes 100.0 damage
```
As you can see, it used the index of cog C from `suits` on the cog at the same index in `activeSuits`, which was cog D.

## Carryover

Toontown Rewritten removed carryover in v3.0.0. When a Version 2.0 cog's first layer is destroyed, any damage left over from the same track is discarded and the skelecog appears at full health. Since v4.0.0, that skelecog can also attack in the same round.

The rest of this section describes Toontown Online.

"Carryover" damage only applies to version 2.0 cogs. Every time an instance of damage is done, the game checks to see if the cog is dead. Once the first layer is destroyed, any further instances of damage bleed through to the skelecog layer. The game calculates the instances of damage in the order of gag damage (Red), `hpBonus` (Yellow) and then `kbBonus` (Orange).

Suppose we have 3 toons use maxed Storm Clouds against a lured Level 12 The Big Cheese V2.0.

```
Toon 1 = 80 damage (Red). Is the cog destroyed? No, HP = 120.
Toon 2 = 80 damage (Red). Is the cog destroyed? No, HP = 40.
Toon 3 = 80 damage (Red). Is the cog destroyed? Yes, but it is a version 2.0, so revive it with max HP.
hpBonus is calculated (240 * 0.20 = 48). Is the skelecog destroyed? No, HP = 152.
kbBonus is calculated (240 * 0.5 = 120). Is the skelecog destroyed? No, HP = 32.
```
