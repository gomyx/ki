# jocen

jocen is a TypeScript utility that inspects measured quantities for ampere report issues and returns a precise exit code.

jocen - ampere report for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ki/releases) and [wiki](https://github.com/gomyx/ki/wiki)

## Running it

```sh
npx jocen sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: floating-point rounding makes repeated unit conversion drift, while US customary and imperial gallons differ by about 20 percent.

## Getting it

```sh
npm install github:gomyx/ki
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- The abbreviation m can mean metre or minute depending on context.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- Dimensionless ratios still need a stated base to compare.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N quantitys |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

Floating-point rounding makes repeated unit conversion drift. US customary and imperial gallons differ by about 20 percent. The abbreviation m can mean metre or minute depending on context. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Dimensionless ratios still need a stated base to compare. KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Sample output

```
jocen [repair] quantity #1: floating-point rounding makes repeated unit conversion drift
jocen [note] quantity #2: US customary and imperial gallons differ by about 20 percent
jocen [repair] quantity #3: the abbreviation m can mean metre or minute depending on con
jocen [note] quantity #4: Fahrenheit-Celsius conversion has an offset, so ratios do no
jocen [note] quantity #5: dimensionless ratios still need a stated base to compare
jocen [note] quantity #6: kB means 1000 bytes and KiB means 1024, and tools mix them f
jocen [repair] quantity #7: floating-point rounding makes repeated unit conversion drift
jocen [note] quantity #8: US customary and imperial gallons differ by about 20 percent
jocen [note] quantity #9: the abbreviation m can mean metre or minute depending on con
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
