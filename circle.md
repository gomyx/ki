# votak

I wrote votak after the third time smarthost fix in email addresses and headers broke a release; it is one Python file.

votak - smarthost fix for email addresses and headers, in Python


## Links

- [Releases](https://github.com/gomyx/ki/releases) and [wiki](https://github.com/gomyx/ki/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/ki
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m votak sample.email
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N addresss |
| `--fail-fast` | stop at the first finding |

## Motivation

The short version: header lines must be folded under 998 characters. Also, a valid syntax says nothing about whether the mailbox exists.

## What it catches

- The local part is case-sensitive by spec but almost never in practice.
- Internationalized addresses need SMTPUTF8 support end to end.
- Plus addressing (user+tag) is supported by many providers but not all.
- Display names with commas must be quoted.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

Header lines must be folded under 998 characters. A valid syntax says nothing about whether the mailbox exists. The local part is case-sensitive by spec but almost never in practice. Internationalized addresses need SMTPUTF8 support end to end. Plus addressing (user+tag) is supported by many providers but not all. Display names with commas must be quoted.

## Sample output

```
votak [repair] address #1: header lines must be folded under 998 characters
votak [note] address #2: a valid syntax says nothing about whether the mailbox exists
votak [repair] address #3: the local part is case-sensitive by spec but almost never in
votak [pass] address #4: internationalized addresses need SMTPUTF8 support end to end
votak [note] address #5: plus addressing (user+tag) is supported by many providers bu
votak [pass] address #6: display names with commas must be quoted
votak [note] address #7: header lines must be folded under 998 characters
votak [repair] address #8: a valid syntax says nothing about whether the mailbox exists
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

votak only handles smarthost fix for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
