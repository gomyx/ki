# fipav

I wrote fipav after the third time hole report in geographic coordinates broke a release; it is one Python file.

fipav - hole report for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/ki/releases) and [wiki](https://github.com/gomyx/ki/wiki)

## Motivation

The short version: degrees-minutes-seconds strings use several symbol conventions. Also, WGS84 and web mercator coordinates look alike but are not interchangeable.

## Running it

```sh
python -m fipav sample.geo
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Ring winding order matters in GeoJSON RFC 7946.
- GeoJSON puts longitude before latitude, the reverse of most maps.
- Polygons that cross the antimeridian need special handling.

## Getting it

```sh
pip install git+https://github.com/gomyx/ki
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on geographic coordinates

Degrees-minutes-seconds strings use several symbol conventions. WGS84 and web mercator coordinates look alike but are not interchangeable. Ring winding order matters in GeoJSON RFC 7946. GeoJSON puts longitude before latitude, the reverse of most maps. Polygons that cross the antimeridian need special handling. Distance on a sphere is not Euclidean; haversine is the usual approximation.

## Sample output

```
fipav [note] point #1: degrees-minutes-seconds strings use several symbol conventio
fipav [note] point #2: WGS84 and web mercator coordinates look alike but are not in
fipav [note] point #3: ring winding order matters in GeoJSON RFC 7946
fipav [repair] point #4: GeoJSON puts longitude before latitude, the reverse of most 
fipav [repair] point #5: polygons that cross the antimeridian need special handling
fipav [pass] point #6: distance on a sphere is not Euclidean; haversine is the usua
fipav [repair] point #7: degrees-minutes-seconds strings use several symbol conventio
fipav [note] point #8: WGS84 and web mercator coordinates look alike but are not in
fipav [pass] point #9: ring winding order matters in GeoJSON RFC 7946
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

fipav only handles hole report for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
