# lisuq

lisuq is a Python utility that inspects color values for invert diff issues and returns a precise exit code.

lisuq - invert diff for color values, in Python


## Links

- [Releases](https://github.com/gomyx/ki/releases) and [wiki](https://github.com/gomyx/ki/wiki)

## Motivation

The short version: HSL lightness is not perceptually uniform; OKLCH is closer. Also, alpha may be written as 0-1 or as a percentage.

## Running it

```sh
python -m lisuq sample.color
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- SRGB values are gamma-encoded, so averaging them darkens the result.
- Named CSS colors differ slightly from X11 names with the same spelling.
- Hex colors come in 3, 4, 6 and 8 digit forms.

## Getting it

```sh
pip install git+https://github.com/gomyx/ki
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on color values

HSL lightness is not perceptually uniform; OKLCH is closer. Alpha may be written as 0-1 or as a percentage. SRGB values are gamma-encoded, so averaging them darkens the result. Named CSS colors differ slightly from X11 names with the same spelling. Hex colors come in 3, 4, 6 and 8 digit forms. WCAG contrast uses relative luminance, not perceived lightness.

## Sample output

```
lisuq [pass] color #1: HSL lightness is not perceptually uniform; OKLCH is closer
lisuq [pass] color #2: alpha may be written as 0-1 or as a percentage
lisuq [repair] color #3: sRGB values are gamma-encoded, so averaging them darkens the
lisuq [pass] color #4: named CSS colors differ slightly from X11 names with the sam
lisuq [repair] color #5: hex colors come in 3, 4, 6 and 8 digit forms
lisuq [pass] color #6: WCAG contrast uses relative luminance, not perceived lightne
lisuq [repair] color #7: HSL lightness is not perceptually uniform; OKLCH is closer
lisuq [note] color #8: alpha may be written as 0-1 or as a percentage
lisuq [pass] color #9: sRGB values are gamma-encoded, so averaging them darkens the
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

lisuq only handles invert diff for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

lisuq only handles invert diff for color values. Anything else is left to other tools.
