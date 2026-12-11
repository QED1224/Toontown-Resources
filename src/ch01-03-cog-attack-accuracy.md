<a id="cog-atk-acc"></a>

# Cog Attack Accuracy

The following three sections outline the calculations that are performed for each active cog in battle.

The process is Toontown Online's, and so are the values in the appendices it points to. Toontown Rewritten rebalanced the damage, accuracy, and frequency of every cog attack in v4.0.0 and added twelve new ones, without publishing the new values. It also set a floor: a Cogs Miss SOS card lowers a cog attack's accuracy by 75, but never below 5.

<a id="cog-atk-acc-1"></a>

## Which attack will be used?

There are two variables used in the calculation of `atk` (the attack to be used): `theSuit` and `attacks`. The former represents the cog being used in the calculation, while the latter was a tuple containing the information for each of `theSuit`'s possible attacks. Also note that a "relative" cog level is used for frequency calculation purposes. This was calculated as follows.
```
relative level = cog level - base level
```
Where "cog level" is the actual level and "base level" is the lowest possible level. From here, the `pickSuitAttack` function uses the following process to determine which attack to use:

1. A pseudorandom integer `randNum` is generated such that 0 <= `randNum` <= 99.
2. The attack frequencies associated with `theSuit`'s relative level are then iteratively summed. This sum is stored in a variable `count`.
3. On each iteration, `randNum` is compared to `count`.
    - if `randNum` is less than `count`, `attackNum` is assigned an integer representing the number of completed iterations (starting at 0).
    - if `randNum` is greater than or equal to `count`, the loop continued.
4. `attackNum` is returned.

Let's look at an example. Here's the output of a simulation of the above algorithm for a Level 3 Yesman:

```
:SuitBattleGlobals(LP): Entering pickSuitAttack...
:SuitBattleGlobals(LP): Attacks ...
:SuitBattleGlobals(LP): RubberStamp with freq = 35
:SuitBattleGlobals(LP): RazzleDazzle with freq = 25
:SuitBattleGlobals(LP): Synergy with freq = 5
:SuitBattleGlobals(LP): TeeOff with freq = 35
:SuitBattleGlobals(LP):
	randNum = 60
	count = 0
	index = 0
:SuitBattleGlobals(LP): Looping through attacks...
:SuitBattleGlobals(LP):
	count = 35 (RubberStamp)
	index = 0
:SuitBattleGlobals(LP): 60 < 35? => False
:SuitBattleGlobals(LP):
	count = 60 (RubberStamp + RazzleDazzle)
	index = 1
:SuitBattleGlobals(LP): 60 < 60? => False
:SuitBattleGlobals(LP):
	count = 65 (RubberStamp + RazzleDazzle + Synergy)
	index = 2
:SuitBattleGlobals(LP): 60 < 65? => True
:SuitBattleGlobals(LP): Picking Synergy...
```

As you can see above,

- `RubberStamp` had a 35% chance of being selected (0 <= `randNum` < 35)
- `RazzleDazzle` had a 25% chance of being selected (35 <= `randNum` < 60)
- `Synergy` had a 5% chance of being selected (60 <= `randNum` < 65)
- `TeeOff` had a 35% chance of being selected (65 <= `randNum` < 99)

In addition, since `randNum` has an equal chance to be any integer between 0 and 99, we expected to see (roughly) the above percentages as the number of trials got sufficiently large. Here are the results of simulating a Level 3 Yesman choosing an attack 5000000 times:

```
Cog: Yesman
Level: 3
Trials: 5000000
RubberStamp: 1750610 (35.0122%)
RazzleDazzle: 1250705 (25.0141%)
Synergy: 249389 (4.98778%)
TeeOff: 1749296 (34.98592%)
```

So, for any cog, the probability that a given attack will be chosen is equal to the attack's frequency value as listed in [Appendix A](appendix-a-cog-attack-frequencies.md#appendix-a).

<a id="cog-atk-acc-2"></a>

## Which toon(s) will be attacked?

Each active cog uses to following process to determine its target(s).

- If the selected cog attack is a group attack, all active toons are attacked (see previous section).
- If the current cog hasn't taken any damage or `randNum` is >= 75, a toon is selected at random.

If neither of the above are true, the following algorithm is used to select a toon:

1. The total amount of damage done to the current cog is stored in a variable `totalDamage`.
2. The relative contributions by each toon, (contributed / `totalDamage`) * 100, are stored in a list `dmgs`.
3. A pseudorandom integer `randNum` is generated such that 0 <= `randNum` <= 99.
4. The values in `dmgs` are then iteratively summed. This sum is stored in a variable `count`.
5. On each iteration, `randNum` is compared to `count`.
    - if `randNum` is less than `count`, an integer representing the number of completed iterations is returned (starting at 0).
    - if `randNum` is greater than or equal to `count`, the loop continued.
6. If no toon is found by the above, a toon is selected at random.

An example of the above process can be seen in the following.

```
:BattleCalculatorAI(debug): Attack [100000003L, 3, 3, 0, [16.0, -1], 0, 0, [-1, -1], 0, 0] has hit
:BattleCalculatorAI(debug): 401003878: suit takes 21.0 damage
:BattleCalculatorAI(debug): Attack [100000002L, 5, 3, 401003878, [21.0, -1], 0, 0, [-1, -1], 0, 0] has hit
:BattleCalculatorAI(debug): Final Toon attack: [100000003L, 3, 3, 0, [16.0, -1], 0, 0, [-1, -1], 0, 0]
:BattleCalculatorAI(debug): Final Toon attack: [100000002L, 5, 3, 401003878, [21.0, -1], 0, 0, [-1, -1], 0, 0]
:BattleCalculatorAI(debug): __updateLureTimeouts()
:BattleCalculatorAI(debug): Lured suits: {}
:BattleCalculatorAI(debug): Lured suits: {}
:SuitBattleGlobals(debug): pickSuitAttack: rolled 21
:SuitBattleGlobals(debug): picking attack 0
:BattleCalculatorAI(debug): randNum chance = 36
:BattleCalculatorAI(debug): randNum = 36
:BattleCalculatorAI(debug): totalDamage for toon # 100000002 = 21.0
:BattleCalculatorAI(debug): totalDamage for toon # 100000003 = 16.0
:BattleCalculatorAI(debug): Toon # 100000002 has contributed 56.7567567568 percent of damage total
:BattleCalculatorAI(debug): Toon # 100000003 has contributed 43.2432432432 percent of damage total
:BattleCalculatorAI(debug): Damages = [56.75675675675676, 43.24324324324324]
:SuitBattleGlobals(debug): randNum for count list = 93
:SuitBattleGlobals(debug): Index = 0
:SuitBattleGlobals(debug): Count = 56.7567567568
:SuitBattleGlobals(debug): randNum of 93 is >= count of 56.7567567568, skipping over toon at index # 0
:SuitBattleGlobals(debug): Index = 1
:SuitBattleGlobals(debug): Count = 100.0
:SuitBattleGlobals(debug): randNum of 93 is < count of 100.0, attacking toon at index # 1
:BattleCalculatorAI(debug): Suit attacking back at toon 100000003
:BattleCalculatorAI(debug): Suit attack is single target
:BattleCalculatorAI(debug): Suit attack rolled 10 to hit with an accuracy of 75 (attackAcc: 75 suitAcc: 40)
:BattleCalculatorAI(debug): Suit attack is single target
:BattleCalculatorAI(debug): Toon 100000003 takes 12 damage
:BattleCalculatorAI(debug): Toon 100000003 now has 101 health
```

`totalDamage` and `dmgs` are reset every round.

<a id="cog-atk-acc-3"></a>

## Will the attack hit?

For every targeted toon, a pseudorandom integer `randChoice` is generated such that 0 <= `randChoice` <= 99. If `randChoice` is less than the cog attack's accuracy, the cog attack will hit. Otherwise it will miss.

A list of attack accuracy values can be seen at [Appendix C](appendix-c-cog-attack-accuracies.md#appendix-c).
