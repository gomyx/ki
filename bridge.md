# nizim

nizim is a TypeScript utility that inspects dates and durations for zoneinfo map issues and returns a precise exit code.

nizim - zoneinfo map for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ki/releases) and [wiki](https://github.com/gomyx/ki/wiki)

## Motivation

The short version: adding a month to January 31 has no single right answer. Also, epoch timestamps can be seconds, milliseconds or microseconds.

## Running it

```sh
npx nizim sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Time zone abbreviations like CST are ambiguous across regions.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Leap seconds exist in UTC but most systems ignore them.

## Getting it

```sh
npm install github:gomyx/ki
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

Adding a month to January 31 has no single right answer. Epoch timestamps can be seconds, milliseconds or microseconds. Time zone abbreviations like CST are ambiguous across regions. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Leap seconds exist in UTC but most systems ignore them. The IANA time zone database changes several times a year.

## Sample output

```
nizim [repair] timestamp #1: adding a month to January 31 has no single right answer
nizim [note] timestamp #2: epoch timestamps can be seconds, milliseconds or microsecond
nizim [repair] timestamp #3: time zone abbreviations like CST are ambiguous across region
nizim [pass] timestamp #4: ISO 8601 allows week dates and ordinal dates as well as cale
nizim [pass] timestamp #5: leap seconds exist in UTC but most systems ignore them
nizim [note] timestamp #6: the IANA time zone database changes several times a year
nizim [pass] timestamp #7: adding a month to January 31 has no single right answer
nizim [pass] timestamp #8: epoch timestamps can be seconds, milliseconds or microsecond
nizim [pass] timestamp #9: time zone abbreviations like CST are ambiguous across region
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

nizim only handles zoneinfo map for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
