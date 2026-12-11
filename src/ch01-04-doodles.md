<a id="doodles"></a>

# Doodle Training and Tricks

<a id="doodles-1"></a>

## How is Doodle trick experience calculated?

Doodle tricks have parallels to how gags gain experience. Each time a successful trick is performed, that trick gains +5 experience points. Each trick requires 10000 experience points to fully max out. 10000 / 5 requires the Doodle to perform 2000 successful tricks, in order to max out a particular trick. To max all 7 tricks, a total of 14000 successful tricks are required.

Performing a successful trick increases the `aptitude` value of that trick by 0.0005. When a trick is fully maxed, `aptitude` capped out at 1.0. To determine the `aptitude` value a Doodle has, the following equation can be used.

`aptitude = trick experience / 10000`

Note: A Doodle will *not* gain any `aptitude` points if it uses a trick in battle, while under the effects of a Toons Hit SOS card.

<a id="doodles-2"></a>

## Do Doodle tricks have base accuracy values to them?

Yes, Doodle tricks have individual accuracy values for each trick. These values are used in determining the final accuracy value of the trick, referred to as `cutoff`. Below is a list of the base accuracy values for each trick.

| Trick  | Base accuracy value |
|:------:|:-------------:|
| Jump | 1.0 |
| Beg | 0.9 |
| Play Dead | 0.8 |
| Rollover | 0.7 |
| Backflip | 0.6 |
| Dance | 0.5 |
| Speak | 0.4 |

<a id="doodles-3"></a>

## How does the game determine if the Doodle will successfully perform the trick?

To determine if a trick will be successful or not, the following equation can be used.

```python
cutoff = trickAcc * (minApt + ((maxApt - minApt) * aptitude))
```

`cutoff` is the end result of the following variables being calculated. `trickAcc` referred to the base accuracy value of the trick being used (see previous question). `minApt` and `maxApt` are predetermined values set by the Doodle's mood. If the Doodle is neutral, excited, playful or affectionate, `minApt = 0.5` and `maxApt = 0.97`. However, if the Doodle is bored, restless, lonely, sad, tired, hungry or angry, `minApt = 0.1` and `maxApt = 0.6`. `aptitude` is determined by taking the trick's experience / 10000.

If the Doodle is tired either at the Estate or the battle selection screen, `cutoff` is multiplied by 0.5.

If the Doodle has a negative mood at the Estate, but a positive mood on the battle selection screen, `minApt` and `maxApt` are still equal 0.5 and 0.97 respectively.

If the Doodle has negative moods in both the Estate and the battle selection screen, `minApt = 0.1` and `maxApt = 0.6`. However, `cutoff` is not multiplied by 0.5 unless one of the negative moods is tired.

Once the final value of `cutoff` is determined, a pseudorandom number, `randVal`, is generated such that 0.0 <= `randVal` < 1.0. If `cutoff` is greater than `randVal`, the Doodle will successfully perform the trick. Otherwise, the Doodle will not perform the trick.

Below is a table that shows the final `cutoff` value for each trick, assuming the doodle was maxed in said trick, and have no negative emotions on both the battle selection screen and the Estate.

| Trick  | `cutoff` value |
|:------:|:-------------:|
| Jump | 0.97 |
| Beg | 0.873 |
| Play Dead | 0.776 |
| Rollover | 0.679 |
| Backflip | 0.582 |
| Dance | 0.485 |
| Speak | 0.388 |

Based on the above table, it's possible to quantitatively compare the effectiveness of each trick. Consider the following:

```
Expected Laff = cutoff * Laff Given

0.970 * 10 = 9.7000 Laff (Jump)
0.873 * 12 = 10.476 Laff (Beg)
0.776 * 14 = 10.864 Laff (Play Dead)
0.679 * 16 = 10.864 Laff (Rollover)
0.582 * 18 = 10.476 Laff (Backflip)
0.485 * 20 = 9.7000 Laff (Dance)
0.388 * 22 = 8.5360 Laff (Speak)
```
As you can see, maxed Play Dead and Rollover are the most efficient tricks. Therefore Play Dead is likely the only trick worth training, since it maximizes the work-reward ratio.

<a id="doodles-4"></a>

## How does the game determine if a Doodle will become tired after performing a trick?

Each Doodle has a threshold for when certain emotions will activate. Below is an example of a Doodle purchased from Donald's Dreamland.

```python
fields:
setOwnerId: (100000014)
setPetName: ("Yukon")
setTraitSeed: (1801515691)
setSafeZone: (9000)
setForgetfulness: (926)
setBoredomThreshold: (8323)
setRestlessnessThreshold: (8352)
setPlayfulnessThreshold: (1503)
setLonelinessThreshold: (8134)
setSadnessThreshold: (7954)
setFatigueThreshold: (7809)
setHungerThreshold: (7805)
setConfusionThreshold: (8129)
setExcitementThreshold: (1646)
setAngerThreshold: (8392)
setSurpriseThreshold: (8239)
setAffectionThreshold: (1963)
```

As seen here, the Doodle's `setFatigueThreshold` = 7809. Each time a Doodle performs a successful trick, the `setFatigue` value will increase. To determine how much `setFatigue` will increase after each trick, the following equation can be used.

```
setFatigue = (MaxTrickFatigue + ((MinTrickFatigue - MaxTrickFatigue) * aptitude))
```

Where `MinTrickFatigue` = 0.1 and `MaxTrickFatigue` = 0.65. When the Doodle's `setFatigue` is >= `setFatigueThreshold` / 10000 rounded down, the Doodle will become tired. Consider the following example, where a hypothetical Doodle has a `setFatigueThreshold` of 8530, and performs a trick with an `aptitude` of 0.6.

```python
setFatigueThreshold = 8530 / 10000 = 0.853
setFatigue = (0.65 + ((0.1 - 0.65) * 0.6))
setFatigue = (0.65 + (-0.55 * 0.6))
setFatigue = (0.65 + (-0.33))
setFatigue = (0.32)
0.32 >= 0.853? False
```

<a id="doodles-5"></a>

## Do Doodle tricks count as a stun in battle?

Not in Toontown Rewritten. Since v4.0.0, only hits that damage a cog count as a stun (see the [bonus section](ch01-01-toon-attack-accuracy.md#toon-atk-acc-6)).

In Toontown Online, Doodle tricks count as a stun in battles, provided that the trick is successful. Tricks count as their own individual track, meaning they would satisfy the conditions listed in the [bonus section](ch01-01-toon-attack-accuracy.md#toon-atk-acc-6).

### Battle Simulations

- [Jump & Grand Piano](http://pastebin.com/x4g9dZuZ)

<a id="doodles-6"></a>

## Doodle trait distributions

The range in quality for traits that a Doodle shows at a Pet Shop is determined by the `TraitCutoffs` array, which can be see in the table below.

<table>
	        <tr>
			<th colspan="3">Trait Cutoffs</th>
		</tr>
		<tr>
			<th>Trait Type</th>
			<th>Trait Quality</th>
			<th>Cutoff value</th>
	        </tr>
		<tr>
			<td align="center">Increasing</td>
			<td align="center">Very Bad</td>
			<td align="center">0.1</td>
		</tr>
		<tr>
			<td align="center">Increasing</td>
			<td align="center">Bad</td>
			<td align="center">0.25</td>
		</tr>
		<tr>
			<td align="center">Increasing</td>
			<td align="center">Good</td>
			<td align="center">0.75</td>
		</tr>
		<tr>
			<td align="center">Increasing</td>
			<td align="center">Very Good</td>
			<td align="center">0.9</td>
		</tr>
		<tr>
			<td align="center">Decreasing</td>
			<td align="center">Very Bad</td>
			<td align="center">0.9</td>
		</tr>
		<tr>
			<td align="center">Decreasing</td>
			<td align="center">Bad</td>
			<td align="center">0.75</td>
		</tr>
		<tr>
			<td align="center">Decreasing</td>
			<td align="center">Good</td>
			<td align="center">0.25</td>
		</tr>
		<tr>
			<td align="center">Decreasing</td>
			<td align="center">Very Good</td>
			<td align="center">0.1</td>
		</tr>
</table>

Depending on the emotion, the threshold to reach that emotion is generated with an increasing or decreasing distribution. Below is a table that shows which emotions thresholds use increasing and decreasing distributions.

<table>
	        <tr>
			<th colspan="2">Emotion Distributions</th>
		</tr>
		<tr>
			<th>Emotion</th>
			<th>Trait Distribution</th>
	        </tr>
		<tr>
			<td align="center">Boredom</td>
			<td align="center">Increasing</td>
		</tr>
		<tr>
			<td align="center">Restlessness</td>
			<td align="center">Increasing</td>
		</tr>
		<tr>
			<td align="center">Playfulness</td>
			<td align="center">Decreasing</td>
		</tr>
		<tr>
			<td align="center">Loneliness</td>
			<td align="center">Increasing</td>
		</tr>
		<tr>
			<td align="center">Sadness</td>
			<td align="center">Increasing</td>
		</tr>
		<tr>
			<td align="center">Fatigue</td>
			<td align="center">Increasing</td>
		</tr>
		<tr>
			<td align="center">Hunger</td>
			<td align="center">Increasing</td>
		</tr>
		<tr>
			<td align="center">Confusion</td>
			<td align="center">Increasing</td>
		</tr>
		<tr>
			<td align="center">Excitement</td>
			<td align="center">Decreasing</td>
		</tr>
		<tr>
			<td align="center">Anger</td>
			<td align="center">Increasing</td>
		</tr>
		<tr>
			<td align="center">Affection</td>
			<td align="center">Decreasing</td>
		</tr>
</table>

Each playground Pet Shop has a minimum and maximum range for the distributions. Below are the three classes; one for increasing distributions, one for decreasing distributions, and one for the Forgetfulness trait.

<table>
	        <tr>
			<th colspan="3">Increasing Distributions</th>
		</tr>
		<tr>
			<th>Playground</th>
			<th>Minimum Value</th>
			<th>Maximum Value</th>
	        </tr>
		<tr>
			<td align="center">Toontown Central</td>
			<td align="center">0.2</td>
			<td align="center">0.65</td>
		</tr>
		<tr>
			<td align="center">Donald's Dock</td>
			<td align="center">0.3</td>
			<td align="center">0.7</td>
		</tr>
		<tr>
			<td align="center">Daisy Gardens</td>
			<td align="center">0.4</td>
			<td align="center">0.75</td>
		</tr>
		<tr>
			<td align="center">Minnie's Melodyland</td>
			<td align="center">0.5</td>
			<td align="center">0.8</td>
		</tr>
		<tr>
			<td align="center">The Brrrgh</td>
			<td align="center">0.6</td>
			<td align="center">0.85</td>
		</tr>
		<tr>
			<td align="center">Donald's Dreamland</td>
			<td align="center">0.7</td>
			<td align="center">0.9</td>
		</tr>
</table>

<table>
	        <tr>
			<th colspan="3">Decreasing Distributions</th>
		</tr>
		<tr>
			<th>Playground</th>
			<th>Minimum Value</th>
			<th>Maximum Value</th>
	        </tr>
		<tr>
			<td align="center">Toontown Central</td>
			<td align="center">0.35</td>
			<td align="center">0.8</td>
		</tr>
		<tr>
			<td align="center">Donald's Dock</td>
			<td align="center">0.3</td>
			<td align="center">0.7</td>
		</tr>
		<tr>
			<td align="center">Daisy Gardens</td>
			<td align="center">0.25</td>
			<td align="center">0.6</td>
		</tr>
		<tr>
			<td align="center">Minnie's Melodyland</td>
			<td align="center">0.2</td>
			<td align="center">0.5</td>
		</tr>
		<tr>
			<td align="center">The Brrrgh</td>
			<td align="center">0.15</td>
			<td align="center">0.4</td>
		</tr>
		<tr>
			<td align="center">Donald's Dreamland</td>
			<td align="center">0.1</td>
			<td align="center">0.3</td>
		</tr>
</table>

<table>
	        <tr>
			<th colspan="3">Forgetfulness Distributions</th>
		</tr>
		<tr>
			<th>Playground</th>
			<th>Minimum Value</th>
			<th>Maximum Value</th>
	        </tr>
		<tr>
			<td align="center">Toontown Central</td>
			<td align="center">0.0</td>
			<td align="center">1.0</td>
		</tr>
		<tr>
			<td align="center">Donald's Dock</td>
			<td align="center">0.0</td>
			<td align="center">0.9</td>
		</tr>
		<tr>
			<td align="center">Daisy Gardens</td>
			<td align="center">0.0</td>
			<td align="center">0.8</td>
		</tr>
		<tr>
			<td align="center">Minnie's Melodyland</td>
			<td align="center">0.0</td>
			<td align="center">0.7</td>
		</tr>
		<tr>
			<td align="center">The Brrrgh</td>
			<td align="center">0.0</td>
			<td align="center">0.6</td>
		</tr>
		<tr>
			<td align="center">Donald's Dreamland</td>
			<td align="center">0.0</td>
			<td align="center">0.5</td>
		</tr>
</table>

For increasing distributions, a higher number is desirable. For decreasing distributions, and the Forgetfulness distribution, a lower number is desirable.
