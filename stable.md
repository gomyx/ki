# xucuj

xucuj is a Python utility that inspects geographic coordinates for loxodrome score issues and returns a precise exit code.

xucuj - loxodrome score for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/ki/releases) and [wiki](https://github.com/gomyx/ki/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/ki
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m xucuj sample.geo
```

From code:

```python
from main import run

code = run(["--write", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N points |
| `-` | read from stdin |

## Motivation

The short version: WGS84 and web mercator coordinates look alike but are not interchangeable. Also, polygons that cross the antimeridian need special handling.

## What it catches

- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- Degrees-minutes-seconds strings use several symbol conventions.
- Ring winding order matters in GeoJSON RFC 7946.
- GeoJSON puts longitude before latitude, the reverse of most maps.

## Questions

**Will it modify my geographic coordinates?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Bug reports with a tiny reproducing point get fixed first.

## Notes on geographic coordinates

WGS84 and web mercator coordinates look alike but are not interchangeable. Polygons that cross the antimeridian need special handling. Distance on a sphere is not Euclidean; haversine is the usual approximation. Degrees-minutes-seconds strings use several symbol conventions. Ring winding order matters in GeoJSON RFC 7946. GeoJSON puts longitude before latitude, the reverse of most maps.

## Sample output

```
xucuj [note] point #1: WGS84 and web mercator coordinates look alike but are not in
xucuj [note] point #2: polygons that cross the antimeridian need special handling
xucuj [repair] point #3: distance on a sphere is not Euclidean; haversine is the usua
xucuj [repair] point #4: degrees-minutes-seconds strings use several symbol conventio
xucuj [pass] point #5: ring winding order matters in GeoJSON RFC 7946
xucuj [note] point #6: GeoJSON puts longitude before latitude, the reverse of most 
xucuj [repair] point #7: WGS84 and web mercator coordinates look alike but are not in
xucuj [repair] point #8: polygons that cross the antimeridian need special handling
xucuj [pass] point #9: distance on a sphere is not Euclidean; haversine is the usua
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
