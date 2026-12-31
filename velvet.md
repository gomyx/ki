# molax

molax is a TypeScript utility that inspects dates and durations for recur fix issues and returns a precise exit code.

molax - recur fix for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ki/releases) and [wiki](https://github.com/gomyx/ki/wiki)

## Motivation

The short version: epoch timestamps can be seconds, milliseconds or microseconds. Also, time zone abbreviations like CST are ambiguous across regions.

## Running it

```sh
npx molax sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Leap seconds exist in UTC but most systems ignore them.
- The IANA time zone database changes several times a year.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Adding a month to January 31 has no single right answer.

## Getting it

```sh
npm install github:gomyx/ki
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed timestamps are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing timestamp get fixed first.

## Notes on dates and durations

Epoch timestamps can be seconds, milliseconds or microseconds. Time zone abbreviations like CST are ambiguous across regions. Leap seconds exist in UTC but most systems ignore them. The IANA time zone database changes several times a year. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Adding a month to January 31 has no single right answer.

## Sample output

```
molax [note] timestamp #1: epoch timestamps can be seconds, milliseconds or microsecond
molax [repair] timestamp #2: time zone abbreviations like CST are ambiguous across region
molax [note] timestamp #3: leap seconds exist in UTC but most systems ignore them
molax [repair] timestamp #4: the IANA time zone database changes several times a year
molax [note] timestamp #5: ISO 8601 allows week dates and ordinal dates as well as cale
molax [repair] timestamp #6: adding a month to January 31 has no single right answer
molax [pass] timestamp #7: epoch timestamps can be seconds, milliseconds or microsecond
molax [note] timestamp #8: time zone abbreviations like CST are ambiguous across region
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

molax only handles recur fix for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
