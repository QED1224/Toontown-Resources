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

## The old guide

The original, single-page guide to Toontown Online is still [on the `master` branch][OLD].

[TTR]: https://www.toontownrewritten.com/
[MDBOOK]: https://github.com/rust-lang/mdBook
[VALE]: https://github.com/vale-cli/vale
[OLD]: https://github.com/QED1224/Toontown-Resources/blob/master/README.md
