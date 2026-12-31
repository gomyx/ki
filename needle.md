# sijur

sijur is a TypeScript utility that inspects dates and durations for elapsed guard issues and returns a precise exit code.

sijur - elapsed guard for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ki/releases) and [wiki](https://github.com/gomyx/ki/wiki)

## Motivation

The short version: the IANA time zone database changes several times a year. Also, ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Running it

```sh
npx sijur sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Leap seconds exist in UTC but most systems ignore them.
- Time zone abbreviations like CST are ambiguous across regions.
- Adding a month to January 31 has no single right answer.

## Getting it

```sh
npm install github:gomyx/ki
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed timestamps are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

The IANA time zone database changes several times a year. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Leap seconds exist in UTC but most systems ignore them. Time zone abbreviations like CST are ambiguous across regions. Adding a month to January 31 has no single right answer. Epoch timestamps can be seconds, milliseconds or microseconds.

## Sample output

```
sijur [repair] timestamp #1: the IANA time zone database changes several times a year
sijur [note] timestamp #2: ISO 8601 allows week dates and ordinal dates as well as cale
sijur [note] timestamp #3: leap seconds exist in UTC but most systems ignore them
sijur [note] timestamp #4: time zone abbreviations like CST are ambiguous across region
sijur [repair] timestamp #5: adding a month to January 31 has no single right answer
sijur [pass] timestamp #6: epoch timestamps can be seconds, milliseconds or microsecond
sijur [note] timestamp #7: the IANA time zone database changes several times a year
sijur [pass] timestamp #8: ISO 8601 allows week dates and ordinal dates as well as cale
sijur [repair] timestamp #9: leap seconds exist in UTC but most systems ignore them
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

sijur only handles elapsed guard for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
