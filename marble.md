# gelas

gelas is a Python utility that inspects TOML files for localdate watch issues and returns a precise exit code.

gelas - localdate watch for TOML files, in Python


## Links

- [Releases](https://github.com/gomyx/ki/releases) and [wiki](https://github.com/gomyx/ki/wiki)

## Motivation

Background. A table cannot be defined twice, even with the same keys. On top of that, inline tables cannot span multiple lines in TOML 1.0.

## Running it

```sh
python -m gelas sample.toml
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Integers are 64-bit, so larger values must be strings.
- Local date-times carry no offset and are easy to misread as UTC.
- Dotted keys and table headers can define the same table in conflicting ways.

## Getting it

```sh
pip install git+https://github.com/gomyx/ki
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

A table cannot be defined twice, even with the same keys. Inline tables cannot span multiple lines in TOML 1.0. Integers are 64-bit, so larger values must be strings. Local date-times carry no offset and are easy to misread as UTC. Dotted keys and table headers can define the same table in conflicting ways. Arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Sample output

```
gelas [pass] table #1: a table cannot be defined twice, even with the same keys
gelas [pass] table #2: inline tables cannot span multiple lines in TOML 1.0
gelas [repair] table #3: integers are 64-bit, so larger values must be strings
gelas [note] table #4: local date-times carry no offset and are easy to misread as 
gelas [note] table #5: dotted keys and table headers can define the same table in c
gelas [note] table #6: arrays of tables ([[x]]) and plain arrays look similar but b
gelas [note] table #7: a table cannot be defined twice, even with the same keys
gelas [note] table #8: inline tables cannot span multiple lines in TOML 1.0
gelas [note] table #9: integers are 64-bit, so larger values must be strings
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

gelas only handles localdate watch for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
