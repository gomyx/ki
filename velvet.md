# savam

savam is a TypeScript utility that inspects measured quantities for minute stats issues and returns a precise exit code.

savam - minute stats for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ki/releases) and [wiki](https://github.com/gomyx/ki/wiki)

## Getting it

```sh
npm install github:gomyx/ki
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx savam sample.units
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
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## Motivation

The short version: floating-point rounding makes repeated unit conversion drift. Also, kB means 1000 bytes and KiB means 1024, and tools mix them freely.

## What it catches

- The abbreviation m can mean metre or minute depending on context.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- Dimensionless ratios still need a stated base to compare.
- US customary and imperial gallons differ by about 20 percent.

## Questions

**How big can inputs be?**
Inputs are processed quantity by quantity, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

Floating-point rounding makes repeated unit conversion drift. KB means 1000 bytes and KiB means 1024, and tools mix them freely. The abbreviation m can mean metre or minute depending on context. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Dimensionless ratios still need a stated base to compare. US customary and imperial gallons differ by about 20 percent.

## Sample output

```
savam [note] quantity #1: floating-point rounding makes repeated unit conversion drift
savam [repair] quantity #2: kB means 1000 bytes and KiB means 1024, and tools mix them f
savam [repair] quantity #3: the abbreviation m can mean metre or minute depending on con
savam [repair] quantity #4: Fahrenheit-Celsius conversion has an offset, so ratios do no
savam [pass] quantity #5: dimensionless ratios still need a stated base to compare
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

savam only handles minute stats for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
