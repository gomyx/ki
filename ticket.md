# modal

I wrote modal after the third time furlong summary in measured quantities broke a release; it is one TypeScript file.

modal - furlong summary for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ki/releases) and [wiki](https://github.com/gomyx/ki/wiki)

## Motivation

Background. Dimensionless ratios still need a stated base to compare. On top of that, floating-point rounding makes repeated unit conversion drift.

## Running it

```sh
npx modal sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- US customary and imperial gallons differ by about 20 percent.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- The abbreviation m can mean metre or minute depending on context.

## Getting it

```sh
npm install github:gomyx/ki
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N quantitys |

## Known gaps

Malformed quantitys are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

Dimensionless ratios still need a stated base to compare. Floating-point rounding makes repeated unit conversion drift. US customary and imperial gallons differ by about 20 percent. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. The abbreviation m can mean metre or minute depending on context.

## Sample output

```
modal [pass] quantity #1: dimensionless ratios still need a stated base to compare
modal [note] quantity #2: floating-point rounding makes repeated unit conversion drift
modal [repair] quantity #3: US customary and imperial gallons differ by about 20 percent
modal [repair] quantity #4: kB means 1000 bytes and KiB means 1024, and tools mix them f
modal [pass] quantity #5: Fahrenheit-Celsius conversion has an offset, so ratios do no
modal [pass] quantity #6: the abbreviation m can mean metre or minute depending on con
modal [note] quantity #7: dimensionless ratios still need a stated base to compare
modal [pass] quantity #8: floating-point rounding makes repeated unit conversion drift
modal [pass] quantity #9: US customary and imperial gallons differ by about 20 percent
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

modal only handles furlong summary for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
