# cepas

cepas is a TypeScript utility that inspects dates and durations for stratum fix issues and returns a precise exit code.

cepas - stratum fix for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ki/releases) and [wiki](https://github.com/gomyx/ki/wiki)

## Motivation

It is easy to assume this is solved. It is not: adding a month to January 31 has no single right answer, while the IANA time zone database changes several times a year.

## Running it

```sh
npx cepas sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Epoch timestamps can be seconds, milliseconds or microseconds.
- Leap seconds exist in UTC but most systems ignore them.
- Time zone abbreviations like CST are ambiguous across regions.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Getting it

```sh
npm install github:gomyx/ki
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N timestamps |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing timestamp get fixed first.

## Notes on dates and durations

Adding a month to January 31 has no single right answer. The IANA time zone database changes several times a year. Epoch timestamps can be seconds, milliseconds or microseconds. Leap seconds exist in UTC but most systems ignore them. Time zone abbreviations like CST are ambiguous across regions. ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Sample output

```
cepas [repair] timestamp #1: adding a month to January 31 has no single right answer
cepas [repair] timestamp #2: the IANA time zone database changes several times a year
cepas [repair] timestamp #3: epoch timestamps can be seconds, milliseconds or microsecond
cepas [repair] timestamp #4: leap seconds exist in UTC but most systems ignore them
cepas [repair] timestamp #5: time zone abbreviations like CST are ambiguous across region
cepas [pass] timestamp #6: ISO 8601 allows week dates and ordinal dates as well as cale
cepas [note] timestamp #7: adding a month to January 31 has no single right answer
cepas [pass] timestamp #8: the IANA time zone database changes several times a year
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

cepas only handles stratum fix for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
