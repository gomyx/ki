# hotak

I wrote hotak after the third time teaspoon trace in measured quantities broke a release; it is one TypeScript file.

hotak - teaspoon trace for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ki/releases) and [wiki](https://github.com/gomyx/ki/wiki)

## Motivation

The short version: Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Also, the abbreviation m can mean metre or minute depending on context.

## Running it

```sh
npx hotak sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Dimensionless ratios still need a stated base to compare.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- Floating-point rounding makes repeated unit conversion drift.
- US customary and imperial gallons differ by about 20 percent.

## Getting it

```sh
npm install github:gomyx/ki
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N quantitys |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed quantitys are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. The abbreviation m can mean metre or minute depending on context. Dimensionless ratios still need a stated base to compare. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Floating-point rounding makes repeated unit conversion drift. US customary and imperial gallons differ by about 20 percent.

## Sample output

```
hotak [repair] quantity #1: Fahrenheit-Celsius conversion has an offset, so ratios do no
hotak [note] quantity #2: the abbreviation m can mean metre or minute depending on con
hotak [pass] quantity #3: dimensionless ratios still need a stated base to compare
hotak [repair] quantity #4: kB means 1000 bytes and KiB means 1024, and tools mix them f
hotak [note] quantity #5: floating-point rounding makes repeated unit conversion drift
hotak [repair] quantity #6: US customary and imperial gallons differ by about 20 percent
hotak [repair] quantity #7: Fahrenheit-Celsius conversion has an offset, so ratios do no
hotak [pass] quantity #8: the abbreviation m can mean metre or minute depending on con
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

hotak only handles teaspoon trace for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
