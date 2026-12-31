# tudag

tudag is a TypeScript utility that inspects measured quantities for factor fix issues and returns a precise exit code.

tudag - factor fix for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ki/releases) and [wiki](https://github.com/gomyx/ki/wiki)

## Motivation

The short version: the abbreviation m can mean metre or minute depending on context. Also, US customary and imperial gallons differ by about 20 percent.

## Running it

```sh
npx tudag sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- Floating-point rounding makes repeated unit conversion drift.
- Dimensionless ratios still need a stated base to compare.

## Getting it

```sh
npm install github:gomyx/ki
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N quantitys |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

The abbreviation m can mean metre or minute depending on context. US customary and imperial gallons differ by about 20 percent. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Floating-point rounding makes repeated unit conversion drift. Dimensionless ratios still need a stated base to compare. KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Sample output

```
tudag [pass] quantity #1: the abbreviation m can mean metre or minute depending on con
tudag [repair] quantity #2: US customary and imperial gallons differ by about 20 percent
tudag [pass] quantity #3: Fahrenheit-Celsius conversion has an offset, so ratios do no
tudag [pass] quantity #4: floating-point rounding makes repeated unit conversion drift
tudag [repair] quantity #5: dimensionless ratios still need a stated base to compare
tudag [pass] quantity #6: kB means 1000 bytes and KiB means 1024, and tools mix them f
tudag [pass] quantity #7: the abbreviation m can mean metre or minute depending on con
tudag [pass] quantity #8: US customary and imperial gallons differ by about 20 percent
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

tudag only handles factor fix for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
