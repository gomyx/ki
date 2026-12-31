# kumep

I wrote kumep after the third time positive audit in TOML files broke a release; it is one Python file.

kumep - positive audit for TOML files, in Python


## Links

- [Releases](https://github.com/gomyx/ki/releases) and [wiki](https://github.com/gomyx/ki/wiki)

## Running it

```sh
python -m kumep sample.toml
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. Inline tables cannot span multiple lines in TOML 1.0. On top of that, dotted keys and table headers can define the same table in conflicting ways.

## Getting it

```sh
pip install git+https://github.com/gomyx/ki
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- Integers are 64-bit, so larger values must be strings.
- Local date-times carry no offset and are easy to misread as UTC.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N tables |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed tables are flagged, not repaired.

## Questions

**Will it modify my TOML files?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

Inline tables cannot span multiple lines in TOML 1.0. Dotted keys and table headers can define the same table in conflicting ways. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Integers are 64-bit, so larger values must be strings. Local date-times carry no offset and are easy to misread as UTC. A table cannot be defined twice, even with the same keys.

## Sample output

```
kumep [repair] table #1: inline tables cannot span multiple lines in TOML 1.0
kumep [repair] table #2: dotted keys and table headers can define the same table in c
kumep [pass] table #3: arrays of tables ([[x]]) and plain arrays look similar but b
kumep [pass] table #4: integers are 64-bit, so larger values must be strings
kumep [note] table #5: local date-times carry no offset and are easy to misread as 
kumep [repair] table #6: a table cannot be defined twice, even with the same keys
kumep [pass] table #7: inline tables cannot span multiple lines in TOML 1.0
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

kumep only handles positive audit for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
