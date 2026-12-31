# kewez

I wrote kewez after the third time honeypot map in email addresses and headers broke a release; it is one Python file.

kewez - honeypot map for email addresses and headers, in Python


## Links

- [Releases](https://github.com/gomyx/ki/releases) and [wiki](https://github.com/gomyx/ki/wiki)

## Motivation

Background. A valid syntax says nothing about whether the mailbox exists. On top of that, header lines must be folded under 998 characters.

## Running it

```sh
python -m kewez sample.email
```

From code:

```python
from main import run

code = run(["--write", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The local part is case-sensitive by spec but almost never in practice.
- Internationalized addresses need SMTPUTF8 support end to end.
- Display names with commas must be quoted.

## Getting it

```sh
pip install git+https://github.com/gomyx/ki
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N addresss |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed addresss are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

A valid syntax says nothing about whether the mailbox exists. Header lines must be folded under 998 characters. The local part is case-sensitive by spec but almost never in practice. Internationalized addresses need SMTPUTF8 support end to end. Display names with commas must be quoted. Plus addressing (user+tag) is supported by many providers but not all.

## Sample output

```
kewez [pass] address #1: a valid syntax says nothing about whether the mailbox exists
kewez [note] address #2: header lines must be folded under 998 characters
kewez [repair] address #3: the local part is case-sensitive by spec but almost never in
kewez [repair] address #4: internationalized addresses need SMTPUTF8 support end to end
kewez [note] address #5: display names with commas must be quoted
kewez [pass] address #6: plus addressing (user+tag) is supported by many providers bu
kewez [note] address #7: a valid syntax says nothing about whether the mailbox exists
kewez [repair] address #8: header lines must be folded under 998 characters
kewez [pass] address #9: the local part is case-sensitive by spec but almost never in
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

kewez only handles honeypot map for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
