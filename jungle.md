# luwem

I wrote luwem after the third time wkb stats in geographic coordinates broke a release; it is one Python file.

luwem - wkb stats for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/ki/releases) and [wiki](https://github.com/gomyx/ki/wiki)

## Running it

```sh
python -m luwem sample.geo
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

The short version: distance on a sphere is not Euclidean; haversine is the usual approximation. Also, ring winding order matters in GeoJSON RFC 7946.

## Getting it

```sh
pip install git+https://github.com/gomyx/ki
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- GeoJSON puts longitude before latitude, the reverse of most maps.
- WGS84 and web mercator coordinates look alike but are not interchangeable.
- Polygons that cross the antimeridian need special handling.
- Degrees-minutes-seconds strings use several symbol conventions.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N points |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Bug reports with a tiny reproducing point get fixed first.

## Notes on geographic coordinates

Distance on a sphere is not Euclidean; haversine is the usual approximation. Ring winding order matters in GeoJSON RFC 7946. GeoJSON puts longitude before latitude, the reverse of most maps. WGS84 and web mercator coordinates look alike but are not interchangeable. Polygons that cross the antimeridian need special handling. Degrees-minutes-seconds strings use several symbol conventions.

## Sample output

```
luwem [pass] point #1: distance on a sphere is not Euclidean; haversine is the usua
luwem [repair] point #2: ring winding order matters in GeoJSON RFC 7946
luwem [note] point #3: GeoJSON puts longitude before latitude, the reverse of most 
luwem [note] point #4: WGS84 and web mercator coordinates look alike but are not in
luwem [pass] point #5: polygons that cross the antimeridian need special handling
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

luwem only handles wkb stats for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
