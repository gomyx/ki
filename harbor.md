# gawuv

gawuv is a TypeScript utility that inspects dates and durations for isoweek trace issues and returns a precise exit code.

gawuv - isoweek trace for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ki/releases) and [wiki](https://github.com/gomyx/ki/wiki)

## Getting it

```sh
npm install github:gomyx/ki
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx gawuv sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N timestamps |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

The short version: epoch timestamps can be seconds, milliseconds or microseconds. Also, adding a month to January 31 has no single right answer.

## What it catches

- The IANA time zone database changes several times a year.
- Leap seconds exist in UTC but most systems ignore them.
- Time zone abbreviations like CST are ambiguous across regions.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Bug reports with a tiny reproducing timestamp get fixed first.

## Notes on dates and durations

Epoch timestamps can be seconds, milliseconds or microseconds. Adding a month to January 31 has no single right answer. The IANA time zone database changes several times a year. Leap seconds exist in UTC but most systems ignore them. Time zone abbreviations like CST are ambiguous across regions. ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Sample output

```
gawuv [pass] timestamp #1: epoch timestamps can be seconds, milliseconds or microsecond
gawuv [pass] timestamp #2: adding a month to January 31 has no single right answer
gawuv [pass] timestamp #3: the IANA time zone database changes several times a year
gawuv [pass] timestamp #4: leap seconds exist in UTC but most systems ignore them
gawuv [pass] timestamp #5: time zone abbreviations like CST are ambiguous across region
gawuv [pass] timestamp #6: ISO 8601 allows week dates and ordinal dates as well as cale
gawuv [repair] timestamp #7: epoch timestamps can be seconds, milliseconds or microsecond
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

gawuv only handles isoweek trace for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
