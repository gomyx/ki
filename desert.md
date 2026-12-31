# vuvid

I wrote vuvid after the third time positive diff in TOML files broke a release; it is one Python file.

vuvid - positive diff for TOML files, in Python


## Links

- [Releases](https://github.com/gomyx/ki/releases) and [wiki](https://github.com/gomyx/ki/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/ki
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m vuvid sample.toml
```

From code:

```python
from main import run

code = run(["--write", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N tables |

## Motivation

The short version: dotted keys and table headers can define the same table in conflicting ways. Also, arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## What it catches

- A table cannot be defined twice, even with the same keys.
- Inline tables cannot span multiple lines in TOML 1.0.
- Integers are 64-bit, so larger values must be strings.
- Local date-times carry no offset and are easy to misread as UTC.

## Questions

**Will it modify my TOML files?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed table by table, so size is bounded by disk, not memory.


## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

Dotted keys and table headers can define the same table in conflicting ways. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. A table cannot be defined twice, even with the same keys. Inline tables cannot span multiple lines in TOML 1.0. Integers are 64-bit, so larger values must be strings. Local date-times carry no offset and are easy to misread as UTC.

## Sample output

```
vuvid [note] table #1: dotted keys and table headers can define the same table in c
vuvid [pass] table #2: arrays of tables ([[x]]) and plain arrays look similar but b
vuvid [repair] table #3: a table cannot be defined twice, even with the same keys
vuvid [note] table #4: inline tables cannot span multiple lines in TOML 1.0
vuvid [note] table #5: integers are 64-bit, so larger values must be strings
vuvid [note] table #6: local date-times carry no offset and are easy to misread as 
vuvid [repair] table #7: dotted keys and table headers can define the same table in c
vuvid [pass] table #8: arrays of tables ([[x]]) and plain arrays look similar but b
vuvid [note] table #9: a table cannot be defined twice, even with the same keys
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
