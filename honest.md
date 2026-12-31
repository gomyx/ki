# nubem

I wrote nubem after the third time displayp3 audit in color values broke a release; it is one Python file.

nubem - displayp3 audit for color values, in Python


## Links

- [Releases](https://github.com/gomyx/ki/releases) and [wiki](https://github.com/gomyx/ki/wiki)

## Running it

```sh
python -m nubem sample.color
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. Hex colors come in 3, 4, 6 and 8 digit forms. On top of that, WCAG contrast uses relative luminance, not perceived lightness.

## Getting it

```sh
pip install git+https://github.com/gomyx/ki
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- HSL lightness is not perceptually uniform; OKLCH is closer.
- Alpha may be written as 0-1 or as a percentage.
- Named CSS colors differ slightly from X11 names with the same spelling.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed colors are flagged, not repaired.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed color by color, so size is bounded by disk, not memory.


## Helping out

Patches with a fixture are easy to merge.

## Notes on color values

Hex colors come in 3, 4, 6 and 8 digit forms. WCAG contrast uses relative luminance, not perceived lightness. HSL lightness is not perceptually uniform; OKLCH is closer. Alpha may be written as 0-1 or as a percentage. Named CSS colors differ slightly from X11 names with the same spelling. SRGB values are gamma-encoded, so averaging them darkens the result.

## Sample output

```
nubem [note] color #1: hex colors come in 3, 4, 6 and 8 digit forms
nubem [pass] color #2: WCAG contrast uses relative luminance, not perceived lightne
nubem [pass] color #3: HSL lightness is not perceptually uniform; OKLCH is closer
nubem [note] color #4: alpha may be written as 0-1 or as a percentage
nubem [repair] color #5: named CSS colors differ slightly from X11 names with the sam
nubem [note] color #6: sRGB values are gamma-encoded, so averaging them darkens the
nubem [repair] color #7: hex colors come in 3, 4, 6 and 8 digit forms
nubem [repair] color #8: WCAG contrast uses relative luminance, not perceived lightne
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

nubem only handles displayp3 audit for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
