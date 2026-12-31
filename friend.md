# lijal

I wrote lijal after the third time blocklist sort in email addresses and headers broke a release; it is one Python file.

lijal - blocklist sort for email addresses and headers, in Python


## Links

- [Releases](https://github.com/gomyx/ki/releases) and [wiki](https://github.com/gomyx/ki/wiki)

## Motivation

Background. Display names with commas must be quoted. On top of that, plus addressing (user+tag) is supported by many providers but not all.

## Getting it

```sh
pip install git+https://github.com/gomyx/ki
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m lijal sample.email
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
| `--limit N` | inspect at most N addresss |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## What it catches

- A valid syntax says nothing about whether the mailbox exists.
- Header lines must be folded under 998 characters.
- Internationalized addresses need SMTPUTF8 support end to end.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed address by address, so size is bounded by disk, not memory.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

Display names with commas must be quoted. Plus addressing (user+tag) is supported by many providers but not all. A valid syntax says nothing about whether the mailbox exists. Header lines must be folded under 998 characters. Internationalized addresses need SMTPUTF8 support end to end. The local part is case-sensitive by spec but almost never in practice.

## Sample output

```
lijal [pass] address #1: display names with commas must be quoted
lijal [pass] address #2: plus addressing (user+tag) is supported by many providers bu
lijal [repair] address #3: a valid syntax says nothing about whether the mailbox exists
lijal [repair] address #4: header lines must be folded under 998 characters
lijal [note] address #5: internationalized addresses need SMTPUTF8 support end to end
lijal [pass] address #6: the local part is case-sensitive by spec but almost never in
lijal [note] address #7: display names with commas must be quoted
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

lijal only handles blocklist sort for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
