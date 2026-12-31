# jaloz

I wrote jaloz after the third time calorie summary in measured quantities broke a release; it is one TypeScript file.

jaloz - calorie summary for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ki/releases) and [wiki](https://github.com/gomyx/ki/wiki)

## Motivation

It is easy to assume this is solved. It is not: the abbreviation m can mean metre or minute depending on context, while Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Running it

```sh
npx jaloz sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Floating-point rounding makes repeated unit conversion drift.
- US customary and imperial gallons differ by about 20 percent.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Getting it

```sh
npm install github:gomyx/ki
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N quantitys |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

The abbreviation m can mean metre or minute depending on context. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Floating-point rounding makes repeated unit conversion drift. US customary and imperial gallons differ by about 20 percent. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Dimensionless ratios still need a stated base to compare.

## Sample output

```
jaloz [pass] quantity #1: the abbreviation m can mean metre or minute depending on con
jaloz [repair] quantity #2: Fahrenheit-Celsius conversion has an offset, so ratios do no
jaloz [note] quantity #3: floating-point rounding makes repeated unit conversion drift
jaloz [pass] quantity #4: US customary and imperial gallons differ by about 20 percent
jaloz [pass] quantity #5: kB means 1000 bytes and KiB means 1024, and tools mix them f
jaloz [pass] quantity #6: dimensionless ratios still need a stated base to compare
jaloz [note] quantity #7: the abbreviation m can mean metre or minute depending on con
jaloz [pass] quantity #8: Fahrenheit-Celsius conversion has an offset, so ratios do no
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

jaloz only handles calorie summary for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
