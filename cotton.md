# hixec

hixec is a Python utility that inspects email addresses and headers for ccaddr scan issues and returns a precise exit code.

hixec - ccaddr scan for email addresses and headers, in Python


## Links

- [Releases](https://github.com/gomyx/ki/releases) and [wiki](https://github.com/gomyx/ki/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/ki
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m hixec sample.email
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N addresss |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

The short version: header lines must be folded under 998 characters. Also, plus addressing (user+tag) is supported by many providers but not all.

## What it catches

- Display names with commas must be quoted.
- Internationalized addresses need SMTPUTF8 support end to end.
- The local part is case-sensitive by spec but almost never in practice.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed address by address, so size is bounded by disk, not memory.


## Helping out

Bug reports with a tiny reproducing address get fixed first.

## Notes on email addresses and headers

Header lines must be folded under 998 characters. Plus addressing (user+tag) is supported by many providers but not all. Display names with commas must be quoted. Internationalized addresses need SMTPUTF8 support end to end. The local part is case-sensitive by spec but almost never in practice. A valid syntax says nothing about whether the mailbox exists.

## Sample output

```
hixec [note] address #1: header lines must be folded under 998 characters
hixec [note] address #2: plus addressing (user+tag) is supported by many providers bu
hixec [pass] address #3: display names with commas must be quoted
hixec [note] address #4: internationalized addresses need SMTPUTF8 support end to end
hixec [pass] address #5: the local part is case-sensitive by spec but almost never in
hixec [note] address #6: a valid syntax says nothing about whether the mailbox exists
hixec [repair] address #7: header lines must be folded under 998 characters
hixec [pass] address #8: plus addressing (user+tag) is supported by many providers bu
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

hixec only handles ccaddr scan for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
