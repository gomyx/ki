# xipuv

xipuv is a Python utility that inspects email addresses and headers for lineend diff issues and returns a precise exit code.

xipuv - lineend diff for email addresses and headers, in Python


## Links

- [Releases](https://github.com/gomyx/ki/releases) and [wiki](https://github.com/gomyx/ki/wiki)

## Motivation

The short version: internationalized addresses need SMTPUTF8 support end to end. Also, display names with commas must be quoted.

## Running it

```sh
python -m xipuv sample.email
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Plus addressing (user+tag) is supported by many providers but not all.
- A valid syntax says nothing about whether the mailbox exists.
- Header lines must be folded under 998 characters.
- The local part is case-sensitive by spec but almost never in practice.

## Getting it

```sh
pip install git+https://github.com/gomyx/ki
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N addresss |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed addresss are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing address get fixed first.

## Notes on email addresses and headers

Internationalized addresses need SMTPUTF8 support end to end. Display names with commas must be quoted. Plus addressing (user+tag) is supported by many providers but not all. A valid syntax says nothing about whether the mailbox exists. Header lines must be folded under 998 characters. The local part is case-sensitive by spec but almost never in practice.

## Sample output

```
xipuv [note] address #1: internationalized addresses need SMTPUTF8 support end to end
xipuv [pass] address #2: display names with commas must be quoted
xipuv [note] address #3: plus addressing (user+tag) is supported by many providers bu
xipuv [pass] address #4: a valid syntax says nothing about whether the mailbox exists
xipuv [pass] address #5: header lines must be folded under 998 characters
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

xipuv only handles lineend diff for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest address that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
