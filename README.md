# The Toontown Rewritten Strategy Guide

The TTRSG (or *Toontown Rewritten Strategy Guide*) is a strategy-oriented guide to the mechanics of [Toontown Rewritten][TTR]: how accuracy and damage are calculated, how cogs and bosses choose what to do, and what that means in battle.

**Read it at <https://qed1224.github.io/Toontown-Resources/>.**

Its formulas come from the source code of Toontown Online. Its account of what Toontown Rewritten has changed comes from that game's release notes and rebalancing documents, and every change is listed with its source.

## What's in it

- **Core Knowledge**: gag accuracy, gag damage, cog attacks, Doodles, fishing, and Toontasks.
- **Questions**: answers about Toon-up, Trap, Lure, cogs, the four bosses, fishing, and racing.
- **What Toontown Rewritten Changed**: a dated list of rule changes.
- **Appendices**: cog attack frequencies, damages, and accuracies, SOS toons, flower combinations, and Toontask item-recovery rates.

## Building it

The guide is built with [mdBook][MDBOOK] and linted with [Vale][VALE]:

```console
$ mdbook serve
$ vale README.md src
```

See [CONTRIBUTING.md](.github/CONTRIBUTING.md) for more.

## History

The guide began on May 28, 2015, as a single page written by QED1224 and Cell1234. Toontown players had argued for years about how battles really worked, and the aim was to settle those questions from the one source that couldn't be wrong: the code of Toontown Online. Most of it was written that year, with the formulas checked against simulated battles.

Two of its terms passed into how players talk about the game. `wakeupChance`, the odds that a lured cog wakes up early, appeared in the first day's draft. "Attack mismatches", where two gags of the same track aimed at the same cog could hit and miss independently, followed in June 2015. Toontown Rewritten removed both from its game: mismatches on July 20, 2018, and the early wake-up on May 30, 2022.

The original guide was last revised in 2020 and is still [on the `master` branch][OLD], as it was. In December 2021, after Toontown Rewritten's first battle rebalance, work started here on a successor written for that game. In December 2026 the old guide was moved into this book, chapter by chapter, and brought up to date with everything Toontown Rewritten has announced since.

[TTR]: https://www.toontownrewritten.com/
[MDBOOK]: https://github.com/rust-lang/mdBook
[VALE]: https://github.com/vale-cli/vale
[OLD]: https://github.com/QED1224/Toontown-Resources/blob/master/README.md
