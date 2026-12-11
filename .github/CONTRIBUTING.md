# Contributing to the TTRSG

Interested in contributing to the TTRSG? Great&mdash;we welcome contributions
of any kind (typo fixes, corrections, new content, etc).

## Getting Started

The TTRSG is built with [mdBook][1] and linted with [Vale][2]. While neither
tool is strictly required for contributing, you'll likely want to install both
if you plan on committing non-trivial work.

```console
$ mdbook serve
$ vale README.md src
```

Each chapter is a Markdown file in `src`, and `src/SUMMARY.md` is the table of
contents.

## Sources

The guide keeps two kinds of claims apart:

- A claim about Toontown Online should be traceable to its source code.
- A claim about Toontown Rewritten should link to the release note or document
  that announced it, and be added to `src/ch03-00-rewritten.md`.

If Toontown Rewritten changed something without publishing a number, say that
it isn't published.

[1]: https://github.com/rust-lang/mdBook
[2]: https://github.com/vale-cli/vale
