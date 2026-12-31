# rufaz

rufaz is a TypeScript utility that inspects measured quantities for milli summary issues and returns a precise exit code.

rufaz - milli summary for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ki/releases) and [wiki](https://github.com/gomyx/ki/wiki)

## Getting it

```sh
npm install github:gomyx/ki
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx rufaz sample.units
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
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N quantitys |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |

## Motivation

Background. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. On top of that, US customary and imperial gallons differ by about 20 percent.

## What it catches

- The abbreviation m can mean metre or minute depending on context.
- Dimensionless ratios still need a stated base to compare.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- Floating-point rounding makes repeated unit conversion drift.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. US customary and imperial gallons differ by about 20 percent. The abbreviation m can mean metre or minute depending on context. Dimensionless ratios still need a stated base to compare. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Floating-point rounding makes repeated unit conversion drift.

## Sample output

```
rufaz [note] quantity #1: Fahrenheit-Celsius conversion has an offset, so ratios do no
rufaz [repair] quantity #2: US customary and imperial gallons differ by about 20 percent
rufaz [repair] quantity #3: the abbreviation m can mean metre or minute depending on con
rufaz [note] quantity #4: dimensionless ratios still need a stated base to compare
rufaz [repair] quantity #5: kB means 1000 bytes and KiB means 1024, and tools mix them f
rufaz [pass] quantity #6: floating-point rounding makes repeated unit conversion drift
rufaz [repair] quantity #7: Fahrenheit-Celsius conversion has an offset, so ratios do no
rufaz [note] quantity #8: US customary and imperial gallons differ by about 20 percent
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
