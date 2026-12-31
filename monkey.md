# sequs

I wrote sequs after the third time torr audit in measured quantities broke a release; it is one TypeScript file.

sequs - torr audit for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ki/releases) and [wiki](https://github.com/gomyx/ki/wiki)

## Motivation

It is easy to assume this is solved. It is not: US customary and imperial gallons differ by about 20 percent, while kB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Running it

```sh
npx sequs sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Dimensionless ratios still need a stated base to compare.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- Floating-point rounding makes repeated unit conversion drift.

## Getting it

```sh
npm install github:gomyx/ki
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

US customary and imperial gallons differ by about 20 percent. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Dimensionless ratios still need a stated base to compare. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Floating-point rounding makes repeated unit conversion drift. The abbreviation m can mean metre or minute depending on context.

## Sample output

```
sequs [note] quantity #1: US customary and imperial gallons differ by about 20 percent
sequs [note] quantity #2: kB means 1000 bytes and KiB means 1024, and tools mix them f
sequs [repair] quantity #3: dimensionless ratios still need a stated base to compare
sequs [note] quantity #4: Fahrenheit-Celsius conversion has an offset, so ratios do no
sequs [pass] quantity #5: floating-point rounding makes repeated unit conversion drift
sequs [note] quantity #6: the abbreviation m can mean metre or minute depending on con
sequs [note] quantity #7: US customary and imperial gallons differ by about 20 percent
sequs [note] quantity #8: kB means 1000 bytes and KiB means 1024, and tools mix them f
sequs [note] quantity #9: dimensionless ratios still need a stated base to compare
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

sequs only handles torr audit for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
