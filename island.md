# gubow

gubow is a Python utility that inspects geographic coordinates for mgrs trace issues and returns a precise exit code.

gubow - mgrs trace for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/ki/releases) and [wiki](https://github.com/gomyx/ki/wiki)

## Motivation

Background. WGS84 and web mercator coordinates look alike but are not interchangeable. On top of that, GeoJSON puts longitude before latitude, the reverse of most maps.

## Getting it

```sh
pip install git+https://github.com/gomyx/ki
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m gubow sample.geo
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N points |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |

## What it catches

- Ring winding order matters in GeoJSON RFC 7946.
- Polygons that cross the antimeridian need special handling.
- Degrees-minutes-seconds strings use several symbol conventions.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.

## Questions

**Will it modify my geographic coordinates?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed point by point, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing point get fixed first.

## Notes on geographic coordinates

WGS84 and web mercator coordinates look alike but are not interchangeable. GeoJSON puts longitude before latitude, the reverse of most maps. Ring winding order matters in GeoJSON RFC 7946. Polygons that cross the antimeridian need special handling. Degrees-minutes-seconds strings use several symbol conventions. Distance on a sphere is not Euclidean; haversine is the usual approximation.

## Sample output

```
gubow [repair] point #1: WGS84 and web mercator coordinates look alike but are not in
gubow [repair] point #2: GeoJSON puts longitude before latitude, the reverse of most 
gubow [repair] point #3: ring winding order matters in GeoJSON RFC 7946
gubow [repair] point #4: polygons that cross the antimeridian need special handling
gubow [pass] point #5: degrees-minutes-seconds strings use several symbol conventio
gubow [note] point #6: distance on a sphere is not Euclidean; haversine is the usua
gubow [repair] point #7: WGS84 and web mercator coordinates look alike but are not in
gubow [pass] point #8: GeoJSON puts longitude before latitude, the reverse of most 
gubow [note] point #9: ring winding order matters in GeoJSON RFC 7946
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
