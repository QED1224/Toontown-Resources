<a id="toon-atk-acc"></a>

# Toon Attack Accuracy

`atkAcc` represents the likelihood of an attack performing to its highest degree. This is used in two ways:

1. For Lure, it is used when calculating the odds that cogs will "wake up" early each round.
2. It is used when calculating the value of `atkHit`, which is a boolean (true or false) value that represents whether or not an attack hit.

<a id="toon-atk-acc-1"></a>

## Special Cases

Fires and Trap have 95% and 100% accuracy respectively. In addition, both are always assigned an `atkHit` of 1, which means they are *guaranteed* to hit.

<a id="toon-atk-acc-2"></a>

## Equation

A gag's overall accuracy is calculated using the following equation:

```python
atkAcc = propAcc + trackExp + tgtDef + bonus
```

<a id="toon-atk-acc-3"></a>

### `propAcc`

For all gags, `propAcc` is assigned a value from `AvPropAccuracy`. For Lure gags, `propAcc` is re-assigned a value from `AvLureBonusAccuracy` if the toon has Lure trees planted at a level equal to (or greater than) the gag level being used or there is an active Lure interactive prop. See the tables below for all possible values.

The Lure values are Toontown Rewritten's, set in [v4.0.0](ch03-00-rewritten.md). Every other row is unchanged from Toontown Online.

<table>
  <tr>
    <th colspan="9">AvPropAccuracy</th>
  </tr>
  <tr>
    <th colspan="2">Track</th>
    <th>Level 1</th>
    <th>Level 2</th>
    <th>Level 3</th>
    <th>Level 4</th>
    <th>Level 5</th>
    <th>Level 6</th>
    <th>Level 7</th>
  </tr>
  <tr>
    <td colspan="2" align="center">Toon-up</td>
    <td align="center">70</td>
    <td align="center">70</td>
    <td align="center">70</td>
    <td align="center">70</td>
    <td align="center">70</td>
    <td align="center">70</td>
    <td align="center">100</td>
  </tr>
  <tr>
    <td colspan="2" align="center">Trap</td>
    <td align="center">0</td>
    <td align="center">0</td>
    <td align="center">0</td>
    <td align="center">0</td>
    <td align="center">0</td>
    <td align="center">0</td>
    <td align="center">0</td>
  </tr>
  <tr>
    <td colspan="2" align="center">Lure</td>
    <td align="center">60</td>
    <td align="center">55</td>
    <td align="center">70</td>
    <td align="center">65</td>
    <td align="center">80</td>
    <td align="center">75</td>
    <td align="center">90</td>
  </tr>
  <tr>
    <td colspan="2" align="center">Sound</td>
    <td align="center">95</td>
    <td align="center">95</td>
    <td align="center">95</td>
    <td align="center">95</td>
    <td align="center">95</td>
    <td align="center">95</td>
    <td align="center">95</td>
  </tr>
  <tr>
    <td colspan="2" align="center">Throw</td>
    <td align="center">75</td>
    <td align="center">75</td>
    <td align="center">75</td>
    <td align="center">75</td>
    <td align="center">75</td>
    <td align="center">75</td>
    <td align="center">75</td>
  </tr>
  <tr>
    <td colspan="2" align="center">Squirt</td>
    <td align="center">95</td>
    <td align="center">95</td>
    <td align="center">95</td>
    <td align="center">95</td>
    <td align="center">95</td>
    <td align="center">95</td>
    <td align="center">95</td>
  </tr>
  <tr>
    <td colspan="2" align="center">Drop</td>
    <td align="center">50</td>
    <td align="center">50</td>
    <td align="center">50</td>
    <td align="center">50</td>
    <td align="center">50</td>
    <td align="center">50</td>
    <td align="center">50</td>
  </tr>
</table>

<table>
  <tr>
    <th colspan="9"><a id="AvLureBonusAccuracy">AvLureBonusAccuracy</a></th>
  </tr>
  <tr>
    <th colspan="2">Track</th>
    <th>Level 1</th>
    <th>Level 2</th>
    <th>Level 3</th>
    <th>Level 4</th>
    <th>Level 5</th>
    <th>Level 6</th>
    <th>Level 7</th>
  </tr>
  <tr>
    <td colspan="2" align="center">Lure</td>
    <td align="center">70</td>
    <td align="center">65</td>
    <td align="center">80</td>
    <td align="center">75</td>
    <td align="center">90</td>
    <td align="center">85</td>
    <td align="center">100</td>
  </tr>
</table>

<a id="toon-atk-acc-4"></a>

### `trackExp`

`trackExp` is calculated according to the following:

```
 trackExp = [highest gag level in track - 1] * 10
```

If the track is Toon-up, the above result is halved.

If a toon does not own a track, their `trackExp` is still treated as 0.

This is repeated for every gag within a particular track. So, if multiple toons use the *same gag track* (outside of Toon-up and Trap) on the *same target*, the highest `trackExp` is used in the `atkAcc` calculations for all of them. The latter requirement is particularly important: In order for weaker gags to inherit an increased `trackExp`, the target(s) of the weaker and stronger gags must be the same.

<a id="toon-atk-acc-5"></a>

### `tgtDef`

In Toon-up calculations, `tgtDef` is always 0. For the other tracks, it is assigned the defense value of the strongest cog among the attack's `targetList`. In other words, multi-cog attacks always face the strongest `tgtDef` available since every active cog is in their `targetList`. For single-cog attacks it is based on the specific cog the attack targeted.

Here's a summary of all possible defense values:

| Cog Level |  1 |  2 |  3  |    4    |    5    |  6  |  7  |  8  |  9  |  10 |  11 |  12 |
|:---------:|:--:|:--:|:---:|:-------:|:-------:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **`tgtDef`** | -2 | -5 | -10 | -12/-15* | -15/-20* | -25 | -30 | -35 | -40 | -45 | -50 | -55 |

*Tier 1 cogs (e.g., Cold Callers and Flunkies) have the less negative value.

Toontown Rewritten has cogs above level 12, in Field Offices and in Cog HQ facilities. It hasn't published their defense values.

<a id="toon-atk-acc-6"></a>

### `bonus`

Toontown Rewritten replaced Toontown Online's bonus rules in [v4.0.0](ch03-00-rewritten.md). Both sets are described here, the current one first.

#### In Toontown Rewritten

A hit that damages a cog stuns it, which raises the accuracy of the gags that follow in the same round:

| Source | Bonus |
|:-------|:-----:|
| Each Sound, Throw, or Squirt hit | 25 |
| An activated Trap | 50 |

Drop hits would count too, but nothing follows Drop. SOS toons that use a damaging gag also stun.

Trap placements, successful Lures, Toon-up, Doodle tricks, and rewards such as SOS cards and Pink Slips don't stun.

The notes don't restate the conditions a stun has to meet or mention the Lured Ratio, both described below, so treat those as unchanged but unconfirmed.

Lure has two bonuses of its own:

- **Lure Bonus**: When two or more Lure gags of the same targeting type are used together (group Lures with group Lures, or Dollar Bills with Dollar Bills), they earn a bonus of 20, 15, or 10. The bonus is smaller when the extra Lure gags are of a lower level. A group Lure paired with a Dollar Bill earns nothing.
- **Trap**: A Lure gag used on a trapped cog gets a bonus of 10, whether the Trap was placed that turn or earlier. With a group Lure, each additional trapped cog adds 5.

A Toons Hit SOS card adds 75 for as long as it lasts.

#### In Toontown Online

There are two possible sources of bonus: PrevHits and the Lured Ratio.

In order for PrevHits to be applied, the followings conditions have to be met

- The previous attack hit; **and**
- The previous attack was not the same track as the current; **and**
- The previous attack affected the group; **or**
- The current attack affects the group; **or**
- The current and previous attacks affect the same target.

Assuming the above conditions are met, PrevHits is calculated like so:

```
20 * [number of previous hits to a given cog in the current round]
```

The Lured Ratio bonus is calculated like so:

```
luredRatio = ([number of cogs lured] / [total cogs]) * 100
```
(Note: The Lured Ratio bonus does not apply to Lure, Toon-up or Drop gags.)

<a id="toon-atk-acc-7"></a>

## Hit or Miss: the impact of `randChoice`

Once we've calculated an attacks accuracy (`atkAcc`), we need to determine whether or not it will hit its intended target. This is decided by the value of `randChoice`, which is simply a pseudorandom integer between 0 and 99.

If `randChoice` is less than `atkAcc`, the attack hit. Otherwise, the attack missed. It's important to note, however, that in Toontown Online `atkAcc` is capped at 95 -- so, any gag which wasn't mentioned in the [Special Cases section](#toon-atk-acc-1) could in fact miss.

Toontown Rewritten kept that cap until [v4.3.3](ch03-00-rewritten.md), which turned it into a soft cap: accuracy bonuses can now push `atkAcc` past 95, and with enough of them a gag is guaranteed to hit. The thresholds aren't published.

<a id="toon-atk-acc-8"></a>

### Special Cases

For all SOS Cards, `randChoice` is assigned 0.

Because 0 is only less than a positive `atkAcc`, an SOS card could still miss in Toontown Online when its accuracy came out at 0 or below (see [this question](ch02-05-vp.md#vp-1)). Toontown Rewritten has fixed the cases it found: Drop SOS cards used without the Drop track, and SOS cards that followed a missed gag of the same track.
