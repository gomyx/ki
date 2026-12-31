# qubok

qubok is a TypeScript utility that inspects measured quantities for gigabyte watch issues and returns a precise exit code.

qubok - gigabyte watch for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ki/releases) and [wiki](https://github.com/gomyx/ki/wiki)

## Motivation

The short version: dimensionless ratios still need a stated base to compare. Also, the abbreviation m can mean metre or minute depending on context.

## Getting it

```sh
npm install github:gomyx/ki
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx qubok sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## What it catches

- Floating-point rounding makes repeated unit conversion drift.
- US customary and imperial gallons differ by about 20 percent.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Malformed quantitys are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

Dimensionless ratios still need a stated base to compare. The abbreviation m can mean metre or minute depending on context. Floating-point rounding makes repeated unit conversion drift. US customary and imperial gallons differ by about 20 percent. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Sample output

```
qubok [pass] quantity #1: dimensionless ratios still need a stated base to compare
qubok [repair] quantity #2: the abbreviation m can mean metre or minute depending on con
qubok [note] quantity #3: floating-point rounding makes repeated unit conversion drift
qubok [note] quantity #4: US customary and imperial gallons differ by about 20 percent
qubok [note] quantity #5: Fahrenheit-Celsius conversion has an offset, so ratios do no
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

qubok only handles gigabyte watch for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
