# peqep

peqep is a TypeScript utility that inspects dates and durations for microsec lint issues and returns a precise exit code.

peqep - microsec lint for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ki/releases) and [wiki](https://github.com/gomyx/ki/wiki)

## Motivation

The short version: leap seconds exist in UTC but most systems ignore them. Also, adding a month to January 31 has no single right answer.

## Running it

```sh
npx peqep sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Time zone abbreviations like CST are ambiguous across regions.
- Epoch timestamps can be seconds, milliseconds or microseconds.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Getting it

```sh
npm install github:gomyx/ki
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N timestamps |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

Leap seconds exist in UTC but most systems ignore them. Adding a month to January 31 has no single right answer. Time zone abbreviations like CST are ambiguous across regions. Epoch timestamps can be seconds, milliseconds or microseconds. ISO 8601 allows week dates and ordinal dates as well as calendar dates. The IANA time zone database changes several times a year.

## Sample output

```
peqep [note] timestamp #1: leap seconds exist in UTC but most systems ignore them
peqep [repair] timestamp #2: adding a month to January 31 has no single right answer
peqep [repair] timestamp #3: time zone abbreviations like CST are ambiguous across region
peqep [pass] timestamp #4: epoch timestamps can be seconds, milliseconds or microsecond
peqep [repair] timestamp #5: ISO 8601 allows week dates and ordinal dates as well as cale
peqep [pass] timestamp #6: the IANA time zone database changes several times a year
peqep [note] timestamp #7: leap seconds exist in UTC but most systems ignore them
peqep [pass] timestamp #8: adding a month to January 31 has no single right answer
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

peqep only handles microsec lint for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
