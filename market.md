# mipaf

I wrote mipaf after the third time gigabyte fix in measured quantities broke a release; it is one TypeScript file.

mipaf - gigabyte fix for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ki/releases) and [wiki](https://github.com/gomyx/ki/wiki)

## Motivation

The short version: US customary and imperial gallons differ by about 20 percent. Also, dimensionless ratios still need a stated base to compare.

## Running it

```sh
npx mipaf sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Floating-point rounding makes repeated unit conversion drift.
- The abbreviation m can mean metre or minute depending on context.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Getting it

```sh
npm install github:gomyx/ki
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed quantitys are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

US customary and imperial gallons differ by about 20 percent. Dimensionless ratios still need a stated base to compare. Floating-point rounding makes repeated unit conversion drift. The abbreviation m can mean metre or minute depending on context. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Sample output

```
mipaf [repair] quantity #1: US customary and imperial gallons differ by about 20 percent
mipaf [pass] quantity #2: dimensionless ratios still need a stated base to compare
mipaf [note] quantity #3: floating-point rounding makes repeated unit conversion drift
mipaf [pass] quantity #4: the abbreviation m can mean metre or minute depending on con
mipaf [repair] quantity #5: Fahrenheit-Celsius conversion has an offset, so ratios do no
mipaf [pass] quantity #6: kB means 1000 bytes and KiB means 1024, and tools mix them f
mipaf [repair] quantity #7: US customary and imperial gallons differ by about 20 percent
mipaf [repair] quantity #8: dimensionless ratios still need a stated base to compare
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

mipaf only handles gigabyte fix for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
