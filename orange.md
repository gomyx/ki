# muwiq

muwiq is a Python utility that inspects color values for whitepoint count issues and returns a precise exit code.

muwiq - whitepoint count for color values, in Python


## Links

- [Releases](https://github.com/gomyx/ki/releases) and [wiki](https://github.com/gomyx/ki/wiki)

## Motivation

It is easy to assume this is solved. It is not: HSL lightness is not perceptually uniform; OKLCH is closer, while named CSS colors differ slightly from X11 names with the same spelling.

## Running it

```sh
python -m muwiq sample.color
```

From code:

```python
from main import run

code = run(["--write", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Hex colors come in 3, 4, 6 and 8 digit forms.
- WCAG contrast uses relative luminance, not perceived lightness.
- Alpha may be written as 0-1 or as a percentage.
- SRGB values are gamma-encoded, so averaging them darkens the result.

## Getting it

```sh
pip install git+https://github.com/gomyx/ki
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on color values

HSL lightness is not perceptually uniform; OKLCH is closer. Named CSS colors differ slightly from X11 names with the same spelling. Hex colors come in 3, 4, 6 and 8 digit forms. WCAG contrast uses relative luminance, not perceived lightness. Alpha may be written as 0-1 or as a percentage. SRGB values are gamma-encoded, so averaging them darkens the result.

## Sample output

```
muwiq [repair] color #1: HSL lightness is not perceptually uniform; OKLCH is closer
muwiq [pass] color #2: named CSS colors differ slightly from X11 names with the sam
muwiq [repair] color #3: hex colors come in 3, 4, 6 and 8 digit forms
muwiq [repair] color #4: WCAG contrast uses relative luminance, not perceived lightne
muwiq [note] color #5: alpha may be written as 0-1 or as a percentage
muwiq [note] color #6: sRGB values are gamma-encoded, so averaging them darkens the
muwiq [note] color #7: HSL lightness is not perceptually uniform; OKLCH is closer
muwiq [repair] color #8: named CSS colors differ slightly from X11 names with the sam
muwiq [note] color #9: hex colors come in 3, 4, 6 and 8 digit forms
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

muwiq only handles whitepoint count for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
