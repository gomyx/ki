# waqip

waqip is a Python utility that inspects geographic coordinates for disjoint stats issues and returns a precise exit code.

waqip - disjoint stats for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/ki/releases) and [wiki](https://github.com/gomyx/ki/wiki)

## Motivation

Background. Degrees-minutes-seconds strings use several symbol conventions. On top of that, ring winding order matters in GeoJSON RFC 7946.

## Running it

```sh
python -m waqip sample.geo
```

From code:

```python
from main import run

code = run(["--write", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Polygons that cross the antimeridian need special handling.
- WGS84 and web mercator coordinates look alike but are not interchangeable.
- GeoJSON puts longitude before latitude, the reverse of most maps.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.

## Getting it

```sh
pip install git+https://github.com/gomyx/ki
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N points |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on geographic coordinates

Degrees-minutes-seconds strings use several symbol conventions. Ring winding order matters in GeoJSON RFC 7946. Polygons that cross the antimeridian need special handling. WGS84 and web mercator coordinates look alike but are not interchangeable. GeoJSON puts longitude before latitude, the reverse of most maps. Distance on a sphere is not Euclidean; haversine is the usual approximation.

## Sample output

```
waqip [repair] point #1: degrees-minutes-seconds strings use several symbol conventio
waqip [repair] point #2: ring winding order matters in GeoJSON RFC 7946
waqip [repair] point #3: polygons that cross the antimeridian need special handling
waqip [pass] point #4: WGS84 and web mercator coordinates look alike but are not in
waqip [pass] point #5: GeoJSON puts longitude before latitude, the reverse of most 
waqip [pass] point #6: distance on a sphere is not Euclidean; haversine is the usua
waqip [note] point #7: degrees-minutes-seconds strings use several symbol conventio
waqip [repair] point #8: ring winding order matters in GeoJSON RFC 7946
waqip [note] point #9: polygons that cross the antimeridian need special handling
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

waqip only handles disjoint stats for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
