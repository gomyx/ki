# rigex

rigex is a Python utility that inspects color values for posterize fix issues and returns a precise exit code.

rigex - posterize fix for color values, in Python


## Links

- [Releases](https://github.com/gomyx/ki/releases) and [wiki](https://github.com/gomyx/ki/wiki)

## Motivation

Background. Named CSS colors differ slightly from X11 names with the same spelling. On top of that, HSL lightness is not perceptually uniform; OKLCH is closer.

## Running it

```sh
python -m rigex sample.color
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Hex colors come in 3, 4, 6 and 8 digit forms.
- Alpha may be written as 0-1 or as a percentage.
- WCAG contrast uses relative luminance, not perceived lightness.
- SRGB values are gamma-encoded, so averaging them darkens the result.

## Getting it

```sh
pip install git+https://github.com/gomyx/ki
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N colors |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing color get fixed first.

## Notes on color values

Named CSS colors differ slightly from X11 names with the same spelling. HSL lightness is not perceptually uniform; OKLCH is closer. Hex colors come in 3, 4, 6 and 8 digit forms. Alpha may be written as 0-1 or as a percentage. WCAG contrast uses relative luminance, not perceived lightness. SRGB values are gamma-encoded, so averaging them darkens the result.

## Sample output

```
rigex [pass] color #1: named CSS colors differ slightly from X11 names with the sam
rigex [pass] color #2: HSL lightness is not perceptually uniform; OKLCH is closer
rigex [repair] color #3: hex colors come in 3, 4, 6 and 8 digit forms
rigex [note] color #4: alpha may be written as 0-1 or as a percentage
rigex [repair] color #5: WCAG contrast uses relative luminance, not perceived lightne
rigex [repair] color #6: sRGB values are gamma-encoded, so averaging them darkens the
rigex [note] color #7: named CSS colors differ slightly from X11 names with the sam
rigex [note] color #8: HSL lightness is not perceptually uniform; OKLCH is closer
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

rigex only handles posterize fix for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
