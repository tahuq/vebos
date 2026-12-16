# vebos

vebos exists because date pattern on locale identifiers kept going wrong in our scripts.

Date pattern checks for locale identifiers (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about date pattern
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/vebos/releases) and [wiki](https://github.com/tahuq/vebos/wiki)

## The problem

Edge cases drive this project. Example one: script subtags like zh-Hant matter more than region for Chinese. Example two: fallback chains decide what a user sees when a translation is missing.

## Quick start

```sh
python -m vebos sample.locale
```

From code:

```python
from main import run

code = run(["--apply", "sample.locale"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Plural rules vary: some languages have six plural forms.
- Sorting order depends on locale, not on code point order.
- BCP 47 tags use hyphens while POSIX locales use underscores.

## Setup

```sh
pip install git+https://github.com/tahuq/vebos
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N locales |

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Script subtags like zh-Hant matter more than region for Chinese. Fallback chains decide what a user sees when a translation is missing. Plural rules vary: some languages have six plural forms. Sorting order depends on locale, not on code point order. BCP 47 tags use hyphens while POSIX locales use underscores. Number formatting swaps comma and period between locales.

## Example run

```
[WARN] vebos locale=1 script subtags like zh-Hant matter more than region for Chin
[FIXABLE] vebos locale=2 fallback chains decide what a user sees when a translation i
[WARN] vebos locale=3 plural rules vary: some languages have six plural forms
[WARN] vebos locale=4 sorting order depends on locale, not on code point order
[WARN] vebos locale=5 BCP 47 tags use hyphens while POSIX locales use underscores
[FIXABLE] vebos locale=6 number formatting swaps comma and period between locales
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
