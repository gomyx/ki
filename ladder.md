# badac

badac is a Python utility that inspects TOML files for valuelen stats issues and returns a precise exit code.

badac - valuelen stats for TOML files, in Python


## Links

- [Releases](https://github.com/gomyx/ki/releases) and [wiki](https://github.com/gomyx/ki/wiki)

## Motivation

Background. Inline tables cannot span multiple lines in TOML 1.0. On top of that, integers are 64-bit, so larger values must be strings.

## Running it

```sh
python -m badac sample.toml
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Dotted keys and table headers can define the same table in conflicting ways.
- A table cannot be defined twice, even with the same keys.
- Local date-times carry no offset and are easy to misread as UTC.
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Getting it

```sh
pip install git+https://github.com/gomyx/ki
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

Inline tables cannot span multiple lines in TOML 1.0. Integers are 64-bit, so larger values must be strings. Dotted keys and table headers can define the same table in conflicting ways. A table cannot be defined twice, even with the same keys. Local date-times carry no offset and are easy to misread as UTC. Arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Sample output

```
badac [pass] table #1: inline tables cannot span multiple lines in TOML 1.0
badac [note] table #2: integers are 64-bit, so larger values must be strings
badac [pass] table #3: dotted keys and table headers can define the same table in c
badac [note] table #4: a table cannot be defined twice, even with the same keys
badac [repair] table #5: local date-times carry no offset and are easy to misread as 
badac [note] table #6: arrays of tables ([[x]]) and plain arrays look similar but b
badac [note] table #7: inline tables cannot span multiple lines in TOML 1.0
badac [pass] table #8: integers are 64-bit, so larger values must be strings
badac [note] table #9: dotted keys and table headers can define the same table in c
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

badac only handles valuelen stats for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
