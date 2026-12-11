<a id="ttr"></a>

# What Toontown Rewritten Changed

The formulas in this guide come from the source code of Toontown Online. Toontown Rewritten started from that code and has been changing it since. This chapter lists every change that touches something the guide covers, with the release note or document that announced it.

Two limits apply to everything below:

- Toontown Rewritten's code isn't public, so its changes are known only as far as its notes describe them. Where a note gives no number, this guide doesn't supply one.
- A few notes are April Toons jokes. They're left out.

The chapters themselves state the current rule wherever one is known. Use this page to see when a rule changed and where it was announced.

## Battle accuracy

| Date | Version | Change |
|:-----|:--------|:-------|
| July 20, 2018 | [v2.2.0][218] | Gags of the same type used on the same cog now all hit or all miss. This ended [attack mismatches](ch02-11-misc.md#misc-3). |
| July 20, 2018 | [v2.2.0][218] | Luring a cog no longer lowers the accuracy of Lure gags used on a lower-level cog in a later round. |
| December 12, 2019 | [v2.6.7][245] | Drop SOS cards no longer miss level 11 and 12 cogs when the caller has no Drop track, or when used with another Drop gag. |
| December 3, 2021 | [v3.0.0][284] | Presentation's base accuracy went from 90 to 95. |
| December 3, 2021 | [v3.0.0][284] | Toons Hit and Cogs Miss SOS cards stopped being guarantees. They add or subtract 75 accuracy, within a 95 maximum for gags and a 5 minimum for cog attacks, and each tier lasts a round longer. |
| December 29, 2021 | [v3.0.13][294] | A low-level gag used with a high-level gag of the same track now gets the accuracy it should. |
| May 30, 2022 | [v3.3.0][303] | An SOS toon no longer misses because an earlier gag of the same track missed, and gags no longer miss "when crossing targets". |
| July 24, 2022 | [v3.4.0][306] | Group attacks no longer miss a group of cogs that are all lured. |
| May 24, 2024 | [v4.0.0][357] | Stuns were reworked. Trap placements, successful Lures, Toon-up, Doodle tricks, and rewards such as SOS cards and Pink Slips no longer raise the accuracy of later gags. A Sound, Throw, or Squirt hit raises it by 25 instead of 20. An activated Trap raises it by 30. |
| May 24, 2024 | [v4.0.0][357] | Lure's base accuracy changed at every level: 60, 55, 70, 65, 80, 75, and 90 for levels 1 through 7. Organic Lure adds 10 to the base value. |
| May 24, 2024 | [v4.0.0][357] | When several Lure gags are used together, the highest one sets the base accuracy. Lure gags of the same targeting type (two group Lures, or two Dollar Bills) also earn a Lure Bonus of 20, 15, or 10. |
| May 24, 2024 | [v4.0.0][357] | A trapped cog gives Lure gags used on it a bonus of 10, in the same turn or a later one. |
| July 19, 2024 | [v4.0.5][367] | An activated Trap's stun went from 30 to 50. With a group Lure, each extra trapped cog adds 5 to the Trap bonus. |
| March 31, 2026 | [v4.3.3][503] | The 95 cap on gag accuracy became a soft cap. Enough bonuses can push accuracy past 95, and some combinations are guaranteed. The thresholds aren't published. |

## Battle damage

| Date | Version | Change |
|:-----|:--------|:-------|
| February 1, 2015 | [v1.8.0][152] | The [knockback bug](ch01-02-toon-attack-damage.md#kbbonus) from Toontown Online was fixed. |
| July 20, 2018 | [v2.2.0][218] | A bug in how organic and knockback damage were calculated was fixed. |
| December 3, 2021 | [v3.0.0][284] | Level 12 cogs lost a little health. Cogs of level 13 and up, new in Sellbot Field Offices, use a health formula of their own. |
| December 3, 2021 | [v3.0.0][284] | Carryover damage on Version 2.0 cogs was removed. Extra damage from the same track is discarded and the skelecog appears at full health. |
| December 3, 2021 | [v3.0.0][284] | The same-track bonus from a level 7 gag now goes only to cogs that were hit by both the level 7 gag and a level 1 to 6 gag. |
| December 3, 2021 | [v3.0.0][284] | Trapdoor went from 60–70 damage to 75–85, Railroad from 195 to 200, and Safe from 60 to 60–70. Pixie Dust went from healing 60–70 to 50–60 and Juggling Cubes from 90–120 to 75–105. |
| March 27, 2022 | [v3.2.0][300] | Version 2.0 cogs gained Reinforced Plating, which blocked some damage from each gag based on the cog's level. |
| March 23, 2023 | [v3.8.1][327] | Knockback damage no longer goes missing on lured cogs. |
| May 24, 2024 | [v4.0.0][357] | Reinforced Plating lost its damage block. A Version 2.0 cog that becomes a skelecog can now attack in the same round. |
| May 24, 2024 | [v4.0.0][357] | Organic bonuses round up instead of down. Organic Toon-up heals 20% more instead of 10%, and organic Squirt and Drop deal 15% more instead of 10%. |

## Lure

| Date | Version | Change |
|:-----|:--------|:-------|
| December 12, 2019 | [v2.6.7][245] | Cogs no longer wake up early when a Lure SOS card is used by a toon without the Lure track. |
| December 3, 2021 | [v3.0.0][284] | Lure rounds no longer stack when several Lure gags are used together. |
| December 3, 2021 | [v3.0.0][284] | Presentation lures for 8 rounds instead of 15. Lil Oldman lures for 5 instead of 15. |
| May 30, 2022 | [v3.3.0][303] | The Lured effect no longer has a random chance to end early. This removed [`wakeupChance`](ch02-03-lure.md#lure-2). |

## SOS cards, Unites, and Pink Slips

| Date | Version | Change |
|:-----|:--------|:-------|
| February 1, 2015 | [v1.8.0][152] | The V.P. gives two SOS cards. |
| May 7, 2016 | [v1.11.7][190] | SOS cards were reworked. [Appendix D](appendix-d-sos-toons.md) reflects the result. |
| September 1, 2017 | [v2.0.0][207] | Toons can hold every SOS card. |
| December 3, 2021 | [v3.0.0][284] | Toon-up SOS cards heal 60, 120, and 180 for 3, 4, and 5 stars. Trap SOS cards deal 60 and 120 for 3 and 4 stars, and place traps only on cogs with a free spot. Sound SOS cards deal 35, 55, and 75. |
| December 3, 2021 | [v3.0.0][284] | A single-track restock SOS card gives at most 12 gags, and Professor Pete at most 45. A single-track Gag-up Unite gives at most 7, and Gag-up All at most 30. |
| December 3, 2021 | [v3.0.0][284] | Toon-up Unites heal 20, 35, 50, 65, or 80. Each Unite is capped at 100 and Pink Slips at 200. Using a Toon-up or Gag-up Unite starts a cooldown of three minutes, or three rounds in battle. |
| December 3, 2021 | [v3.0.0][284] | The C.E.O. gives one more Pink Slip at every difficulty. |
| June 27, 2026 | [v4.4.0][509] | The C.E.O. gives between 3 and 5 Pink Slips, depending on difficulty. |

## Bosses

| Date | Version | Change |
|:-----|:--------|:-------|
| May 16, 2017 | [v1.15.2][205] | The C.E.O. attacks from a randomly ordered schedule. |
| September 1, 2017 | [v2.0.0][207] | "Improved general behavior of CFO attacks." |
| March 27, 2022 | [v3.2.0][300] | The C.E.O. battle was reworked. Banquet cogs take damage from oil cans and reset to full health if they get angry. Seltzer bottles deal 6, 12, or 24 damage. |
| June 8, 2024 | [v4.0.2][364] | The banquet round lasts 270 seconds, plus 15 for each difficulty tier above the first, up to 330. |
| June 25, 2025 | [v4.2.1][446] | Toons have unlimited cannon shots in the C.J.'s jury round. |
| March 12, 2026 | [v4.3.2][501] | The V.P.'s undercarriage always opens from the front when he is near the edge of the tower, and opens less often toward the end of the battle. |
| May 29, 2026 | [v4.3.4][506] | Toons get 1.25 seconds to hit inside the V.P.'s undercarriage after the door starts to close. |
| June 27, 2026 | [v4.4.0][509] | The C.E.O. has 2,000 health instead of 2,500. Golf balls slow him twice as much. The eating and hunger times of banquet cogs are the same at every difficulty. |
| June 27, 2026 | [v4.4.0][509] | Cogs in the C.J. battle top out at level 12, with a level 13 on each side at the start. |

## Cogs

| Date | Version | Change |
|:-----|:--------|:-------|
| December 3, 2021 | [v3.0.0][284] | Cogs above level 12 appear, first in Sellbot Field Offices. |
| May 24, 2024 | [v4.0.0][357] | Every cog attack was rebalanced: damage, accuracy, and frequency. Twelve new attacks were added. The new values aren't published, so Appendices [A](appendix-a-cog-attack-frequencies.md), [B](appendix-b-cog-attack-damages.md), and [C](appendix-c-cog-attack-accuracies.md) hold Toontown Online's. |
| May 24, 2024 | [v4.0.0][357] | Cog levels inside facilities are partly random instead of fixed. |

## Doodles, fishing, racing, and Toontasks

| Date | Version | Change |
|:-----|:--------|:-------|
| February 1, 2015 | [v1.8.0][152] | "The rarity of fish has been slightly decreased." By this guide's estimate at the time, `GlobalRarityDialBase` went from 4.3 to somewhere between 3.5 and 3.8. |
| April 10, 2017 | [v1.15.0][203] | Doodles arrived. |
| September 1, 2017 | [v2.0.0][207] | Racing was rewritten from the ground up. |
| July 20, 2018 | [v2.2.0][218] | Doodles get experience for a successful trick in battle. |
| September 28, 2022 | [v3.5.1][310] | A mechanic "to improve Toon luck" in item-recovery Toontasks was added. No details were given. |
| January 26, 2023 | [v3.7.0][323] | Fish rarity was lowered again, "by a smidge". A catch that rolls a rarity the pond doesn't have now rerolls to the next rarity down instead of producing a Balloon Fish. Fish values were rebalanced toward heavier and rarer fish. Several rare fish moved ponds. |
| May 24, 2024 | [v4.0.0][357] | Doodle tricks no longer count as a stun. |
| April 25, 2025 | [v4.2.0][435] | The Toontask system was rebuilt. |
| June 27, 2026 | [v4.4.0][509] | The Lawbot and Bossbot tasklines were replaced with more than fifty new Toontasks. |

## The rebalancing documents

Toontown Rewritten published a longer explanation with each of its two battle rebalances:

- [Battle Rebalancing Patch Notes, v3.0.0][doc-3] (December 3, 2021)
- [Battle Rebalancing Patch Notes, v4.0.0][doc-4] (May 24, 2024)

[152]: https://www.toontownrewritten.com/news/release-notes/152
[190]: https://www.toontownrewritten.com/news/release-notes/190
[203]: https://www.toontownrewritten.com/news/release-notes/203
[205]: https://www.toontownrewritten.com/news/release-notes/205
[207]: https://www.toontownrewritten.com/news/release-notes/207
[218]: https://www.toontownrewritten.com/news/release-notes/218
[245]: https://www.toontownrewritten.com/news/release-notes/245
[284]: https://www.toontownrewritten.com/news/release-notes/284
[294]: https://www.toontownrewritten.com/news/release-notes/294
[300]: https://www.toontownrewritten.com/news/release-notes/300
[303]: https://www.toontownrewritten.com/news/release-notes/303
[306]: https://www.toontownrewritten.com/news/release-notes/306
[310]: https://www.toontownrewritten.com/news/release-notes/310
[323]: https://www.toontownrewritten.com/news/release-notes/323
[327]: https://www.toontownrewritten.com/news/release-notes/327
[357]: https://www.toontownrewritten.com/news/release-notes/357
[364]: https://www.toontownrewritten.com/news/release-notes/364
[367]: https://www.toontownrewritten.com/news/release-notes/367
[435]: https://www.toontownrewritten.com/news/release-notes/435
[446]: https://www.toontownrewritten.com/news/release-notes/446
[501]: https://www.toontownrewritten.com/news/release-notes/501
[503]: https://www.toontownrewritten.com/news/release-notes/503
[506]: https://www.toontownrewritten.com/news/release-notes/506
[509]: https://www.toontownrewritten.com/news/release-notes/509
[doc-3]: https://cdn.toontownrewritten.com/community/notices/Rebalancing_Update_December_2021.pdf
[doc-4]: https://cdn.toontownrewritten.com/community/notices/Toontown_Rewritten_Rebalancing_v4.0.0_Patch_Notes.pdf
