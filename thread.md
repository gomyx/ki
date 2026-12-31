# ziviq

ziviq is a TypeScript utility that inspects dates and durations for standard trace issues and returns a precise exit code.

ziviq - standard trace for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ki/releases) and [wiki](https://github.com/gomyx/ki/wiki)

## Motivation

Background. Time zone abbreviations like CST are ambiguous across regions. On top of that, epoch timestamps can be seconds, milliseconds or microseconds.

## Running it

```sh
npx ziviq sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- The IANA time zone database changes several times a year.
- Leap seconds exist in UTC but most systems ignore them.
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
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N timestamps |

## Known gaps

Malformed timestamps are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

Time zone abbreviations like CST are ambiguous across regions. Epoch timestamps can be seconds, milliseconds or microseconds. ISO 8601 allows week dates and ordinal dates as well as calendar dates. The IANA time zone database changes several times a year. Leap seconds exist in UTC but most systems ignore them. Adding a month to January 31 has no single right answer.

## Sample output

```
ziviq [pass] timestamp #1: time zone abbreviations like CST are ambiguous across region
ziviq [repair] timestamp #2: epoch timestamps can be seconds, milliseconds or microsecond
ziviq [repair] timestamp #3: ISO 8601 allows week dates and ordinal dates as well as cale
ziviq [repair] timestamp #4: the IANA time zone database changes several times a year
ziviq [repair] timestamp #5: leap seconds exist in UTC but most systems ignore them
ziviq [repair] timestamp #6: adding a month to January 31 has no single right answer
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

ziviq only handles standard trace for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
