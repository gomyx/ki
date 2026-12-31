# jequw

jequw is a TypeScript utility that inspects measured quantities for lumen lint issues and returns a precise exit code.

jequw - lumen lint for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ki/releases) and [wiki](https://github.com/gomyx/ki/wiki)

## Motivation

It is easy to assume this is solved. It is not: Fahrenheit-Celsius conversion has an offset, so ratios do not survive it, while kB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Running it

```sh
npx jequw sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Dimensionless ratios still need a stated base to compare.
- Floating-point rounding makes repeated unit conversion drift.
- The abbreviation m can mean metre or minute depending on context.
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
| `--fail-fast` | stop at the first finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Dimensionless ratios still need a stated base to compare. Floating-point rounding makes repeated unit conversion drift. The abbreviation m can mean metre or minute depending on context. US customary and imperial gallons differ by about 20 percent.

## Sample output

```
jequw [repair] quantity #1: Fahrenheit-Celsius conversion has an offset, so ratios do no
jequw [repair] quantity #2: kB means 1000 bytes and KiB means 1024, and tools mix them f
jequw [note] quantity #3: dimensionless ratios still need a stated base to compare
jequw [repair] quantity #4: floating-point rounding makes repeated unit conversion drift
jequw [pass] quantity #5: the abbreviation m can mean metre or minute depending on con
jequw [pass] quantity #6: US customary and imperial gallons differ by about 20 percent
jequw [pass] quantity #7: Fahrenheit-Celsius conversion has an offset, so ratios do no
jequw [repair] quantity #8: kB means 1000 bytes and KiB means 1024, and tools mix them f
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

jequw only handles lumen lint for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
