# vajic

I wrote vajic after the third time mile stats in measured quantities broke a release; it is one TypeScript file.

vajic - mile stats for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ki/releases) and [wiki](https://github.com/gomyx/ki/wiki)

## Getting it

```sh
npm install github:gomyx/ki
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx vajic sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |

## Motivation

It is easy to assume this is solved. It is not: kB means 1000 bytes and KiB means 1024, and tools mix them freely, while Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## What it catches

- The abbreviation m can mean metre or minute depending on context.
- US customary and imperial gallons differ by about 20 percent.
- Floating-point rounding makes repeated unit conversion drift.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed quantity by quantity, so size is bounded by disk, not memory.

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

KB means 1000 bytes and KiB means 1024, and tools mix them freely. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. The abbreviation m can mean metre or minute depending on context. US customary and imperial gallons differ by about 20 percent. Floating-point rounding makes repeated unit conversion drift. Dimensionless ratios still need a stated base to compare.

## Sample output

```
vajic [note] quantity #1: kB means 1000 bytes and KiB means 1024, and tools mix them f
vajic [note] quantity #2: Fahrenheit-Celsius conversion has an offset, so ratios do no
vajic [repair] quantity #3: the abbreviation m can mean metre or minute depending on con
vajic [repair] quantity #4: US customary and imperial gallons differ by about 20 percent
vajic [repair] quantity #5: floating-point rounding makes repeated unit conversion drift
vajic [repair] quantity #6: dimensionless ratios still need a stated base to compare
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
