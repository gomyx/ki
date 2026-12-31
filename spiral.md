# guleb

I wrote guleb after the third time ampere diff in measured quantities broke a release; it is one TypeScript file.

guleb - ampere diff for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ki/releases) and [wiki](https://github.com/gomyx/ki/wiki)

## Running it

```sh
npx guleb sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: kB means 1000 bytes and KiB means 1024, and tools mix them freely, while dimensionless ratios still need a stated base to compare.

## Getting it

```sh
npm install github:gomyx/ki
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Floating-point rounding makes repeated unit conversion drift.
- The abbreviation m can mean metre or minute depending on context.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- US customary and imperial gallons differ by about 20 percent.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N quantitys |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

KB means 1000 bytes and KiB means 1024, and tools mix them freely. Dimensionless ratios still need a stated base to compare. Floating-point rounding makes repeated unit conversion drift. The abbreviation m can mean metre or minute depending on context. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. US customary and imperial gallons differ by about 20 percent.

## Sample output

```
guleb [pass] quantity #1: kB means 1000 bytes and KiB means 1024, and tools mix them f
guleb [note] quantity #2: dimensionless ratios still need a stated base to compare
guleb [note] quantity #3: floating-point rounding makes repeated unit conversion drift
guleb [repair] quantity #4: the abbreviation m can mean metre or minute depending on con
guleb [repair] quantity #5: Fahrenheit-Celsius conversion has an offset, so ratios do no
guleb [note] quantity #6: US customary and imperial gallons differ by about 20 percent
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
