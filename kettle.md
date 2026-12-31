# bamon

I wrote bamon after the third time geofence score in geographic coordinates broke a release; it is one Python file.

bamon - geofence score for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/ki/releases) and [wiki](https://github.com/gomyx/ki/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/ki
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m bamon sample.geo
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
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## Motivation

It is easy to assume this is solved. It is not: polygons that cross the antimeridian need special handling, while distance on a sphere is not Euclidean; haversine is the usual approximation.

## What it catches

- Degrees-minutes-seconds strings use several symbol conventions.
- Ring winding order matters in GeoJSON RFC 7946.
- GeoJSON puts longitude before latitude, the reverse of most maps.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Patches with a fixture are easy to merge.

## Notes on geographic coordinates

Polygons that cross the antimeridian need special handling. Distance on a sphere is not Euclidean; haversine is the usual approximation. Degrees-minutes-seconds strings use several symbol conventions. Ring winding order matters in GeoJSON RFC 7946. GeoJSON puts longitude before latitude, the reverse of most maps. WGS84 and web mercator coordinates look alike but are not interchangeable.

## Sample output

```
bamon [note] point #1: polygons that cross the antimeridian need special handling
bamon [pass] point #2: distance on a sphere is not Euclidean; haversine is the usua
bamon [pass] point #3: degrees-minutes-seconds strings use several symbol conventio
bamon [pass] point #4: ring winding order matters in GeoJSON RFC 7946
bamon [note] point #5: GeoJSON puts longitude before latitude, the reverse of most 
bamon [note] point #6: WGS84 and web mercator coordinates look alike but are not in
bamon [pass] point #7: polygons that cross the antimeridian need special handling
bamon [pass] point #8: distance on a sphere is not Euclidean; haversine is the usua
bamon [pass] point #9: degrees-minutes-seconds strings use several symbol conventio
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

bamon only handles geofence score for geographic coordinates. Anything else is left to other tools.
