# pubib

I wrote pubib after the third time overflow audit in TOML files broke a release; it is one Python file.

pubib - overflow audit for TOML files, in Python


## Links

- [Releases](https://github.com/gomyx/ki/releases) and [wiki](https://github.com/gomyx/ki/wiki)

## Running it

```sh
python -m pubib sample.toml
```

From code:

```python
from main import run

code = run(["--write", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

The short version: local date-times carry no offset and are easy to misread as UTC. Also, integers are 64-bit, so larger values must be strings.

## Getting it

```sh
pip install git+https://github.com/gomyx/ki
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- Inline tables cannot span multiple lines in TOML 1.0.
- Dotted keys and table headers can define the same table in conflicting ways.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N tables |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**How big can inputs be?**
Inputs are processed table by table, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my TOML files?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TOML files

Local date-times carry no offset and are easy to misread as UTC. Integers are 64-bit, so larger values must be strings. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Inline tables cannot span multiple lines in TOML 1.0. Dotted keys and table headers can define the same table in conflicting ways. A table cannot be defined twice, even with the same keys.

## Sample output

```
pubib [note] table #1: local date-times carry no offset and are easy to misread as 
pubib [pass] table #2: integers are 64-bit, so larger values must be strings
pubib [pass] table #3: arrays of tables ([[x]]) and plain arrays look similar but b
pubib [repair] table #4: inline tables cannot span multiple lines in TOML 1.0
pubib [note] table #5: dotted keys and table headers can define the same table in c
pubib [repair] table #6: a table cannot be defined twice, even with the same keys
pubib [pass] table #7: local date-times carry no offset and are easy to misread as 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
