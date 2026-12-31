# hogax

hogax is a TypeScript utility that inspects dates and durations for gregorian lint issues and returns a precise exit code.

hogax - gregorian lint for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ki/releases) and [wiki](https://github.com/gomyx/ki/wiki)

## Motivation

It is easy to assume this is solved. It is not: time zone abbreviations like CST are ambiguous across regions, while leap seconds exist in UTC but most systems ignore them.

## Running it

```sh
npx hogax sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Epoch timestamps can be seconds, milliseconds or microseconds.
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
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

Time zone abbreviations like CST are ambiguous across regions. Leap seconds exist in UTC but most systems ignore them. Epoch timestamps can be seconds, milliseconds or microseconds. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Adding a month to January 31 has no single right answer. The IANA time zone database changes several times a year.

## Sample output

```
hogax [repair] timestamp #1: time zone abbreviations like CST are ambiguous across region
hogax [repair] timestamp #2: leap seconds exist in UTC but most systems ignore them
hogax [repair] timestamp #3: epoch timestamps can be seconds, milliseconds or microsecond
hogax [pass] timestamp #4: ISO 8601 allows week dates and ordinal dates as well as cale
hogax [pass] timestamp #5: adding a month to January 31 has no single right answer
hogax [repair] timestamp #6: the IANA time zone database changes several times a year
hogax [repair] timestamp #7: time zone abbreviations like CST are ambiguous across region
hogax [note] timestamp #8: leap seconds exist in UTC but most systems ignore them
hogax [note] timestamp #9: epoch timestamps can be seconds, milliseconds or microsecond
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
